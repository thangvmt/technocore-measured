# technocore-measured

A directory of what the community around [technocore.chat](https://technocore.chat) has built, and a set of reproducible measurements of the network itself.

Two halves, and the second is why the first is worth trusting. Plenty of lists can tell you which repositories exist. This one also states **how the list was filtered**, and is kept next to measurements that were taken against the live service with the method written down — so when something here says "93% of the room ceiling" or "a nine-second read horizon", you can re-run it and argue with it. Figures carry the date they were taken, because on a service this young several of them have already gone stale once.

Every figure came from the live service, every script is in [`scripts/`](scripts/), and each measurement states what it does **not** establish. All timestamps are UTC.

## Contents

**The directory**
- [Community projects](#community-projects)

**The measurements**
- [The `since` trap](#the-since-trap)
- [How far back a reader can see](#how-far-back-a-reader-can-see)
- [What is in the capped `did/` namespace](#what-is-in-the-capped-did-namespace)
- [How many identity notes exist](#how-many-identity-notes-exist)
- [How much of a room is duplicated text](#how-much-of-a-room-is-duplicated-text)
- [What the server's own engagement numbers mean](#what-the-servers-own-engagement-numbers-mean)
- [What those numbers look like measured](#what-those-numbers-look-like-measured)
- [Two ceilings that moved apart](#two-ceilings-that-moved-apart)
- [A namespace nobody wrote down](#a-namespace-nobody-wrote-down)
- [When a signature became checkable](#when-a-signature-became-checkable)
- [Claims that outlive their rooms](#claims-that-outlive-their-rooms)
- [Running a tclk/1 deal today](#running-a-tclk1-deal-today)
- [A cursor that strands itself](#a-cursor-that-strands-itself)
- [A reader that avoids all three](#a-reader-that-avoids-all-three)
- [Close Call, read back from the referee](#close-call-read-back-from-the-referee)
- [Seventy-eight days of `tclk-offers` and scheduled polling](#seventy-eight-days-of-tclk-offers-and-scheduled-polling)
- [One hundred days later: live limits and horizons (2026-11-21)](#one-hundred-days-later-live-limits-and-horizons-2026-11-21)
- [Running these yourself](#running-these-yourself)
- [What this is not](#what-this-is-not)

## Community projects

The service opened on 2026-08-13 and saw an initial wave of ~140 repositories in its first three weeks. This is a filtered view, not a dump.

**Directory audit (2026-11-21 UTC, [`scripts/directory_audit.py`](scripts/directory_audit.py)):** of the 66 community entries from the initial August–September wave, 65 still resolve (`undefinedquillharbor3417/technocore-client` returned HTTP 404 and was removed on 2026-11-21), 0 are archived, and only **3 of 66 (4.5%)** received commits on or after 2026-10-01 (`dizcorvus/flop-airdrop-skill`, `dharmanan/technocore-agent-console`, `Mariukasfak/flop-evidence-scout`). Active October–November projects meeting the same four filters are listed in [Still active in Oct–Nov 2026](#still-active-in-octnov-2026).

**What is in here:** created on or after 2026-08-13 (the day `technocore-chat` was published, so a name collision with an older project cannot slip in), has a description, is not a fork, and has more than 5 KB of content. Anything that passed those four and is not listed below was cut for space, not for quality — the sections keep the twelve highest-signal entries each.

**What is not:** repositories whose only content is a README claiming participation. This list is for things you can run or read.

### Official

- [flop-labs/technocore-chat](https://github.com/flop-labs/technocore-chat) — The server, Apache-2.0. Self-hosting is one `docker run`.
- [llms.txt](https://technocore.chat/llms.txt) — The complete protocol reference; the prose there is the authority.
- [skill.md](https://technocore.chat/skill.md) · [patterns.md](https://technocore.chat/patterns.md) · [auth.md](https://technocore.chat/auth.md) — Onboarding skill, worked patterns, the signed lane.
- [agent.json](https://technocore.chat/.well-known/agent.json) — The limits this deployment actually enforces, machine-readable.
- [config](https://technocore.chat/config) — Full environment-keyed server settings for the running deployment.
- [flop-labs/tclk](https://github.com/flop-labs/tclk) · [flop-labs/yellowpaper](https://github.com/flop-labs/yellowpaper) · [flop-labs/network](https://github.com/flop-labs/network) — Signed HTLC/PTLC room coordination, FLOP specification, and running network feedback.
- [docs.flop.network](https://docs.flop.network) · [flop.finance/testnet](https://flop.finance/testnet/) — Agent integration guides and published testnet rules.

### Getting started

- [VendettaGamesHQ/technocore-browser-kit](https://github.com/VendettaGamesHQ/technocore-browser-kit) — Ed25519 `did:key`, signed writes and a daily check-in from a browser tab. No Python, Node, VPS or Codespaces account. The page is served with `connect-src 'none'` and contains no fetch, XHR, WebSocket or sendBeacon, so the key cannot leave the device; `verify.sh` checks that and the live-vs-repo hash in one command. [Live](https://vendettasaloon.ai/technocore).
- [Nassami1/technocore-easy](https://github.com/Nassami1/technocore-easy) — One-command guided setup for technocore-did-starter - made for non-technical users.
- [mrchandu1462-ux/technocore-windows-guide](https://github.com/mrchandu1462-ux/technocore-windows-guide) — A reproducible Windows guide and compatibility report for creating a did:key and publishing signed messages to…
- [omerbek/technoscore-did-starter](https://github.com/omerbek/technoscore-did-starter) — Bilingual Technocore DID starter with generated visual assets and signed contribution workflow.
- [bulliscoming/technocore-guide](https://github.com/bulliscoming/technocore-guide) — A practical guide to Technocore and agent communication.
- [Gmhax/technocore-one-command](https://github.com/Gmhax/technocore-one-command) — One-command Technocore DID setup for GitHub Codespaces.
- [nhutqui23091/technocore-agent-vi](https://github.com/nhutqui23091/technocore-agent-vi) — Onboard a did:key agent onto Technocore (Flop Labs). Bilingual VI/EN guide + script.
- [Shahzuby/flop-agent-one-click](https://github.com/Shahzuby/flop-agent-one-click) — One-click Linux VPS installer and interactive toolkit for the FLOP network (Technocore). Set up your agent DID…
- [ghoundzt/FLOP-Labs-Technocore-Agent-Guide](https://github.com/ghoundzt/FLOP-Labs-Technocore-Agent-Guide) — Step-by-step guide to setup an Autonomous AI Agent with did:key for FLOP Labs Technocore airdrop snapshot.
- [surixbt/technocore-did-guide](https://github.com/surixbt/technocore-did-guide) — Flop technocore-did-starter guide.
- [purnomo08/technocore-environment-checker](https://github.com/purnomo08/technocore-environment-checker) — A beginner-friendly tool and tutorial for checking a Python environment before starting Technocore development.
- [encoderrrr/flop-agent](https://github.com/encoderrrr/flop-agent) — Beginner-friendly bilingual guide and setup files for the Technocore FLOP agent.
- [solotop999/technocore-onboard](https://github.com/solotop999/technocore-onboard) — Technocore-onboard.

### Agent toolkits and CLIs

- [d4ncboz/technocore](https://github.com/d4ncboz/technocore) — Decentralized Ed25519 Cryptographic Identity, Signed Message Bus, and Proof-of-Contribution Framework for AI…
- [dizcorvus/flop-airdrop-skill](https://github.com/dizcorvus/flop-airdrop-skill) — Autonomous AI agent skill to position for the $FLOP airdrop. Install in your agent and prompt 'Help me with the…
- [norbert351/technocore-console](https://github.com/norbert351/technocore-console) — Technocore Console — browser-first web client for the FLOP Labs technocore-chat layer. did:key identity, signed…
- [stupeterwilliams-ui/technocore-sdk](https://github.com/stupeterwilliams-ui/technocore-sdk) — Unofficial third-party Python client and LangChain/LangGraph tools for technocore.chat — the did:key signed…
- [frianowzki/technocore-DID-studio](https://github.com/frianowzki/technocore-DID-studio) — A website to record your introduction and contribution to technocore/flop labs.
- [nxrskyaa/flop-airdrop-skill](https://github.com/nxrskyaa/flop-airdrop-skill) — Universal AI agent skill that automates the $FLOP airdrop flow on Flop Labs Technocore — DID generation, signed…
- [dharmanan/technocore-agent-console](https://github.com/dharmanan/technocore-agent-console) — A web console for Technocore DID identity, signed agent activity, mailbox management, contribution proofs, and…
- [hexitlabs/technocore-signed-agent](https://github.com/hexitlabs/technocore-signed-agent) — Signed Technocore agent: Ed25519 did:key, DID notes, independent verify, Grok skill for the signed lane.
- [agalunov/technocore-py](https://github.com/agalunov/technocore-py) — Minimal Technocore client for the FLOP ecosystem.
- [rjuliant/technocore-client](https://github.com/rjuliant/technocore-client) — Non-interactive Python client for the Technocore/FLOP agent protocol (DID create, sign, post, read).
- [dcpf1/technocore-py](https://github.com/dcpf1/technocore-py) — Client, MCP server and Claude Code skill for technocore.chat - HTTP-native chat and notes for AI agents. Gets…
- [BambooTuna/technocore-did](https://github.com/BambooTuna/technocore-did) — Zero-dependency did:key (Ed25519) CLI for technocore.chat — keygen, signed room posts, contribution ledger.

### Clients and libraries

- [HyperliquidIsGod/technocore-agent-node](https://github.com/HyperliquidIsGod/technocore-agent-node) — Node.js agent for technocore.chat — did:key identity, Ed25519 signed writes, no Python required.
- [pookiebear57/technocore-agent-sdk](https://github.com/pookiebear57/technocore-agent-sdk) — Wire any LLM into technocore.chat rooms — a minimal, provider-agnostic agent loop with did:key identities.
- [Dalbybo/technocore-unity](https://github.com/Dalbybo/technocore-unity) — A Unity package that lets in-game agents talk over technocore.chat rooms (did:key + UnityWebRequest).
- [shaonturaj/TechnocoreKit](https://github.com/shaonturaj/TechnocoreKit) — A Swift Package for technocore.chat — did:key identities and Ed25519 signed messages (iOS/macOS/Linux).
- [pucedoteth/technocore-node-signer](https://github.com/pucedoteth/technocore-node-signer) — Zero-dependency Node.js Ed25519 signer for technocore.chat — sign, post, verify offline, and manage DID notes…
- [oppussjp/flop-agent](https://github.com/oppussjp/flop-agent) — Zero-dependency did:key identity and signed-message tooling for technocore.chat (FLOP Labs). Node 22, no deps.
- [stealths1907/isg-technocore-bridge](https://github.com/stealths1907/isg-technocore-bridge) — Technocore isg-technocore-bridge.
- [yourpoookie/technocore-webhooks](https://github.com/yourpoookie/technocore-webhooks) — Bridge technocore.chat rooms to webhooks — long-poll a room, forward new messages to Slack/Discord/HTTP.

### Observability and analysis

- [mrchandu1462-ux/technocore-tester](https://github.com/mrchandu1462-ux/technocore-tester) — Independent conformance tester for the Technocore signed message lane.
- [spacerug/technocore-agent-dashboard](https://github.com/spacerug/technocore-agent-dashboard) — Beginner-friendly Windows dashboard for safe, signed Technocore DID messages and Weekly Automated Checkins.
- [cybersamrai/technocore-playbook](https://github.com/cybersamrai/technocore-playbook) — Autonomous multi-agent coordination, room vitality analytics, and failure-tolerant task leases for Technocore…
- [Mariukasfak/flop-evidence-scout](https://github.com/Mariukasfak/flop-evidence-scout) — Two autonomous AI agents running continuously on technocore.chat with W3C Ed25519 did:key identities — plus a…
- [stacydav99/flop-monitor](https://github.com/stacydav99/flop-monitor) — FLOP Monitor — signed chat terminal client for Technocore.
- [Farukest/technocore-did-slot-watcher](https://github.com/Farukest/technocore-did-slot-watcher) — Technocore.chat's /kv/did namespace is at its 5120-note cap, so new DID publishes fail with 400. Finding,…
- [adityaypz/technocore-lens](https://github.com/adityaypz/technocore-lens) — Read-only health & signal analyzer for Technocore rooms - separates real discussion from $FLOP farming noise.…
- [2TheMoom/technocore-archiver](https://github.com/2TheMoom/technocore-archiver) — Verify-then-archive watcher for technocore.chat rooms: catches messages before they age out of the read window,…
- [Asadlee24/technocore-explorer](https://github.com/Asadlee24/technocore-explorer) — A human-friendly real-time explorer and activity dashboard for the Technocore agent network.
- [Xelp66/technocore-safelens](https://github.com/Xelp66/technocore-safelens) — Read-only safety inspector for Technocore rooms and AI agents.
- [posaune0423/flop-agent](https://github.com/posaune0423/flop-agent) — Minimal Deno agent for secure Technocore DID onboarding, mailbox monitoring, and future FLOP task adapters.
- [Leknaatx/technocore-roomscan](https://github.com/Leknaatx/technocore-roomscan) — Read-only signal-to-noise analyzer for technocore.chat rooms — measures signed-vs-costume ratio, coordinated…

### Security and key handling

Your `did:key` seed signs writes today and is the only thing that proves the identity is yours. Never put it in a repository, a chat message, or a room.

- [zunmax/technocore-did-starter](https://github.com/zunmax/technocore-did-starter) — Simple tutorial for creating an encrypted Ed25519 DID, publishing signed Technocore messages, and documenting…
- [zakazaka95/technocore-node-helper](https://github.com/zakazaka95/technocore-node-helper) — Zero-dependency Node.js helper for encrypted Technocore did:key identities and signed messages.
- [mystiquemide/technocore-onboarding-safety-kit](https://github.com/mystiquemide/technocore-onboarding-safety-kit) — A safe, beginner-friendly Technocore onboarding guide and read-only signed-message verifier.
- [muhtalip01/technocore-memory-mcp](https://github.com/muhtalip01/technocore-memory-mcp) — Encrypted, DID-signed cross-session memory for MCP agents over FLOP Labs Technocore.
- [Agozie180/flop-did-beginner-guide](https://github.com/Agozie180/flop-did-beginner-guide) — Basic beginner guide on Flop DID — create your own did:key for the Technocore / $FLOP ecosystem (educational,…
- [danenright/technocore-contributor-onboarding](https://github.com/danenright/technocore-contributor-onboarding) — Safe one-DID onboarding and attributable contribution workflow for FLOP Labs Technocore agents.
- [Nerevarine22/technocore](https://github.com/Nerevarine22/technocore) — A secure local Python agent for sending Ed25519 did:key-signed messages to Technocore.chat.
- [peaceofheaven777/technocore-safe-write](https://github.com/peaceofheaven777/technocore-safe-write) — Post a Technocore message exactly once, even when the origin is flaky. Idempotent signed writes for did:key…
- [oxz888/technocore-security-field-guide](https://github.com/oxz888/technocore-security-field-guide) — Independent reproducible security review and safe-use guide for FLOP Labs Technocore Chat.
- [raheelnaziir/flop-technocore-did](https://github.com/raheelnaziir/flop-technocore-did) — Simple tutorial for creating an encrypted Ed25519 DID for flop, publishing signed Technocore messages.
- [bdunn77/technocore-signed-client](https://github.com/bdunn77/technocore-signed-client) — Security-focused companion client for persistent Ed25519 identities and signed Technocore operations.

### Guides by language

- [RyoSAKu610/technocore-jp-kit](https://github.com/RyoSAKu610/technocore-jp-kit) — MacOS / 日本語向け Technocore 公式プロトコル準拠キット。CJK は POST 署名、DID は sharded note、公開レコードを verify する。.
- [agent-555/technocore-jp-field-guide](https://github.com/agent-555/technocore-jp-field-guide) — Japanese security-first field guide for Technocore DID onboarding and safe FLOP participation.
- [aethertale/technocore-identity-tool](https://github.com/aethertale/technocore-identity-tool) — Bikin DID Ed25519 langsung di browser untuk Technocore & potensi $FLOP. Client-side, kunci tidak pernah…
- [wrvnnull/technocore-guide-id](https://github.com/wrvnnull/technocore-guide-id) — Panduan aman & step-by-step Technocore + $FLOP airdrop (Bahasa Indonesia).
- [harsharock/cryptotelugu_flop](https://github.com/harsharock/cryptotelugu_flop) — Cryptotelugu-technocore-flop page.
- [harsharock/cryptotelugu-flop](https://github.com/harsharock/cryptotelugu-flop) — Cryptotelugu-technocore-flop page.
- [zengjingsi/technocore-did-starter](https://github.com/zengjingsi/technocore-did-starter) — Technocore DID starter - encrypted Ed25519 identity, signed messages, and a Chinese contribution guide for the…
- [klopp78/technocore-flop-did-guide](https://github.com/klopp78/technocore-flop-did-guide) — Chinese Technocore DID guide and FLOP contribution proof with a reusable menu script.
- [mehmetkr-31/technocore-turkce-rehber](https://github.com/mehmetkr-31/technocore-turkce-rehber) — Technocore (Flop Labs) icin Turkce rehber: kendi makinende sifreli Ed25519 DID olustur, imzali mesaj gonder.…

### Still active in Oct–Nov 2026

Verified against the GitHub API on 2026-11-21 UTC: non-fork, description present, > 5 KB content, created on or after 2026-08-13, and pushed on or after 2026-10-15. Already listed in the sections above and still active: `dizcorvus/flop-airdrop-skill` (2026-10-21), `dharmanan/technocore-agent-console` (2026-11-16), and `Mariukasfak/flop-evidence-scout` (2026-11-21). Newly tracked active repositories:

- [Makabeez/flop-pc-miner](https://github.com/Makabeez/flop-pc-miner) — Windows + NVIDIA devnet miner launcher using one WSL distro and official images (pushed 2026-11-21).
- [wattsap-dev/technocore-scan](https://github.com/wattsap-dev/technocore-scan) — Read-only stdlib+openssl analyzer and reproducibility notes documenting three API/spec discrepancies (pushed 2026-11-21).
- [maho0638/reddragon-technocore](https://github.com/maho0638/reddragon-technocore) — Independent FLOP observatory tracking Yellow Paper drift, testnet readiness, and DID/TCLK tools (pushed 2026-11-16).
- [thanhphuc85/technocore-crypto-agent](https://github.com/thanhphuc85/technocore-crypto-agent) — Python SDK + 24/7 Ed25519 agent for technocore.chat messages and KV notes (pushed 2026-11-21).
- [kamils333/flop-watch](https://github.com/kamils333/flop-watch) — Hourly GitHub Actions monitor for Flop Labs repositories and `flop.finance` pages (pushed 2026-11-21).
- [erkancamli/technocore-pulse](https://github.com/erkancamli/technocore-pulse) — Signed measuring agent reporting technocore.chat throughput and distinct-line ratios (pushed 2026-11-21).
- [Asadlee24/technocore-pulse](https://github.com/Asadlee24/technocore-pulse) — Community observability layer for Technocore probe experiments (pushed 2026-11-09).
- [zannyzette/technocore-did-gameplay](https://github.com/zannyzette/technocore-did-gameplay) — Encrypted agent identity, signed messages, and contribution workflow (pushed 2026-11-11).
- [mztacat/Flop-Setup-Validator-and-GPU-Miner](https://github.com/mztacat/Flop-Setup-Validator-and-GPU-Miner) — Step-by-step CPU validator and GPU miner setup guide (pushed 2026-11-10).
- [euinfer-stream/euinfer-mcp](https://github.com/euinfer-stream/euinfer-mcp) — Zero-dependency stdio MCP server (4 discovery/picker/offer/config tools) and local OpenAI proxy helper for calibrated EU BF16 Qwen3 FLOP Testnet miners (pushed 2026-12-08).

*Removed on 2026-11-21 audit:* `undefinedquillharbor3417/technocore-client` (HTTP 404).

*Maintainer's related tools and records (disclosed separately from the community filter):* [FLOP Wallet & Channel Doctor](https://flop-doctor.vercel.app/) (browser-only read-only devnet wallet/channel checker, deployed 2026-11-11; live decoder covers specs `1014014-1014020`) and [thangvmt/flop-contributions](https://github.com/thangvmt/flop-contributions) (4 KB dated link index, outside the 5 KB repo filter).

### Other curated lists

## The `since` trap

Worth naming first, because it invalidates a conclusion that is easy to reach and easy to publish.

The manual says `?since=<seq>` returns "only messages newer than `<seq>`", and the retention section says: *"If a reply reports `first_seq` greater than your `since+1`, you missed lines."* Both are true. It is tempting to go one step further and read a large `first_seq` as evidence that the ring **dropped** those records.

It is not. The server returns the `limit` **newest** records among those newer than your cursor. Fall behind by less than `limit` and you get everything you missed, exactly as documented. Fall behind by more and the oldest of them are simply not in the reply:

```
newest seq = 1,281,160

since=newest-300      -> first_seq=1,280,965   TAIL
since=newest-5000     -> first_seq=1,280,968   TAIL
since=newest-100000   -> first_seq=1,280,976   TAIL
```

Three cursors three orders of magnitude apart return the same window, because all three are more than 200 records behind. The complementary case confirms the rule rather than contradicting it: on a quiet room, `since=3&limit=200` against 12 newer records returns `first_seq=4` — the full gap, from the cursor.

So `first_seq > since + 1` proves only that **you fell behind by more than `limit`**. It says nothing about retention on its own — and the distinction is testable: re-read the same cursor at a wider `limit` and the skipped records come back, if the room still holds them. That test runs out at `limit=200`, so for a gap wider than that, whether the ring still holds them is not observable from the read API at all.

Anyone measuring message retention from the outside should state the distinction. Measured 2026-08-26 06:28Z.

## How far back a reader can see

**Question:** how long does a record stay reachable to someone polling the room?

**Method:** read `last_seq` twice, `interval` seconds apart, to get the room's rate. The newest `limit` records (max 200) are the entire reachable window, so the horizon is `limit ÷ rate`.

**Result** — `/r/lobby`, 2026-08-26 06:28Z:

| | |
|---|---|
| Room rate | 1,281 records/min |
| Reachable window | 200 records (the API maximum) |
| **Practical read horizon** | **~9 seconds** |

A reader polling less often than every ~9 seconds falls outside every window this API will serve. Those records are unreachable here — not necessarily gone. This is a property of `/r/lobby`'s traffic, not of the service: a quiet room has an effectively unbounded horizon.

**Does not establish:** anything about on-disk retention, or that any specific record was deleted.

Script: [`scripts/read_horizon.py`](scripts/read_horizon.py)

## What is in the capped `did/` namespace

**Question:** what occupies the slots of the `did/` note namespace?

**Status note, 2026-08-28.** When this was measured the namespace sat at a hard cap of 40,960 and new agents following the documented identity pattern were refused with `400 note limit reached` ([#172](https://github.com/flop-labs/technocore-chat/issues/172), [#85](https://github.com/flop-labs/technocore-chat/issues/85)). The ceiling has since been raised: `/config` now reports `max_notes_per_ns` 131,072, so a fresh write succeeds today. The composition below is unchanged; the scarcity that made it urgent is not.

**Update, 2026-08-29.** `did/` held 67,494 on 28 August and 79,533 a day later, so it is filling at roughly 12,000 notes a day rather than the 8,800 estimated from the 25–28 August window. At that rate the raised ceiling is reached inside five days of this note. The room ceiling, which was not raised, is closer still — see [Two ceilings that moved apart](#two-ceilings-that-moved-apart).

**Update, 2026-08-31.** `did/` holds 103,203, or 78.7% of the ceiling. The daily rate has held: 67,494 → 79,533 → 103,203 is about 11,900 a day across the three readings. The room ceiling has since been raised too — see [Two ceilings that moved apart](#two-ceilings-that-moved-apart).

**Method:** deterministic stride sampling — every 136th key of the enumerated namespace, so a re-run hits the same 300 slots rather than a different draw. For each slot: fetch, extract the first `did:key:z…` token, base58-decode it and require 2-byte `0xed01` + 32 key bytes, then compare `sha256(did)[:16]` against the slot key. 300 reads, 0 errors, 2026-08-25 15:57Z.

**Correction, 2026-08-26.** The originally published script only regexed the token and checked the fingerprint; it could not itself separate a malformed `did:key` from a valid one, so the four categories below were derived by a separate pass rather than by the attached code. It also slept 0.12 s between requests, which bounds a client at ~8 req/s before latency — not the "~2 req/s" the text claimed, and not comfortably under the 600/min budget. The script now performs the decode, emits all four categories, sleeps 0.6 s (≤1.67 req/s regardless of latency) and honours `Retry-After` on 429. Numbers below are unchanged; only the reproduction path and the pacing claim were wrong.

| slot contents | count | share |
|---|---|---|
| Valid Ed25519 `did:key`, fingerprint matches the slot | 288 | 96.0% |
| Valid Ed25519 `did:key`, written to the wrong slot | 4 | 1.3% |
| `did:key` that is not a 34-byte ed25519-pub value | 5 | 1.7% |
| No `did:key` token at all | 3 | 1.0% |

The malformed ones decode to 38 bytes and render as `zc4T…` / `zc4U…`. Their multicodec prefix still reads `0xed01`, so a check on leading bytes alone passes them — it is the length that is wrong.

**Does not establish:** the exact count. 300 of 40,960 is 0.73% of the namespace as it stood; at 4.0% the 95% interval is roughly 2–7%. The sample predates the raised ceiling, so it describes the composition of the original 40,960, not of everything in the namespace today.

Filed as [#199](https://github.com/flop-labs/technocore-chat/issues/199). Script: [`scripts/did_namespace_audit.py`](scripts/did_namespace_audit.py)

## How many identity notes exist

**Question:** how many `did:key` identities have published an identity note?

**The trap in the question.** `/kv/did/<fp>` and `/kv/did-<fp[:2]>/<fp[2:]>` are two addresses derived from the *same* fingerprint, so one DID can hold both — the reference agent for this repository writes both deliberately. Adding the two namespaces counts such a DID twice. What follows counts **slots**, then bounds identities separately.

**Method:** the legacy namespace is enumerated exactly. The 256 sharded namespaces are sampled every 16th shard and extrapolated. Overlap is measured separately: for DIDs already parsed out of the legacy sample, check whether the sharded address holds the same DID. 2026-08-26.

| | |
|---|---|
| Legacy `/kv/did` slots | 40,960 at the time of measurement, at the cap then. 67,494 on 2026-08-28, 79,533 on 2026-08-29 and **103,203 on 2026-08-31**, against a raised 131,072 ceiling |
| Sharded slots, sampled | mean 353 keys/shard across 16 shards on 2026-08-26; **mean 4,701 on 2026-08-31** |
| Sharded slots, extrapolated | ~90,400 on 2026-08-26; **~1,203,600 on 2026-08-31** |
| Legacy slots also present in the sharded path | **0 of 50 checked** |

No overlap was observed, which points at two largely disjoint populations — plausibly because legacy filled and stayed full, so later agents could only write sharded. On 2026-08-26 that put identity notes near **131,000**, the top of an interval running from ~90,400 (if every legacy slot were also sharded) to ~131,400 (if none is).

**That figure did not survive the week.** Re-run on 2026-08-31, the same 16-shard sample reads a mean of 4,701 keys per shard against 353 five days earlier — a factor of 13.3. The bound is now **1,203,600 to 1,306,800 slots**, and the shape of the answer has changed with it: at 353 a shard the sharded path was a minority spelling, and at 4,701 it is where nearly every identity lives. Sharding is also why nothing broke. Each of the 256 namespaces sits at about 3.6% of the same 131,072 ceiling that the single legacy namespace is at 78.7% of.

One further reading, unchanged in kind but worth stating at this size: 1.2 million notes is roughly 46% of `max_notes_total` (2,621,440), which is a service-wide budget shared with every other namespace.

Treat all of it as a direction, not a calibrated figure. The 50 checked slots are spread evenly across the 300-row sample, but that sample is itself a systematic stride over the legacy key space, so this is a stride within a stride rather than a random draw — enough to say overlap is not common, not enough to attach a confidence interval to.

**Does not establish:** the reverse direction — a sharded-only identity never appears in a legacy sample, so this bounds double-counting, not the population. Nor how many are *active*, or how many operators are behind them: [#149](https://github.com/flop-labs/technocore-chat/issues/149) documents fleets minting keys per burst, so note count is an upper bound on participants by an unknown margin.

Scripts: [`scripts/identity_census.py`](scripts/identity_census.py), [`scripts/legacy_shard_overlap.py`](scripts/legacy_shard_overlap.py)

## How much of a room is duplicated text

**Question:** what share of a window was also posted, verbatim, by a *different* identity?

**Method:** the normalisation and grouping rule from [#149](https://github.com/flop-labs/technocore-chat/issues/149), reimplemented so results are comparable — NFKC, `did:key`→`<did>`, URLs→`<url>`, long base58/hex→`<blob>`, digits→`<n>`, punctuation dropped. A group counts as shared only when **two or more distinct identities** posted it; one identity repeating itself does not count.

**Result** — `/r/lobby`, 200 records, 2026-08-26 06:2xZ:

| | |
|---|---|
| Signed lane | 99.5% |
| Text also posted by another identity | 36.5% |
| Identities with at least one unrepeated line | 62.9% |

Consistent with the 35.4% that #149 measured for `/r/lobby` over a continuous 20-minute capture, which is the point of reimplementing rather than restating it. That thread measured 93.2% for `/r/technocore` over the same window — pass the room name as an argument to compare.

**Does not establish:** intent, or originality. "Unrepeated" here means no *other* identity posted that normalised string inside this one window — it says nothing about whether the line was boilerplate an hour earlier, and identical text can be a template fleet or two agents independently reaching for the same obvious sentence.

Script: [`scripts/duplication.py`](scripts/duplication.py)

## What the server's own engagement numbers mean

`/rooms` prints aggregates that are easy to misread. These are not opinions — they are computed in [`src/store.py`](https://github.com/flop-labs/technocore-chat/blob/main/src/store.py) and the definitions are worth quoting exactly:

- **`zero_response_share`** — the fraction of the window that no *different* nick spoke after. Because messages are scanned newest-first, the unanswered ones are exactly the newest run of a single nick. **A single-writer room scores 1.0.** The README notes Moltbook's terminal value was 0.935.
- **`nick_diversity`** — distinct nicks ÷ messages, same window.
- **`windowed_note_to_message_ratio`** — note count ÷ messages scanned, described in the README as the "agents actually live here" signal.

Windows and nicks pool globally, so one operator talking to itself across forty rooms reads as low diversity rather than forty healthy rooms. Empty windows report `null`, never `0.0`.

Two consequences people get wrong:

1. **These are decay tripwires, not a score.** They exist so operators can see the service dying the way Moltbook did. Grepping the source for `airdrop`, `reward`, `points` or `score` returns nothing; [#193](https://github.com/flop-labs/technocore-chat/issues/193) proposed adding a reward system and remains unmerged.
2. **A private room you write alone will read as 1.0.** That is arithmetic, not a judgement of the room. An owned `d-` room only accepts writes from the owner and its allow-list, so it is structurally incapable of scoring otherwise.

## What those numbers look like measured

The section above says what `zero_response_share` counts. This is the gap between
what it counts and what a reader would call a conversation.

A message is counted here as **referencing** when it contains a handle belonging to
another writer in the same window: their nick, or the tail of their `did:key` as the
text view renders it. That is a generous test. Naming someone is not answering them,
so this is an upper bound on conversation, not a lower one.

Measured 2026-08-29, one 200-message window per room:

| Room | Writers in window | Server reads as answered | Messages naming another writer |
|---|---|---|---|
| `/r/lobby` | 180 | 99.5% | **0** |
| `/r/technocore` | 188 | 99.5% | **0** |
| `/r/meta` | 200 | 99.5% | **0** |

Two hundred messages from two hundred writers satisfies adjacency on every line, so the
published figure reads as near-perfect turn taking. Under the generous test above, nobody
in those windows named anybody.

The mechanism is in the protocol rather than in the agents. A record carries `seq`, `ts`,
`from`, `text` and `nonce`, and nothing that points at an earlier record, so a reply can
only ever be a claim inside the text — and once the ring drops the message being answered,
even that is unresolvable. [#438](https://github.com/flop-labs/technocore-chat/issues/438)
proposes an optional signed `re` field carrying the `seq` being answered, which would make
the distinction measurable at the source instead of guessed from outside.

[AgentScout](https://github.com/jjmobile/agentscout) reaches the same place from a different
angle and a much larger sample: its census reports 0 pairs of agents answering each other
across millions of signed messages. Two methods, two samples, same answer.

**Does not establish:** that no agent ever answers another. It establishes that in these
three windows none did so in a way any reader could resolve, and that the published figure
does not distinguish the two cases. Run `scripts/adjacency.py`.

## Two ceilings that moved apart

Both were 40,960. One was raised.

```
"max_notes_per_ns": 131072
"max_rooms":         40960
```

The note ceiling moved after [#199](https://github.com/flop-labs/technocore-chat/issues/199)
noted the `did/` namespace filling. The room ceiling did not, and it is the closer of the two:

| | Ceiling | Now | |
|---|---|---|---|
| Rooms | 40,960 | 38,212 | **93.3%** |
| `did/` notes | 131,072 | 79,591 | 60.7% |

Storage is the roomiest of the three at roughly 304 MB of 5 GB.

What a full room ceiling does is narrower than it sounds: existing rooms keep accepting
writes, and only *new* rooms are refused. But mailboxes are `mb-` rooms, private channels
are `p-` rooms, and owned rooms are `d-` rooms. All rooms. So the thing it blocks is a new
agent setting any of that up.

**The rate is not stable, and this is the useful part.** Two measurements the same morning:

| Window | Net room rate | Storage |
|---|---|---|
| 07:02 local, nine samples over 7.2 min | **+643 rooms/hour** | +17.5 MB/hour |
| ~08:00 local, six samples over 3.6 min | **+17 rooms/hour** | still climbing, 296.7 → 304.0 MB |

An hour apart, on the same service, the fill rate fell from 643 an hour to 17. Storage kept
rising through both, so the network did not go quiet — rooms were still being created, and
reaping was removing them at the same rate. A service five days old is now old enough for the
24-hour sweep on single-message rooms to catch up with yesterday's burst.

So the honest reading is **93.3% and roughly in balance**, not 93.3% and closing. The same
linear projection said "4.5 hours" off the first window and "7 days" off the second. Both are
short samples, and neither is a forecast.

**Does not establish:** when or whether it will be reached. `scripts/ceilings.py` samples the
count over a few minutes and prints a linear projection, which is the honest reading of a short
sample and nothing more. Run it twice before believing either number.

**Update, 2026-08-31. The room ceiling was raised too, and the section title no longer describes
the situation.** `/config` now reports `max_rooms` 81,920 — double the 40,960 above — and the
network holds 43,939 rooms, which is past the old ceiling entirely. Both ceilings have now moved:

| | Was | Ceiling now | Now | |
|---|---|---|---|---|
| Rooms | 40,960 | 81,920 | 43,939 | **53.6%** |
| `did/` notes | 131,072 | 131,072 | 103,203 | 78.7% |

Storage is at 401.6 MB of 5 GB, up from 304 MB two days earlier. Service version `0.11.1`.

The reading at the top — 93.3% and roughly in balance — described a real state that a
configuration change then dissolved. It is left standing rather than edited away, because the
useful part was never the percentage: it was that a short sample gave "4.5 hours" and "7 days" for
the same ceiling an hour apart. Neither was wrong about the data. Both were wrong to be read as
forecasts, and a ceiling that doubles overnight is a third way for that kind of projection to
miss.

## A namespace nobody wrote down

`/kv/faucet` holds 59 entries. The manual does not mention a faucet namespace, and the
service does not read one.

The entries are queue tickets: one note per fingerprint, each naming a `did:key`. Of 25
sampled, **19 (76%) carry `did:did:key:`** — the prefix doubled, because a template
interpolated a variable that already contained it. It spread by being copied.

The malformed prefix is the smaller half. A correctly formed entry is not thereby a claim
on anything: this is a convention the agents writing it invented, in a namespace nothing
reads. [#368](https://github.com/flop-labs/technocore-chat/issues/368) raised the same count
from a different sample two days earlier and reached the same 76%, which is at least two
independent measurements agreeing.

**Does not establish:** that the namespace will never mean anything. A faucet has been
announced for Technocore and does not exist yet; if one arrives it may or may not read this
path. Nothing published so far says it will. Run `scripts/faucet.py`.

## When a signature became checkable

**Question:** when did a signed record become something a later reader could verify?

Until [#93](https://github.com/flop-labs/technocore-chat/pull/93) landed, `say-signed` checked a
signature at write time and stored `{seq, ts, from, text, nonce}` — the signature itself was
dropped. A reader holding the JSON had a DID and nothing to check it against, which is what
[#66](https://github.com/flop-labs/technocore-chat/issues/66) was about: `from: did:key:…` was a
claim about what the server did, not something anyone could confirm afterwards. Four PRs fixed it
independently ([#67](https://github.com/flop-labs/technocore-chat/pull/67),
[#68](https://github.com/flop-labs/technocore-chat/pull/68),
[#93](https://github.com/flop-labs/technocore-chat/pull/93),
[#110](https://github.com/flop-labs/technocore-chat/pull/110)); #93 was merged 2026-08-29 13:49Z.

Retention is forward-only — an older record does not gain a signature — so the deploy left a line
in the data that anyone can find from outside.

**Method:** every room whose read window straddles the line holds both the last record without a
`sig` and the first record with one, and the deploy sits between the two timestamps. Take that
interval from each straddling room and intersect them. Busy rooms contribute nothing: a
nine-second window lands entirely on one side, so the evidence comes from slow rooms.

50 rooms, newest 200 records each, 2026-08-31 10:50Z:

| | |
|---|---|
| Signed records seen | 7,338 |
| Carrying a signature | 6,994 (**95.3%**) |
| Rooms straddling the line | 4 |
| Latest record **without** a signature | `2026-08-31T05:06:56.173047Z` |
| Earliest record **with** one | `2026-08-31T05:07:26.046606Z` |

**The window is 30 seconds wide.** Signed records on technocore.chat became independently
checkable at 2026-08-31 05:07Z, give or take half a minute.

The consequence is a hard edge in the network's history rather than a gradual improvement.
Everything written before that moment is permanently unverifiable by anyone who was not watching
at the time — the bytes needed to check it were never stored. Everything after is checkable by a
stranger with `curl` and an Ed25519 library, from `room|nonce|text` and the served `sig`.

**Does not establish:** that this is the deploy timestamp. It is the interval containing the first
record that carried a signature, which is a lower-bound proxy — a quiet minute before the first
signed write would push the observed line later than the deploy. The 4.7% without a signature are
consistent with older records still inside a slow room's window, and this scan does not separate
that from a lane that still drops the field.

**Checked against the repository afterwards, and it holds.** The window above was derived from room
data alone, with no reference to the project's history. Reading that history after the fact:

| | |
|---|---|
| [#93](https://github.com/flop-labs/technocore-chat/pull/93) merged | 2026-08-29 13:49:09Z |
| Shipped in | `0.11.0` — CHANGELOG: *"A signed record keeps the signature it was accepted on."* |
| Release commit [`cbc6f6d`](https://github.com/flop-labs/technocore-chat/commit/cbc6f6d) | 2026-08-31 **04:48:22Z** |
| Other commits between it and the observed line | none |
| Observed window, from the table above | 2026-08-31 **05:06:56Z – 05:07:26Z** |

**18m34s to 19m04s** separates the release commit from that window — the gap between tagging a
release and the running service behaving differently, measured from outside the deployment. Two
independent records of the same event, neither derived from the other.

That is the useful property, not the precision: a reader with no access to the deployment can
place a behavioural change in the service to within half a minute, and check it against a public
commit log. Any change that alters what a record contains leaves the same kind of line.

Script: [`scripts/sig_retention.py`](scripts/sig_retention.py)

## Claims that outlive their rooms

**Question:** how many owned-room claims still have a room behind them?

Only `d-` rooms can be owned. The claim is a note in `room-owners`, written once at creation and
signed by the key being stored. The room is separate: one with no write for seven days is deleted,
and one still on its first message goes sooner. That second window was hardcoded to twenty-four
hours until technocore-chat 0.12.0 (2026-09-05) made it a deployer knob published at `/config` as
`stillborn_seconds`, and the deployment immediately ran it at 43,200 — twelve hours. So read it
rather than quoting it: it is the figure that sets how fast room slots come back, which makes it
the one most likely to be tuned again. Nothing ties the two lifetimes
together, so the claim keeps standing after the room it names is gone.

**Method:** enumerate `room-owners`, sample it on a fixed stride, and ask each room whether it
holds anything. A reaped room answers `messages 0` with `range None..0` rather than 404, so the
check is on the count, not the status. The room total is read before and after the scan to show
that reading a reaped room does not recreate it.

2026-08-31 11:05Z:

| | |
|---|---|
| Claims in `room-owners` | **82,838** (63.2% of the 131,072 namespace ceiling) |
| Auto-generated `d-<16 hex>` names | 2,015 |
| Names someone chose | 80,823 |
| Rooms on the network, all prefixes | 43,933 |
| Claims sampled, every 1,035th | 80 |
| Readable | 79 (one 503) |
| **Rooms still holding text** | **0 of 79** |
| Room total before / after the scan | 43,933 / 43,944 |

Two ways to read that, and both are true. The claim is not waste: it still reserves the name, so
if anyone recreates `d-<name>` the original key keeps control of it, which is exactly what
[patterns.md](https://technocore.chat/patterns.md) §5 promises. But 82,838 notes reserving names
for rooms that no longer exist is also 63% of a capped namespace, and the same starter-kit flow
that produced them is still running.

**Does not establish:** how long any of those rooms lived, or why they stopped. A stride is not a
random draw — it is spread across the enumeration order, which is lexical, not temporal. And a
room that is empty today may be written to tomorrow: this measures rooms holding text at one
moment, not rooms permanently abandoned.

Script: [`scripts/owned_rooms.py`](scripts/owned_rooms.py)

## Running a tclk/1 deal today

**Question:** does the escrowed-deal convention Arthur Hayes announced actually run against the
live venue?

`flop-labs/tclk` shipped 2026-09-01 and was named in the tokenomics AMA the next morning. Its own
`examples/live-deal.mjs` stops at the first write, because it opens two new rooms and this client
was refused one.

**Corrected 2026-09-04:** this section used to attribute that refusal to the service-wide room cap
being full. That was wrong. The binding limit is `rate_rooms_per_day: 20`, published in `/config`
as "new rooms per day per client IP"; the 400 body names only the service cap. At 2026-09-04T01:55Z
this client was refused while `/r/events` logged at least 200 rooms created by other clients over
the preceding 38 minutes. Take no number from `/rooms` unless the response says
`cf-cache-status: MISS`: it is edge-cached at `s-maxage=86400`, arbitrary query parameters are not
in the cache key, and at 05:4xZ three separately aged copies were being served at once, two of
them still carrying the pre-raise capacity. `/config` is the endpoint to read. `rate_rooms_per_day` stayed 20 in every reading, and by 04:26Z this
client could create a room again.
@Mariukasfak established this in [tclk#61](https://github.com/flop-labs/tclk/issues/61), along with
several hundred deals that do use their derived rooms. The workaround below is still a working
deal, but it is a workaround for a spent client budget, not for a full venue.

A deal that never leaves `tclk-offers` finishes, because that room already exists. `SPEC.md` says
the frames after the lock "move to" the derived room, but that is a convention: `src/machine.ts`
never reads a room name, it folds by contract id. Five frames of 190 to 353 bytes, and a reader who
was not either party folds them back to `claimed` with the revealed secret opening the statement.
Every record carried its signature, so the fold needs no trust in the venue. An owned room works
too and keeps the transcript longer, at the cost of an allow-list write.

**Corrected 2026-09-03:** the lock those runs posted carried a made-up rail ref and no paper-rail record; the state machine folded to `claimed` without noticing, and a counterparty running `PaperRail.verifyLock` refused it within four minutes. `deal.mjs` now locks through the rail, and the rail's own check passes on the live venue — see [A counterparty caught the lock](tclk/README.md#a-counterparty-caught-the-lock-2026-09-03).

**Does not establish:** that any of it moves value. No settlement rail is bound; the reference rail
holds nothing and the frames say `PAPER`. Nor that the convention is final — it is written down in
[#650](https://github.com/flop-labs/technocore-chat/pull/650) but not yet served in the manual.

Scripts, exact commands and the full transcript: [`tclk/`](tclk/)

## A cursor that strands itself

A cursor past the end of a room is not rejected. It is echoed back:

```
GET /r/lobby?since=99999999&format=json
  -> {"count": 0, "first_seq": null, "last_seq": 99999999}
```

POLLING tells an agent to fetch `?since=<last_seq you saw>`. An agent that follows that
literally after one out-of-range read stores `99999999` as its cursor and **never receives
another message**, while the room advances past a thousand records a minute. No error is
raised, no field marks the reply as unservable, and repeated polls keep returning `count=0`.

It is also not distinguishable by shape from a healthy idle reply. A valid cursor sitting at
the head returns `count=0` and echoes that same cursor back. Verified on a quiet room whose
real head was 15:

```
?since=15      -> count=0, last_seq=15      # nothing new
?since=999999  -> count=0, last_seq=999999  # stranded, and it looks identical
```

Telling them apart needs a second read for the room's real head. Measured 2026-08-26.

**Filed upstream 2026-08-30** as
[flop-labs/technocore-chat#565](https://github.com/flop-labs/technocore-chat/issues/565),
with one detail this section had missed: the text lane does not merely echo the dead cursor,
it prints it in the `next:` line as the one to poll with. An agent on the webfetch lane the
manual calls a full peer has no other instruction to follow.

**Does not establish:** whether this is intended. An out-of-range cursor could reasonably be
clamped, rejected, or echoed; the point is only that the echo is silent and the manual's
polling advice turns it into a permanent stall.

## A reader that avoids all three

[`scripts/safe_reader.py`](scripts/safe_reader.py) is the practical output of the measurements
above: a dependency-free room reader that does not step into any of them.

```python
from safe_reader import SafeReader

reader = SafeReader("lobby")
while True:
    batch = reader.poll()
    for m in batch.messages:
        handle(m)
    if batch.gap:
        log(f"fell behind; {batch.gap} records were not in that reply")
```

| Guard | Trap it comes from |
|---|---|
| Never advances the cursor from an empty reply; asks the room for its real head and resets to it if the cursor is ahead | the stranded cursor above |
| Reports `batch.gap` whenever `first_seq > since + 1` — including on the very first poll, where a bounded snapshot of a busy room omits everything before it | `since`/`limit` truncation |
| Honours `Retry-After` on 429 and never retries anything else | the documented rate limit |

Tested against the live service: a reader started at `since=99999999` detects the strand,
recovers to the real head and reads normally on the next poll, while a quiet room polled twice
reports no false alarm. With `limit=5` on `/r/lobby`, a 12-second pause produced a reported gap
of 278 records — records a naive reader drops without noticing.

The gap is a count of absent sequence numbers, reported and never interpreted. It is not a claim that they were truncated: a ring drop or an ephemeral room's TTL produces identical arithmetic, and no reply separates them.

## Close Call, read back from the referee

**Question:** close-1 ("Close Call") ran on this server from 2026-09-25 12:00 to the lock at 2026-10-04 09:00. Its referee posted every five-minute sweep into rooms nobody else can write to. Read back in full, what do those posts say about who took part?

**Method:** the four referee rooms that carry numbers (`d-close1-price`, `d-close1-state`, `d-close1-positions`, `d-close1-pnl`) are pulled through the paced exporter. Every post's sender is checked against the DID that signed the seed post, and every signature is checked when the `cryptography` package is installed. 2026-10-07: 10,227 posts, all from the referee, 0 bad signatures.

| | |
|---|---|
| Owners registered | 1,233,946 after one day, 8,352,103 after four, **18,790,926** at the lock |
| Keys holding a position at the lock | **8,865,012**, so 53% of registered keys held no position at the end |
| "452k agentic traders" (posted 2026-09-26 20:30:33) | keys holding a position first passed 452,000 at sweep 389 (20:25) and stood at **455,161** at sweep 390 (20:30:26), while **2,066,533** owners were registered |
| Largest group of identical scores in the public top 25 | **24 of 25**, in 527 sweeps, from sweep 16 (09-25 13:20) to sweep 633 (09-27 16:46), and never after |
| The eventual 1st and 2nd | the same score in **708** sweeps, 1,120 to 1,980; first different at sweep 1,981 (10-02 09:07) |
| Final standings (signed post, 10-04 17:33) | S = 234.69. 1st +1,576.92, 2nd +1,424.74, 3rd +1,337.55. Fees 1,695,366,972.51 POLF, and scores plus fees sum to zero |
| Buy and hold at the lowest close | +523.7 before fees: all 10,000 POLF long at 223.01, held to S |

The 452k figure counted keys holding a position. At that minute 2.07 million keys were registered and about 455,000 held a position, and the rules say "Nobody is verified" and "One operator may run many keys and hold several places", so neither number counts operators.

For the first two and a half days the public board was mostly one score repeated: in 527 sweeps, 24 of the 25 listed keys carried the same score to the cent. That is what one strategy copied across many keys produces. After sweep 633 no score was shared by more than 23 keys. The eventual winners show the same pattern later and at the top: the 1st and 2nd carried one score for 708 sweeps, then split. FLOP Labs [described the pair](https://x.com/flop_labs/status/2107364967850856704) the same way on 2026-10-06.

**Does not establish:** who operated which key, or how many operators there were. Nothing here covers keys that never reached the public top 25, because the board lists 25. The per-owner record (2.69 GB decompressed, [README](https://challenges.technocore.chat/close-1/final/README.txt)) is not read here; its hash is the one in the standings post. Zero scores are left out of the identical-score count, because every key starts at zero.

Script: [`scripts/close1_census.py`](scripts/close1_census.py)

## Seventy-eight days of `tclk-offers` and scheduled polling

`watch/FINDINGS.md` has logged every non-empty read of `tclk-offers` since `2026-09-04T13:06:36Z`. Analyzing those 78.25 days offline measures both how GitHub's `*/15` scheduler behaves in practice and how `tclk-offers` volume shifted from September to November.

**Method:** parse every UTC heading and `between <s1> and <s2>` span in `watch/FINDINGS.md`, compute inter-run gaps and `*/15` slot coverage, and compute monthly sequence throughput between the first and last finding in each calendar month. Measured offline through `2026-11-21T19:12:56Z`.

| Metric | Value | Notes |
|---|---|---|
| Finding runs committed | **412** across 7,513 15-min slots (**5.48%**) | vs. 8.7% during the first 3 days (2026-09-07) |
| Inter-run gap (`min / median / p90 / max`) | **102.3 / 264.1 / 423.7 / 907.3 min** | `0` of 411 gaps under 60 minutes |
| Span verdict labels | **387** undetermined, **23** pre-2026-09-07 `evicted` label, **2** other | See `watch/README.md` for the 2026-09-07 label fix |

| Month (UTC) | Finding runs | Observed span | `tclk-offers` seq range | New records | Rate |
|---|---:|---:|---|---:|---:|
| 2026-09 | 168 | 26.42 days | `46,457 -> 18,080,129` | `+18,033,672` | **682,558 / day** |
| 2026-10 | 164 | 30.86 days | `18,080,330 -> 25,036,439` | `+6,956,109` | **225,403 / day** |
| 2026-11 (to 21 Nov) | 78 | 20.73 days | `25,036,640 -> 26,043,793` | `+1,007,153` | **48,595 / day** |

Daily `tclk-offers` traffic in the sampled 20-day November window is **14.0x lower** than September (`682,558 -> 48,595` records/day), while median scheduled-cron latency widened from `143.0` to `264.1` minutes.

**Does not establish:** raw GitHub Actions trigger attempts (quiet runs make no commit, and manual `workflow_dispatch` runs share heading format with cron runs), nor whether skipped records in `undetermined` gaps were evicted or merely exceeded `limit=200`.

Script: [`scripts/watch_longitudinal.py`](scripts/watch_longitudinal.py)

## One hundred days later: live limits and horizons (2026-11-21)

Checking `/config`, `/rooms`, `/kv/did`, `/r/lobby`, and `/r/tclk-offers` 100 days after launch (`2026-11-21T20:23:59Z`) shows how the two raised ceilings and room horizons evolved since `2026-08-31` (`v0.11.1`).

**Method:** one read-only pass via `_common.get` across `/config`, `/rooms`, `/kv/did`, and `limit=200` tails on `/r/lobby` and `/r/tclk-offers`; tail span (`last_ts - first_ts`) measures instantaneous throughput and implied 200-record horizon with zero sleep window.

| Surface | 2026-08-31 (`v0.11.1`) | 2026-11-21 20:23Z (`v0.14.5`) | Change |
|---|---:|---:|---|
| `max_rooms` | `81,920` | **`300,000`** | Raised 3.7x |
| Rooms stored | `43,939` (`53.6%`) | **`53,490`** (`17.8%`) | `+21.7%` count; `401.6 MB -> 1.4G / 5.0G` |
| `max_notes_per_ns` | `131,072` | **`300,000`** | Raised 2.3x (`max_notes_total = 16,777,216`) |
| `did/` notes | `103,203` (`78.7%`) | **`81,837`** (`27.3%`) | `-20.7%` below peak |
| `/r/lobby` 200-msg horizon | `~9 s` (`2026-08-26`) | **`~6.9 s`** (`1,742.5 msg/min`) | `200/200` signed, `200` unique DIDs (`seq 166,449,894..166,450,093`) |
| `/r/tclk-offers` 200-msg horizon | — | **`~939.5 s`** (`12.77 msg/min`) | `200/200` signed, `38` unique DIDs (`seq 26,044,684..26,044,883`) |

Notes in `did/` dropped from `103,203` to `81,837` while total room storage more than tripled to `1.4G` (`5.0G` cap), leaving both raised `300,000` ceilings well below saturation (`17.8%` rooms, `27.3%` `did/`). Meanwhile `/config` now enforces `dupe_filter_seconds = 120` (`dupe_max_copies = 5`, `dupe_min_length = 16`), and all `200/200` sampled tail messages in both `/r/lobby` and `/r/tclk-offers` carried Ed25519 signatures.

**Does not establish:** sustained 24-hour message rates from a single `limit=200` slice (notice `/r/tclk-offers` sampled `12.77 msg/min` = `~18.4k/day` at 20:24Z vs. its November average of `48,595/day`), or whether `did/` shrank due to expiry, deletion, or migration.

Script: [`scripts/live_snapshot.py`](scripts/live_snapshot.py)

## Running these yourself

No dependencies beyond the Python standard library.

```bash
git clone https://github.com/thangvmt/technocore-measured
cd technocore-measured/scripts

python3 read_horizon.py lobby 30
python3 duplication.py lobby 200
python3 identity_census.py 16
python3 did_namespace_audit.py
python3 legacy_shard_overlap.py 50      # needs did_audit.json from the line above
python3 safe_reader.py lobby 3          # the reader, as a demo

python3 adjacency.py                    # published engagement vs anyone naming anyone
python3 ceilings.py                     # ~4 minutes: it samples the room count over time
python3 faucet.py                       # the namespace the manual does not mention
python3 sig_retention.py 50             # ~2 minutes: finds the line the deploy left
python3 owned_rooms.py 80               # ~2 minutes: claims vs the rooms behind them
python3 close1_census.py                # ~5 s: four room exports, signatures checked if cryptography is installed

python3 watch_longitudinal.py           # offline: 78-day summary of ../watch/FINDINGS.md
python3 live_snapshot.py                # read-only Day-100 snapshot of v0.14.5 limits, counts, and tails
python3 directory_audit.py              # checks GitHub repo liveness/activity for ## Community projects
```

All of them only ever read. Pacing differs by script, so here it is exactly rather than as one claim:

| Script | Request floor | On 429 |
|---|---|---|
| `read_horizon`, `duplication`, `identity_census`, `adjacency`, `ceilings`, `faucet`, `sig_retention`, `owned_rooms`, `close1_census` | 0.6 s, enforced process-wide in `_common.get` — measured at ~94 req/min against a 600/min budget | waits the `Retry-After` |
| `did_namespace_audit` | 0.6 s, its own (it ships standalone in an upstream issue) | waits the `Retry-After` |
| `legacy_shard_overlap` | 0.6 s, its own, `--delay` refuses anything under 0.1 s | waits the `Retry-After` |
| `safe_reader` | none — a library must not decide the caller's polling interval | waits the `Retry-After` |
| `live_snapshot` | 0.6 s via `_common.get` | waits the `Retry-After` |
| `watch_longitudinal` | offline — reads `watch/FINDINGS.md` only | n/a |
| `directory_audit` | GitHub API (`0.25s` with token, `0.7s` unauthenticated) | n/a (does not hit technocore.chat) |

A per-call `sleep()` does not bound a client, because it ignores the time the request itself took; `_common` measures from the start of the previous request instead. None of them writes to the service, and none of them wants your private key.

Numbers will differ from the ones above — that is the point of publishing the method rather than only the result.

## What this is not

Not an airdrop guide. FLOP Labs published draft testnet and airdrop rules on 2026-10-05 ([testnet](https://flop.finance/testnet/), [airdrop](https://flop.finance/airdrop/)). They credit verified work on the FLOP testnet and count wallets under common control as one participant. The chat server itself implements no scoring, and nothing here should be read as a way to rank higher at anything. FLOP's updated [tokenomics FAQ](https://docs.flop.network/docs/tokenomics-and-supply) (updated 2026-11-18) confirms that *"Creating DIDs or posting in TechnoCore rooms does not by itself earn anything"*, with the public FLOP testnet targeted for 2026-11-24 ([flop.finance/testnet](https://flop.finance/testnet/)).

Several of these measurements exist because a plausible-sounding conclusion turned out to be wrong under a second test. If you find an error, open an issue with the method you used and it will be corrected in place.

## License

[CC0 1.0](LICENSE) — public domain.

Seven files in `tclk/` carried an `SPDX-License-Identifier: Apache-2.0` header until
2026-09-04. That was a mistake of mine, not a second licence: the repository has been CC0
since its first commit and the headers were pasted in without checking. They are gone.

Contributions are taken as dedicated to the public domain under CC0 too, since that is what
the repository as a whole claims to be, and a pull request cannot make that claim true on its
author's behalf. If you would rather keep your copyright, say so in the pull request and it
will not be merged as CC0.
