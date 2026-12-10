# 7link Skills

A collection of independently installable Agent Skills.

| Skill | Purpose |
| --- | --- |
| [deep-acceptance-test](skills/deep-acceptance-test/SKILL.md) | Software release acceptance across design, code, SQL, API contracts, end-to-end workflows, and targeted regression |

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
