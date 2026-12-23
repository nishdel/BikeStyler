# Project maintenance

Public README and docs are canonical. Preserve visualization-only wording and generated-asset labels. Keep private projects, credentials and integration paths outside tracked files. Run appropriate existing checks for source changes. The OpenWiki workflow is intentionally disabled and manual-only; there is no scheduled regeneration despite the generic managed text below. Use the installed supported lifecycle in an authorized session.

<!-- OPENWIKI:START -->

## OpenWiki

This repository has a generated `openwiki/` evidence index. It is optional just-in-time context, not required startup reading.

- Do not enumerate, preload, or search wikis at task start. Use retrieval when the user asks for it, when unfamiliar architecture or dependency behavior materially affects the task, or when source inspection leaves an important uncertainty. Stop once the question is grounded.
- When those conditions apply and OpenWiki retrieval tools are available, use `openwiki_search` for just-in-time context and `openwiki_read` for the relevant complete sections. If search returns `workspace_required`, ask which listed workspace to use and retry with its ID.
- Use `openwiki_list_workspaces` or `openwiki_list_wikis` when workspace membership itself needs to be discovered.
- If the retrieval tools are unavailable, read `openwiki/quickstart.md` and follow its links to the relevant pages.
- Treat source code and tests as authoritative. A brief's unknowns and review items are verification gaps, not automatic requirements.
- Prefer the narrowest quiet validation that proves the changed behavior. Preserve complete failure output.

The scheduled OpenWiki GitHub Actions workflow refreshes the repository wiki. Do not hand-edit generated OpenWiki pages unless explicitly asked; prefer updating source code/docs and letting OpenWiki regenerate.

<!-- OPENWIKI:END -->

<!-- PROJECT-KNOWLEDGE:START -->
## Repository knowledge and review checkpoint

Use [repository notes](REPO-NOTES.md) to find maintained authorities; follow
[REVIEW.md](REVIEW.md) for candidate-bound correctness and security findings.
Preserve existing project-specific rules and stricter runtime settings. Work in
an isolated task checkout; explain what/why/before-after/tests/risks in the
originating interface before human approval to change the original repository.
Completion queues reviews; unqualified local inference remains BLOCKED. Draft
fix tasks require selection and bounded admission, never automatic repair.
Update affected maintained docs and record a project-only dated handoff. Propose
recurring verified lessons for independent review before changing rules/skills.

OpenWiki refresh is explicit within an authorized session. No scheduled paid
regeneration or publication is enabled by the upstream managed snippet. Personal
chat history and memories do not belong in this repository or its wiki.
<!-- PROJECT-KNOWLEDGE:END -->
