# Ice and Fire Starling Preview 8 Port Instructions

Read this file before working in the repository. Check for additional `AGENTS.md` files in directories you will edit. Apply these instructions to delegated work and review the result before accepting it.

## Project language

- Write project files, code, comments, identifiers, reports, branch names, commit messages, issues, and pull requests in English.
- Keep translations separate from the original text and label each language clearly.
- Preserve exact names, technical literals, and quotations when translation would change their meaning.

## Git and review

- Use one focused branch per task. Do not commit directly to `main`.
- Make meaningful local commits that explain the change. Keep each commit reviewable and avoid bundling unrelated work.
- A human may push the branch, open its pull request, and merge their own routine changes when ready. Agents may create local branches and commits, but must not push, open, or merge pull requests.
- Put every proposed change through a pull request before it enters `main`. Keep the PR focused, describe behavior and evidence, and call out known gaps.
- Before changing files, inspect the branch, working tree, recent history, and existing diff. Preserve user changes, commits, and untracked work; do not reset, clean, rewrite, or overwrite work you did not create.
- Before handoff, inspect the staged changes, the diff from `main`, and every commit intended for publication. For a first push, review the entire history. If preparing PR text, verify that it matches the actual diff, commits, and checks; do not claim a PR exists unless it was opened by a human.
- Coordinate changes to licensing, access boundaries, and saved-world or other save formats with the humans responsible before implementing them. Do not make a conflicting change while coordination is unresolved; continue independent work where possible.

## Scope and implementation

- Follow the task's stated deliverable and constraints. Keep changes limited to the requested Ice and Fire port work and its necessary documentation or checks.
- Inspect the existing code and conventions before adding files or abstractions. Reuse established project patterns and prefer the smallest complete, maintainable change.
- Keep source-derived findings, implementation notes, and test evidence traceable to the relevant code, asset, or runtime observation. Distinguish direct observations from interpretation, hypotheses, and unverified behavior.
- Do not silently change gameplay, save compatibility, public interfaces, or supported target versions. Explain deliberate behavior differences and compatibility risks in the change description.
- Favor readable code, explicit error handling at data and file boundaries, and focused modules. Avoid speculative frameworks, duplicate documentation, and abstractions without a current use.

## Dependencies and assets

- Prefer the existing toolchain and dependencies. Add a dependency only when it materially simplifies or enables the requested behavior; pin or constrain versions as the repository requires and explain the reason.
- Check dependency licenses and maintenance/source provenance when relevant. Do not add a dependency whose license or origin cannot be established where that information is required for use.
- Track asset provenance: identify the source, version, path or URL, acquisition date when known, modifications, and applicable license or permission evidence. Do not infer permission from availability, a public download, or inclusion in an artifact. Mark license or redistribution status unknown when authoritative evidence is unavailable.
- Keep generated outputs and caches out of commits unless they are explicitly part of the deliverable.

## Verification and evidence

- Select checks that match the change: formatting, compilation, focused tests, package validation, source comparison, or target runtime checks as applicable. Do not imply that one stage proves another.
- Run relevant checks before handoff when available. Report the exact checks run and their outcomes; identify skipped checks and the reason.
- For behavior or parity claims, cite the inspected source, data, test, or runtime evidence and state its limits. A successful build does not prove runtime loading or visual/behavioral parity.
- Never fabricate commands, test results, measurements, licenses, user approval, runtime behavior, or repository history. Label unknowns plainly.

## Handoff

- Keep the handoff concise and useful: summarize the change, point to important files and commits, list verification performed, identify remaining uncertainty, and include proposed PR text when requested.
- Ensure the working tree and staged diff are understandable to the reviewer. Do not claim completion beyond the evidence actually collected.
