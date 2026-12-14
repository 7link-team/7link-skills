# 7link Skills

A collection of independently installable Agent Skills.

| Skill | Purpose |
| --- | --- |
| [deep-acceptance-test](skills/deep-acceptance-test/SKILL.md) | Evidence-based release acceptance for any software type (services, clients, libraries, CLIs, pipelines, AI features, IaC, firmware): design, code, data, interface contracts, menu/interface/data permissions, web URL state, design principles, distributed baseline (Snowflake IDs, UTC), end-to-end workflows, systematic case inventory with input and file baselines, scored case review, spreadsheet case export (functional and smoke), risk-tiered coverage analysis, defect fix tracking, and targeted regression |

## Discover and install

List the skills in this repository.

```sh
npx skills add 7link-team/7link-skills --list
```

Run the following from the project where you want to use the skill.

```sh
npx skills add 7link-team/7link-skills --skill deep-acceptance-test --agent codex
```

Add `--global` for a user-level installation.

## Add a skill

1. Create `skills/<skill-name>/SKILL.md`. Use lowercase letters, digits, and hyphens for the directory name. Match it to the YAML `name` and describe when the skill applies in `description`.
2. Place required `references/`, `scripts/`, `assets/`, or `agents/` inside that skill. Use relative links so the package works on its own.
3. Update the index above. Run `npx skills add . --list` from the repository root, then install the new skill into a temporary project to verify discovery and packaging.
