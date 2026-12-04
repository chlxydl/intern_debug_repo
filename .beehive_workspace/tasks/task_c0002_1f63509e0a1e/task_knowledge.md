# Task knowledge

<!-- METADATA:SESSION=0 -->

Accepted task definition. Product scope is one new documentation paragraph and the requested documentation build check `c0002_1f63509e0a1e`. All changes must remain on the task branch for review in PR https://github.com/chlxydl/intern_debug_repo/pull/305; do not merge or close without supervisor approval.

The repository README defines `git diff --check` as the reproducible documentation check, together with review of heading levels, lists, and links. No standalone documentation generator is configured for this change. The new paragraph appends body text only.

Document build check `c0002_1f63509e0a1e` evidence: final `git diff --check -- README.md` returned exit 0. A read-only structural assertion verified one blank separator and one appended paragraph, with no deletion or change of existing document lines, no heading/list changes, balanced inline-code delimiters, and no introduced link targets. An initial assertion incorrectly rejected the required blank separator; it was corrected and both checks were rerun successfully. This is the repository-prescribed Markdown check, not a rendered site build.
