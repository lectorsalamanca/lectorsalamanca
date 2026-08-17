### Hi, I'm Efe.

I run [Lector Interactive](https://lectorinteractive.com), a one-person studio in İstanbul, and I build the whole thing myself — netcode, audio DSP, 3D, backend, infra, the legal pages, all of it. Most of what I've written in 2026 lives in my company's private repos, so this profile looks quieter than my year actually was. The products are live though, and the interesting pieces are extracted below.

**Currently looking for a full-time role** — full-stack / real-time systems / game engineering. Remote or İstanbul. efeatasayar@protonmail.com

---

## MoonLite — [play.moonlite.gg](https://play.moonlite.gg)

[![MoonLite](moonlite.jpg)](https://play.moonlite.gg)

A free multiplayer 3D "after-hours park": you're a voxel avatar on a shared floor, you make music with strangers on a synced timeline, watch films together on an open-air screen, read and write in a library, race go-karts, bowl, play chess or 8-ball. Runs in any browser on Windows / macOS / Linux / iOS / Android; a Steam desktop build is on the way.

Solo, from first commit to public launch in about three weeks, live since July 2026. ~53k lines of strict TypeScript across a client / shared-protocol / relay / desktop monorepo, 418 tests, ~390 signed commits. Some of what's under the hood:

- a three-plane netcode (reliable control · lossy 15 Hz int16-quantized presence with area-of-interest culling and delta snapshots · batched reactions) — 480 players on a €4/month VPS at ~2 ms tick
- a browser audio engine: multi-stem mixer with Ableton-style auto-warp, WSOLA pitch-preserving stretch in Web Workers, an AudioWorklet synth, and a small arrangement DAW
- every mini-game is a pure deterministic sim that syncs by tick-stamped inputs; the wire never carries frames
- end-to-end encrypted DMs with a hybrid X25519 + ML-KEM-768 scheme
- Cloudflare Workers / D1 / R2 / Durable Objects on the edge, a multi-VPS relay fleet behind Caddy with rolling drain-based deploys, Google OAuth, an admin console behind Cloudflare Access
- Electron + Steamworks shell (overlay verified in-process, system-browser OAuth via loopback)

Pieces of it you can actually read:

| repo | what it is |
|---|---|
| [moonlite-netcode](https://github.com/lectorsalamanca/moonlite-netcode) | the shared package: binary wire protocol, clock sync, quantization, and all the deterministic mini-game sims. 14 test files. |
| [wsola-timestretch](https://github.com/lectorsalamanca/wsola-timestretch) | pitch-preserving time-stretch, ~80 lines of TS + a drop-in Web Worker |
| [pq-hybrid-crypto](https://github.com/lectorsalamanca/pq-hybrid-crypto) | the DM encryption: hybrid X25519 + ML-KEM-768 → HKDF → AES-256-GCM, per-device keys |
| [worklet-synth](https://github.com/lectorsalamanca/worklet-synth) | polyphonic wavetable synth as a self-contained AudioWorklet, mod matrix, `.vital` preset import |
| [ws-loadbot](https://github.com/lectorsalamanca/ws-loadbot) | the load bot behind the numbers above, with the results |
| [moonlite-landing](https://github.com/lectorsalamanca/moonlite-landing) | [moonlite.gg](https://www.moonlite.gg) itself — Next.js, Three.js sky, an in-browser synth that plays the Moonlight Sonata |

## Other things I've built

- **Horus** — real-time OSINT / situational-awareness platform (private beta). Live Cesium globe fusing aircraft, ships, satellites, seismic and disaster feeds into one picture; entity resolution across sources; a multi-agent LLM harness with 28 typed tools and permission-gated actions. Python/FastAPI + Next.js + Postgres, ~41k lines, load-tested at 355 rps.
- **Project Persei** — co-op space-survival voxel sandbox on jMonkeyEngine (Java 21). All 6,278 confirmed NASA exoplanets at real galactic coordinates; streaming voxel world; ships you build block-by-block and fly. ~35k lines, in development.
- **Debait** — 4–22 player online debate party game in Unity with live voice over Steam P2P and hand-drawn secret ballots. Steam, planned for March 2027.
- [lectorinteractive.com](https://lectorinteractive.com), [haweddings.com.tr](https://haweddings.com.tr) — Next.js sites, the second one a client project.

## How I work

TypeScript / Node, Java, C#, Python; React / Next.js; Three.js and Web Audio; Cloudflare's edge stack and plain Linux boxes. I like measuring before optimizing, writing tests that catch real physics bugs, and keeping an engineering journal so decisions (and rejected alternatives) don't get lost. I also build my own agent harnesses and use them heavily — the Horus one, and my own agent/sub-agent setups on top of Claude Code for day-to-day work.

Happy to walk through any of the private code live.
