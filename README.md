# CAP Skills

Curated set of skills helping AI coding agents build and maintain [CAP](https://cap.cloud.sap) applications.

## Included Skills

| Skill                                            | Purpose                                       |
| ------------------------------------------------ | --------------------------------------------- |
| cap-development                                  | build, extend, review; compact capability map |
| [cap-inner-loop](skills/cap-inner-loop/SKILL.md) | discover and manage local servers             |
| [cap-testing](skills/cap-testing/SKILL.md)       | small observable-contract tests               |
| [cap-integration](skills/cap-integration/SKILL.md)  | integrate external systems                    |
| [cap-diagnostics](skills/cap-diagnostics/SKILL.md)  | diagnosis plus setup checks                   |
| [cap-upgrade](skills/cap-upgrade/SKILL.md)          | migration/report workflow                     |

## Installation

Skills work with AI coding tools that support the open skill standard, such as [OpenCode](https://opencode.ai), [Claude Code](https://docs.anthropic.com/en/docs/claude-code), or VS Code Copilot.

### [Skills CLI](https://www.skills.sh/docs/cli)

Inside your project, run:

```sh
npx skills add https://github.com/capire/skills.git#2bmain
```

### [Claude Code plugin](https://code.claude.com/docs/en/discover-plugins)

Inside Claude Code, run:

```text
/plugin marketplace add capire/skills#2bmain
/plugin install cap-development@cap
```

### [VS Code Copilot plugin](https://code.visualstudio.com/docs/agent-customization/agent-plugins)

Add the repository to your Copilot marketplace sources in `settings.json`:

```json
"chat.plugins.marketplaces": ["capire/skills#2bmain"]
```

Run **Chat: Open Customizations**, select **Plugins → Browse Marketplace**, and install **cap-development** from **cap**.

### Manual installation

For a local clone, symlink `skills/` into your project's configuration directory:

```sh
mkdir -p .opencode
ln -s /path/to/cap-skills/skills .opencode/skills
```

Use `.claude` instead of `.opencode` for Claude Code. Check for an existing target before linking; do not overwrite an installation. See [OpenCode](https://opencode.ai/docs/skills) or [Claude Code](https://code.claude.com/docs/en/skills) for other installation scopes.

## Usage

Ask your agent for a task, such as “Discover and start this project's CAP services.” In OpenCode, explicitly select a skill with `@cap-inner-loop`; in Claude Code, choose it from the `/` menu.

The inner-loop skill requires `@sap/cds-dk` 10.2+ and an application runtime of `@sap/cds` 10.3+.

## Support, Feedback, Contributing

Report bugs and suggest improvements through [GitHub issues](https://github.com/capire/skills/issues). Contributions are welcome; see [Contributing](CONTRIBUTING.md).

## Code of Conduct

By participating, you agree to the [SAP Open Source Code of Conduct](https://github.com/SAP/.github/blob/main/CODE_OF_CONDUCT.md).

## Licensing

Copyright 2026 SAP SE or an SAP affiliate company and capire/skills contributors. See [LICENSE](LICENSE) and [REUSE](https://api.reuse.software/info/github.com/capire/skills) for licensing and copyright information.
