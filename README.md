# tinocord

Discord API v10 and Bot library for [Tinoc](https://github.com/tinoc-lang).

Status: **v0.1.0 — Phase 1 of 15 complete.**

## Quick Test

```bash
export TINOC_STD=~/tinoc_project/tinoc_compiler/std
~/tinoc_project/tinoc_compiler/out/tinoc run tests/test_phase1.tnc
```

## 15-Phase Roadmap (v0.1)

- [x] **Phase 1:** Repo scaffold (`tinoc.tncc`), core errors, `Snowflake`, `Intents`, `DiscordConfig`, unit tests
- [ ] **Phase 2:** TLS stream wrapper (OpenSSL `extern` over `std.net.tcp`)
- [ ] **Phase 3:** HTTPS REST client for `discord.com/api/v10`
- [ ] **Phase 4:** Rate-limit bucket handler (`X-RateLimit-*` & `429 retry_after`)
- [ ] **Phase 5:** Core REST endpoints (`@me`, `/gateway/bot`, send/edit/delete message, reactions)
- [ ] **Phase 6:** RFC 6455 WebSocket client (`sha1` + `base64` over TLS)
- [ ] **Phase 7:** Gateway payloads & opcodes (`Hello`, `Identify`, `Heartbeat`, `Dispatch`, `Reconnect`)
- [ ] **Phase 8:** Heartbeat loop, sequence tracking & session resume
- [ ] **Phase 9:** Typed event parser (`READY`, `MESSAGE_*`, `REACTION_*`, `GUILD_CREATE`)
- [ ] **Phase 10:** High-level Bot client + live `examples/ping_bot.tnc`
- [ ] **Phase 11:** Embed builder
- [ ] **Phase 12:** Message components (buttons, action rows, select menus)
- [ ] **Phase 13:** Slash command registration (global & guild)
- [ ] **Phase 14:** `INTERACTION_CREATE` handling & responses
- [ ] **Phase 15:** Env loader (`DISCORD_TOKEN`), full tests, docs & `v0.1.0` tag
