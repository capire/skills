# Optional OpenCode Agents

[CAPNodeDeveloper](CAPNodeDeveloper.md) and [CAPJavaDeveloper](CAPJavaDeveloper.md)
are primary-agent templates for **OpenCode V2**. They load the installed
`cap-developer` skill instead of maintaining a second copy of its development recipes.
They do not replace the tool-independent skills or add agents to other tools.

## Installation

Install `cap-developer` with its complete `references/` directory using the
[skill installation instructions](../README.md#requirements-and-setup).
Other skills named by the agents are optional and loaded only for the corresponding task.

Install an agent separately by copying its Markdown file to one of:

| Scope | Destination |
| --- | --- |
| Project | `.opencode/agents/CAPNodeDeveloper.md` or `.opencode/agents/CAPJavaDeveloper.md` |
| Global | `~/.config/opencode/agents/CAPNodeDeveloper.md` or `~/.config/opencode/agents/CAPJavaDeveloper.md` |

Create the destination directory first. Check for existing files and preserve local
modifications; do not overwrite an existing agent blindly. Copy only the selected
agent files, not this README. Copies do not update automatically.

Select `CAPNodeDeveloper` or `CAPJavaDeveloper` as the session's primary agent.
These IDs are derived from the filenames; installation does not change your default
agent or existing session selection. See [OpenCode agents](https://opencode.ai/docs/agents).

The repository-root `agents/` directory is a distribution location, not an OpenCode
discovery path. Installing skills via `npx skills add` or the Claude Code/Copilot
plugin instructions does **not** constitute installation of these OpenCode agents.

Links in the agent bodies are for browsing this repository. Installed agents must
load skills by name and resolve topic references from the loaded skill's directory,
not from the copied agent file. Missing skills/references are reported explicitly;
official CAP documentation is a degraded fallback, not an equivalent installation.
Neither links nor agent instructions automatically install dependencies.

## V2 configuration notes

- Both agents keep `mode: primary` and leave model selection to the user's configuration.
- The Node agent retains its blue color and its original allow-all delegation rule
  as `permissions: [{ action: subagent, resource: "*", effect: allow }]`.
  Review this explicit grant against your own policy; it is not a sandbox.
- The Java agent adds no agent-specific permission rules; it inherits configured permissions.
- Legacy `temperature: 0.1` is removed. V2 does not apply agent-level sampling
  overlays; configure sampling on a provider/model variant if needed. No model or
  provider configuration is changed by installing these templates.

See the [V1 → V2 migration guide](https://opencode.ai/docs/migrate-v1#agent-files).
