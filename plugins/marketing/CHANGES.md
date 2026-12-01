# Changes in this copy

This folder is a copy of the Marketing plugin by Anthropic, version 1.2.0, from the `marketing` folder of https://github.com/anthropics/knowledge-work-plugins at commit 0f9465302d18cc503f46846404d270678dc2e971. It is under the Apache License 2.0, in `LICENSE`. LibraOS made this copy for the LibraOS Next plugin catalogue; Anthropic does not maintain it.

LibraOS changed two files and added this one. Every other file is as Anthropic published it at that commit.

- `.mcp.json`: three connectors removed.
  - `gmail` and `google calendar` had an empty `url`. LibraOS Next refuses a plugin whose `.mcp.json` has a server without a URL or a server name with a space, so with them the plugin could not be installed at all.
  - `hubspot` (`https://mcp.hubspot.com/anthropic`) brings no OAuth client ID, and HubSpot's sign-in offers no dynamic client registration, so Claude Code cannot sign in to it.
- `.claude-plugin/plugin.json`: the version `1.2.0` is now `1.2.0+libraos.1`, so this copy's version is not taken for Anthropic's 1.2.0, and `displayName` is set to `Marketing` for LibraOS Next's plugin list.

`README.md` and `CONNECTORS.md` are Anthropic's text, unchanged. They still list HubSpot as an included connector, and the README's skill list is older than the skills in `skills/`.
