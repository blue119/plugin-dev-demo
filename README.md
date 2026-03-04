# plugin-dev-demo

A minimal skeleton repo to demo the **Plugin Developer Toolkit** (`plugin-dev`) workflow.

Plugin page: https://claude.com/plugins/plugin-dev

External reference (plugins index in `anthropics/claude-code`):
https://raw.githubusercontent.com/anthropics/claude-code/main/plugins/README.md

## What to try

Use the command (as described in the plugins index):

```text
/plugin-dev:create-plugin
```

Or ask targeted questions like:

```text
how do I create a PreToolUse hook?
```

```text
how do I set up an MCP server?
```

```text
what's the best plugin structure?
```

## Repo contents

This repo includes a tiny sample plugin-like structure (for illustration):
- `.claude-plugin/plugin.json` (metadata)
- `commands/hello.md` (dummy command doc)
- `hooks/pre-tool-use.sh` (dummy hook)
- `skills/hello-skill/SKILL.md` (dummy skill)

