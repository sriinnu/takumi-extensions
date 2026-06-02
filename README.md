# takumi-extensions — the `takumi://` plugin registry

The official registry for [Takumi](https://github.com/sriinnu/takumi)
plugins. Each plugin is one JSON file at the repo root.

## Install

In Takumi:

```
/install takumi://commit      # → fetches commit.json from this repo's main
/install takumi://review
```

`takumi://<name>` resolves to
`https://raw.githubusercontent.com/sriinnu/takumi-extensions/main/<name>.json`.
You can also `/install https://…` any raw URL, or a local path.

## Plugin shape

A **prompt plugin** adds a slash command that sends a templated prompt
(`{args}` is replaced with what the user typed):

```json
{
  "slash": "/commit",
  "description": "draft a conventional commit message from staged changes",
  "prompt": "Run `git diff --staged`. Draft a conventional commit… {args}",
  "capabilities": ["karma:bash", "karma:fs-read"]
}
```

An **MCP plugin** adds tools by spawning a server:

```json
{
  "slash": "/brave",
  "description": "web search via Brave",
  "mcp": { "command": "npx", "args": ["-y", "@modelcontextprotocol/server-brave-search"] }
}
```

## Index

`index.json` lists every plugin (`name`, `slash`, `description`, `kind`,
`install`) — for discovery / a future `/plugins` browser.

## Contributing

Add `<name>.json` at the root, regenerate `index.json`, open a PR.
