# skills

Agent skills for building APIs with pyRPC.

This is the installable skill pack for developers using pyRPC, not the rules for
contributing to pyRPC itself. It teaches a coding agent the few decisions that
prevent broken pyRPC setups, and links to the docs for everything else.

## Install

```bash
npx skills add pyrpc/skills

# see what the repository contains without installing
npx skills add pyrpc/skills --list
```

The CLI copies the skill into `.agents/skills/` in the current project and
symlinks it into the agent folders it knows (`.claude/skills/`, and dozens of
others), so one install covers Claude Code, Cursor, Codex, Gemini CLI, and any
other client that reads the open Agent Skills format.

## What is inside

| Skill | Use when |
|---|---|
| [`pyrpc`](skills/pyrpc/SKILL.md) | Someone is setting up, extending, or debugging an application built with pyRPC |

The skill is deliberately thin. It holds the decisions and the failure modes that
the docs do not make obvious, and links each topic back to the docs page that
owns it. The docs stay the source of truth.

## Origin

The procedures come from pyRPC's own repositories: `pyrpc-core`, the four
adapters, the TypeScript packages, and the MCP servers. When this repository and
the docs disagree, the docs win and this repository gets a fix.

- [Quickstart](https://www.pyrpc.com/docs/get-started/quickstart)
- [Server](https://www.pyrpc.com/docs/server)
- [Client](https://www.pyrpc.com/docs/client)
- [MCP](https://www.pyrpc.com/docs/ai-resources/mcp)

## Verify

```bash
npx skills add pyrpc/skills --list
```

## License

MIT. See [LICENSE](LICENSE).

Built and maintained by [pyRPC](https://pyrpc.com).
