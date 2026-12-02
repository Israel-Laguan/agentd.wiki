# agentd Architecture

agentd is designed with a clear separation of concerns between the control plane and execution plane.

## Core Components

### API Server
- REST API for project management and task coordination
- WebSocket support for real-time updates
- Authentication and authorization

### Project Board
- SQLite-based durable storage
- Kanban-style task management
- State transitions (PENDING → READY → RUNNING → COMPLETED/BLOCKED/FAILED)

### Worker Queue
- Background workers for task execution
- Sandboxed environments for safety
- Token budget management

### Gateway
- LLM provider abstraction layer
- Adapter pattern for different providers
- Token budget enforcement

## Design Principles

1. **Model Agnostic**: Works with any LLM provider
2. **Durable State**: SQLite as source of truth
3. **Sandboxed Execution**: Workers run in isolated environments
4. **Explicit Approval**: No autonomous actions without human approval
5. **Governance First**: Built-in mechanisms for oversight and control

## Data Flow

```
User Request → Plan Generation → Explicit Approval → Board Materialization → Worker Execution → Task Completion
                               ↓
                          HUMAN Handoff (on failure/outage)
```

## Related Documentation

- [Configuration Reference](../docs/config-reference.md)
- [Agent Kit Documentation](../docs/agent-kit.md)
