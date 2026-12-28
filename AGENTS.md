# Guidelines

- For new DOM/browser API usage, use `app.ownerDocument` and `app.ownerWindow` instead of globals; without `app`, derive them from the mounted node's `ownerDocument` and its `defaultView`.
- When overriding properties of an existing type, prefer `Merge<Base, Overrides>` from `@excalidraw/common/utility-types` over `Omit<Base, keyof Overrides> & Overrides`.

# Crowdin (translations)

Crowdin is the source of truth for `packages/excalidraw/locales/*.json` (except `en.json`). The GitHub integration reads `en.json` from `master` (Crowdin branch `master`, hence `-b master` on every CLI command) and pushes translations to `l10n_master`; edits committed straight to locale files are overwritten on its next sync.

Workflow for changing translations:

1. Check out `l10n_master` and pull. Older locale files would be imported as extra translations and can override translators' newer fixes.
2. Edit the locale JSON files; keep `{{placeholders}}` and tags intact.
3. Upload each edited language: `crowdin upload translations -b master -l <lang> --import-eq-suggestions --preserve-hierarchy`.
   - `--preserve-hierarchy` is required: without it the CLI looks for `en.json` at the root of the Crowdin branch and fails ("Source file … does not exist"), even though `--dryrun` passes.
   - `-l` takes one language (repeated flags keep only the last); without it, every language is uploaded.
   - `--import-eq-suggestions` keeps translations identical to the English source (key names like `Ctrl`, `Tab`, product names); otherwise Crowdin skips them as untranslated.
   - Uploads land as unapproved suggestions. A string with an approved translation keeps exporting the approved one, so changing an approved translation also needs an approval (Crowdin editor, or the API: add the translation, then `POST /approvals`).
4. Sync back: `crowdin download -b master` in the same checkout. The output matches the integration's files byte for byte, so its next sync finds nothing to push.
5. Check `git diff`: the edited files should match your edits exactly (a mismatch means Crowdin still exports another translation). Commit and push to `l10n_master`; CI recomputes `percentages.json`.


<!-- BEGIN SYNEXIA-LDD-INVARIANT-1 -->
## Log-Driven Scaffolding Development (LDD)

Use LDD for code, tests and documentation in every project. Respect stricter local contracts, privacy, licensing and release rules.

1. Start from a chat prompt, TODO, issue or FAQ. Record its identity, pinned source, expected result, acceptance checks and unknowns.
2. Inventory the repository, project, module, package, file, class, method, behavioral atoms and imports. Resolve each caller, callee and dependency. Describe what the method does, how and why, inputs, outputs, side effects, exceptions, cost and examples.
3. Scaffold only missing behavior in an isolated candidate. Delegate to a verified reference or fail explicitly. Never replace working code with a stub. Log bounded, redacted entry, return, failure and unresolved work on each step down and up. Preserve ordering, state, lifetimes and public behavior.
4. Use MOP, M3 and CPULLM on CPU. Keep exact evidence and mandatory checks separate from summaries. Give an LLM only the unresolved task and context it needs. Verify its proposal independently.
5. Implement one cohesive atom per pass. Use tested, repeatable recipes for recurring patterns. Verify the diff, lint, compilation, tests and runtime. Record failed, held, uncovered and unrun checks explicitly.
6. Recheck affected callers, tests and documentation. Return from method to class, file, package, module, project and repository, then verify downstream consumers. A blocked dependency or missing required gate keeps the parent open.
7. Deposit authorized source, documentation, tests, redacted logs and receipts. Record the next unresolved TODO. Repeat this review for the LDD tools themselves. Logs establish observed events only.
<!-- END SYNEXIA-LDD-INVARIANT-1 -->

<!-- M3-DCD-LDD-1:2026-12-26 -->
## Donor-first review for this fork

Apply M3-DCD-1, FAQDD and SYNEXIA-LDD-1 to all modules, including bug fixes, documentation, proposals and enhancements. Preserve upstream guidance, attribution and stricter local rules. Record the source, license, behavior and tests of existing implementations. Reuse, compose, bridge or adapt them before writing code for a remaining gap.

Connect each FAQ to a contract, example and regression check. Attach imports to files and track method use separately. Reproduce bugs with bounded test-only debug probes, check the first divergence against a counterexample, and remove probes before delivery. Run deterministic M3/MOP passes and Luhn summaries before bounded CpuLLM review. Keep every mandatory diagnostic. Build each change in dependency order, run independent checks in parallel where appropriate and reconcile results serially. Record unrun checks as NOT_RUN. Keep private evidence in authorized GitHub and Drive locations.
<!-- /M3-DCD-LDD-1:2026-12-26 -->
