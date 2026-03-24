<div align="center">

# OpenACP Cowork

**Multi-agent collaboration for OpenACP**

Put multiple AI agents in a Telegram group. They share a workspace, see each other's progress, and coordinate automatically.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Built on OpenACP](https://img.shields.io/badge/Built%20on-OpenACP-purple.svg)](https://github.com/Open-ACP/OpenACP)

</div>

---

## What is this?

[OpenACP](https://github.com/Open-ACP/OpenACP) lets you control AI agents from Telegram. **OpenACP Cowork** extends it so multiple agents can work together on the same project.

You create a cowork group in Telegram, assign roles, and give each agent a task. They work in a shared folder, post status updates to the group thread, and automatically see what the others are doing.

```
Telegram Group (Forum)
  │
  ├── 🤝 Cowork: API Team          ← Group thread (status updates appear here)
  │
  ├── 🔄 claude — backend          ← Agent 1's session topic
  │     User: "Build the auth API"
  │     Agent: [works, posts STATUS]
  │
  └── 🔄 claude — frontend         ← Agent 2's session topic
        User: "Build the login page"
        Agent: [sees backend's STATUS, uses the endpoint details]
```

## How it works

### 1. Create a group

Send in your Telegram forum group:

```
/cowork "API Team" claude:backend claude:frontend
```

This creates:
- A **group thread** (`🤝 Cowork: API Team`) where all status updates are posted
- A **session topic** for each agent (each gets its own forum topic)
- A **shared workspace folder** on disk (`cowork-{id}/`)

### 2. Give each agent a task

Go to each agent's topic and send a message:

- **claude (backend):** "Build REST API for user auth with JWT"
- **claude (frontend):** "Build login/register pages using the auth API"

### 3. Agents coordinate through status updates

When the backend agent finishes, it posts a status to the group thread:

```
claude (backend)

[STATUS]
DONE: Created /api/auth with JWT support
- POST /api/auth/login → { token, refreshToken }
- POST /api/auth/register → creates user
DECISIONS: RS256 signing, 15min token expiry
FILES: src/api/auth.ts, src/middleware/verifyToken.ts
```

The frontend agent **automatically sees this** in its next prompt — the status is injected as context before the user's message. No manual copy-pasting needed.

### 4. End the group

When done, send `/cowork end` in the group thread, or:

```
/cowork end <groupId>
```

## Coordination model

OpenACP Cowork uses **file-based coordination** — the same approach Claude Code uses for its multi-agent system:

- Agents write status updates to a shared `status/` folder as JSON files
- Before each prompt, recent status from peer agents is automatically injected as context
- Status updates are also posted to the Telegram group thread for human visibility
- No push notifications between agents — context flows passively, avoiding token waste and infinite loops

```
Shared Workspace: cowork-abc123/
  ├── status/
  │     ├── 2026-03-24T09-42_claude-backend_x8f2.json
  │     └── 2026-03-24T09-53_claude-frontend_k3m1.json
  └── src/
        ├── api/auth.ts          ← written by backend agent
        └── pages/login.tsx      ← written by frontend agent
```

## Commands

| Command | Description |
|---------|-------------|
| `/cowork "Name" agent1:role1 agent2:role2` | Create a cowork group |
| `/cowork status` | List active cowork groups |
| `/cowork end [groupId]` | End a cowork group |

## Configuration

In OpenACP's `~/.openacp/config.json`:

```json
{
  "cowork": {
    "maxAgentsPerGroup": 5,
    "statusLogSize": 50,
    "contextInjectionLimit": 10
  }
}
```

| Option | Default | Description |
|--------|---------|-------------|
| `maxAgentsPerGroup` | 5 | Max agents per group |
| `statusLogSize` | 50 | Status entries kept in memory |
| `contextInjectionLimit` | 10 | Peer statuses injected per prompt |

## Prerequisites

- [OpenACP](https://github.com/Open-ACP/OpenACP) installed and running
- Telegram bot with **Manage Topics** permission in a forum group
- At least one agent configured (e.g., `claude`)

## Architecture

OpenACP Cowork is a package built on top of OpenACP. It imports OpenACP's core (sessions, adapters, agent instances) and adds the coordination layer.

```
OpenACP Cowork
  ├── CoworkGroup       — Members, status log, workspace
  ├── CoworkStore       — Persistence (JSON)
  ├── CoworkBridge      — Event capture + context injection
  └── CoworkPrompt      — System prompt for cowork mode
         │
         ▼
OpenACP Core (dependency)
  ├── Session / SessionManager
  ├── AgentInstance (ACP subprocess)
  ├── ChannelAdapter (Telegram)
  └── ConfigManager
```

See [spec.md](./spec.md) for the full technical specification.

## Development

```bash
pnpm install
pnpm build
pnpm test
```

## License

[MIT](LICENSE)
