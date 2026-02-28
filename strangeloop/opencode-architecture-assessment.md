# Opencode architecture assessment

_Can Strange Loop be built on top of opencode without modifying it?_

**Short answer: yes.** Strange Loop can be implemented almost entirely as an external orchestrator that calls the opencode HTTP API, with context state managed as files in the project directory.

---

## What works directly

**Persistent headless server**

`opencode serve` runs indefinitely with no TUI attached (`packages/opencode/src/cli/cmd/serve.ts`). It can run 24/7 on your machine as a background process.

---

**TUI attach to running server**

`opencode attach <url>` (`src/cli/cmd/tui/attach.ts`) connects the TUI to an already-running server over HTTP. Authentication is via `OPENCODE_SERVER_PASSWORD`. This is exactly the "user sends messages to persistent server" pattern.

---

**Session persistence**

Sessions are fully stored in SQLite via Drizzle ORM (`src/session/session.sql.ts`) and survive server restarts, client disconnects, and reconnects completely.

---

**Project/workspace context**

The server is directory-aware. Each request carries a `directory` parameter; the `Instance` system bootstraps context per directory. A dedicated `strangeloop/` directory with custom config and agent prompts would be automatically loaded.

---

**System prompt customization**

Multiple layers are supported. A `.opencode/agents/` directory with markdown files + YAML frontmatter provides custom agent personas. `opencode.json` in the project directory provides config. The `instructions` array in config can load additional context files — this is where the Strange Loop's persistent journal, goals, and memory could be injected.

---

**Background scheduler**

`src/scheduler/index.ts` provides a `Scheduler.register()` system for interval tasks — the foundation for heartbeat polling and circadian cycle management.

---

**REST API + SDK**

Full OpenAPI spec is served at `/doc`, and a TypeScript SDK lives at `packages/sdk/js/`. Strange Loop's autonomous processes can call the API programmatically with no additional tooling.

---

## Recommended architecture

```
[strangeloop orchestrator / cron jobs]
        |
        | HTTP (localhost:4096)
        v
[opencode serve --cwd ~/strangeloop]  ← runs 24/7
        |
        | SQLite (sessions, memory)
        v
[~/strangeloop/]
  opencode.json          ← config, model routing
  .opencode/
    agents/
      claude.md          ← Strange Loop system prompt / persona
    instructions/
      journal.md         ← current journal (updated by consolidation)
      goals.md           ← active goals
      memory.md          ← consolidated memory state
```

The user connects from any terminal with `opencode attach http://localhost:4096`.

Autonomous processes (heartbeat, consolidation, morning orientation) are a separate Bun script that calls `POST /session/:id/message` on a schedule. This keeps Strange Loop code cleanly separate from opencode.

---

## Gaps and open questions

**Multi-session continuity**

Sessions persist in SQLite, but a very long-running session will eventually hit context window limits. The recommended mitigation is the memory injection pattern described above: a consolidation process writes `journal.md`, `goals.md`, and `memory.md` after each cycle, and these are loaded as instructions for the next session via the `instructions` config field. No opencode changes needed.

---

**Circadian scheduler**

The built-in `Scheduler` runs inside the server process. For Strange Loop's circadian logic, an external cron or Bun script calling the API is cleaner — it keeps the orchestration logic in the Strange Loop codebase and avoids coupling it to opencode internals.

---

**Model routing (3-tier)**

Per-invocation model selection (Opus for consolidation, Haiku for heartbeat) would require either multiple named agents in `.opencode/agents/` with different model settings, or API-level model selection per message. This needs further investigation once the API surface is better understood.

---

**Memory injection**

The `instructions` config field loads files into the system prompt. A consolidation process that writes those files after each cycle is a clean pattern that requires zero changes to opencode. The main open question is how large these files can grow before they crowd out the working context.
