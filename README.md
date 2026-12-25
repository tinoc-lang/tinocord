# tinocord

Discord API v10 and Bot library for [Tinoc](https://github.com/tinoc-lang).

Status: **v0.1.0 — Phase 14 of 15 complete.**

## Requirements

- Tinoc compiler installed (`tinoc --version`)
- OpenSSL headers and libraries (on Termux: `pkg install openssl`)

## Quick Test

```bash
tinoc check src/mod.tnc
tinoc test --all
```

## Run the Live Auto-Replying Bot (Verified!)

Copy `token.txt.example` to `token.txt` (gitignored), enable **Message Content Intent** in the Discord Developer Portal, then run:

```bash
tinoc run examples/ping_bot.tnc
```

Commands: `!ping`, `!echo hello`, `!react`.

## 15-Phase Roadmap (v0.1)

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
- [ ] **Phase 15:** Env loader (`DISCORD_TOKEN`), full tests, docs & `v0.1.0` tag
