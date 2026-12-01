# LibraOS Next plugins

The plugin catalogue LibraOS Next installs from, in **Settings → Plugins**.

The catalogue lists each plugin with the one commit that was reviewed. The app installs only that commit and checks every file, so a change here reaches users only after a new review updates the catalogue.

| Plugin | What it does |
|---|---|
| [Local redaction](plugins/redact) | Replaces names, contact details, ID numbers and credentials in a message and its attachments with placeholders before it is sent, on your own computer. Word documents and PDFs with a text layer go as redacted text. |
| [Google Analytics and Search Console, read-only](plugins/google-analytics) | Gives agents Google Analytics 4 reports and Google Search results from Search Console with one service account key: sessions and key events by source, medium and campaign; clicks, impressions and position by search term and page. It changes nothing in either. Needs Python 3.10+ with pipx. |
| [Google Trends through SerpApi, read-only](plugins/google-trends) | Gives agents Google Trends data bought from SerpApi: interest over time for up to five search terms, related and rising searches, interest by region. Each call sends its search terms to serpapi.com and uses one search of your SerpApi plan. Needs Python 3 and a SerpApi key. |
| [Marketing](plugins/marketing) | Anthropic's Marketing plugin, in a copy with three connectors removed (see its `CHANGES.md`): skills to draft content, plan campaigns and email sequences, review copy against your brand voice, brief on competitors, audit SEO and report on performance. The skills need no connector; competitor briefs and SEO audits use web search. Its connectors to Canva, Figma, Amplitude, Notion, Ahrefs, Similarweb, Klaviyo and Supermetrics each need their own sign-in. In Codex, each one you have not signed in to shows a notice in every new thread, and each replaces a server of yours with the same name; in Claude Code they can take the place of a connector you already use for the same service. Slack works in Claude Code only. |

A plugin is a Claude Code plugin folder (`.claude-plugin/plugin.json`, and `.mcp.json` for MCP servers), with an `agentd-plugin.json` beside it for what only LibraOS Next runs: setup, which settings are secrets kept as files, and a `before-send` hook, a command that reads one JSON object on stdin and prints one decision on stdout: pass, rewrite or block. Anything else stops the send.

`.claude-plugin/marketplace.json` lists each plugin with the one reviewed commit. `catalog.json` is the earlier format, kept for LibraOS Next builds that do not read the marketplace; it stays pinned at the last commit in that format.

The plugins here are under the MIT licence (`LICENSE`), except [Marketing](plugins/marketing): it is Anthropic's, under Apache-2.0, and keeps its own `LICENSE` with the changes LibraOS made listed in `CHANGES.md`. The redaction model, [veil-detect](https://huggingface.co/libraos/veil-detect), is under Apache-2.0 and is downloaded by the plugin's setup, not stored here.
