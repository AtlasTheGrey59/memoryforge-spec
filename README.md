# MemoryForge Spec

Open specification for self-compressing agent memory. Agents emit a compact structured memory block on every turn. Downstream systems extract it with zero extra model calls.

## Core Idea

Replace growing conversation history with a small, updated JSON memory object that captures facts, decisions, open tasks, and relevant context.

## Example Block

```json
{
  "memory": {
    "facts": ["User prefers MIT-licensed open protocols"],
    "decisions": ["Use self-describing JSON blocks"],
    "open_tasks": ["Publish reference implementation"],
    "context": "Building lightweight agent memory infrastructure"
  }
}
```

## Integration

1. Add instruction to system prompt requiring the block at the end of every response.
2. Parse the final JSON object.
3. Store and re-inject on subsequent turns.

## Status

Public MIT specification. Pair with agent-memory-protocol and agent-memory-cli.

## License

MIT
