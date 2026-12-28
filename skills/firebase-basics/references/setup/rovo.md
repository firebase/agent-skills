# Rovo CLI setup

## Check the Firebase skills

The skills CLI calls this agent `rovodev` and displays it as **Rovo Dev**. Check
both scopes before installing anything.

```bash
npx -y skills@latest list --agent rovodev
npx -y skills@latest list --agent rovodev --global
```

If only `firebase-basics` is available, ask the user before installing the full
set. For a personal installation, run the following command. For a project
installation, omit `--global`.

```bash
npx -y skills@latest add firebase/agent-skills --agent rovodev --skill "*" --global --yes
```

Repeat the list command for the chosen scope and check that Firebase skills
include Rovo Dev in the agents list.

## Connect the Firebase MCP server

Run `rovo mcp` to open the
[personal Rovo CLI configuration](https://community.atlassian.com/forums/discussion/3315222/introducing-rovo-cli-beta)
at `~/.rovo/mcp.json`. This affects all projects.

If Firebase is already configured, keep the existing entry and verify the
connection. If the file is invalid or a different server uses the name
`firebase`, stop and ask the user before making changes.

With the user's approval, merge only the `firebase` entry below into
`mcpServers`. Preserve other servers and settings. For a new file, use the whole
example.

```json
{
  "mcpServers": {
    "firebase": {
      "transport": "stdio",
      "command": "npx",
      "args": ["-y", "firebase-tools@latest", "mcp"]
    }
  }
}
```

Save the file and ask the user to restart Rovo CLI. Wait for confirmation, then
check that the
[Firebase MCP server](https://firebase.google.com/docs/ai-assistance/mcp-server)
exposes Firebase tools before continuing.
