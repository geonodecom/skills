![Geonode web data skills](assets/banner.svg)

# Geonode Skills: Web Scraping for AI Agents

Four skills that teach your agent how to get useful web data with Geonode.

| Skill | What it does | Try asking |
| --- | --- | --- |
| [scrape-page](skills/scrape-page/SKILL.md) | Saves a web page as clean Markdown. | “Save this article as Markdown with its source URL.” |
| [extract-dataset](skills/extract-dataset/SKILL.md) | Turns pages into a CSV or JSON dataset. | “Extract names, prices and currencies from these product URLs.” |
| [research-web](skills/research-web/SKILL.md) | Answers a question using web sources. | “Compare these products’ pricing and shipping, with citations.” |
| [geonode-overview](skills/geonode-overview/SKILL.md) | Explains what Geonode does, how sign-in, the free plan and the monthly cap work. | “What can Geonode do?” |

## What is inside

The skills are plain Markdown files. They work in any agent that reads `SKILL.md` skills, such as Codex and Claude Code.

For Claude Code, this repository is also a plugin named `geonode`. It installs:

- the four skills above;
- one remote MCP server, `geonode`, at `https://mcp.geonode.com/mcp`, the hosted Geonode MCP Server.

The plugin runs no local code: no scripts, hooks or packages.

## Install in Claude Code

```sh
/plugin marketplace add geonodecom/skills
/plugin install geonode@geonode
```

Open a new session, run `/mcp`, select `plugin:geonode:geonode` and choose **Authenticate** to sign in with your Geonode account. The server shows as connected before you sign in, but only limited anonymous extraction works until you do. Then ask in plain words, or use `/geonode:scrape-page`, `/geonode:extract-dataset`, `/geonode:research-web` or `/geonode:geonode-overview`. Include the URL or question in your request.

Sign in to use search and the other operations included in your plan. [Try Geonode for free](https://app.geonode.com/signup).

## Use in Claude

The same server works in Claude as a custom connector. Add a connector with the URL `https://mcp.geonode.com/mcp` and sign in with your Geonode account when Claude asks.

## Install in Codex

Clone this repository and copy the skills into your Codex skills directory. These commands leave existing files in place; move an older copy aside before installing an update.

```sh
git clone https://github.com/geonodecom/skills.git geonode-skills
cd geonode-skills
mkdir -p "$HOME/.agents/skills"
cp -Rn skills/* "$HOME/.agents/skills/"
```

Open a new session and invoke `$scrape-page`, `$extract-dataset`, `$research-web` or `$geonode-overview`. Connect Geonode through an existing [Geonode MCP connection](https://docs.geonode.com/docs/scraper-api/guides/mcp/00_overview) or the [Geonode CLI](https://github.com/geonodecom/cli); there is no additional runtime to install.

If you installed the earlier `geonode-web-data` skill, remove that old installed folder once you switch to these four.

## What is sent and where

The plugin sends data only to `https://mcp.geonode.com/mcp`. It sends the page URLs and search queries that you ask for, with the requested options such as output format. After you sign in, requests run under your Geonode account. Geonode then fetches the requested pages from their websites and returns the content.

Your agent does the field extraction, summaries and research reasoning using the returned content. Files such as Markdown, CSV or JSON are written on your machine only when you ask for them.

See the [Geonode privacy policy](https://geonode.com/privacy-policy). Questions: [contact Geonode](https://geonode.com/contact).

[API documentation](https://docs.geonode.com/docs/scraper-api) · [Support](https://geonode.com/contact) · [MIT license](LICENSE)
