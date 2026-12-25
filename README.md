# tinocord

Discord API v10 and Bot library written in pure [Tinoc](https://github.com/tinoc-lang).

Status: **v0.1.0 — Complete (15/15 phases, 54 tests passing).**

## Requirements

- Tinoc compiler (`tinoc --version`, `beta-v1.0-p1` or newer)
- OpenSSL headers and libraries (on Termux: `pkg install openssl`)

## Quick Test

```bash
tinoc check src/mod.tnc
tinoc test --all
```

## Setup Credentials

Copy `token.txt.example` to `.env` or `token.txt` (both are gitignored), or export `DISCORD_TOKEN` in your shell:

```bash
DISCORD_TOKEN=your_bot_token_here
DISCORD_CHANNEL_ID=optional_channel_id
DISCORD_APP_ID=optional_application_id
DISCORD_GUILD_ID=optional_test_guild_id
```

Turn on **Message Content Intent** in the Discord Developer Portal if your bot reads prefix commands like `!ping`.

## Examples

- **REST smoke test** (`GET /users/@me`, `/gateway/bot`, send message, add reaction):
  ```bash
  tinoc run examples/rest_smoke_test.tnc
  ```
- **Live prefix bot** (`!ping`, `!echo hello`, `!react`):
  ```bash
  tinoc run examples/ping_bot.tnc
  ```
- **Slash command bot** (`/ping` with rich embed reply):
  ```bash
  tinoc run examples/slash_bot.tnc
  ```

## Modules

- `src/error.tnc` — `DiscordErr` error union
- `src/snowflake.tnc` — 64-bit Discord Snowflake parser and timestamp decoder
- `src/intents.tnc` — Gateway Intent bitflags and presets
- `src/config.tnc` — `DiscordConfig`, token checks, API/Gateway constants
- `src/tls.tnc` — OpenSSL TLS wrapper over `std.net.tcp` (with Termux CA path support)
- `src/rest.tnc` — HTTPS REST client (`GET`, `POST`, `PATCH`, `PUT`, `DELETE`, chunked decoding)
- `src/ratelimit.tnc` — Per-route & global `X-RateLimit-*` and `429 retry_after` tracker
- `src/endpoints.tnc` — Core REST endpoints (`@me`, `/gateway/bot`, messages, reactions)
- `src/ws.tnc` — Pure-Tinoc RFC 6455 WebSocket client over TLS (with fragmentation & close codes)
- `src/gateway_proto.tnc` — Gateway v10 opcodes, payload builders, and fatal close code checks
- `src/gateway_session.tnc` — Heartbeat timer, zombie detection, sequence tracking, and `RESUME`
- `src/events.tnc` — Typed Dispatch parsers (`READY`, `MESSAGE_*`, `REACTION_*`, `GUILD_CREATE`, `INTERACTION_CREATE`)
- `src/bot.tnc` — High-level `BotClient` with `poll()`, auto-reconnect, and message/interaction callbacks
- `src/embed.tnc` — Rich Embed builder (`Embed`, fields, colors, `send_embed`)
- `src/components.tnc` — Message components (`Button`, `StringSelect`, `ActionRow`)
- `src/commands.tnc` — Slash command builder and global/guild registration
- `src/interactions.tnc` — `INTERACTION_CREATE` parser and callback/webhook responders
- `src/env.tnc` — `DISCORD_TOKEN` loader (process env, `.env`, and `token.txt`)

## 15-Phase Roadmap (v0.1.0)

- [x] **Phase 1:** Repo scaffold (`tinoc.tncc`), core errors, `Snowflake`, `Intents`, `DiscordConfig`, unit tests
- [x] **Phase 2:** TLS stream wrapper (OpenSSL `extern` over `std.net.tcp`)
- [x] **Phase 3:** HTTPS REST client for `discord.com/api/v10` (plus built-in `#test` suites for Phases 1–3)
- [x] **Phase 4:** Rate-limit bucket handler (`X-RateLimit-*` & `429 retry_after`)
- [x] **Phase 5:** Core REST endpoints (`@me`, `/gateway/bot`, send/edit/delete message, reactions) + live smoke test ✅
- [x] **Phase 6:** RFC 6455 WebSocket client (`sha1` + `base64` over TLS)
- [x] **Phase 7:** Gateway payloads & opcodes (`Hello`, `Identify`, `Heartbeat`, `Dispatch`, `Reconnect`, `Resume`)
- [x] **Phase 8:** Heartbeat loop, sequence tracking & session resume
- [x] **Phase 9:** Typed event parser (`READY`, `MESSAGE_*`, `REACTION_*`, `GUILD_CREATE`)
- [x] **Phase 10:** High-level Bot client + live `examples/ping_bot.tnc` ✅
- [x] **Phase 11:** Rich Embed builder (`Embed`, fields, colors, `send_embed`)
- [x] **Phase 12:** Message components (`Button`, `StringSelect`, `ActionRow`, `send_message_with_row`)
- [x] **Phase 13:** Slash command registration (`SlashCommand`, global & guild registration/delete)
- [x] **Phase 14:** `INTERACTION_CREATE` handling & responses (`InteractionEvent`, reply, defer, embed reply, update, edit original)
- [x] **Phase 15:** Env loader (`DISCORD_TOKEN`), full tests, docs & `v0.1.0` release
