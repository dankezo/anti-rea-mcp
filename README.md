# @dannyphan190/anti-rea-mcp

[Browse antiRea MCP on Glama](https://glama.ai/mcp/servers/dankezo/anti-rea-mcp) for its tool inventory and quality checks.

[![Listed on MCP Servers](https://img.shields.io/badge/Listed%20on-MCP%20Servers-blue)](https://mcpservers.org/servers/dankezo/antirea)

[![Anti Rea MCP server](https://mcprush.com/badge/anti-rea-mcp/card.svg)](https://mcprush.com/to/anti-rea-mcp?ref=badge)

**This is an MCP server** - a Model Context Protocol (MCP) server for the antiRea library ([`@dannyphan190/anti-rea`](https://www.npmjs.com/package/@dannyphan190/anti-rea)).

- **Protocol:** Model Context Protocol (MCP) - https://modelcontextprotocol.io
- **Transport:** stdio - the server reads JSON-RPC from stdin and writes to stdout; startup logs go to stderr
- **Built with:** the official `@modelcontextprotocol/sdk` for TypeScript
- **Version:** 3.3.6, wrapping `@dannyphan190/anti-rea` 3.3.6
- **Exposes:** 6 MCP tools - `list_signals`, `create_signal`, `observe`, `observe_reference`, `evaluate`, `close_signal` - that run antiRea's eight advisory signal kinds as stateful sessions

antiRea is a server-side TypeScript library that meters dataset access per identity and flags coordinated bot abuse - bulk extraction crews, scheduler-driven herds, seat squatting - for web apps and SaaS. This MCP server exposes the library's coordinated-cohort signal family - herd phase, herd tightness, seat occupancy, room guard, activity phase, vote brigading, room hopping and reconnect storms - as **stateful sessions** an MCP client can drive with tool calls. The library's core - per-identity dataset metering against bulk extraction and cloning - stays in-process by design and is not part of this server; only the signal family is exposed here, because signals are what an agent can exercise through tool calls.

It exists so an AI agent (or a developer driving one) can open a signal, feed it a synthetic or replayed event stream, and read the signal's verdict - for trying antiRea out, running the integration checklist shapes from the library's `AGENT-GUIDE.md`, and demoing what each signal does, without writing any host code first.

## The library's current release

The antiRea SDK itself is now at **3.3.6** - 2,015 automated tests (2,013 passing, 0 failing, 2 skipped). New in 3.3.6, the Scrapling-defense build: decision variants (C-DECISION-CANARY) - same-id price variants served only to host-flagged identities, flipping an extractor's threshold-on-price decisions near their margin (frozen bench, catalog twin: the 5-entry table flipped decisions 10/10 -> 5/10 at claimed_real 115 with FP 0/18 legit sessions; scope partial and printed - threshold-on-price decision rules on the catalog class only, the SPA negative control stayed 9/10; this is decision poisoning, not a block, and the attacker still collected 115 real records); cohort enforcement (C-COHORT-ENF) - a group record budget keyed by herd group, a per-member budget freeze at flag time and echo-window degradation, plus herd-detector scale presets for smaller catalogues (frozen bench, catalog twin: the rotating attacker capped at 90 claimed real - parity with the single-IP arm - against 108 with enforcement off, a randomized variant at 76/87/90 across 3 seeds, legit arms 0 broken); and an opt-in export pre-flight reservation (the export guard holds budget before serving and refuses 429 when the hold does not fit; SPA transfer check: rotating export calls denied 5/5, served union 0). 3.3.6 also corrects the cost evidence: the pooled session-cost metric quoted since 3.3.3 (including the 0.408x SPA figure) is retired as an accounting artifact, the re-baselined numbers are printed in the SDK docs, the frozen cost gate remains FAILED and no cost claim is made. C-DISCOVERY-LEDGER was closed KILL on 2026-12-03 and only its export-reservation component ships; C-PAGE-LINEAGE is deferred; LAB-E, CB-01, IH-01 and FC-07 are not in this release either. Every number is a lab measurement on a synthetic surface; what was not measured is not claimed. This MCP wrapper is at 3.3.6 and wraps SDK 3.3.6: it exposes the signal family for evaluation and demos.

## Run it

Requires Node.js >= 20.

Run it directly:

```bash
npx -y @dannyphan190/anti-rea-mcp
```

Or install globally:

```bash
npm install -g @dannyphan190/anti-rea-mcp
anti-rea-mcp
```

### Client configuration

Standard `mcpServers` config for MCP clients (Claude Code, Cursor, and other stdio clients use this shape):

```json
{
  "mcpServers": {
    "anti-rea": {
      "command": "npx",
      "args": ["-y", "@dannyphan190/anti-rea-mcp"]
    }
  }
}
```

## Honest caveat - read this first

**This wrapper is a registry-presence, evaluation and demo channel. It is not a production enforcement path.**

antiRea's signals are designed to live **inside the host application's process**, fed by its real event streams (room joins, seat lifecycles, socket connect/disconnect hooks). Every signal output is advisory - each result carries `enforcement: "none"` - because antiRea measures and reports; the host application decides what to do. A signal session held in this MCP server's memory sees only what a tool caller feeds it, dies when the server process exits, and is separated from your serving path by an agent round-trip. Production integrations should import `@dannyphan190/anti-rea` in-process and follow its `AGENT-GUIDE.md`. The strongest legitimate reaction to any signal remains a step-up challenge for **new** actions, wired host-side through `createVerificationGrace` - never a ban, kick or block driven by this wrapper's output.

## Tools

| Tool | What it does |
|---|---|
| `list_signals` | Returns the 8 signal kinds, the library factory behind each, and the exact event shape `observe` expects per kind. |
| `create_signal` | Opens a session around one library signal instance. `{ kind, sessionId?, options? }` - `options` are forwarded verbatim to the factory; **seat-occupancy and room-guard require `options: { capacity }`**. Returns the `sessionId`. |
| `observe` | Feeds one event into a session. Fill only the fields the kind uses (see the table below). Returns the library's observation object. |
| `observe_reference` | Feeds `{ identity, ts }` to a **herd-tightness** session's `observeReference()` - the established legitimate population the cohort is standardised against. Other kinds return an error: they have no such method in the library. |
| `evaluate` | Runs the instance's `evaluate()` and returns its JSON verbatim. `{ sessionId, args? }` - `args` are forwarded as the evaluate options. |
| `close_signal` | Drops the session and its in-memory instance. Nothing is persisted. |

### The eight kinds and their event shapes

| kind | factory | `observe` event | Notes |
|---|---|---|---|
| `herd-phase` | `createHerdPhaseSignal` | `{ identity, ts }` | Shared-scheduler fleet on a 900 s grid. Evaluate with `args: { cohortWindowMs: 86400000 }` for room joins. |
| `seat-occupancy` | `createSeatOccupancySignal` | `{ type: "join" \| "leave" \| "activity", identity, ts, accountCreatedTs? }` | Requires `capacity` at create. Population-only room state; names nobody. |
| `room-guard` | `createRoomGuard` | `{ type: "join" \| "leave" \| "activity", identity, ts, accountCreatedTs? }` | Requires `capacity` at create. Combined guard: burst / sustained / churn join-pressure paths plus the seat-occupancy FAST/DRIP laws, on 30 s ticks. Population-only; its step-up recommendation covers NEW joins only. |
| `activity-phase` | `createActivityPhaseSignal` | `{ identity, ts }` | Herd-phase law over one activity stream. Scoped evaluation is mandatory - pass `cohortWindowMs`. |
| `vote-brigading` | `createVoteBrigadingSignal` | `{ identity, ts, accountCreatedTs? }` | Vote-skip scope only (the measured scope). Flags need >= 2 contributing windows. |
| `room-hop` | `createRoomHopSignal` | `{ identity, room, ts }` | >= 16 distinct rooms / trailing hour. Self-disarms above a 25% flagged share - never act on names while `disarmed`. |
| `reconnect-storm` | `createReconnectStormSignal` | `{ source, kind: "connect" \| "disconnect", ts }` | `source` is a session/account key, **never an IP**. >= 40 connects / 10 min with median session < 5 s. |
| `herd-tightness` | `createHerdTightnessSignal` | `{ identity, ts }` (+ `observe_reference`) | Whole-cohort tightness vs the fed reference; without one it returns `status: "uncalibrated"` and classifies nothing. Names nobody. |

`ts` is always a millisecond timestamp. Feed **one homogeneous stream per session** (joins OR chats OR retries - never mixed), and keep the lab-frozen default options unless you have your own measurements: thresholds in these modules were fixed before the lab ran.

### A first session

1. `list_signals` - pick a kind.
2. `create_signal` `{ "kind": "herd-phase" }` - keep the returned `sessionId`.
3. `observe` `{ "sessionId": "...", "identity": "acct-1", "ts": 1730000000000 }` - repeat per event.
4. `evaluate` `{ "sessionId": "...", "args": { "cohortWindowMs": 86400000 } }` - read the advisory result.
5. `close_signal` `{ "sessionId": "..." }` when done.

## Development

```bash
npm install
npm run build   # tsc -> dist/index.js
npm run smoke   # scripted JSON-RPC smoke test over stdio (scripts/smoke.mjs)
npm start       # node dist/index.js
```

The smoke test mirrors the library's own verification checklist: a synthetic shared-grid herd (12 identities x 12 events, 900 s grid, ~+/-30 s jitter) confirms in `herd-phase` and names exactly its members; a herd-tightness cohort fed against a spread reference scores `tight`; 16 fresh silent joins flag a 30-seat room in `seat-occupancy` after the 600 s sustain; missing `capacity` and use-after-close return clean tool errors.

## Scope notes

- Sessions are in-memory only and unbounded in count; this is a deliberate thin-wrapper trade-off for evaluation use, not a serving component.
- `seat-occupancy` and `room-guard` sessions require `options: { capacity }` at create time - the wrapper forwards options verbatim and invents nothing on top of the published `dist/index.d.ts` surface.
- All lab numbers quoted by the library (and echoed in its result `notice` fields) are seeded-simulation numbers, not real-traffic performance.

## License

MIT. The wrapped library `@dannyphan190/anti-rea` is also MIT.
