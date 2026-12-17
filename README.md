# Helious skills

**How to read US macro and Treasury market data, as skills your agent can install, plus the Helious MCP server in one plugin.**

Four skills, each a `SKILL.md` your agent reads when a question touches its subject:

| Skill | What it teaches |
|---|---|
| `treasury-auction-results` | The tail against the when-issued yield, bid-to-cover, the indirect and direct split, why bills have no tail |
| `economic-release-surprise` | Reading a print by its surprise against forecast in standard deviations, why the revision matters as much as the number |
| `treasury-curve-regime` | The four curve regimes, how they flip, what a steepener or flattener says |
| `helious-market-data` | Which Helious tool or endpoint answers which question, how to cite the source page, how to handle limits and errors |

The same files are published at [helious.io/.well-known/agent-skills](https://helious.io/.well-known/agent-skills/index.json). This repository is the GitHub copy so the usual installers find them.

## Install

**Any agent that reads skills** (Claude Code, Codex, Cursor, Copilot and the rest, through the open skills CLI):

```
npx skills add heliousio/skills
```

**Claude Code, skills and the MCP server together** as one plugin:

```
claude plugin marketplace add heliousio/skills
claude plugin install helious@helious
```

On Claude Code 2.1.292 or later the two steps are one: `claude plugin install helious --marketplace heliousio/skills`.

The plugin adds the remote server `https://api.helious.io/mcp` (28 tools; without a key it gives five sample answers per conversation) and the four skills. To use your own key and plan limits, add the server yourself instead. Set the key as an environment variable without typing it into a command line. In bash, run `read -rs HELIOUS_API_KEY && export HELIOUS_API_KEY`: it shows no prompt, so paste the key and press Enter. In PowerShell 7.1 or later, run `$env:HELIOUS_API_KEY = Read-Host -MaskInput 'Helious key'`, and write `$env:HELIOUS_API_KEY` in place of `$HELIOUS_API_KEY` below. Check the variable before you add the server: if it is empty, the server is added with no key and runs on the free sample with no error. In bash `echo ${#HELIOUS_API_KEY}` must print more than 0; in PowerShell, `$env:HELIOUS_API_KEY.Length`.

```
claude mcp add --transport http --scope user helious https://api.helious.io/mcp --header "Authorization: Bearer $HELIOUS_API_KEY"
```

You can also sign in instead of pasting a key. Add the account endpoint, then run `/mcp` in Claude Code and choose Authenticate:

```
claude mcp add --transport http --scope user helious-account https://api.helious.io/mcp/account
```

Claude Code stores the header, key included, in `~/.claude.json`, so keep that file private. The `helious-account` server and the plugin's server are two servers: turn the plugin's one off in the `/mcp` menu, or you get the 28 tools twice. A server you add at the same `https://api.helious.io/mcp` address replaces the plugin's one. Keys and plans: [helious.io/pricing](https://helious.io/pricing). Tool reference: [helious.io/developers/mcp-server](https://helious.io/developers/mcp-server/).

## What the skills assume

They are written for an agent that can call Helious, by MCP or by the REST API at `https://api.helious.io`. The reasoning in them stands on its own: a human can read `treasury-auction-results/SKILL.md` and come away knowing how to read a 10-year auction.

Every number an agent quotes should carry the Helious page it came from. The skills say how.

## Layout

```
skills/<name>/SKILL.md      the skills (also what npx skills add installs)
.mcp.json                   the Helious MCP server, loaded by the Claude Code plugin
.claude-plugin/plugin.json  the plugin manifest
.claude-plugin/marketplace.json  the marketplace that lists this plugin
```

## Contributing

Corrections and additions are welcome as pull requests. Keep the voice: short sentences, plain words, every claim checkable. A new skill needs the `name` and `description` frontmatter and a `Use when` sentence in the description so agents know when to load it.

## Licence

The skills (everything under `skills/`) are free to use with attribution to Helious, as each file states; the full terms are [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), in `skills/LICENSE.md`. The manifests and this README are under the [MIT License](LICENSE). Data served by Helious is covered by the [Helious terms](https://helious.io/terms.html).

Helious is operated by TradeIQ Ltd, Glasgow, UK.
