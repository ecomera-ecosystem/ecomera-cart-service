# AI-assisted development

`AGENTS.md` is the shared, repository-specific guide for Codex and other coding agents. Focused Skills live at `.agents/skills/<skill-name>/SKILL.md`; their YAML `name` and `description` support task matching. Contributors may explicitly invoke a Skill when their Codex interface supports it.

Create Skills for recurring cart-service workflows, keep them self-contained, and do not duplicate repository-wide rules. Validate frontmatter with the Agent Skills validator when available. Update guidance when cart APIs, Feign contracts, schema, or tests change; distinguish declared integrations from external infrastructure confirmed running.

Provide Codex clear acceptance criteria, have it inspect affected contracts before implementation, then review the focused diff and actual test output. Commit, push, merge, and deployment require explicit authorization.
