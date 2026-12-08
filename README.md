# CAP Skills

Curated set of skills helping AI coding agents build and maintain [CAP](https://cap.cloud.sap) applications.

## Included Skills

| Skill | Purpose |
| --- | --- |
| [cap-guided-dev](skills/cap-guided-dev/SKILL.md) | Guided, step-by-step development |
| [cap-developer](skills/cap-developer/SKILL.md) | CAP application development |
| [cap-add-remote-service](skills/cap-add-remote-service/SKILL.md) | Remote-service integration |
| [cap-upgrade](skills/cap-upgrade/SKILL.md) | CAP version upgrades |
| [cap-trivia](skills/cap-trivia/SKILL.md) | CAP knowledge quiz |
| [cap-check-setup](skills/cap-check-setup/SKILL.md) | Development-environment checks |
| [cap-troubleshooting](skills/cap-troubleshooting/SKILL.md) | Diagnose CAP application failures |
| [cap-cds-review](skills/cap-cds-review/SKILL.md) | Review CDS data models |
| [cap-messaging](skills/cap-messaging/SKILL.md) | Event-driven messaging |
| [cap-mtx](skills/cap-mtx/SKILL.md) | Multitenancy and extensibility |

### Coming with CAP 10.3

`cap-inner-loop`, `cap-cql`, and `cap-hcql` are prepared on the
[`2bmain` branch](https://github.com/capire/skills/tree/2bmain). They target CAP 10.3
and will join `main` after that release; they are not part of the default installation yet.
Some current skills refer to `cap-inner-loop` for optional lifecycle guidance; until
CAP 10.3, use their existing inline commands and the CAP documentation for that workflow.

## Requirements and Setup

Skills work with AI coding tools that support the open skill standard, such as [OpenCode](https://opencode.ai), [Claude Code](https://docs.anthropic.com/en/docs/claude-code), or VS Code Copilot.

The repository's `.claude-plugin/marketplace.json` supports plugin installation
from the public repository or a local clone.

### `skills` CLI

Inside your project, run:

```sh
npx skills add https://github.com/capire/skills.git
```

See [skills CLI](https://www.skills.sh/docs/cli).

### Claude Code Plugin

Inside Claude Code, run:

```text
/plugin marketplace add capire/skills
/plugin install cap-developer@cap
```

To register a local clone instead, use `/plugin marketplace add /path/to/cap-skills-public`.

See [Claude Code plugins](https://code.claude.com/docs/en/discover-plugins#add-marketplaces).

### VS Code Copilot Plugin

Add the repository to your Copilot marketplace sources in `settings.json`:

```json
"chat.plugins.marketplaces": [
  "https://github.com/capire/skills.git"
]
```

In Extensions (<kbd>Shift+Cmd+X</kbd>), search for `@agentPlugins`, find the desired skill, and click "Install".

See [Copilot agent plugins](https://code.visualstudio.com/docs/copilot/customization/agent-plugins).

## Other install methods

### Symlink

Symlink the `skills/` directory into your tool's config folder:

```sh
# OpenCode (project-level)
ln -s /path/to/cap-skills-public/skills .opencode/skills

# OpenCode (global)
ln -s /path/to/cap-skills-public/skills ~/.config/opencode/skills

# Claude Code (project-level)
ln -s /path/to/cap-skills-public/skills .claude/skills

# Claude Code (global)
ln -s /path/to/cap-skills-public/skills ~/.claude/skills
```

You can also symlink an individual skill directory when you only need a subset.
Create the parent configuration directory first, and check for an existing target
before adding a link; do not replace user files or an existing installation blindly.

### Copy

Copy a complete skill directory, including its supporting resources, into your
tool's skill directory. For example, after creating `~/.config/opencode/skills/`:

```sh
cp -R /path/to/cap-skills-public/skills/cap-check-setup ~/.config/opencode/skills/
```

Check for an existing copy before running this command. Copied skills do not
update automatically; preserve local modifications when refreshing them.

## Discovery Paths

For manual installations, each skill is a directory containing `SKILL.md` and any
supporting files:

| Tool / scope | Path |
| --- | --- |
| OpenCode project | `.opencode/skills/<name>/SKILL.md` |
| OpenCode global | `~/.config/opencode/skills/<name>/SKILL.md` |
| Claude Code project | `.claude/skills/<name>/SKILL.md` |
| Claude Code global | `~/.claude/skills/<name>/SKILL.md` |
| OpenCode shared-layout compatibility, project | `.agents/skills/<name>/SKILL.md` |
| OpenCode shared-layout compatibility, global | `~/.agents/skills/<name>/SKILL.md` |

OpenCode also discovers skills in the Claude Code locations. Avoid duplicate
installations across discovery paths unless you deliberately want an override.
See [OpenCode skills](https://opencode.ai/docs/skills) and
[Claude Code skills](https://code.claude.com/docs/en/skills) for current discovery rules.

## Optional OpenCode Agents

[CAPNodeDeveloper and CAPJavaDeveloper](agents/README.md) are OpenCode V2 primary-agent
templates that read and follow `cap-developer` and its runtime/topic references.
Install agents separately from skills; the skills CLI and plugin instructions above
do not install these templates. See the agent guide for discovery paths, companion
skills, permissions and migration notes.

## Support, Feedback, Contributing

This project is open to feature requests/suggestions, bug reports etc. via [GitHub issues](https://github.com/capire/skills/issues). Contribution and feedback are encouraged and always welcome. For more information about how to contribute, the project structure, as well as additional contribution information, see our [Contribution Guidelines](CONTRIBUTING.md).

## Code of Conduct

We as members, contributors, and leaders pledge to make participation in our community a harassment-free experience for everyone. By participating in this project, you agree to abide by its [Code of Conduct](https://github.com/SAP/.github/blob/main/CODE_OF_CONDUCT.md) at all times.

## Licensing

Copyright 2026 SAP SE or an SAP affiliate company and capire/skills contributors. Please see our [LICENSE](LICENSE) for copyright and license information. Detailed information including third-party components and their licensing/copyright information is available [via the REUSE tool](https://api.reuse.software/info/github.com/capire/skills).
