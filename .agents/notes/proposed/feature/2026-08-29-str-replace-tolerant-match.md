# Agent Note: Tolerant `str_replace` matching and a closest-region hint

Status: proposed

English | [中文](2026-08-29-str-replace-tolerant-match.zh.md)

## Problem

`str_replace_editor` locates `old_str` with a bare `content.indexOf(old_str)` and, on a miss, returns only "did not appear verbatim". Local models driven through the harness (Qwen 3.8 27B at 8-bit and 4-bit over oMLX) miss this literal contract repeatedly: they re-type the target lines from memory instead of copying them from a recent `view`, dropping a level of indentation, adding trailing whitespace, or — the case that prompted this note — starting a code span one line early by inventing an opening backtick. Each miss costs the model a `grep -n` round trip before it can retry, which at local decode speeds is the dominant cost of an edit.

Two failure classes need different answers:

- **Whitespace-only misses** (indentation shift, trailing spaces, CRLF) carry the model's intent intact; refusing them is pure friction.
- **Content misses** (a fabricated character, a dropped line) must not be auto-applied, but the model needs to see *what* the file actually says at the spot it meant.

## Proposal

Keep the literal match as the first and preferred path, then:

1. **Tolerant fallback, applied only when unique.** When the literal match fails, compare line windows after trimming trailing whitespace (which also absorbs `\r`) and require every non-blank line to carry the same indentation shift — a prefix added or a fixed count stripped, never tabs against spaces. Exactly one such window is applied: `new_str` receives the same shift and the window's line ending, and the success message says `old_str matched after normalising indentation and trailing whitespace`. More than one window is refused as `FS_AMBIGUOUS_EDIT` with the matching line numbers.
2. **Closest-region hint on a miss.** When neither match exists, score every window by per-line similarity (exact-after-trim counts 1, otherwise the common-prefix ratio) and append the best region to the `FS_EDIT_NOT_FOUND` message in `view`'s numbered format, followed by one instruction: copy `old_str` exactly from a view of those lines, including leading whitespace and markup such as backticks. Nothing is appended when no window resembles `old_str` or the file is shorter than it.

The public `old_str` vocabulary, the error codes, and the literal-match behaviour are unchanged; a model that copies correctly never sees the new paths. The default tool description is not changed here — deployments that need a stricter procedure for weaker models can set the `description` config.

## Evidence

- `packages/fs/tool-str-replace-editor/tests/tools.spec.ts`: indentation shift applied and re-indented; surplus indentation stripped with CRLF preserved; whitespace-only window; ambiguous normalised match refused; closest-region hint (fabricated backtick, tabs versus spaces, uneven shift); no hint when nothing resembles `old_str` or the file is shorter.
- Observed on a Mac mini, 2026-08-28: `old_str` began with a fabricated opening backtick one line into a wrapped Markdown code span listing repository paths; the hint names the three lines the model meant.

## Alternatives considered

**Similarity-based auto-apply (Aider-style fuzzy edit blocks).** Applying the best-scoring window above a ratio threshold would also have "fixed" the fabricated-backtick case — by editing lines the model never quoted. A content miss is exactly the case where the model's picture of the file is wrong, so the tool must show, not guess. Rejected.

**A line-range replacement command.** `replace_lines(start, end, new_str)` sidesteps `old_str` entirely and suits weaker models, but it is a new command on a tool whose vocabulary deliberately mirrors the Claude Code editor, and it does nothing for the whitespace misses that dominate. Left as a possible follow-up, not part of this change.

**Description-only guidance.** Telling the model to `view` first and copy verbatim reduces misses and remains available through the `description` config, but it does not remove the `grep -n` round trip when a miss still happens. Complementary, not sufficient.

**Normalising the file before matching.** Stripping all whitespace on both sides before `indexOf` would match more but cannot map the hit back to a precise span with the file's own indentation. The window comparison keeps the mapping exact.

## Acceptance criteria

- Every existing literal-match test passes unchanged; a literal hit never enters the tolerant path.
- A unique window differing only by trailing whitespace, line endings, or a uniform indentation shift is applied, `new_str` receives that shift and line ending, and the result says so.
- Two or more such windows refuse with `FS_AMBIGUOUS_EDIT` naming their first lines.
- A miss with a resembling region appends that region in `view`'s numbered format plus the copy-verbatim instruction; a miss with no resembling region, or a file shorter than `old_str`, appends nothing.
- `packages/fs/tool-str-replace-editor` keeps 100% per-file coverage; lint, typecheck, and `doc-sync` pass.

## Risks

- **Silent re-indentation.** When the model's `old_str` and `new_str` both carry the "wrong" indentation, the shift is applied to `new_str` as well — the intended outcome — but a model that meant to change indentation while also mis-copying it will get the file's indentation. The result message names the normalisation so the model can see what happened.
- **Hint cost on very large files.** The closest-region scan is O(file lines × `old_str` lines) common-prefix comparisons; it runs only on a miss and only after the literal and tolerant scans, and each comparison is bounded by line length.
- **Longer error output.** The hint adds up to the `old_str` line count of numbered lines to the error; the existing `<response clipped>` clipping does not apply to errors, so a pathological `old_str` of hundreds of lines echoes twice.
- **Snapshot drift.** Recorded outputs that assert the exact `FS_EDIT_NOT_FOUND` text for a resembling miss will change; none exist in the repository today.
