# Use Sacred Calendars with your assistant

Look up a church season, a Hebrew date or an upcoming holy day, and put observances from both calendars on the same civil timeline.

## ChatGPT and Codex

[Download the full portable package](https://raw.githubusercontent.com/OpZero-sh/sacred-calendars-plugin/downloads/sacred-calendars.zip). The full ZIP includes all connections for clients that support multi-server packages. ChatGPT’s developer dashboard connects one remote server per plugin. Use these individually packaged connections there. Each includes a workflow for that service.

[Liturgical Year](https://raw.githubusercontent.com/OpZero-sh/sacred-calendars-plugin/downloads/sacred-calendars--church.zip) · [Jewish Calendar](https://raw.githubusercontent.com/OpZero-sh/sacred-calendars-plugin/downloads/sacred-calendars--jewish.zip)

For a publisher or developer setup, open the OpenAI developer dashboard, choose **Upload plugin**, upload the one-connection ZIP and connect the declared MCP endpoint. People with an existing directory listing can install it directly in ChatGPT. For an OAuth-protected service select OAuth and complete its browser sign-in. Choose no authentication for a public service. The builder is not in this repository. To rebuild the archives, clone [OpZero-sh/plugins](https://github.com/OpZero-sh/plugins) beside this checkout and run `python3 ../plugins/tools/build_openai.py ../plugin-zips` from this checkout.

[OpenAI package guide](https://developers.openai.com/plugins/build/plugins) · [Upload and connection setup](https://developers.openai.com/plugins/deploy/submission)

## Claude

In Claude Code run `/plugin marketplace add OpZero-sh/plugins`, then `/plugin install sacred-calendars@opzero`. In Claude chat or Cowork, add the OpZero marketplace if available to your account and connect the services in the installed plugin’s **Connectors** tab.

## Grok Build

From a checkout of this repository, run `grok plugin validate .` and `grok plugin install .`. View installed capabilities with `grok plugin details sacred-calendars`. Grok Build reads the Claude-compatible plugin, its skills and MCP configuration. [Grok Build plugins](https://docs.x.ai/build/features/skills-plugins-marketplaces)

## Grok API

The example script is not in this repository. Clone [OpZero-sh/plugins](https://github.com/OpZero-sh/plugins) beside this checkout, then preview a request from this checkout with Python 3. Add `XAI_API_KEY` in your environment and omit `--dry-run` to send it. Use `--model` to select a model enabled for your account. The example requests a focused set of product tools; its tool list is in [grok-servers.json](integrations/grok-servers.json). Jewish Calendar requires sign in, so a request that uses it must carry an OAuth access token for an OpZero account in the MCP server's authorization field; without one only the Liturgical Year tools answer.

```sh
python3 ../plugins/tools/grok_example.py --dry-run 'When are Western Easter and Orthodox Pascha in 2027?'
```

[Remote MCP tools in the xAI API](https://docs.x.ai/developers/tools/remote-mcp)

## Muse Code

From the repository root, validate and install the native plugin. Approve its MCP connections, then start a new Muse session. Liturgical Year is public; Jewish Calendar asks you to sign in with a free OpZero account the first time it connects.

```sh
muse plugins validate .
muse plugins install .
muse plugins approve sacred-calendars
```

[Muse Code plugins](https://meta-models.github.io/muse-code-sdk/next/guides/plugins/reference/manifest/)
