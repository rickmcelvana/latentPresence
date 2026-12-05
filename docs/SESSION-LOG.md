# Session log

Append-only. Newest at the bottom. Five lines per entry. Prune entries older than 30 into `docs/archive/`.

## 2026-09-07 claude — planning session 1
Did: researched landscape (avatar tech, speech stack, memory, platform); wrote RESEARCH, DECISIONS (13 proposed ADRs), PLAN, LLM-PLAN, WORKFLOW, Aider template, CLAUDE.md, PROJECT.md, README.
Left: all ADRs are `proposed`; no code yet.
Next: Rick reviews RESEARCH §2 and §8 and the open questions in PROJECT.md; then P0-T01 monorepo scaffold.
Decisions: none accepted yet.

## 2026-09-07 claude — planning session 2
Did: renamed to latentPresence (ADR-19); accepted ADR-01..13 from Rick's answers, amended 07 (Windows first) and 13 (architect edits, gate, commit on green; Aider optional); added ADR-14 schedules, 15 design system (teal), 16 hosting, 17 remote dev DB, 18 Alice; added tasks P0-T02b, P6-T07/08, P8-T05; rewrote WORKFLOW from the latentCreate loop.
Left: no code. Rick's backlog in PROJECT.md (feedback API source, Caddy, tunnel check).
Next: P0-T01 monorepo scaffold, then P0-T02 and P0-T02b.
Decisions: 19 ADRs accepted.

## 2026-09-08 claude — P0-T01, P0-T02, P0-T02b
Did: monorepo scaffold with pnpm workspaces, TS7/Vite 8/React 19, cargo companion with axum /health, `pnpm gate` and CI (cce86f0, CI green on first push); protocol package — data schemas then ports, companion route table, README (995ea32, c954de9); design system, /gallery dev route, theme tests ported from latentCreate plus the no-colour-literal test (d1e27f8). 93 TS tests, 2 Rust tests, gate green.
Left: Rick's click-through of /gallery. `apps/desktop`, `site/` and `assets/` not created (their own tasks). Gallery is dev-only, so Playwright screenshots will need the dev server.
Next: P0-T03 site skeleton and deploy script (owner: aider — architect writes the brief first), or P0-T04 Spike A if Rick prefers spikes first.
Decisions: none proposed. Three judgement calls recorded in the commits — packages are `emitDeclarationOnly` because TS refuses `noEmit` on a referenced project (TS6310); pnpm 11's `minimumReleaseAge` protection kept, with oxlint pinned behind the window rather than excluded; token names follow latentCreate (`--bg`, `--text-muted`) rather than ADR-15's prose, values unchanged.
Click-through: pending — `pnpm dev`, then http://localhost:5173/gallery

## 2026-09-08 claude — P0-T03 site skeleton
Did: wrote the P0-T03 brief with the feedback API contract verified against the running service (SURFACE.md); designed a mark of its own for latentPresence, teal, six PNGs from one SVG master (2326319); reviewed Rick's Aider run and fixed five defects (9900e87, 8909dd1) — deploy.sh died on every run from a doubled backslash in an eval, its own test resolved the site root one level too high so nothing ran, four colour literals sat outside :root, and `.reveal` hid content unconditionally so the page was blank without JS. 107 TS + 2 Rust tests, gate green.
Left: `app.latentpresence.com` has no build behind it yet. The five Phase 0 spikes are untouched.
Next: P0-T04 Spike A, browser voice loop latency (architect-direct).
Decisions: ADR-16 amended — the server deploys by `git pull` then `pnpm build`, not rsync, so scripts/deploy.sh was deleted the day it was written and the DEPLOY_* variables left .env.example.
Click-through: passed 2026-09-08 (/gallery, and the live site, docs and feedback form — a submission arrived tagged `App: Latent Presence`).

## 2026-09-08 claude — P0-T04 Spike A
Did: built the voice-loop harness at /spike/voice (consent screen, three workers, per-turn timing) and measured it with Rick at the microphone. Twenty clean turns: **947 ms end of speech to first audio on WebGPU/fp32**, of which 512 ms is the VAD hangover, against 4397 ms on wasm where Kokoro takes 3779 ms. Found four real problems on the way: q8 recognition returns the same fluent nonsense for every utterance on WebGPU, kokoro-js `stream()` given a string never returns, the production build was shipping 21 MB of ONNX Runtime for an unreachable route, and my own marks were kept in one slot while turns overlap. Write-up in `docs/spikes/A-voice-loop.md`.
Left: mixed precision untested (fp32 costs 437 MB; Kokoro q8 works on WebGPU, so ~204 MB is likely). Cold-load and wasm-memory figures unmeasured.
Next: P0-T07 Spike D, promoted ahead of B and C — the hangover is 54% of the latency, so turn detection decides whether the target is reachable.
Decisions: **ADR-20 accepted** (Rick, same day) — WebGPU required for synthesis, precision chosen per stage never inherited, and the single 800 ms target replaced by two numbers because one figure hides which half the project owns. RESEARCH §3.3 and `docs/PLAN.md` now follow it, and the spike harness measures against the 500 ms pipeline budget.
Click-through: n/a — Rick ran the spike directly and supplied the numbers.

## 2026-09-08 claude — P0-T07 Spike D
Did: verified the Smart Turn v3 input surface by reading both ONNX graphs and pipecat's `inference.py` — 80 mel bins by 800 frames, not the 128 by 3000 a summary of the model card claimed, and the audio is front-padded and waveform-normalised, neither of which transformers.js does. Built the harness at `/spike/turn` reusing Spike A's capture and VAD (new optional `candidateMs` on the VAD worker; defaults unchanged, so Spike A stays reproducible), then benched all four build/backend combinations on synthetic audio. **fp32 on WebGPU: 8 ms an inference, 38 ms for the log-mel, identical probabilities to its own wasm run.** int8 on WebGPU will not load (DequantizeLinear kernel error — loudly, unlike Moonshine q8). 27 new tests, 121→148 TS, gate green.
Left: the labelled run. Ten complete and ten incomplete utterances with a microphone and headphones is what decides go/no-go; everything measured so far is cost, not correctness on speech. Also worth a second pass at threshold 0.7 and a 100 ms candidate.
Next: Rick runs `/spike/turn`; then P0-T05 Spike B or P0-T06 Spike C.
Decisions: none proposed. Two judgement calls in the commits — the page defaults to fp32/WebGPU on the strength of the bench rather than to the cheap download, and int8 and fp32 disagree on the same audio by enough to cross the threshold in both directions, so the builds are recorded as not interchangeable.
Click-through: pending — `pnpm dev`, then http://localhost:5173/spike/turn, per `docs/spikes/D-smart-turn.md` "Outstanding".

## 2026-09-08 claude — P0-T07 Spike D closed
Did: took Rick's eight runs (`docs/spikes/raw/D-runs-2026-09-08.md`) and closed the spike. **Go**: fp32/WebGPU at a 100 ms candidate and 0.7 threshold answers in **168 ms** against the 512 ms hangover, and interrupted **0 of 51** held pauses across the five runs after the first — finished sentences score 0.70–0.99, trailed-off ones 0.005–0.03, so the threshold is not a knife edge. int8 on WebGPU failed twenty for twenty with the DequantizeLinear error, exactly as benched. Fixed two harness defects the run exposed and re-wrote the write-up.
Left: a candidate under 100 ms is untested, as is overlapped recognition and any speaker but Rick. The 21st turn in run 1 could not be attributed — that is why the stats change went in.
Next: P0-T05 Spike B or P0-T06 Spike C.
Decisions: **ADR-21 proposed** — turn detection now counts inside ADR-20's 500 ms pipeline budget (it is no longer a tuning constant), and the budget stays at 500 rather than being restated to fit the measured 553 ms; the two levers that close the gap, overlapping recognition and a shorter candidate, are real and unexercised. Recommended option taken; Rick to confirm.
Click-through: passed 2026-09-08 — Rick ran all eight configurations directly.

Two things the run caught in my own harness, both now fixed and tested. `probability 0.979 arrived for turn 1, already closed` appeared twice, both on wasm, both cold: the model had judged the sentence finished and its answer arrived after the 512 ms backstop, and the matrix booked both as misses — blaming the model for a backend problem, since a 224 ms candidate plus a 222 ms inference leaves under 70 ms of headroom. Those are now `late`: a fire for judgement, out of the latency medians, counted separately. And the first run recorded twenty-one turns where twenty were spoken (Rick recalls a bell), which nothing in the record could confirm because no per-turn audio detail was kept; candidates now carry the duration, RMS, peak and max p(speech) the VAD was already computing.

## 2026-09-09 claude — ADR-21 accepted, then P0-T05 Spike B
Did: followed ADR-21 through DECISIONS, PROJECT, PLAN, RESEARCH, LLM-PLAN and the Spike D write-up after Rick accepted it — P1-T07 loses "or adaptive silence" and P1-T06 gains the consequence that recognition must tolerate being cancelled mid-transcription. Then took P0-T05 over P0-T06, because Spike C has neither `.env` nor Docker on this box and cannot produce a number. Verified the avatar stack against the npm registry and the asset files themselves, and built `/spike/avatar`: r3f scene, consent, frame-rate model, and the viseme mapping in `packages/avatar`. 173 TS tests, gate green.
Left: **the frame-rate run**. The browser pane this session had is hidden, and a hidden page neither runs `requestAnimationFrame` nor delivers `ResizeObserver` callbacks — which produced two convincing symptoms (a canvas stuck at 300×150, a frame window that never filled) that were chased to the environment rather than written up as page bugs. Spike C stays blocked.
Next: Rick runs `/spike/avatar` in a real Chrome window; then P0-T06 once `.env` or Docker exists.
Decisions: **ADR-21 accepted** (Rick). None proposed. Three judgement calls in the commits — the sample VRM is fetched at run time rather than committed because it carries the VRM Public License 1.0 and not CC0/CC-BY as ADR-11 asks; `three` is pinned to 0.185.1 rather than the newest, which is inside pnpm's release-age window; and the viseme mapping went into `packages/avatar` rather than the spike because P2 keeps it.
Click-through: pending — `pnpm dev`, then http://localhost:5173/spike/avatar in a normal Chrome window.

Two things worth keeping. wawa-lipsync emits the fifteen Oculus visemes, not VRM's five, and nine of them have no VRM mouth shape at all — the plan entry assumed the library drove `aa/ih/ou/ee/oh` directly. The mapping is now a table with the reason on every line, held in place by a `satisfies Record<OculusViseme, Viseme>` so a sixteenth viseme fails the build rather than silently falling through to silence. And Chrome ignores `powerPreference` in `requestAdapter()` on Windows (crbug 369219127), so the integrated-versus-discrete comparison the brief asked for may not be possible on this machine at all; the write-up says so rather than printing the discrete number twice.

## 2026-09-09 claude — P0-T05 Spike B closed
Did: took Rick's run and closed the spike. **Go** — a full-body VRM 1.0 with MToon, spring bones and node constraints held **570 consecutive frames with no misses at 120 Hz** (median frame 8.3 ms, worst 8.8) at 958×538 on an RTX 5060 Ti, and the lip sync reads as speech from both a microphone and a voice-only file, which was the real question the five-shape mapping had to answer. Rewrote the write-up around what the numbers actually say.
Left: **one 1080p reading**. The run was at 958×538 and `docs/PLAN.md` budgets 60 fps at 1080p — four times the pixels — so a render-scale control now sets the drawing buffer to 1916×1076 (2.06 Mpx against 1080p's 2.07) and one reading turns an extrapolated pass into a measured one. The GPU-preference comparison could not be run at all: no integrated GPU on that motherboard, the Linux box is identical hardware, the rest are headless.
Next: P0-T06 Spike C, unblocked — `.env` now carries `DATABASE_URL`. No Docker anywhere, so the local-container path is gone and CI uses a service container.
Decisions: none proposed.
Click-through: passed 2026-09-09 — Rick ran the page, screenshot in the write-up's results.

The reading that mattered was not the headline. 120.5 fps median sounds like a comfortable pass; read as frame times it is stronger and narrower than that. The worst frame in 570 was 8.8 ms and a dropped frame at 120 Hz would be 16.6, so there was not one miss — but 8.3 ms is the display's period, not the scene's cost, and vsync means the loop waited rather than that the work took that long. The honest claim is "never came close to missing a frame at twice the required rate", not "renders in 8.3 ms", and the headroom stays unknown until something unthrottles the context or asks the GPU for a timer query.

## 2026-09-09 claude — P0-T06 Spike C closed
Did: built the vector stack against a live MariaDB 11.8.8 — migration, binary `VECTOR(768)` encoding, batched insert, top-k, `EXPLAIN`, and a `bench` subcommand — then measured it honestly twice, because the first set of numbers was worthless. **Go**: top-8 at 100k rows is **4.90 ms median, 8.47 ms p95** on the LAN against a 100 ms budget, `EXPLAIN` names the index at both row counts, and storage is bit-exact per dimension. CI gained a `mariadb:11.8.8` service container so the SQL is covered by the gate. 173 TS and 17 Rust tests, gate green.
Left: recall, which this fixture cannot measure and P4 must — random 768-dim unit vectors are near-orthogonal, so the index lands in the best 0.4% but genuinely misses the true top-8, and that is a floor rather than an estimate. `mhnsw_max_cache_size` needs to reach deployment docs before anything ships.
Next: P0-T08 Spike E (needs a Linux box with a display), then P0-T09 the retrospective.
Decisions: none proposed. ADR-17 is confirmed rather than changed — over the 39.8 ms tunnel one statement costs 44 ms, two 86 ms, three 128 ms, so "one batched retrieval per turn" now has arithmetic behind it.
Click-through: none needed — this spike is a command, not a page, and Rick ran the server side.

**The finding was a default, and my first conclusion was wrong.** The first pass said 100k rows was impractical: insert throughput collapsed and an `ALTER TABLE … ADD VECTOR INDEX` was still running after six minutes. 768 float32 is 3072 bytes a row, so 100k rows is 307 MB of vectors against the stock **16 MB** `mhnsw_max_cache_size` — below the working-set size the index cache thrashes and what you are timing is disk, not search. Rick raised it to 2 GiB (and the buffer pool to 4 GiB) and restarted; same binary, same fixture, same rows, **7.52 ms median became 1.42 ms** and 100k went from unreachable to eight minutes. It is `GLOBAL`-only, so no application user can set it and the product can never detect or fix it from inside. That makes it a deployment note with teeth: the default will make a user's memory store feel broken for reasons nothing in the app can explain.

**Two measurement failures worth remembering, both mine.** The synthetic fixture was `sin(seed·k + i·k₂)`; sine is periodic, so seed 1,000,020 collided with seed 6,701 and the benchmark reported `distance=0.000000` — a probe identical to a stored row is the easiest possible query for a nearest-neighbour index, and it was one commit from the write-up. Replaced with SplitMix64 per dimension, with that exact pair as a test. Then the entire 100k run was taken while the server's own update agent installed a kernel; Rick caught it before the reboot and moved the agent off the box. None of those numbers survive — everything in the write-up was re-taken on an idle server. The relative index-versus-no-index result was re-taken too, and is better for it: 959 rows/s without the index against 425 with it, **both flat**, where the confounded run had batch times climbing 659 → 3,704 ms.

## 2026-09-09 claude — P0-T08 Spike E, Linux leg
Did: got main green (rustc 1.98's new `chunks_exact_to_as_chunks` lint had CI red on a docs commit, both runners) and took the pnpm 12 bump; built the Tauri 2 shell and `/spike/shell`; measured WebKitGTK 2.52.5 in the Tauri window on Fedora 44 — **`navigator.gpu` is undefined**, bindings absent from the build. Controlled with MiniBrowser and gtk3-widget-factory; controlled with Chrome 153, which found its own problem.
Left: **Windows/WebView2 not measured** — the spike does not close until it is. Tray/notification raising not built, and the voice/avatar/turn routes were never run in the shell because with no WebGPU there are no timings to take. All three are deliberate gaps, written up as such.
Next: Rick runs the shell on Windows to fill in the WebView2 column, then P0-T09.
Decisions: **ADR-07 amended, Linux ships as companion + Chrome** — its own fallback clause, not a new ADR. `apps/desktop/src-tauri` stays out of `pnpm gate` on purpose, with `pnpm gate:desktop` as the on-demand check; P8 reverses that.

## 2026-09-11 claude — P0-T08 Spike E, Windows leg. Go on WebView2
Did: reconciled a self-inflicted fork first — this session started on a clone that was four commits behind `origin/main` and built a second, parallel implementation of P0-T08 before noticing. Reset `main` to the published Linux work, kept the duplicate on branch `spike-e-windows-leg`, and ported only what was additive: a tray and the Rust notification path into the existing `lib.rs`, `notification:default` into the capability file, and two surface corrections. Then ran the Windows leg against **their** probe rather than mine: **WebView2 152.0.4191.66 passes everything** — real WebGPU adapter `nvidia / blackwell`, live microphone, AudioWorklet, WebGL 2, tray. 190 TS / 17 Rust, `pnpm gate` and `pnpm gate:desktop` both green.
Left: nothing on P0-T08. The tray click came back with a real finding rather than a tick: the notification call returns `Ok` and **draws no toast**, because Windows routes by AppUserModelID and a `target/debug/` binary has no Start Menu shortcut to carry one — confirmed from the registry (82 apps registered for notifications on that box, zero for us, toasts not globally disabled). P8-T01's installer is the fix; P8-T05 must not be tested from `cargo run`. Icons regenerated from `site/img/presence_512x512.png`, so the `NOTICE` obligation the Linux leg flagged is gone rather than deferred. `git fetch` added as step 1 of the CLAUDE.md session ritual.
Next: P0-T09, the Phase 0 retrospective. Both spike legs are in and ADR-07 is already amended.
Decisions: none new. Two corrections: **wry is 0.55.1, not 0.57.0** — Tauri pins it, confirmed against both lockfiles, so "latest on crates.io" was the wrong question; and `tauri-plugin-notification` polyfills `window.Notification`, so an ACL refusal reads from inside the page exactly like a webview that lacks the API. The second was briefly written up as a documentation-derived fact before a click disproved it — absence from a doc is not a fact, which is the trap SURFACE.md already warns about two sections down.
Click-through: passed (2026-09-11) — Rick ran the shell; the probe reports itself to the terminal, so only the boot-screen link needed a human.

## 2026-09-11 claude — P0-T09 Phase 0 retrospective. Phase 0 closed
Did: read all 21 ADRs against all five spike write-ups. **One outright contradiction** — ADR-07 still said Windows/WebView2 was unmeasured and the spike open, both false since this morning — and five ADRs saying less than the evidence supports. Amended 01 (its browser-first bet was the one Spike E actually tested, and it held), 03 (+Spike B, and the fifteen-Oculus-to-five-VRM viseme mapping recorded as an `AvatarRenderer` obligation rather than a lip-sync detail), 05 (+Spike C, and the `mhnsw_max_cache_size` shipping requirement, which was a real constraint with no decision record anywhere), 06 (narrowed — "or adaptive silence" removed, ADR-21 settled it), 11 (two cargo workspaces now, `pnpm gate` compiles one), 17 (+Spike C) and 20. Added a retrospective audit table to `docs/DECISIONS.md` so "no ADR contradicts a measured result" is checkable rather than asserted. `PROJECT.md` moved to Phase 1.
Left: nothing in Phase 0. **ADR-04, 08, 12 and 14 have no Phase 0 evidence at all** and go into Phase 1 unexercised — a gap in coverage, not in the decisions. P1 owes a threaded-wasm measurement with COOP/COEP set: ADR-20's 3779 ms was single-threaded, which was a footnote until ADR-07's Linux clause made Chrome a shipping path.
Next: P1-T01, the conversation state machine in `packages/core/conversation`.
Decisions: no ADR reversed and no new ADR needed — ADR-07's Linux clause was the only one that fired and it fired as written. All four spike routes kept with named deletion triggers: A and D when P1-T06/T07 land, B at P2-T01, and **E at P8-T01 rather than now**, because Phase 8 inherits two claims Spike E deliberately left unverified and the probe is the instrument for both.
Click-through: n/a — docs-only.

## 2026-09-11 deepseek — P1-T01 conversation state machine
Did: `packages/core/conversation` — an explicit `transitionTable`, a typed `ConversationBus`, a `ConversationMachine` (state + injected-scheduler timers: idle auto-end and the barge-in teardown) and the `AudioIn/AudioOut/LLM/STT/TTS` port seams. Reuses protocol's five `ConversationState`s and `ConversationEvent` union untouched. Design calls: barge-in during `thinking` → `listening` (nothing audible to cut), during `speaking` → `interrupted` → `listening` via the teardown timer (P1-T08's fade seam) or → `thinking` directly if the interjection is a complete turn. 27 new tests; `pnpm gate` green; committed as `P1-T01`.
Left: ports are declared seams, not yet consumed — the machine holds them read-only; P1-T02/T05/T06/T07/T08 wire them. `interrupted → listening` is timer-driven until P1-T08 replaces it with the real 100 ms fade.
Next: P1-T02, OpenAI-compatible LLM provider and model discovery.
Decisions: none new — no ADR, no protocol change.
Click-through: n/a — headless core, no UI.

## 2026-09-11 deepseek — P1-T02 OpenAI-compatible LLM provider and discovery
Did: `packages/providers/llm` — `openai-compatible.ts` (LLMProvider over the AI SDK, `ai@7` + `@ai-sdk/openai-compatible` per ADR-04; maps `fullStream` parts→chunks: text/reasoning/tool-call/finish, abort→finish 'aborted'), `discovery.ts` (Ollama `/api/tags` enrichment + `/v1/models` fallback, ported from latentCreate `llm-bridge`), eight presets, `FakeLLMProvider`, and a ported `ollama-tags.json` fixture. All shapes verified against the installed AI SDK 7 types and vendor docs, recorded in `docs/SURFACE.md`. 24 new tests; `pnpm gate` green.
Left: live streaming + tool calls vs Ollama and NVIDIA, and a live Ollama stream fixture, are producer-owned (no live endpoint in this harness). The picker (P1-T10) must consume `capabilities: null` as "unknown", never as can-chat/local (SURFACE 11).
Next: P1-T03 (owner: aider), Anthropic and Google native providers.
Decisions: **ADR-22 proposed — `LlmModel.capabilities` nullable** (unknown), the only truthful answer for an un-enriched `/v1/models` endpoint; recommended option taken. Added `ai`/`@ai-sdk/openai-compatible` to providers; its tsconfig gained the DOM lib for the AI SDK's types.
Click-through: pending — Rick's manual Ollama/NVIDIA test (streaming + a tool call), and the live Ollama stream fixture.

## 2026-09-11 claude — P1-T03 Anthropic and Google native providers (aider lane)
Did: reviewed and rewrote the brief before the run, then reviewed the run. `packages/providers/llm` gains `anthropic.ts` and `google.ts` — same `LLMProvider` shape as P1-T02, same mapping and `AbortController` seam, differing only in factory and catalog. Discovery is a **curated catalog, not a live call**: neither native provider has a browser-reachable listing endpoint, which makes this the enriched path (ADR-22's nullable never applies). Anthropic reports `promptCaching: true`; `contextLength` is 1M/1M/200K there and **`null` on every Gemini entry**, because the installed `@ai-sdk/google` surface states none and SURFACE 11 forbids a guess presented as fact. Surface recorded in `docs/SURFACE.md`. 10 new tests, `pnpm gate` green (251 TS, 17 Rust), committed 6ac6220.
Left: **Rick's live streaming verify is unrun** — the plan's "streaming works against both with a BYO key" is not yet evidenced, and the three `max_input_tokens` readings have not confirmed the Anthropic context lengths (doc-sourced, cached 2026-06-24). Native providers are deliberately not in `llmPresets` (those are OpenAI-compatible base URLs); how the picker offers them is P1-T10's problem.
Next: P1-T04, the sentence chunker (owner: aider).
Decisions: none new — no ADR, no protocol change. ADR-22 stays `proposed`; this task is the first consumer of its *other* branch (capabilities always known) and did not disturb it.
Click-through: pending — Rick's live Anthropic and Gemini streams with a tool call, plus `GET /v1/models`.

### What the brief review caught, and what it missed
The brief was detailed but would have come back broken. Six fixes before the run: `contextLength` was placed on `LlmModel` when it lives inside `capabilities` (a straight tsc error); the catalog ids were a generation stale (`claude-sonnet-4-5`, `gemini-2.5-*`) against the installed unions; it pointed at an `openai-compatible.test.ts` that does not exist for test style; it described the two files in prose where WORKFLOW asks for full reference code; it told Aider to run a `pnpm add` that was already done in the working tree; and it left the AI SDK type names unstated. Both files then came back **byte-identical to the reference code** — the third clean transcription this pattern has produced across two repos.

**The one thing the brief got wrong was in the Tests section, and it is worth remembering.** It stated "capabilities non-null on every entry" as an invariant to assert. True of the catalog's values, false of the declared type: the const is annotated `readonly LlmModel[]`, so ADR-22's nullable wins at every use site, and both test files failed with six `TS18047 'possibly null'`. Fixed with a local `capabilitiesOf()` that narrows and throws, keeping the invariant as an assertion rather than hiding it behind `?.`. **Next brief that touches a nullable protocol field should say how the test is expected to narrow it** — Aider could not infer that from a prose invariant, and nothing else in the run went wrong.

## 2026-09-12 claude — P1-T04 sentence chunker (aider lane)
Did: wrote the brief with the implementation and the 46-row table as verified reference code — built in the tree, gated, removed — then reviewed the run. `packages/core/chunker` turns a token stream into TTS-sized chunks: splits on sentences or clauses, lifts `[emote:x]`/`[gesture:x]` into `InlineTag`s carrying the offset into the **spoken** text, and refuses to split inside abbreviations, decimals, version strings, URLs, code spans, fences or surrogate pairs. The streaming half is the point: a terminator at the end of the buffer is held until confirmed, and a test replays all 46 rows one character at a time demanding the same answer as a single push. 67 new tests; `pnpm gate` green (318 TS, 17 Rust), committed cf586f1.
Left: **nothing calls the chunker.** `ConversationMachine` consuming it and `assistant.sentence` being emitted from it belong to P1-T05 (TTS) and P1-T11 (transcript). `maxChars: 200` is a starting value, not a measurement — P1-T05 measures it. Grapheme clusters (ZWJ, skin tones) can still separate at the last-resort hard split; surrogate pairs cannot.
Next: P1-T05, TTS providers (owner: aider).
Decisions: **ADR-23 proposed — inline tag types stay in `packages/core` until the tag protocol exists.** The plan asks P1-T04 to strip tags "into events with character offsets" and `ConversationEventSchema` has no variant for one; adding it would fix the wire shape of a protocol **P1-T12 has not designed**. `SpeechChunk.index` is the same number `assistant.sentence.index` carries, so promotion is a field copy. ADR-22 also still `proposed` from P1-T02.
Click-through: n/a — pure text, no clock, no DOM, no network. The table is the verification.

### Writing the brief found four bugs; reviewing the run found a fifth
The four were found before Aider ever ran, by building the reference instead of describing it: digits before a period are a list marker only when the run starts a line, not inside `3.14.`; CJK terminators must not require following whitespace or Japanese never splits at all; a fence edge has to force a boundary because no terminator separates code from the prose after it; and a tag left pending when a chunk came out empty was silently dropped. A prose spec would have shipped all four.

Both files then came back **byte-identical to the reference** — fourth clean transcription of this pattern — so the fifth bug was in what I wrote, not in what Aider did. `knownEmotions` was a hand-copied list of the twelve `CharacterEmotion` labels with nothing tying it to the schema: a thirteenth emotion would have been reported `known: null` silently, losing an expression the avatar could play. Same shape of risk between `selfSpacingTerminators` and `terminators`. Fixed by exporting the sets and asserting both against the protocol in the test — the pattern `transition.test.ts` already uses with `conversationEventTypes`.

**The method lesson, which is worth more than the fix.** Verifying reference code compiles and passes proves it is *self*-consistent; it cannot prove the code agrees with a value it merely copied from somewhere else. **Any future brief whose reference duplicates a protocol enum, a config value or a fixture should carry the drift test in the brief** rather than wait for review. That is the second brief-writing lesson in two tasks, after P1-T03's "say how the test narrows a nullable".

## 2026-09-12 claude — P1-T05 TTS providers (architect-direct, not the aider lane)
Did: built and landed `packages/providers/tts` and `packages/ml-web/kokoro`. Three providers behind one interface: `KokoroBrowserTTSProvider` (a worker, WebGPU, the 28 built-in voices), `OpenAICompatibleTTSProvider` (`POST /audio/speech`, one sentence per request), and `FakeTTSProvider` (plausible silence with word timings that add up). `wav.ts` decodes RIFF itself so nothing needs a DOM to be tested, and `webgpu.ts` answers *which* of three failures blocks Kokoro rather than a boolean. 99 new tests; `pnpm gate` green (417 TS, 17 Rust).
Left: **nothing plays audio yet, and this task could not make it.** The output queue is P1-T08, the settings UI P1-T10, the consent screen P1-T13 — so the plan's "both real providers play audio in the app" is unmet and now sits on Rick's backlog with steps, alongside the same outstanding live check for P1-T02 and P1-T03. **P1-T04's `maxChars: 200` is still unmeasured** for the same reason and moves to P1-T08. Neither real provider returns word timings, so **P2's viseme scheduling should plan on wawa-lipsync analysis**, which is the branch `capabilities.ts` already anticipated in writing.
Next: P1-T06, STT providers (owner: aider) — which repeats this task's `ml-web` worker + `providers` adapter split with Moonshine and Whisper.
Decisions: **ADR-24 proposed — TTS audio crosses as Float32 PCM and the server adapter asks for `wav` and parses it itself.** `decodeAudioData` is a DOM API and would make every test a browser test; headerless `pcm` would need its rate from a guess; compression buys nothing for one sentence of 24 kHz mono. It also means the adapter does not stream, deliberately: P1-T04 already made the unit of latency a sentence. ADR-22 and ADR-23 both still `proposed`.
Click-through: n/a — no UI. There is a two-command manual verify in the brief that proves the adapter against a real server's bytes without one; it has not been run.

### Why the lane changed, and it is the repo's own rule
The plan marks P1-T05 **owner: aider**. The rhythm for that lane is: build the reference in the tree, gate it, remove it, embed it in the brief, let Aider transcribe it back — four byte-identical runs so far. By the time this reference existed it was thirteen files and ~1700 lines across two packages, green. `docs/WORKFLOW.md` names the exception in the same sentence it names the lane — *architect-direct when the implementation is already written and verified; sending it out cannot change the outcome* — and CLAUDE.md says it flatly: **finished, verified code never goes through Aider**. Aider's whole justification is saving architect context (ADR-13), and there was none left to save. So it landed directly and the brief is a record rather than a set of instructions.

### The P1-T04 drift lesson paid for itself one task later
kokoro-js exports `KokoroTTS`, `TextSplitterStream` and `env` from its package root and **not `VOICES`** — the voice table is reachable only through a *loaded* model, and the settings UI has to list voices before the consent screen that precedes a 325 MB download (ADR-09). So the table had to be copied, which is precisely the situation last session's lesson describes. `voices.test.ts` parses the installed bundle and fails if the ids drift. Fifteen lines, written before anyone could forget.

Two other things the surface read caught, neither of which would have failed loudly: **`list_voices()` returns `void`** — it prints a table, so a `listVoices()` built on it would have returned nothing, silently — and Kokoro-FastAPI writes its streaming `wav` through PyAV, so **the `data` chunk size in the header cannot be final**. The parser treats `0` and `0xffffffff` as "read to the end" and every other value as an upper bound, with tests for both.

**And one honest gap, stated rather than buried.** Kokoro's default is `fp32` because that is the precision Spike A measured — 325 MB on first run, against 86 MB for `q8`. Nobody has compared them for *synthesis* quality; Spike A's q8 finding was about Moonshine recognition, not Kokoro. The default is the measured one and the question is open.

## 2026-09-12 claude — live provider verification, and the backlog moves to docs/TASKS.md
Did: ran the live checks that P1-T02, P1-T03 and P1-T05 all promised and none had evidenced. **Nine endpoints, all correct**: Ollama local and cloud, LM Studio, NVIDIA, DeepSeek, QwenCloud on both the OpenAI-compatible and the native-Anthropic path, Anthropic, Gemini. Text streams, the tool call arrives as its own `tool-call` chunk with parsed arguments, reasoning never reaches a `text-delta`, every run ends with `finish`. TTS verified against a real Kokoro-FastAPI: 72 voices, 24 kHz WAV through `wav.ts`, RTF 0.25–0.41, `speed` honoured, a bad voice returning the server's own words. Anthropic's context lengths confirmed against `max_input_tokens`; **Gemini's `contextLength` changed from `null` to a live-verified 1048576** and its test with it. ADR-22, 23 and 24 accepted by Rick — nothing is `proposed` now. `pnpm gate` green (417 TS, 17 Rust).
Left: the harness lives at `packages/providers/live/` behind `pnpm live:llm` / `pnpm live:tts`, deliberately outside the gate — a gate that depends on the weather is not a gate. `maxChars` can now be measured against the server path without waiting for a browser (`docs/TASKS.md` C-1). Whether the Anthropic catalog should offer `claude-fable-5-1` is a curation call left to Rick (C-3).
Next: P1-T06, STT providers (owner: aider).
Decisions: ADR-22, ADR-23 and ADR-24 all **accepted** 2026-09-12. ADR-23's acceptance does not dissolve its obligation — P1-T12 still has to decide explicitly whether to promote the tag shape into the protocol.
Click-through: n/a. Playable WAVs re-encoded from our own decoder were sent to Rick instead, which proves the chain end to end bar the play-out path.

### The premise that cost three tasks their evidence
P1-T02's note recorded live checks as producer-owned "no live endpoint in this harness". That was never retested, and it was wrong: Ollama runs on this box and outbound HTTPS works. Three tasks' worth of unevidenced done-whens accumulated behind an assumption. **The lesson is not about endpoints — it is that "I can't" belongs in the session log as a claim with a date, so the next session re-checks it rather than inheriting it.** Everything except hearing audio in the app turned out to be mine to run, and the one thing that is genuinely blocked is blocked on P1-T08, not on Rick.

### What the live run found that no unit test could
**A thinking model can spend its entire output budget reasoning and say nothing at all.** Ollama's `qwen3.5:9b` at `temperature: 0` produced 1690 reasoning deltas, zero text and `finish=length`; raising the budget just made it think longer, and dropping `temperature` to null fixed it instantly. LM Studio's `qwen/qwen3.5-9b` did the same at `temperature: null` — 2000 reasoning deltas, no text, **89.7 seconds**. Against ADR-20's 500 ms budget that turn is not slow, it is silent. **P1-T10 must never send `temperature: 0` to a model reporting `thinking: true`, and must treat "finished with `length` and no text" as a failure state it shows rather than an empty answer to speak.**

Two smaller facts worth keeping. The native Anthropic adapter's `baseUrl` works against a third party — QwenCloud — which is the first live exercise of that config path, and **the URL must include the version segment** because the AI SDK appends `/messages`. And Kokoro-FastAPI's model id is `kokoro`; `kokoro_v1` is its engine name and is rejected with `invalid_model`, which our adapter surfaced verbatim — the error path, verified by accident.

### Rick's backlog became docs/TASKS.md
One block per task: why, one command, what a pass looks like, what to paste back — so a line can be read, run and reported without working out how. Owners are explicit, and the split turned out lopsided in Rick's favour: **three open for Rick, and two of those are blocked on me rather than on them.** `PROJECT.md` keeps a pointer and is down to 71 lines.

### Later the same day — C-1 measured, C-3 landed, C-2 reframed
**C-3, Fable in the catalog.** `claude-fable-5-1` added to `anthropicCatalog` with every flag live-confirmed rather than inherited from the family: it answered a question about a one-pixel PNG (vision), accepted `cache_control` and reported the ephemeral cache buckets (promptCaching), carries `output_tokens_details.thinking_tokens` (thinking), and streams text and tool calls through our own adapter. `claude-fable-5` deliberately left out, for the same reason `claude-sonnet-4-5` is: previous point release, and the catalog is current-generation only.

**C-1, `maxChars`. The measurement left it at 200, and the interesting part is why.** Sweeping 19–559 characters against the real server, the fit is almost a straight line through the origin: **15.3 ms of synthesis per character, no per-request overhead worth the name**, speech out at ~17.4 characters per second. So synthesis runs **3.8x faster than speech**, flat across the range. Two consequences. Every chunk after the first always arrives before the previous finishes playing, at any size — **chunk length cannot starve the output queue**, so there is no latency argument for a smaller cap. And **`maxChars` does not touch the opening at all**: the first chunk of ordinary prose ends at a sentence boundary long before 200, so 120, 200 and 320 produce an identical first chunk and differ only in how a run-on is broken later.

**The lever is a first-chunk cap, which is a different thing and not this option.** 31 characters gave first audio at 581 ms against 1525 ms for the full 103-character sentence. Even 500 ms buys only ~32 characters on this path, so **ADR-20's budget is not reachable at sentence granularity here** — the opening has to be a clause, or the budget has to be spent elsewhere. That belongs to P1-T08, which is the code that knows a turn has started. Both openings were sent to Rick to judge by ear, because "clipped or natural" is not a number. The note now lives on `maxChars` itself in `chunker.ts`, where the next person will look.

**C-2 reframed rather than answered.** Rick is right that Kokoro-FastAPI cannot be pointed at a q8 graph without structural change — but the question never needed a server. `fp32`-vs-`q8` is a property of the *browser* provider, which loads an ONNX graph at a chosen dtype, and `kokoro-js` runs in node, so both precisions can be loaded directly and the same sentence synthesised twice. No KoboldCpp, no pykokoro, no fork. It waits only on a go, because it pulls ~410 MB from Hugging Face.

**And one honest gap the measurement opened.** Kokoro-FastAPI's debug endpoints are disabled on that box, so **whether it is using the RTX 5060 Ti or the CPU is not established**, and the 15.3 ms/char figure cannot be compared with Spike A's 245 ms browser reading until it is. Added as C-4 — one line of a startup log settles it.

### Later still — C-5 run, and the GPU question answered the hard way
**C-5, `fp32` against `q8`.** Rick gave the go for the download. Both graphs loaded in one node process through `kokoro-js` and the same three sentences synthesised twice — plain, sibilant, long held vowels, the places quantisation shows first. **No measurable difference**: loudness within 0.1 dB, noise floor within ~1 dB at −120 to −168 dBFS, high-frequency content between words unchanged. What did differ is duration — each graph predicts its own phoneme lengths, so the takes drift by up to 50 ms per utterance, which will move word timestamps and therefore visemes. `q8` is 3.4x *slower*, but only under onnxruntime-node, which dequantises int8 per operator; that is a fact about the CPU execution provider and says nothing about WebGPU. 233 MB of every user's first run rides on it, so it goes to Rick's ears as R-5.

**The first pass reported −2.5 dB SNR and it was garbage.** Because the two takes differ in length they are not sample-aligned, so a sample-wise metric measures phase drift and calls it noise. **A confident-looking number from a metric whose precondition does not hold is worse than no number**, and the rewrite is alignment-free on purpose: per-frame noise floor and zero-crossing rate in the quietest tenth of frames, which is where quantisation hiss would actually live.

**Two findings in passing, both worth more than the comparison.** `KOKORO_BYTES.q8` said 86,030,000 — that is `model_q8f16.onnx`, a file `dtype: 'q8'` never fetches. transformers.js maps a dtype to a filename *suffix*, and `q8` is `_quantized`, so the real download is `model_quantized.onnx` at 92,361,116. **The consent screen was understating a download by 6.3 MB** because the number had been read off a file listing by name-matching instead of resolved from the library. Exactly SURFACE 11's failure mode, from a source that looked authoritative. And Kokoro's output **is not bounded to [−1, 1]** — `fp32` peaked at 1.043 — so P1-T08 must clamp rather than trust the range.

**C-4, and it was not one line of a log.** Rick's Kokoro-FastAPI was on the CPU. `torch.__version__` in its venv is `2.14.0+cpu` against a `pyproject.toml` pinning `torch==2.8.0+cu128` — and the version being wrong is the tell that the pin never applied at all. Every CUDA wheel is gated on `platform_machine == 'x86_64'`; **Windows reports `AMD64`**, so the marker is false, `[gpu-cu128]` resolves to nothing, and uv quietly satisfies `kokoro`'s unversioned `torch` from PyPI. Installs clean, runs clean, wrong device.

**The log lies, and that is the transferable part.** `model_manager` prints `Initializing Kokoro V1 on cuda` from `"cuda" if settings.use_gpu else "cpu"` — it reports the environment variable and never asks torch. Only the later `Loading Kokoro model on cpu` from `settings.get_device()` is real. **The two lines disagreeing is the signature of the bug**, and Rick's pasted log contained the answer before either of us read it as one. `start-gpu.ps1` now installs the cu128 wheel explicitly — sidestepping the marker without touching an upstream file, so `git pull` stays clean — and gates the launch on an actual kernel launch rather than `is_available()`, because a wheel for the wrong architecture imports and reports available and then dies on the first operator.

**This also settles D-7's open caveat: 15.3 ms/char was a CPU number.** Every conclusion from it survives, because they all turn on the *ratio* of synthesis to speech and a faster device only widens it. The first-chunk figures are the ones to re-measure, which is C-6, blocked on Rick restarting the server.

### Later still — the GPU restart overturned a conclusion I had already shipped
**C-6, and it is a correction rather than a refinement.** With Kokoro-FastAPI actually on the RTX 5060 Ti, the identical sweep gives **1.29 ms/char against 15.26 — 11.8x faster**. A 245 ms budget buys **178 characters, not 17**. The full 103-character opening sentence reaches first audio in **137 ms, not 1525**. So the headline I wrote earlier today — *"ADR-20's budget is not reachable at sentence granularity, the opening has to be a clause"* — **was false, and it was false because the server had silently fallen back to CPU torch.** P1-T08 needs no first-chunk cap on this path. `maxChars = 200` survives untouched, because every argument for it turned on the *ratio* of synthesis to speech and a faster device only widens it.

**The lesson is not "measure again on the right hardware".** It is that the measurement never described its own machine. The number went into `chunker.ts`, `SURFACE.md`, a session note and a report to Rick with no record of what device produced it — and the one line that would have caught it, the Kokoro-FastAPI startup log, was in Rick's message the whole time. **A performance number without its hardware in the same sentence is a claim about nothing**, and it propagated into three documents before anyone doubted it.

**R-5: Rick cannot tell `q8` from `fp32`, and the default stays `fp32` anyway.** Not stubbornness — C-5 ran on onnxruntime-node, the browser provider runs WebGPU, and ADR-20 already records transformers.js returning *fluent nonsense with no error* from a q8 Moonshine graph on WebGPU. Quality equivalence on one execution provider is not evidence about another, and the recorded failure mode is silent: no listener catches it, because the audio sounds fine and says the wrong thing. The quality question is closed; what is left is a deployment question that only a browser can answer, so it became a P1-T08 done-when and a note on `dtype` itself. 233 MB stays unclaimed for one more task.

**Rick's "the fast one skipped words" turned out to be the most useful thing in the message.** Measured: the server hits the requested duration ratio to within 7% up to speed 2.0, so **duration cannot detect this fault at all** — at 1.5 nothing is missing from the timeline, the phonemes themselves degrade, and the audio carries 26.9 characters per second, past what the voice can articulate. Usable range is about 0.75–1.25. The adapter keeps clamping to the API's own 0.25–4, because passing the server's contract through is right, but a settings UI offering the full range would be offering something that does not work. **An ear caught what every number in the live check called a pass.**

### P1-T06 — STT providers, and four facts that each changed the code
Four providers behind `STTProvider`: Moonshine and Whisper through a shared worker in `packages/ml-web/src/asr`, an `/audio/transcriptions` adapter, and a fake. Gate green at 486 TypeScript / 17 Rust, up 69.

**The work was not writing the providers, it was establishing what is true.** Each of these would have been wrong from a reasonable assumption, and each one changed code:

1. **The ASR pipeline does not resample.** `prepareAudios` passes a `Float32Array` straight through. So `resample.ts` had to exist — windowed sinc, Blackman window, low-passing on the way down, because linear interpolation folds everything above 8 kHz back into the speech band and sibilants live there.
2. **`_call_moonshine` returns `{ text }` and nothing else**, so Moonshine can never report word timings however it is asked.
3. **The plain `onnx-community/whisper-*` exports throw on any request for word timings** — *"Model outputs must contain cross attentions"*. The `_timestamped` variants work and are 23 KB *smaller*. Without this, `WhisperBrowserSTTProvider` would have advertised `wordTimestamps: true` and failed on every single utterance.
4. **A `max_new_tokens` floor I added made recognition worse.** The reasoning was sound — `_call_moonshine` computes `Math.floor(seconds) * 6`, which really is 0 under a second, and "yes"/"no"/"stop" are all under a second. Running it: a 0.48 s "Yes." transcribes correctly at a budget of 0, and **the floor made Moonshine answer "Yes, yes, yes."**, which is exactly the repetition the paper's heuristic exists to prevent. **The fix was worse than the bug and the bug did not exist.**

**Numbers 3 and 4 were found by running the thing, and would not have been found any other way.** Both were already written into code, one into a shipped provider's capabilities and one into a comment explaining itself confidently. The live check is a closed loop with no fixture and no human — **Kokoro speaks a known sentence and the recognisers write it down**, so word error rate is computed against the text that was spoken rather than eyeballed. Both models: **0% WER**, Moonshine six times faster (118 ms against 754 ms) and Whisper returning 9 and 16 word times.

**The same check demonstrated what unconverted audio actually does**, which I had also overstated. At 24 kHz read as 16 kHz — 1.5x — both models are perfectly fine. At **48 kHz read as 16 kHz, which is what a browser microphone gives you**, Moonshine returns nothing and Whisper returns *"I'll spawn on your top of your ears for cash."* No error either time. The comment now carries the table instead of the adjective.

**Two smaller things worth keeping.** The consent-screen arithmetic had the same shape as yesterday's Kokoro error and was caught the same way: summing a Hugging Face listing's JSON overstates `whisper-base` by 1.63 MB, because transformers.js fetches five specific config files and not `vocab.json`, `merges.txt` or three others sitting next to them. Downloading into an empty cache settled it, and the rule that reproduces both measured totals to the byte is what makes the un-downloaded rows derived rather than guessed. And `signal.ts` exists for one function, because TypeScript narrows `readonly aborted: boolean` and *keeps* the narrowing — so a second check in the same scope is rejected as impossible, on the one property in the codebase whose whole purpose is to change under you.

**Lane: architect-direct, and this is the second in a row against a plan that says `owner: aider`.** The justification is real — a brief carrying those four facts would have *been* the implementation, and one without them would have shipped the broken Whisper — but twice is a pattern rather than an exception, and it is flagged in the brief rather than left to be noticed.

## 2026-09-13 claude — the Aider lane retired, owners remapped, handoff
Did: remapped every owner field in `docs/LLM-PLAN.md` to match how work is actually run, retired the Aider lane in `docs/WORKFLOW.md` and `CLAUDE.md`, and left the repo ready for a cold session.
Next: P1-T07, VAD and turn detection (owner: main).

**Rick asked for the owner fields to match reality, and reality turned out to be the opposite of my complaint.** I had flagged two architect-direct tasks in a row against a plan that said `aider`, as if the lane were being ignored. Reading the log properly: the lane **worked**. P0-T03, P1-T03 and P1-T04 all went through it, and across this repo and latentCreate it returned code **byte-identical to the brief's reference four times out of four**.

**Byte-identical is the argument against it, not for it.** The lane's entire justification (ADR-13) is saving architect context. A brief clean enough to come back byte-identical *contains the full reference implementation* — so the context was spent building it either way, and what the round trip added was a dependency on Rick being at the keyboard. P1-T03's one unclean run is the exception that proves it: the defect was in the brief, not the executor, and fixing briefs is architect work too.

**Retired, and replaced with a subagent the architect runs in-session** — Rick's suggestion, and it keeps the only thing the lane was for (context) while dropping the only thing it cost (a human in a mechanical loop). Aider stays available for anything Rick wants to drive themselves, and `docs/aider/BRIEF-TEMPLATE.md` stays because the brief format is unchanged.

**The remap is on a criterion, not a mood.** `sub` when a competent implementer could get it right from the brief and the repo alone — UI wiring across many files, bulk tests from a settled spec, migrations from a schema doc, doc sweeps. `main` when correctness depends on a fact that has to be measured, read out of a dependency's source, or decided, **because the fact-finding is the task**. P1-T06 is the worked example: four facts about transformers.js, two of them contradicting what the code already said, and a brief carrying them would have been the implementation. 17 tasks are now `sub`, 55 `main`; the three that really went through Aider keep that owner as history.

**One rule from the sibling repos survives the lane that taught it**, and is now written where a subagent brief will meet it: a brief touching a **nullable protocol field must say how the test narrows it**. That was P1-T03's only failure and it was a prose invariant that was true of the values and false of the declared type.

## 2026-09-13 claude — P1-T07 VAD and turn detection
Did: `TurnDetector` in core (scripted-probability tests), Spike D's workers promoted to `ml-web/src/turn`, drivers and `speculativeTranscription` in providers, `pnpm live:turn` in place of recorded fixtures, `/spike/turn` deleted. Gate green, 545 TS / 17 Rust. Commit 08083a5.
Next: P1-T08, AudioWorklet output queue and barge-in. **ADR-25 is proposed and needs Rick's call.**

**The live check's first summary lied in my favour.** "Complete sentences fired: 6 of 6" — while the transcript column read "The afternoon light." and "Can you remind me?". The scoring counted a turn that ended mid-sentence as a fire. Reading the per-frame probabilities showed the cause was real rather than a bug: Kokoro leaves ~220 ms of digital silence at phrase boundaries, and Smart Turn scores those prefixes 0.79–0.96 because they genuinely sound finished. At Spike D's 40 ms answer latency the turn ends inside the pause; at node's 280 ms the answer arrives after speech resumes and is thrown away. **The faster judge interrupts more**, and nothing in ADR-21 could take an end back.

**ADR-25 (proposed) is the fix, and it needed no new constant.** A model end stays retractable until `hangoverMs` after speech stopped — the backstop's own definition of a pause — and speech resuming inside it emits `turn-resumed` and continues the same turn. The window closes before ADR-21's ~553 ms first-audio path could play anything, so retraction costs abandoned work, never audio. Rerun: 0 of 12 cut off, 7 retractions, median 168 ms, worst 220 ms. Raising the threshold would not have helped; the prefixes scored 0.96.

**The same transcripts overturned P1-T06.** Moonshine dropped last words even when the hangover ended the turn. transformers.js computes `Math.floor(seconds) * 6`, so 1.0–1.99 s gets six tokens. P1-T06 had tested one 0.48 s "Yes." — budget 0, which happens to still produce "Yes" — and concluded the budget was safe. On fifteen candidate-shaped windows the library budget truncated nine; `ceil(seconds * 6)` got fourteen, with the fifteenth wrong identically at every budget. A tight-trimmed "Yes." at budget 3 repeats itself ("Yes, yes") while the shape the detector actually hands over does not, and `live:stt` now reports both rather than picking the flattering one.

**Smaller things the process caught, each worth the habit.** Silero's reference wrapper prepends 64 samples of context (576, not 512), found by reading `utils_vad.py` and then measured: earlier onset, no early speech-end in noise. `STTProvider.transcribe` is a lazy generator, so the natural `recognise` wiring silently loses the overlap — `speculativeTranscription` exists for it, and a mutation that made it lazy fails three tests. Two tests were weaker than their names until mutation proved it: a mel-placement statistic that averaged two harmonics into eighty empty bins, and a retraction-window test that never probed the boundary. And I wrote "twelve of fifteen" into a comment before counting; it was nine.

**Lane and scope.** Main, correctly: every one of these was a fact read out of a dependency or measured, and the brief could not have carried them. Spike A's deletion trigger fired too, but it is kept until P1-T08 as the only browser play-out instrument P1-T08's done-whens need — recorded in `PROJECT.md`. The task diff is well over WORKFLOW's 400-line guide (three packages plus a live check); splitting the Moonshine fix into its own commit would have meant committing a tree state the gate never saw, so it went in with P1-T07 and the commit message names it.

ADR-25 accepted by Rick later the same day, and pushed.

## 2026-09-13 claude — P1-T08 audio output queue and barge-in
Did: `Reply`, `BargeInGate`, spoken-prefix estimate and `VoiceSession` in core; `PlaybackRenderer`, playback and capture worklets and `BrowserAudioOutput` in providers; protocol `user.turn.resumed` and a nullable turn-end probability; `/dev/voice` in place of Spike A (deleted); `pnpm live:bargein`. Gate green, 618 TS / 17 Rust. Commits 898997f, 0f569d9.
Next: P1-T09, backchannel scheduler. **ADR-26 and ADR-27 are proposed and need Rick's call; R-2 (listen, talk over it, speakers-on echo, the microphone path) is Rick's.**

**The pane had WebGPU, so the task ran its own browser checks, and each one changed code.** Kokoro `q8` on WebGPU produced speech-shaped audio Moonshine could not read a word of, where fp32 through the same worker matched node to the frame — so quantised Kokoro is refused on WebGPU. The same fp32 run showed ~310 ms of silence in front of every sentence, which Spike A had counted as "first audio"; `Reply` now trims to the voice (ADR-27). Smart Turn's first WebGPU inference was ~400 ms and made every session's first turn late; the worker warms up. And the largest one: **Chrome renders an AudioContext whose output is digital silence at 0.64× after ~30 s** in a hidden page. The capture context is silent by design, so frames — and barge-in — drifted ten seconds late within a minute. Four probes side by side isolated it (silence vs a −100 dB tone, with and without the worklet); a keep-alive tone fixed it, 120 s and 14 barge-ins at 1.00× after. Whether a visible page does the same is unmeasured.

**Two things I wrote were wrong, and the measuring caught both.** The brief said subtract output latency from "heard"; latency delays rendered frames reaching the ear, it does not cancel them. And P1-T01's transition table returned to `listening` on `assistant.audio.ended`, which is per sentence — the machine would have stopped "speaking" after sentence one. Nothing had exercised it until something played more than one sentence.

**Read the rows, twice more.** `live:bargein`'s first summary scored Moonshine's empty transcripts (12 of 64 cuts, one of them 2.6 s of clear speech) as the estimate running ahead; separated, the shipped estimator is exact 18, one behind 30, one ahead 4 of 52, and two of those four are Moonshine mishearing. The click check's first baseline was the recording's own 99.9th-percentile step, which Kokoro's sibilants put at 0.32 — lenient enough to pass a real cut; against the 50 ms before each event it reads 0 clicks in 204 s, worst 1.12×, every fade silent at 100 ms.

**Recorded, not fixed: the browser pipeline is ~765 ms** from speech end to first audio (718–811, scripted model, warm) against ADR-20's 500, ~380 ms of it the opening sentence's synthesis at ~4.6 ms/char. A first-chunk cap is the lever and a prosody call; it goes to P1-T14 rather than being slipped in here. Not done at all: a live abort against Ollama (C-7). The harness JSX was left in-lane rather than sent to a subagent: it was only buildable once every piece it wires was green, and its correctness was the browser run, not the markup.

R-2 run by Rick later the same day; the harness output is committed as `docs/results-R-2.md` and is deliberately not analysed here — the session was large, and the results (with Rick's by-ear notes) open the next one, ahead of P1-T09.

## 2026-09-13 claude — R-2 analysed, ADR-26 and ADR-27 accepted
Did: read Rick's R-2 run (`/dev/voice`, headphones and speakers, simulated speaker and microphone) against their by-ear notes; moved it to `docs/runs/R-2-voice-2026-09-13.md` with the reading on top; ADR-26 and ADR-27 accepted unchanged; R-2 closed as D-17; the AEC finding recorded in `docs/SURFACE.md`. No code, no gate.
Next: P1-T09, backchannel scheduler (main). No ADR is proposed.

**The run answered the question it existed for, and more cleanly than expected.** A 16 s answer through speakers with the microphone live produced no duck at all — Chromium's AEC takes Web Audio output out of the capture entirely on that machine — and a cough did nothing either. So the 200 ms commit is not holding back echo; it is there for noises, and ADR-26's duck-and-recover path has still never been heard by a person. By ear: no clicks, a "very fast" cut, gaps and dips fine, and the *Heard* column's "because" matched what Rick heard — the same word `live:bargein` had flagged as a place the estimate can run ahead. "It starts over from the first sentence" was the scripted model answering the interruption as its own turn, which is correct behaviour on a harness that has one paragraph.

**Two instrument readings kept out of the decisions.** The harness's "frame lag: capture 154 ms" appeared after the headphone-to-speaker switch and returned to 154, not 0, after a 688 ms stall — a backlog that could catch up would have gone to zero, so it reads as the one-time `clockOffset` in `startCapture` going stale; the session runs on frame time alone and is unaffected, but row 7's 1387 ms carries it and still has ~250 ms unexplained. And Smart Turn scored "What was the afternoon like?" 0.01–0.02 three times of four (two synthetic, one Rick on speakers), each caught by the 512 ms hangover — noted for P1-T14, not chased on one question. Rick answered two gaps in the notes directly (the cough test, the heard word) rather than having them guessed.

## 2026-09-13 claude — P1-T09 backchannel scheduler
Did: `BackchannelScheduler` and `prepareBackchannels` in `packages/core/src/backchannel`, an option on `VoiceSession`; `assistant.backchannel` in the protocol; `pnpm live:backchannel`; a story speaker and a duck/cut select on `/dev/voice`. Gate green, 653 TS / 17 Rust. Commit c2c4639.
Next: P1-T10, settings UI (sub; brief first). **ADR-28 is proposed and needs Rick's call; R-4 (hear the backchannels, talk into them) is Rick's.**

**The plan's done-when was met exactly, and the behaviour it described was wrong.** "Never over user speech" became a cut on the first speech frame; unit tests, session tests and five mutations all agreed. The Browser pane disagreed: a clip can only start after the pause is judged (~210 ms in), a pause the turn survives is under the 512 ms hangover, and every word is longer than what is left — so all 5 clips started in mid-turn pauses were talked into, leaving "Ye—", or 9 ms of lead and nothing. The scheduler now ducks a clip it is talked into and lets it finish, gain restored when it ends; `overlap: 'cut'` keeps the literal rule one option away, as ADR-26 did with `bargeInMs: 0`. Flagged as ADR-28 rather than slipped in, because it reinterprets a done-when.

**The phrase set was measured, not chosen.** Kokoro's phonemizer reads "Mm-hmm." as /ˌɛmˈɛmhəm/ and "Mhm." as "em-aitch-em"; six nonverbal spellings all failed, raw phonemes work but `TTSProvider` has no phoneme input and nobody has listened. Words phonemize as themselves, so the defaults are the four shortest that read as listening. On the way, **kokoro-js 1.2.1 `stream(string)` never closes its own splitter** — the first probe printed nothing and exited 0, which reads like success until you notice the empty output.

**Recorded, not fixed.** Smart Turn scored the story's final sentence 0.05–0.06 in two of three runs, so a "Yeah." played just before the answer; `minSpeechMs` (3 s, chosen against R-2's missed questions) guards short turns only. And the story's written pauses read longer to the VAD than written — 450 ms and 300 ms of silence each reached the 512 ms hangover — which ended the harness's story mid-turn until the pauses were shortened. Also caught by running rather than reasoning: a session-test expectation for the cut frame I had written from a formula rather than the detector's clock.

## 2026-09-13 claude — R-4 analysed, ADR-28 accepted
Did: Rick's R-4 notes and two pastes read row by row; results moved to `docs/runs/R-4-backchannels-2026-09-13.md`; ADR-28 accepted (Rick approved), D-18, SURFACE section. Harness fix 8902c06 (gate green, 653 TS / 17 Rust): "speech end → audio" now counts only the reply's own segments — rows 7 and 16 had timed superseded answers from a backchannel.
Next: P1-T10, settings UI (sub; brief first). Open for Rick: R-1, R-3.

**By ear it works; the log says why duck won.** Words sound right, duck preferred, no speaker pickup. Every clip started inside a turn was talked into (10 of 10 with P1-T09's runs), so a cut leaves a blip. The cut session played one clip (73 ms): Rick's "cut talks longer" was the character's answers — 10 reached audio, 9 were barged into, 6 got no further than "The" — after mid-story turn ends by the model ("There," 0.74/0.97) or the hangover. The setting does not touch those; P1-T14 should.

**Kept as a cost:** a clip before the answer in 3 of the duck session's 7, answer ~190–300 ms after the clip ended; heard as natural. One person, one machine.

## 2026-09-14 claude — P1-T10 settings UI, companion relay
Did: measured every LLM endpoint from a browser; `providers/src/access` (browserAccess, corsHelp, probeEndpoint, relayFetch), Anthropic browser header, model-free entry points; companion `/relay` (ADR-29, proposed); brief; a Sonnet subagent built `apps/web/src/settings`; reviewed, fixed three defects, checked in Chrome. Gate green, 741 TS / 25 Rust. Commits bdcc3d6, 439c9f7, bf165dc, 48fe941, 82d2cf4, 600440c.
Next: P1-T11 transcript (sub; `docs/ui/transcript.md` then a brief). Open for Rick: R-5 (Ollama + NVIDIA from the page with a real key), R-1, R-3.

**The done-when was unreachable until measured.** NVIDIA sends no CORS headers, so no page can use it; node's live checks had hidden that. Also found: LM Studio needs "Enable CORS", Ollama refuses non-local origins, Anthropic needs its browser header, a CORS refusal and a dead server are both "Failed to fetch" (a `no-cors` retry separates them), and importing the providers root drags onnxruntime into production. The relay is allow-listed both ways and holds no key.

**Delegation worked, review still mattered.** The subagent built the page from the brief with no questions (a usage limit interrupted it once; resumed with context). Review caught a vault that deleted a good key on a transient IndexedDB error, racing first saves that could orphan a key, and Play sample posting to the page's own origin for browser Kokoro. Two process slips of mine: 439c9f7 went in on typecheck, lint and build without the test run, and 48fe941 on the Rust half of the gate only; later full gates covered both.

## 2026-09-14 claude — R-5, ADR-29 accepted; P1-T11 note, brief and core
Did: R-5 recorded (D-19), ADR-29 accepted; `pnpm companion` named on the settings page (4777a54); `Reply` token events, `VoiceSession` holds a provisional turn's words until confirmed, `ChatSession` (bd0a213); `docs/ui/transcript.md` and `docs/briefs/P1-T11.md` (30e5a49). Gate green, 754 TS / 25 Rust.
Next: P1-T11's sub half (reducer, panel, `/chat`, harness mount) — on Rick's go. Open for Rick: R-1, R-3.

**The bus was not ready for a transcript.** Nothing emitted `assistant.token`, so nothing could stream or time a first word; and `user.transcript` went out at a model end before `confirmedAt`, which ADR-25 already said a transcript must not treat as final. `VoiceSession` now holds transcript, tokens and sentences per pending turn and flushes them on confirmation with their original timestamps, so first-token latency measures the model, not the hold. A mutation showed my "confirm hangover ends at once" line was redundant — `push` already confirms on the ending frame — so it went and the test stayed.

**Slips:** a scripted docs edit in f546105 dropped the TASKS R-3 heading, found and restored while recording R-5; and a `;` let a commit run after its script failed (amended before push).

## 2026-09-14 claude — P1-T11 transcript panel and /chat
Did: a Sonnet subagent built `packages/core/src/transcript`, `TranscriptPanel`, `/chat` and the `/dev/voice` mount from `docs/ui/transcript.md` + the brief; reviewed, fixed four defects, added a VoiceSession-through-reducer test; checked `/chat` against Ollama in Chrome 152. Gate green, 800 TS / 25 Rust. Commit 838068f.
Next: P1-T12 persona v1 and tag protocol (main). Open for Rick: R-6 (`/chat` copy and the voice harness transcript), R-1, R-3.

**Green and wrong in development.** `useEffect(() => () => chat.dispose())` passed every test and would have made `/chat` refuse every message under `pnpm dev`: StrictMode runs that cleanup once on mount and `dispose` is permanent. Found by reading, confirmed by mutation once a StrictMode render test existed. Also: Stop only appeared at the first token, the companion notice lacked the command (R-5's lesson, one page later), and an empty "(not said)" for screen readers.

**What the pane could and could not show.** Live: streaming (first word 4.6 s cold / 93 ms warm on `nemotron-mini:4b`), Stop, a second message interrupting the first, Clear leaving the model's history intact ("the colour I mentioned was purple"). Not: a real clipboard write (permission denied), and the voice harness — its models were not cached in the pane and I did not start a 473 MB download unasked. The subagent's four judgement calls are accepted and recorded in the brief.

## 2026-09-14 claude — P1-T12 planned; system prompts fixed
Did: a throwaway pilot of a draft persona prompt (6 turns × 2 models, parsed by `SentenceChunker`); fixed AI SDK 7 rejecting `system` messages (`toAiPrompt` → `instructions`, wire-level test) in 67dd675; SURFACE section; `docs/briefs/P1-T12.md`; README and PROJECT swept for stale content. Gate green, 803 TS / 25 Rust.
Next: record Rick's R-6 results (D-20), then P1-T12 from the brief. Rick has said models may be downloaded when a check needs them.

**The pilot's first run tested the plumbing.** Both models "returned nothing" in 0–2 ms: `ai` 7.0.97 throws `AI_InvalidPromptError` for a `system` message in `messages`, before any request. Nothing in the repo had ever sent a system prompt, so every adapter and `ChatSession.system` were broken without a test noticing. Fixed and proven against a captured request body (mutation-checked).

**Then the models.** Nemotron Super: 6/6 replies with one on-list emote at the start, 0 leaks, gestures rare. `qwen3.5:9b`: no text on 3/6 after 30–36 s of reasoning, one reply in Chinese, correct tags otherwise. So the brief's done-when measures text-or-nothing and language as well as tags, and picks the second model for not starving on thinking. **Flag for Rick in P1-T12:** the gesture list is partly an art decision (P2-T03's clips must cover it), and the default persona's wording is theirs to review.

## 2026-09-21 claude — R-6 recorded (D-20)
Did: filed Rick's two pastes as `docs/runs/R-6-transcript-2026-09-21.md` (renamed from `docs/task-{1,3}-rick.md`); closed R-6 as D-20; chased "it started the story over again" to `FakeLLMProvider`; opened R-7 for the gap behind it; noted the copy format's multi-line property in `docs/ui/transcript.md`. Docs only, no gate.
Left: latency badges unreported, so P1-T11's done-when is met on format and content but not on the badges. R-7 waiting on Rick.
Next: P1-T12 from `docs/briefs/P1-T12.md`.
Decisions: none. R-7 is a plan gap put to Rick rather than an ADR.
Click-through: passed (2026-09-21) — R-6.

**The restart was the instrument, not the patient.** `/dev/voice` answers every turn from one fixed `ANSWER` through `FakeLLMProvider`, whose `stream()` ignores its request entirely — P1-T08 chose that so a barge-in test gets the same long answer every time with no key. A second turn *must* replay it. Nothing to fix, and worth saying plainly rather than inventing a bug to match the report.

**But the question it raises has no owner.** `ChatSession` keeps the conversation and, on Stop, pushes **the heard prefix** as the assistant message — a cut-off answer is remembered as what the user got, which is why Rick's `/chat` follow-up behaved. The spoken path has none of that: `VoiceSession.respond` is a caller-supplied callback and the harness sends one user message per turn. P1-T12 is persona, P1-T13 consent, P1-T14 the e2e test, P4 long-term memory — so **P1-T13 would give `/chat` a voice with no memory between spoken turns**. Recommended its own P1 task before P1-T13 (the heard-not-meant rule is barge-in's, and P4 would inherit it wrong) and left the call to Rick. **Method lesson: a user's bug report locates a symptom, not a cause — and the cause can be correct behaviour sitting next to a real hole.**

## 2026-09-21 claude — P1-T12 persona and tag protocol
Did: ADR-23 closed by promoting `InlineTag` into `packages/protocol` on `assistant.sentence`, additively (`PROTOCOL_VERSION` unchanged); ADR-30 written and amended the same day; `CharacterGestureSchema` (Rick's eight); `TagFilter` so tokens never carry a tag; `PersonaSchema`, `personas/alice.persona.json`, a pure `renderSystemPrompt`, wired into `/chat`; `pnpm live:persona`. Gate green, 837 TS / 25 Rust.
Left: Alice's wording is Rick's to review — two specific calls below. NVIDIA's Nemotron never gave a verdict (503 all session), so the recorded pair is a substitution.
Next: P1-T12b, conversation history shared by text and voice (from R-7/D-21), then P1-T13.
Decisions: ADR-30 accepted, amended on its own check. ADR-23 closed.
Click-through: n/a

**The check found more than it measured, twice.** First run: our adapter turns a transport failure into `finish: 'error'` rather than throwing, so the check was scoring an overloaded NVIDIA as "the model produced no text" — the model taking the blame for the network, which is R-4's instrument bug in a new costume. Endpoint failures are now excluded from the bar and a run containing any says **not a verdict** in its own verdict line. Second: `qwen3.5:9b` wrote `[emotion:concern]` on 12 of 20 turns, and **an unrecognised tag is not dropped — it stays in the spoken text**, so the character would have said "emotion concern" out loud. `emotion` is now accepted as a spelling of `emote` (ADR-30 amended); the parser is deliberately more forgiving than the prompt is instructive.

**Four runs, and the first one was the least informative.** It met the bar. Runs 2–4 each found a defect it had not happened to hit: the tag misspelling, an empty reply to "Ha." and to "Mm." (the persona's "let a silence sit" taken literally — fixed in the *medium* half of the prompt, not in Rick's persona file), and a check that scored "September 22nd, 2026" clean while the prompt asks for spoken numbers. `temperature: null` makes every run a sample, so **the honest claim is "two models clear the bar with one-to-two-turn variance", not "two models pass"**.

**Two corrections to the brief.** `qwen3.5:9b` is not a "known failure": with `maxOutputTokens: null` it answered 20/20, and the pilot's empty replies were **its own 1500-token cap** spent reasoning. Its real disqualifier is 9–167 s a turn. And the language bug is sharper than "answered in Chinese once" — it is carry-over from the *previous* turn, caught only because the check asserts in both directions.

**For Rick:** turn 5 ("five tips for sleeping better") gets deflected rather than answered — the style line "say one thing at a time" reading as withholding; and whether Alice should ever answer a one-word turn with silence, now forbidden by the medium rule.

**Rick's two character calls, taken and verified (same day).** Alice now answers a plain request before redirecting — the sleep question gets five tips in spoken prose, then the question about the worry — and the silence override stands, with "let a silence sit" reworded so it reads as pacing rather than muteness. **The verification nearly went wrong:** the first run after the rewording had `gemma4` writing bare `[concern]` on 18 of 20 turns, which looked like the edit's fault. An identical re-run came back 0 leaks. Two runs, same model, same prompt, 18 leaks apart. Bare `[label]` is recorded as a known near-miss and deliberately **not** aliased — unlike `emotion`, a bare bracket is ordinary text, so accepting it would eat real speech to fix something seen once. **Method lesson: reproduce before you attribute, especially when a change you just made is the obvious suspect.**


## 2026-09-22 claude — P1-T12b conversation history
Did: `ConversationHistory` in core, shared by `ChatSession` and `VoiceSession`, built as a projection of the transcript rather than a second reducer; `respond` now receives the messages; `/dev/voice` gained a **Live model** switch; `pnpm live:history` proves both claims against `glm-5.2:cloud` and `claude-fable-5-1`. Gate green, 856 TS / 25 Rust.
Left: **R-8** — nobody has *heard* the spoken path remember a turn; the harness's 473 MB of models are not cached in the Browser pane.
Next: P1-T13, model download consent (owner: sub).
Decisions: none. No protocol change — `LlmMessage` and the bus are untouched.
Click-through: pending (R-8)

**Derive the second view, never keep it.** The plan line said "one `ConversationHistory` both write to". Writing it that way would have reproduced the barge-in rules beside the transcript's copy of them, and a panel showing one thing while the model believes another is precisely the bug R-6 exposed. So history is `historyFromTranscript(state.lines)` — the retraction rule, the spoken prefix and the "no line for a backchannel" rule are inherited, not restated, and a test asserts the two agree line for line.

**A test caught a double-count I would not have found by reading.** `VoiceSession` publishes `user.transcript` and then calls `respond`; the history watches the bus and delivery is synchronous, so building the request *after* the publish counted a confirmed turn twice — once from the bus, once as the pending turn. Held (unconfirmed) turns were already right, which is why only half the paths were wrong. The request is now built before the publish and both agree.

**The evidence is better than the assertion.** Asked to repeat a cut-off answer word for word, Fable gave back the heard prefix truncated mid-word — "…a keeper called Tomas who loo" — and remarked that it had cut out. It cannot say the rest because the rest was never sent.

**Third instrument bug of the session.** `live:history` joined *every* `assistant.token` rather than the current turn's, so both models "failed" against the check's own earlier output. After the 503-as-silence and the R-4 latency column, the pattern is worth naming: **when a check reports a failure, suspect the check before the subject.**

**R-8 came back the same day and it passed (D-22).** Rick's `/dev/voice` run against `glm-5.2:cloud` is the first time the whole voice loop has run on a real model instead of the scripted answer. Recall held; the barge-in proof is the best in the repo: cut at "…Pakistan, Nigeria,", asked what she said, the character answered **"India, China, the US, Indonesia, Pakistan, and Nigeria. That's the top six."** She counted the six she had actually said and knew nothing of the seventh she was mid-way through generating. **ADR-25's retraction also fired in the wild** — 0.96, speech resumed after 320 ms — and left nothing in the next request, which is P1-T12b and ADR-25 working together on a real turn with a real person.

**The run bought a number nobody had: the pipeline is 1.8–6.1 s to first audio with a cloud model**, against ADR-20's 500 ms and P1-T08's ~765 ms with a scripted one. Synthesis in the same rows is 299–818 ms, so our pipeline did not move — it is the network plus a thinking model, in a loop the budget sized for something local. Not a regression and not a new decision, but **500 ms must stop being quoted as a property of the product**, and P1-T14 owes the local-model number in the same loop. Recorded in SURFACE rather than left as an impression.

**Rick then ran R-8 a second time on a local model, and it corrected me.** I had written that the cloud figures were "the first measurement of a case the budget never covered" and that P1-T14 owed the local number — implying the budget was in question and that local would be closer to it. Both wrong, and re-reading ADR-20 showed why: it already budgets "under 500 ms … **excluding the model call**" and already says a local model's first token "can exceed the whole remaining allowance". The R-8 numbers **confirm** the ADR; they do not strain it. Corrected in SURFACE and PROJECT rather than left standing.

**The real finding is the opposite of the intuition: local is the slow option here.** `gemma4:12b-it-qat` ran 4.8–9.2 s to first audio against `glm-5.2:cloud`'s 1.8–6.1 s, plus a **17.8 s cold load** on its first turn. Our own share is unchanged in both legs — turn ends 218–279 ms after speech, first-sentence synthesis 299–818 ms — so all of the difference is the model. So **nothing in this repo should recommend local inference for latency**, and P8 should warm a local model rather than let a new user's first sentence cost eighteen seconds. ADR-20 amended with both.

**ADR-25's retraction fired in both legs** (0.96 and 0.94, speech resuming 320 and 256 ms later), each leaving no transcript line and nothing in the next request. Twice in two runs with a person, where R-2 saw none in four turns — the mechanism is confirmed end to end even though the rate is still uncharacterised. And Smart Turn scored a complete question **0.02** on the local leg, the worst instance yet of the weakness R-2 found three times of four.


## 2026-09-22 claude — P1-T13 model download consent (main + sub)
Did: wrote `docs/briefs/P1-T13.md` after reading the installed transformers.js and onnxruntime call sites; a Sonnet subagent built the consent module, the screen, the `/settings` cache section and the wiring; review made three changes and gated it. Gate green, 894 TS / 25 Rust.
Left: the browser click-through of the gate is owed and belongs to P1-T14's Playwright leg. `DownloadedModelsSection` does not surface a failed `caches.delete()`.
Next: P1-T14, the Phase 1 end-to-end test (owner: main).
Decisions: no Playwright in this task and no protocol change, both taken in the brief and both recorded there with reasons.
Click-through: pending (P1-T14)

**The fact that shaped the whole task had to be read, not guessed.** There are two download paths and only one caches: transformers.js (and kokoro-js through it) uses Cache Storage under `transformers-cache`, while `vad.worker.ts` and `smart-turn.worker.ts` handed a **URL** to `InferenceSession.create` and onnxruntime-web fetched it internally. **So "no fetch before consent" could never have been proven by wrapping `fetch`** — a test stubbing the global would have passed while proving nothing. The gate is structural instead, and the two workers now fetch their own bytes. Recorded in SURFACE with the file and line references before the brief was written.

**The sub's work was sound and review still found the thing that mattered.** It had wired every caller through the gated factories — correct at every call site — but left the ungated `create*Worker` functions exported. That turns `CLAUDE.md`'s "nothing downloads without the consent screen" into a convention the next task could break by accident. They are now withheld from their barrels, so bypassing the gate is a compile error; nothing outside `ml-web` needed them. **Method lesson: when a delegated gate is correct at every call site, ask whether it is still optional.**

**Second review fix, same shape as the first-run bug in `live:persona`.** `model-cache.ts` read the bare `caches` global while building its default deps, which throws `ReferenceError` *before* the careful try/catch beneath it can help. Cache Storage is absent in a non-secure context, and this app is self-hosted — `http://192.168.x.x` is a real way to reach it — so the module's own stated goal ("not no voice in incognito") was defeated by the line above it. Guarded, with a test that exercises the default path.

## 2026-09-22 claude — P1-T14 end-to-end test, and Phase 1 weighed against its exit criteria
Did: added Playwright (its own `pnpm e2e` and CI job, not the gate); built a dev-only `/dev/e2e` with real capture, Silero, turn detection, machine, reply and barge-in over fake model/voice/recognition; committed a looped speech fixture; swept the docs and marked every P1 task done. Gate green, 894 TS / 25 Rust; the e2e runs in 8.2 s.
Left: **Phase 1 does not close here.** P1-T15 (voice in the product) and R-9 (the five-minute conversation) are new, and Smart Turn scoring complete questions under 0.7 is still unowned at five instances.
Next: P1-T15, voice in the product (owner: main).
Decisions: none. Playwright was the plan's own choice, deferred from P1-T13 and taken here.
Click-through: n/a — this task *is* the automated click-through.

**Two probes instead of two assumptions.** Chrome's `--use-fake-device-for-media-stream` *does* drive Silero — not obvious, and it would have been reasonable to assume a synthetic beep was useless to a speech model. But it fires **exactly once, at the start of the stream**: one `user.speech.started` over 30 s. Enough for a turn, never enough for a barge-in. So the microphone is fed a committed 344 KB fixture of two Kokoro utterances with a gap, which Chrome loops — five complete `listening → thinking → speaking → interrupted → listening` cycles in 30 s. Both measurements are in SURFACE, because the second one is the sort of thing that looks like flakiness if you meet it without knowing.

**The consent assertion was mutation-checked before being trusted.** Injecting a pre-consent fetch fails the spec with the right message. After three instrument bugs this week — a 503 scored as model silence, R-4's latency column, `live:history` comparing against its own output — a green assertion is not evidence until it has been made to fail.

**Closing the phase is what found the real gap.** Every P1 task is done and measured. Then `docs/PLAN.md`'s exit criterion — *a five-minute unscripted voice conversation, under 1 s to first audio* — turned out to be unreachable, because **no user-facing route has voice at all**: `/dev/voice` is dropped from production builds, `/chat` is typed, and `/settings`'s Voice and Hearing sections pick providers nothing instantiates. Nothing in Phase 1 *or* Phase 2 owned putting the pipeline in front of a person. P1-T15 does now, and R-9 is the conversation. The timing half also looks unlikely to pass as written: R-8 measured 1.8–9.2 s end to end, nearly all of it the model. **Method lesson: a phase closes on its exit criteria, not on its task list — and checking the difference is how you find the task nobody wrote.**

## 2026-09-22 claude — P1-T15 voice in the product, and a guard re-aimed
Did: voice is a panel on `/chat` (lazy, behind *Start voice*) over P1-T12b's one machine and one history; `src/voice/providers.ts` is the only place the Voice and Hearing selects become providers; consent is derived from the same settings; `kokoroSupport` finally called; `/chat`'s machine given host timers; the build guard's voice needles replaced by two dev-page handles. **Rick's first test then found a bug of mine, fixed below.** Gate green, 929 TS / 25 Rust; `pnpm e2e` 8.1 s; a production build emits the four workers, both worklets and 21.6 MB of onnxruntime wasm.
Left: **the half a machine cannot check is R-9** — nobody has held the five-minute conversation from a production build yet. No progress or cancel while the models load (473 MB on the browser path, with the button just saying "Loading…"). Smart Turn's int8 `cpu` build is still unwired, so a browser without WebGPU has no spoken call at all — refused in a sentence now, which is not a fallback.
Next: R-9 (Rick), then P2-T01 the VRM renderer.
Decisions: none new. `kokoroSupport` and `browserModelsFor` take the options the ADRs already recommend.
Click-through: **failed on first try, then passed the fix** — `/chat` showed a microphone and heard nothing (below). R-9 itself is still pending.

**The guard was the interesting part, and it would have been easy to get backwards.** The five needles in `vite.config.ts` were the pipeline's own imports — ONNX Runtime, transformers.js, kokoro-js, the two worklet names — which is exactly the set that *must* now be in a production bundle. Left alone, the guard fails every build and gets commented out by the next person; deleted, the two dev pages could leak in silence. It names `voiceHarness` and `e2eHandle` instead, the two handles only `/dev/voice` and `/dev/e2e` write, so it is the same instrument measuring the same thing. **And a guard's needle was mutation-checked before it was trusted**: removing `import.meta.env.DEV` from either route fails the build with the right message — done twice, reverted twice. A guard nobody has watched fire is a guard nobody has.

**The machine was the surprise, and it came from re-reading the harness rather than from a failing test.** `/dev/voice` builds its `ConversationMachine` with `ports: { audioOut: sink }`; `/chat` built one with neither ports nor a scheduler, which was fine while it was typed-only. But `startTeardownTimer` — entered on *every* barge-in and every typed Stop — asks the port to fade and, with no port, falls back to a timer it does not have, then silently returns. So the state would have stuck on `interrupted` for the life of the page: invisible in the transcript, visible in P1-T15's own state pill. Host timers fixed it in three lines; the test asserts both halves, and the negative half fails without the fix. **The lesson is not "read the dependency" — it is that moving a feature onto a host that only ever had half its wiring means testing the whole state cycle, not the new code.**

**What P1-T15 cannot claim.** The done-when has two halves and only one is mine: the route exists and a build ships it, but *a user holding a spoken conversation from a production build* is R-9, and I cannot hold it — no browser, no microphone, no WebGPU from here. Two things that will meet Rick there are worth naming instead of discovering: the first call fetches **21.6 MB of onnxruntime wasm** from our own server before Silero's 2.2 MB even starts, and during the 473 MB of weights the panel says "Loading…" with **no progress and no cancel**. Both are honest gaps rather than oversights, and both are recorded in SURFACE and PROJECT.

**Rick's first test found the bug my own tests could not, and it was an identity, not a model.** `Start voice` showed `Listening on <microphone>` and then heard nothing at all — deterministic, not flaky, and `/dev/voice` was fine on the same machine. `/chat` passed `onActive` as an inline arrow, so every re-render gave it a new identity; `VoicePanel`'s teardown effect depended on it, so React ran the cleanup the moment `setCallActive(true)` re-rendered the page. That cleanup is the *stop* path: capture stopped, Silero and Smart Turn terminated, the speech providers disposed, the audio context closed — while the panel stayed in its own `active` phase and went on displaying the microphone it had opened. The panel now keeps the callback in a ref and tears down only on a real unmount (a prop changing identity is never a reason to drop a call), and `/chat`'s handlers are `useCallback` as well. **The test lesson is the sharper one: `harness()` handed every existing test in that file one stable `vi.fn()`, so the seam hid precisely the defect it existed to expose. The regression test re-renders with a new function, and it fails against the previous commit — checked, not assumed.**

## 2026-09-22 claude — P2-T01 VRM renderer (Phase 2 started while R-9 waits on Rick's laptop)
Did: `VrmAvatarRenderer` (`@latentpresence/avatar/vrm`), expression mapping table, gaze points, `FakeAvatarRenderer`, `/dev/avatar`. 929 → 973 tests, gate green, committed a3e9e4c.
Left: R-9 and R-1 are Rick's, both on the lower-powered machine; neither blocks Phase 2. Gaze is visibly subtle on the placeholder (small look-at range). A VRMA look-at track will fight `setGaze` — P2-T03's to settle.
Next: P2-T02 procedural life layer (breathing, blink, gaze drift) — it uses `bone()` and the gaze targets built here.
Decisions: none new; viseme channels and one-shot-resolves-on-replace are recorded in the plan entry.
Click-through: passed in the Browser pane (presets, fallback, `aa`, gaze, clip). A person looking at it is part of P2-T02's 60 s recording.

## 2026-09-22 claude — P2-T02 procedural life layer
Did: `LifeLayer` (breathing, blinks, gaze policy, weight shifts, head follow) pure and seeded; `AdditivePose` on the renderer; Life panel with Record 60 s. 973 → 1002 tests, gate green, committed ea16ec3.
Left: **R-10** — Rick watches a minute and says alive or frozen; the Browser pane was hidden, so rAF never ran continuously and the in-page blink readout could not be read here (node tests carry the rates). Rest pose vs clips is P2-T03's.
Next: R-10 (Rick, any machine), then P2-T03 (clip library — Rick picks CC0 clips) or P2-T04 (lip sync, `sub`).
Decisions: none new. The step cap (100 ms) is a behaviour, recorded in `LifeLayer.update`.
Click-through: pending — R-10.

## 2026-09-22 claude — P2-T04 lip sync (and R-10 recorded as passed)
Did: R-10 → D-23. Ported wawa-lipsync's classifier (golden-tested against the original), `tapAnalyser` on `AudioOutputHandle.node`, `MouthDriver`, word-timing path, lip-sync panel with close-up and voice in the recording. 1002 → 1015 tests, gate green, committed 56ba6a0.
Left: **R-11** — Rick watches (and ideally records) her speaking the Kokoro sample. Nothing drives the mouth in `/chat` yet: there is no avatar there until P2-T06.
Next: R-11 (Rick), then P2-T05 stage v1, or P2-T03 when Rick has picked clips.
Decisions: none new; `sub` kept by the architect because the settings were measurements.
Click-through: mouth seen moving on the Kokoro sample in the Browser pane; R-11 pending.

## 2026-09-22 claude — R-11 analysed and recorded (D-24)
Did: measured Rick's two recordings in the Browser pane (audio via decodeAudioData, mouth via seeked video frames). **Corrected the same day** when Rick said his file was Kokoro too: the direct pixel-vs-loudness readings (−20/+10/+110 ms, "non-speech-shaped") were noise and a wrong explanation; split in two (video vs offline pipeline, pipeline vs loudness) both files give ~50–60 ms. Recordings moved to gitignored `docs/runs/media/`. `docs/runs/R-11-lipsync-2026-09-22.md`.
Left: nothing on P2-T04. P2-T03 waits on Rick's clips.
Next: P2-T05 stage v1.
Decisions: none. Click-through: passed (Rick, 2026-09-22).

## 2026-09-22 claude — P2-T05 stage v1 (sub), R-12 written, R-11 corrected
Did: corrected R-11 (Rick's file was Kokoro: ~50–60 ms, not "one frame"); wrote R-12 (clips: pack, slots, Blender + VRM add-on, verified at source); brief → Sonnet subagent built the stage; review fixed the crown crop, a shadow toggle that did not turn off, and a white window. 1015 → 1033 tests, gate green, committed 076c69f.
Left: **R-13** frame rates (desktop now, laptop later); **R-12** Rick's clip picks; P2-T03 waits on R-12.
Next: P2-T06 video-call layout (`sub`) — the first production route to mount the renderer, so the build guard's three-vrm needle comes out there.
Decisions: none new. The subagent's own calls (desk off her axis, one side wall, bust as default preset) kept.
Click-through: presets, shadows on/off and the 1080p buffer checked in the Browser pane; fps is R-13.

## 2026-09-23 claude — R-13 desktop half, docs brought up to date
Did: recorded R-13's desktop reading (59.9 fps at 1080p, shadows on = off — the 60 Hz display's cap); ADR-03 amended with what P2 learned (viseme channels, the wawa port, additive life, the capped reading); README status moved to Phase 2; PROJECT's phase, dev-route and toolchain lines caught up.
Left: R-13 laptop half, R-1, R-9 (laptop); R-12 (clips + Blender). **Proposed by Rick: a separate session to set up a Blender MCP** — my view is in the reply of this date: worth it for P7 and for inspecting rigs, but P2-T03's retarget should still land as a committed headless script.
Next: P2-T06 video-call layout (`sub`), in a fresh session.
Decisions: none. Click-through: n/a.

## 2026-09-23 claude — R-13 re-read at 120 Hz; Blender tooling in place
Did: R-13 desktop half corrected to **120.5 fps median, 119.0 p5, worst 8.5 ms at 1080p, shadows on = off** (the 59.9 was a 60 Hz refresh after a clean driver install); ADR-03, plan, TASKS, PROJECT updated. Recorded Blender + VRM add-on + Blender's lab MCP server as installed (R-12 step 4).
Left: R-12's clip table and standing/sitting; R-13 laptop half, R-1, R-9 (laptop).
Next: P2-T06 video-call layout (`sub`), fresh session. P2-T03 once R-12's table is in — with the MCP for inspection.
Decisions: none. Click-through: n/a.


## 2026-09-23 claude — P2-T06 video-call layout; R-12 answered
Did: R-12 recorded (Rick: `Idle_Loop`, standing; read from the glb: `Idle_Talking_Loop` for talk, no gestures in the free pack). P2-T06 briefed and built by a Sonnet subagent; review fixed mute (dropping frames froze an open turn — now silence), a bar that wrapped at 1024 px, and 1080p-sized overlays at 4K (stepped `zoom`). Added the missing `setMuted` test. Committed d5d2843, 1052 tests.
Left: R-14 (camera, lip sync in a call, mute — needs Rick's hardware); R-13 laptop half, R-1, R-9.
Next: P2-T03 clip retarget (Idle_Loop, Idle_Talking_Loop → .vrma via Blender headless), then P2-T07.
Decisions: none new; brief took the avatar-consent-via-`ModelConsent` route. Click-through: 1024×768, 1920×1080, 3840×2160 and a typed turn against glm-5.2:cloud in the Browser pane.
Addendum: R-14 run by Rick the same day — camera, mute, resize and lip sync in a live call pass; two overlaps (voice card behind the text box, text box under the drawer) fixed in 1cf832e with a regression test. P2-T06 closed.

## 2026-09-23 claude — P2-T03 base clips, no Blender
Did: measured UAL's rest pose (VRM T-pose facing +Z already) and read the VRMA loader's retarget, so `pnpm clips:build` converts in node (ADR-31, proposed); idle.vrma + talk.vrma + manifest committed; `BaseClipGraph` (250 ms, never re-requests the playing clip) wired into `/chat`; `/dev/avatar` uses the base clips instead of fetching test.vrma. Checked both clips on the placeholder VRM in the Browser pane. cb0367e, 1066 tests.
Left: R-15 (Rick's look at the clips and the idle↔talk crossfade); R-13 laptop half, R-1, R-9. Gesture clips: none in the free pack.
Next: P2-T07 tag → animation bridge (head gestures procedural; others wait for clips).
Decisions: **ADR-31 proposed** — clips converted in node, not Blender, because the source's rest pose already matches; reverses for an A-posed source. Click-through: /dev/avatar full camera, idle and talk looping; /chat idle after load.

## 2026-09-23 claude — R-15 fixes; P2-T07 tag bridge, measured
Did: relaxed the idle's fists (`relaxFingers`); P2-T08 added on Rick's call (typed replies spoken). P2-T07: `SentenceTiming` on `assistant.audio.started` (ADR-30 amended), `scheduleCues`/`TagBridge`/`CuePerformer`, emotion and gesture mappings, `/chat` wiring, a tag player on `/dev/avatar`; fixed backend word timings being on the untrimmed clock. `pnpm live:cues` measured the by-character estimate on Kokoro: median 133 ms, 36/101 within 100 ms. 3f6b92b, 1081 tests.
Left: R-16 (Rick's look at emotes and gestures). R-13 laptop half, R-1, R-9.
Next: P2-T08 typed replies spoken; P2-T09 Kokoro timestamped export for real word timings.
Decisions: none new beyond the ADR-30 amendment; pause-aware estimate tried and dropped (41/101). Click-through: /dev/avatar — tilt-head, nod, shrug, think, joy played in the Browser pane.

## 2026-09-23 claude — R-16 passed; docs brought up to date for the laptop
Did: R-16 recorded (D-28, passed on all); R-12 moved to Done (D-27); TASKS.md gained a "Laptop session" block (setup, then R-13, R-1, R-9) and R-9's preview command was fixed (`pnpm exec vite preview` ran from the root, with no config); README status, PROJECT (P2-T07 done, tasks pointer, phase line, stale P2-T06 guard note, sessions) and the plan caught up.
Left: the laptop session (R-13 laptop half, R-1, R-9) — Rick, today. R-3 (doc I owe). C-7.
Next: P2-T08 typed replies spoken aloud (`main`), then P2-T09 Kokoro word timings, then P3-T01.
Decisions: none. Click-through: n/a (docs only).

## 2026-09-23 claude — P2-T08 typed replies spoken aloud
Did: `ChatSession.setVoice` (typed turn → `Reply`, heard rule on Stop once audible); `Speaker` (lazy, voice only, consent = Kokoro alone, no WebGPU for a server voice); **Speak replies** on `/chat`; `CallStage` lip sync follows a voice output, not a call. 6d7c06e. Live check (Kokoro downloaded with Rick's OK) found `tapAnalyser.disconnect` throwing after the graph closed — blanked `/chat` on switch-off, and End call since P2-T06 — fixed cfc2a61. 1100 tests.
Left: R-17 (Rick hears it); R-13 laptop half, R-1, R-9; R-3; C-7.
Next: P2-T09 Kokoro word timings, then P3-T01.
Decisions: none new; Speak replies ends when a call starts and is not persisted across reloads. Click-through: Browser pane vs glm-5.2:cloud — spoken reply 13.2 s, analyser 255/0, Stop silent < 150 ms with heard prefix, switch off/on.

## 2026-09-23 claude — R-17 passed; P2-T09 Kokoro word timings
Did: R-17 recorded (D-29). P2-T09: probed the timestamped export (outputs `waveform` + `durations`, 600-sample frames, audio bit-identical), `word-timings.ts` (DP word↔phoneme-group aligner, hexgrad's start rule), `speakTimed` (wraps kokoro-js's model call), worker → provider → `Reply` carry words; catalog on the timestamped repo. live:cues 91% within 100 ms (estimate 35%); browser 48/48 words. abaab0a, 1109 tests.
Left: R-13 laptop half, R-1, R-9 (laptop); R-3; C-7. Old plain-Kokoro caches (node and browser) can be deleted from /settings or the transformers cache when Rick wants.
Next: P3-T01 affect engine core.
Decisions: none new; the reference's −3 frame offset kept because it measured best. Click-through: /chat Speak replies with fp32 timestamped — consent asked afresh, 4 sentences timed.

## 2026-09-23 claude — P3-T01 affect engine core
Did: `packages/core/src/affect` — params (baseline, half-lives, gains, EMOTION_PAD/STANCE), pure engine (relax + saturating push, 100 ms fixed step, closed-form jump when nothing is felt), `AffectEngine` queue, tag/user-affect inputs, serialize/parse/restore; seeded property tests (bounded, decays to baseline, cadence-independent), two mutation checks; `docs/affect.md`. f42678c, 1126 tests. Stale protocol comment on word timings fixed (comment only).
Left: R-13 laptop half, R-1, R-9 (laptop); R-3; C-7.
Next: P3-T02 affect → expression and gesture (`sub`: brief, then a Sonnet subagent), then P3-T03.
Decisions: none new — ADR-12 as written; all parameters hand-set for P3-T02's review. Click-through: n/a (core only).

## 2026-09-23 claude — P3-T02 affect to face, gaze and gestures (sub)
Did: brief `docs/briefs/P3-T02.md`; a Sonnet subagent built `packages/avatar/src/affect` (regions, REGION_BODY, affectToBody, modulateMood), `LifeLayer.setModulation`, the `/dev/avatar` Affect panel and the ten review states. Review: Drive off by default and on when used; core baseline imported, not copied; anxious/disdainful faces given preset components (placeholder has no brows/squint). Checked in the Browser pane (hidden pane: frames only on screenshots). c90d2a7, 1150 tests.
Left: R-18 (Rick's ten-state review); R-13 laptop half, R-1, R-9; R-3; C-7.
Next: P3-T03 affect to voice and wording.
Decisions: none new; wiring affect into /chat left for after R-18 (no task yet). Click-through: /dev/avatar Affect — exuberant, hostile, bored, anxious screenshotted; readout live.

## 2026-09-24 claude — R-18 passed; stale docs caught up for a fresh session
Did: R-18 recorded (D-30, all ten states pass) and P3-T02 closed; **P3-T09 "Affect in the call" added to the plan (proposed)** — `/chat` does not run the affect engine yet; README status (Phase 3, spoken typed replies, word timings), PROJECT (phase line, P3-T02, next task, stale laptop and word-timing lines), `docs/affect.md` (who reads it, what feeds it) brought up to date.
Left: the laptop session (R-13 laptop half, R-1, R-9); R-3; C-7. ADR-31 confirmed — see addendum.
Next: P3-T03 affect to voice and wording, then P3-T09 affect in the call, then P3-T04.
Decisions: **P3-T09 proposed** (recommended: straight after P3-T03, so body, voice and wording start agreeing in one call). Click-through: n/a (docs only).
Addendum: ADR-31 accepted by Rick the same day (avatars stay swappable — clips retarget at load); index row added, it had none.

## 2026-09-24 claude — P3-T03 affect to voice and wording
Did: `core/affect/express.ts` (felt emotion, `VoiceStyle` = hint + pace ±15% + pause 150–450 ms, two-line feeling note + length bias); `Reply.voiceStyle` per sentence, `ChatVoice` passes it; `PromptContext.affect` (protocol, additive, ADR-12 amended); chunker accepts `[emotive:x]` (glm wrote it — would have been spoken). `pnpm live:affect`: mean words rest/low/bright 36/21/68 glm, 37/20/87 Fable; `live:affect-voice`: 3.24/3.55/3.75 words/s, 422/300/200 ms gaps on the same text. 547685f, 1170 tests.
Left: R-19 (Rick's ear on the rendered wavs); laptop session (R-13 laptop half, R-1, R-9); R-3; C-7. Not in `/chat` yet — P3-T09.
Next: P3-T09 affect in the call (prompt re-rendered per turn, `voiceStyle` on both Reply paths), then P3-T04.
Decisions: ADR-12 amended (protocol `PromptContext.affect`; prosody we own, since Kokoro has no emotion control). Flag: twelve sad tags in two minutes drive pleasure to −0.92 — engine gains may be hot; P3-T09's live call judges. Click-through: n/a (core + live checks; `/chat` unchanged).
Addendum: R-19 passed (D-31) — Rick shuffled every render into one playlist and could tell low from the others by pace; otherwise the moods sound alike (Kokoro); bright not reported distinct from rest. P3-T03 closed.

## 2026-09-24 claude — P3-T09 affect in the call
Did: `attachAffect` (core) — one engine per `/chat`, fed from the bus, read on the wall clock; `ConversationHistory.system` may be a function (mood rendered per request, `now` fixed); `ChatSession`'s text path now emits `assistant.sentence` so typed answers' tags count (found while wiring — they were never on the bus); `CallStage` drives face (max-merged under tags) and gaze **relative to her baseline** (`relativeGaze`, null at rest — `affectToBody`'s identity is not Alice's baseline); `voiceStyle` on Speak replies and the call. 8a43d8d, 1180 tests.
Left: R-20 (live call by eye: face, gaze, drift); laptop session (R-13 laptop half, R-1, R-9); R-3; C-7.
Next: P3-T04 user affect from text.
Decisions: none new as ADRs. Gaze relative to the baseline; the engine starts at baseline each visit until P4; gesture bias and idle clip unused in the call. Conversation events as affect inputs (interrupted, silence) have no owning task — flagged in affect.md. Click-through: Browser pane vs glm-5.2:cloud — character downloaded with Rick's OK; after a run of sad-tagged replies the prompt read "tired and slow and unsure of yourself, and right now sad … a sentence or two"; face change slight in a screenshot; no console errors.
Addendum: R-20 passed (D-32) — baseline unchanged; low face, gaze and slower replies after a sad run; drift back over ten minutes seemed right. P3-T09 closed.

## 2026-09-24 claude — P3-T04 user affect from text
Did: `core/affect/user-text.ts` — `readUserText` (surface heuristic + `MessagePace`) and `readingFromTag`; `[user:x]` tag kind (protocol additive, chunker, TagFilter, performer ignores it, prompt READING THEM). A Sonnet subagent wrote the 100-message labelled set without seeing the scorer. Heuristic blind surface 84% → tuned 98%; `pnpm live:user-affect`: glm-5.2:cloud right 84–90%, situation-only 77–87%, model-else-heuristic 88–92%. da0831b, 1197 tests.
Left: R-21 (accept ADR-32 and the thresholds; Anthropic credit ran out — Fable live checks fail); laptop session (R-13, R-1, R-9); R-3; C-7. `live:persona` has not been re-run with the new prompt section.
Next: P3-T05 user affect from voice (SER worker).
Decisions: **ADR-32 proposed** ([user:x] inline tag as the LLM side channel, recommended option taken); thresholds proposed in the test file. The live check counted API errors as "no tag" — fixed. Click-through: n/a (core + live check; `/chat` sends the new prompt section but nothing reads the tag yet).
Addendum: R-21 — Rick accepted ADR-32 and the thresholds (D-33).

## 2026-09-24 claude — P3-T05 user affect from voice
Did: read the SER candidates on the HF API (wav2vec2 ONNX export rejected — no traceable licence); `ml-web/src/ser` (catalog pinned to revisions and exact sizes, pure arithmetic, both models, worker, gated factory); `SpeechEmotionReader` → voice-channel `AffectReading`; `/dev/ser` bench; `pnpm live:ser`. Rick chose both models, base default — then the browser worker measured base at 349 ms (3 s) and 1.3 s (6 s), and he flipped the default to the distill (23–43 ms). a0b9d9a, 1210 tests. ~383 MB of weights downloaded with his OK (node cache and the pane).
Left: R-22 (optional: speak to /dev/ser in five tones); laptop session (R-13, R-1, R-9); R-3; C-7; Anthropic credit.
Next: P3-T06 user affect from face (opt-in), then P3-T07 fusion.
Decisions: **ADR-33 accepted** (distill default, base opt-in capped at the last 1.5 s; FunASR licence, attribution on consent lines). `other`/`unknown` = the model not knowing. Click-through: /dev/ser in the Browser pane — consent screen listed both base files with licence; timings above; build guard needle mutation-checked.

## 2026-09-25 claude — hand-off (R-22 recorded)
Did: R-22 recorded (D-34): the default distill heard one clearly happy take; most others read neutral ~0.43 / happy ~0.26 at 23 ms. Docs caught up for a fresh session; tree clean and pushed state checked.
Left: laptop session (R-13 laptop half, R-1, R-9); R-3; C-7; Anthropic API credit (Fable live checks fail until topped up).
Next: **P3-T06 user affect from face (opt-in)** — MediaPipe Face Landmarker in a worker on the user camera, blendshapes → valence/arousal heuristics, explicit consent, no frames stored, indicator while active; done when Playwright proves no camera access before consent. Read `docs/affect.md` and `useUserCamera` (P2-T06) first; the licence and model files are facts to read, not remember (SURFACE). Then **P3-T07 fusion**: inputs ready are `readUserText` + `readingFromTag` (text, core) and `SpeechEmotionReader` (voice, providers) — weight voice low per D-34.
Decisions: none new. Click-through: n/a.

## 2026-09-25 claude — P3-T06 user affect from face
Did: `ml-web/src/face` (catalog pinned to model v1, worker closing every frame, request guard, gated factory); `core/affect/user-face.ts` (`FaceAffectReader`: own-baseline, FACS, smoothing, capped confidence); `providers/src/face` (`FaceExpressionReader`, CPU/GPU fallback); `/chat` **Read my face** with card and light; `/dev/face`; `pnpm live:face-set` (42 faces on local ComfyUI); `e2e/face.spec.ts` (done-when, mutation-checked, prod build too). bccd72a, 1243 tests.
Left: R-23 (optional faces at `/dev/face`; accept ADR-34); laptop session (R-13, R-1, R-9); R-3; C-7; Anthropic credit.
Next: **P3-T07 fusion** — inputs: `readUserText`/`readingFromTag` (text), `SpeechEmotionReader` (voice, weight low per D-34), `FaceAffectReader` (face: arousal and smiling-or-not; discount while the user speaks).
Decisions: **ADR-34 proposed** — tasks-vision 1.x has always-on telemetry to `odml.pa.googleapis.com`; pinned to 0.10.35 plus worker guard plus bundle test. CPU delegate first (both ~24 ms). Heuristic blind 20/42, tuned 23/42 (chin raise into sadness). Click-through: `/dev/face` in the Browser pane (loaded, timed, scored); `/chat` flow by Playwright on dev and `vite preview`; 3.8 MB model downloaded through the consent screen.

## 2026-09-25 claude — P3-T07 affect fusion and injection
Did: ADR-34 accepted (D-35, 844c846). `core/affect/fusion.ts` (`fuseReadings`, `UserAffectFusion` with the publish rule, `attachUserAffect`, `recordFusion`/`replayFusion`); `describeUser` + `PromptContext.userAffect` (protocol additive, ADR-12 amended); call reads voice beside recognition and feels the turn before the request (`hearBoth`, `transcribeAndFeel`; SER in the call's consent list); face readings into fusion; `/chat?affect` overlay with Copy recording; two replay fixtures (scripted, and live from `/chat`). 68fc781, 1264 tests.
Left: R-24 (a real call with voice and face on `/chat?affect`); R-23 (optional); laptop session (R-13, R-1, R-9); R-3; C-7; Anthropic credit.
Next: **P3-T08 reactive listening** — expressions and backchannels during user speech keyed to user affect and prosody; `UserAffectFusion.current(now)` is the live estimate (the face is live; published estimates are per turn).
Decisions: ADR-12 amended (userAffect in the prompt, one line at >= 0.35). Weights tag 1 / text 0.8 / face 0.6 / voice 0.35; previous-turn tag 0.25 (from 0.5, after the live run). Her mood lags a quick exchange by a turn or two — engine inertia, left as R-20 passed it. Click-through: `/chat?affect` in the Browser pane vs glm-5.2:cloud, five typed turns twice; overlay screenshot; e2e green.

## 2026-09-27 claude — R-24 blocker: Start voice hung on "loading models"
Did: R-23 recorded (D-36: passed; sad reads as angry most times). Traced Rick's hang in the Browser pane: Silero ready, Smart Turn's worker module failed to load — Vite had re-bundled the worker-only deps mid-session when the face worker first pulled in `@mediapipe/tasks-vision`, leaving transformers.js importing an export onnxruntime's new chunk lacked; the port ignored the Worker `error` event, so `load()` never settled. Fix: `optimizeDeps.include` (nested form) and `workerPort` turning `error` into a load error. 417de44, 1267 tests.
Left: R-24 (restart `vite --force`, hard reload, then the call); laptop session (R-13, R-1, R-9); R-3; C-7; Anthropic credit.
Next: R-24's result, then **P3-T08 reactive listening**.
Decisions: none new. Face "angry" is weak evidence (D-36) — a note for P3-T08, no weight change without a person's data. Click-through: `/chat` Start voice on 5173 after the server re-bundled: all models loaded in 15 s, stopped at the pane's blocked microphone.

## 2026-09-27 claude — R-24 recorded; P3-T08 reactive listening
Did: R-24 passed (D-37). `ListeningReactor` (avatar, pure): listening face from the fusion's live estimate, contradicting mood damped, nods/tilts at unfinished pauses and with backchannels, loudness as emphasis; `BackchannelScheduler.prefer`; `VoiceCall` `listening` sink (levels, judged pauses); `CallStage` applies it; `/chat?affect` line. fbc7409, 1286 tests. Property test mutation-checked.
Left: R-25 (P3-T08's done-when); laptop session (R-13, R-1, R-9); R-3; C-7; Anthropic credit.
Next: R-25, then P4-T01.
Decisions: angry/disgusted get concern, not a mirrored face (D-36); confidence 0.1 floor, full at 0.4; settle 600 ms; nod interval 3.5 s; emphasis 4–10 dB over an 8 s baseline. D-36's "he" corrected to Rick. Browser pane drew 0 frames (window minimized): only the fused input (sad 0.60) was checked live.

## 2026-09-27 claude — R-25 recorded; P4-T01 memory schema
Did: R-25 passed (D-38), Phase 3's tasks all done. `companion/crates/db` (latentpresence-db): migrations moved, 0002 memory schema, `memory` (model registry, per-collection-per-model vector tables, `self_check`); `memory-check` subcommand; `query!` + committed `.sqlx`, `.cargo/config.toml` SQLX_OFFLINE; CI vector job runs memory-check and `sqlx prepare --check`. Applied to the dev MariaDB. c900e09.
Left: ADR-35 (proposed) for Rick; CI's new steps unrun until a push; laptop session (R-13, R-1, R-9); R-3; C-7; Anthropic credit.
Next: P4-T02 companion memory API (sub; write the brief), then P4-T03.
Decisions: ADR-35 proposed — vectors per collection and model, created from `model_registry`; retrieval nearest-first in a subquery (a filtered join skips the index, measured); `query!` offline. `chunks` renamed `bench_chunks`. sqlx-cli 0.9.0 installed on this machine.

## 2026-09-28 claude — ADR-35/36 accepted; P4-T02 companion memory API
Did: contract reconciled (ADR-36, migration 0003, `companionOpenApi()` + committed OpenAPI, 4988441); Rust routes by a Sonnet subagent from `docs/briefs/P4-T02.md`, reviewed and fixed (registry cache for one-round-trip retrieval, relevance-ranked keyword hits, serial non-leaking integration tests, concurrent-append test), 54d4dc7. Dev DB: 14/14, memory-check, sqlx cache check.
Left: push so CI runs the new vector-job steps; laptop session (R-13, R-1, R-9); R-3; C-7; Anthropic credit.
Next: P4-T03 memory kernel (main).
Decisions: ADR-35 and ADR-36 accepted by Rick. The subagent reverted my ADR-36 acceptance thinking it unsanctioned; re-applied. Dev server judged adequate (reads fast; DDL ~0.5 s a table) — Rick offered a bigger one if needed.

## 2026-09-28 claude — P4-T03 memory kernel
Did: `packages/core/src/memory` — kernel, extraction (JSON, known ids, `replaces`/`ended`), `planFactWrites`, recall ranking and rendering, consolidation, `FakeMemoryStore`; thirty-exchange fixture, `pnpm live:memory`, recorded replay; protocol `expireFact`/`currentFacts` (+ routes), `LlmRequest.reasoning`; adapter maps `off` to `reasoning_effort: "none"`. 339bf39, 1339 tests.
Left: ADR-37 for Rick; push for CI; laptop session (R-13, R-1, R-9); R-3; C-7; Anthropic credit; does glm's cut reach `/chat`?
Next: P4-T04 adapters (sub; brief) with the companion's two new routes and memory in `/chat`'s prompt.
Decisions: ADR-37 proposed. Live glm: 6/12 → (reasoning off) 11/12 → (prompt: only what was said; `ended`) 12/12 and 5/5, three runs of three. Single-valued set gained `work_schedule` variants. The replay's matcher accepts "sister name Priya" for "user has_sibling Priya".

## 2026-09-28 claude — does glm's reasoning cut reach /chat?
Did: `pnpm live:chat-cut` — 40 messages × 2 runs, real persona prompt, raw SSE, reasoning on and off. 0/80 cut on, 0/80 off; every reply opened with a whole tag. SURFACE updated.
Left: nothing new.
Next: P4-T04 as before.
Decisions: no change to /chat. Reasoning off was ~540 ms faster to first character (1771 vs 2310 ms median) with similar answers — offered to Rick as a latency option, not adopted.

## 2026-09-28 claude — P4-T04 MemoryStore adapters
Did: ADR-37 accepted. Companion `dbExpireFact`/`dbCurrentFacts` (+ test, sqlx cache); conformance suite (16 cases) and `MemoryStoreError`; brief; Sonnet subagent built `CompanionMemoryStore`, `IndexedDbMemoryStore`, `SqliteMemoryStore` stub, `local-search.ts`. All pass the suite; companion against the dev MariaDB twice; CI vector job runs it. e54a726, 1400 tests.
Left: push for CI (3 commits ahead); laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P4-T04b memory in `/chat` (proposed; ADR first), then P4-T05.
Decisions: a second expiry keeps the first (all stores). Suite data cleaned by `cargo test … -- --ignored remove_conformance_data`. P4-T04b proposed: facts from the kernel cache, episodes recalled one turn behind, nothing awaited on the speaking path.

## 2026-09-28 claude — P4-T04b memory in the call; CI red since 09-22
Did: CI's gate and e2e checkouts fetch LFS (5bf4ad3; clips and e2e fixture were pointers since 09-22). `PromptContext.memory`, `attachMemory`, Settings → Memory, `chooseMemoryStore`, session per visit; live on IndexedDB and companion/MariaDB with glm-5.2:cloud. 9dc964d, 1418 tests.
Left: push (confirm CI green); ADR-38 for Rick; R-26; laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P4-T05 memory browser.
Decisions: ADR-38 proposed (note kept ready, recall one turn behind, never awaited; store per visit; session per visit). Live-check rows removed from the dev DB (6 facts, 2 sessions) and the pane's IndexedDB.

## 2026-09-28 claude — ADR-38 accepted; CI's last red
Did: CI after the LFS fix: gate green on both OSes, voice e2e passes; the face e2e caught `/chat` probing the companion's `/health` before consent. Memory now defaults to this browser; the companion is asked only when chosen. Both e2e pass locally.
Left: R-26 (Rick, in progress); laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P4-T05 memory browser.
Decisions: ADR-38 accepted, amended on acceptance (default: this browser, not automatic).

## 2026-09-28 claude — P4-T05 memory browser
Did: contract (a0135f8): `listEpisodes`, hard `deleteFact`/`deleteEpisode` in protocol, companion routes (+ test), all stores, conformance 18/18 on MariaDB; kernel `deleteFact`/`correctFact`/`deleteEpisode`/`listEpisodes`/`searchEpisodes`; `attachMemory.lastInjected`. Panel by a Sonnet subagent (c6b6acf); checked live in the Browser pane. 1440 tests.
Left: push (61525ab onward unconfirmed on CI); ADR-39 for Rick; R-26; laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P4-T06 self-model blocks and mood persistence.
Decisions: ADR-39 proposed (deletes are deletes; a fact outlives its deleted turn; edits through the kernel). Panel state resets when the drawer switches view — accepted as is.

## 2026-09-28 claude — P4-T06 mood and self-model blocks
Did: `AffectEngine.restore`; `self/` — `SelfNotes`, `attachMood` (`_mood`), `selfNoteTools`, `withLocalTools`; `PromptContext.notes`; companion `_` blocks at 16000 chars (+ test); `/chat` wired (extraction keeps the bare provider). glm tool calling verified (SURFACE). Live: a note written unprompted, mood kept over a reload. 0fdf12c, 1455 tests.
Left: push; ADR-39, ADR-40 for Rick; R-26; laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P4-T07 planning studio v1.
Decisions: ADR-40 proposed (mood as the system block `_mood`, saved per answer; notes as blocks; tools in a provider wrapper; `self_write_block` not `self.write_block`).

## 2026-09-29 claude — ADR-39/40 accepted; a camera race CI found
Did: CI's ubuntu gate failed "leaves on a camera that was already on": face reading clicked while the camera was still starting read it as off, claimed it, and turned it off on stop. `useUserCamera.starting`, a second `start()` joins the first; face reading claims only a camera it started. Deterministic tests for both, the page one mutation-checked.
Left: push; R-26; laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P4-T07 planning studio v1.
Decisions: ADR-39 and ADR-40 accepted by Rick.

## 2026-09-30 claude — hand-off
Did: CI confirmed green on 63d94d0 (run 36608435248). PROJECT: CI status, and a P4-T07 hand-off (what exists, what the ADR must decide).
Left: R-26; laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P4-T07 planning studio v1 (main; brief/ADR first).
Decisions: none.


## 2026-09-30 claude — R-26, transcript drawer
Did: R-26 passed (D-39). Fixed /chat's transcript running out of its card on long conversations: `.transcript-log-wrap` never passed the drawer's height down, broken since P2-T06 (9b3ed97; measured in the pane with the real CSS, log now bounded and scrolling).
Left: laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P4-T07 planning studio v1 (main; brief/ADR first).
Decisions: none.

## 2026-09-30 claude — P4-T07 planning studio
Did: P4-T07 (e692bc9): `core/plan` (Plans, four tools, prompt section, Markdown), follow-ups as facts via `recordFact`/`closeFact`, the Plans panel (sub, from a brief; I fixed its narrow-drawer layout), `withLocalTools` spaces text across a tool call. `live:plan` 5/5 saved in MariaDB; follow-up 4/5 and task mark 4/5 after the prompt fix (1/5, 2/5 before).
Left: R-27 (new); laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P5-T01 MCP client and server manager (main; brief/ADR first). Phase 4 closes on R-27.
Decisions: ADR-41 proposed (brainstorming is a prompt section; plan in focus in full; edits by title; follow-ups are `follow_up_on` facts, several per plan) — needs Rick's accept.
Decisions: ADR-41 accepted by Rick (2026-09-30).

## 2026-09-30 claude — P5-T01 MCP tools
Did: P5-T01 (0002b01, c5c2b9b): `@ai-sdk/mcp` adapter, the per-tool gate (ask/always/never, fingerprint), MCP tools through `withLocalTools`, a transcript line per call, Settings → Tools and the permission card (sub, from a brief). Done-when met in the pane with DeepWiki; `live:mcp` allowed 3/3 ran, denied 0/3. Fixed: unbound `fetch` ("Illegal invocation"), a too-new `@ai-sdk/mcp` in the lockfile.
Left: R-27, R-28 (new); laptop session (R-13, R-1, R-9); R-3; C-7. The permission card overlaps the character-consent card when both show.
Next: P5-T02 companion MCP host (main; brief/ADR first) — stdio servers from the companion's own config.
Decisions: ADR-41 accepted by Rick. ADR-42 proposed (MCP in the page: per-tool gate with fingerprints, `<server>__<tool>`, every call shown, no stdio from a page) — needs Rick's accept.

## 2026-10-09 claude — R-27 fix, R-28 passed
Did: R-28 passed (D-40). R-27's first try saved no plan: memory set to the companion, companion not answering, failures silent. Fixed (34ac43f): transcript notice for an unreachable companion, plans/notes retry a failed load, follow-ups take a time, the clock is read per request, panel shows the time. Verified in the pane (notice; plan + 18:00 check-in saved).
Left: R-27 retry; laptop session (R-13, R-1, R-9); R-3; C-7. "Tool calling failed without the companion" not reproduced.
Next: P5-T02 companion MCP host (main; brief/ADR first).
Decisions: ADR-41 amended (follow-up times; per-request clock). ADR-42 still proposed — needs Rick's accept. Slip: stopped Rick's running companion without asking; restarted it.

## 2026-10-09 claude — P5-T02 companion MCP host
Did: ADR-42 accepted (Rick). P5-T02 (71afc52): rmcp 3.5.1 in the companion; stdio and HTTP servers from `mcp.json` (OS config dir or `COMPANION_MCP_CONFIG`), started at start, minimal env; read-only Files server in canonical roots; `/mcp/tools` with server states, `/mcp/call` a flattened result (protocol changed, ADR-43); page client + "From the companion" in Settings (sub, from the brief). Live in the pane: Files, stdio `server-everything` and DeepWiki through the companion, cards asked, she answered from a file.
Found live: two tool rounds were too few, and glm called a tool on the no-tools round, ending the answer empty — loop now 4 rounds plus an "answer now" grace round.
Left: R-29 (new), R-27 retry, laptop session (R-13, R-1, R-9), R-3, C-7. Rick's running companion is the old build — restart it for MCP.
Next: P5-T03 document ingestion (owner sub; brief first). Decisions: ADR-43 proposed — needs Rick's accept.

## 2026-10-09 claude — P5-T03 document ingestion
Did: ADR-43 accepted (Rick). Spiked extractors on Edge-printed PDFs (pdf-extract kept; pdf_oxide 0.3.78 does not compile), quick-xml 0.42 API, Ollama nomic-embed-text speed; contract to `/ingest/status` + `/ingest/scan`, page never names a path (ADR-44); brief; two Sonnet subs (Rust, page) in parallel; review fix: activate the configured chunks model when a job ends. P5-T03 (a1be365). Live: 1,274 pages → 6,622 chunks in 81 s, re-run 0 in 102 ms, watcher both ways; test data removed again.
Left: R-29, R-30 (new), R-27 retry; laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P5-T04 cited answers (main).
Decisions: ADR-44 proposed — needs Rick's accept.

## 2026-10-09 claude — P5-T04 cited answers
Did: ADR-44 accepted (Rick). P5-T04 (8175445): `POST /documents/search` (query embedded by the companion, vector + FULLTEXT, RRF), `documents_search` tool, THEIR DOCUMENTS prompt section, `cite` inline tag, chunker keeps a citation with its sentence (also found: closing tags were dropped), transcript Sources (sub, from the brief), Settings switch. `pnpm live:cite`: 14/15 with the rule in the prompt, 20/20 with it in the tool result. Verified in the pane; test documents removed from the dev DB.
Left: R-29, R-30, R-31 (new), R-27 retry; laptop session (R-13, R-1, R-9); R-3; C-7. My test companion on port 8797 (scratchpad `target-ingest\release`, PID 20732) is still running — stopping it was refused.
Next: P5-T05 custom database connector (main).
Decisions: ADR-45 proposed — needs Rick's accept.

## 2026-10-10 claude — R-29 fix, ADR-45 accepted
Did: ADR-45 accepted (Rick). R-29 failed: `herbs.txt` (12,709 chars) was cut at the page's 8,000-character tool-result limit, so herbs from Rose on never reached her; asked again she claimed a second look with no call. Fix (586cf4e): Files `read_text_file` pages by whole lines (6 KB) with a "read on with from_line N" footer, reads up to 4 MB; new `search_text`; the page's cut says it is not the whole result; prompt: a look needs a tool, read on before saying it is not there. Live on the real note via a scratch companion (stopped): 8/8.
Left: R-29 retry, R-30, R-31, R-27 retry; laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P5-T05 custom database connector (main).
Decisions: ADR-43 amended (Files paging and search_text).

## 2026-10-10 claude — P5-T05 custom database connector
Did: P5-T05 (d39d9eb): `databases` in `mcp.json` → companion servers `sql:<name>` with `describe` (schema, 3 sample rows) and `query`; guard (sqlparser 0.63, dialect, one reading query, denylist, `/*!` refused), read-only transactions (Postgres, MySQL/MariaDB) or read-only SQLite, server and client time limits, row limit; contract kind `sql`; card shows string arguments as written; CI gains a Postgres 17.11 service. Suites: guard refuses all; past it MariaDB 11.8.8 and SQLite refuse every write. Live glm 10/10.
Left: R-29 retry, R-30, R-31, R-32 (new), R-27 retry; laptop session (R-13, R-1, R-9); R-3; C-7. Postgres layer runs only in CI.
Next: P5-T06 web search and browser tools (main).
Decisions: ADR-46 proposed — needs Rick's accept.

## 2026-10-10 claude — R-29 retry, CI flake
Did: R-29 retry (Rick): yarrow passed; a file outside the root got an invented answer with no tool line. 25 glm runs through a scratch companion (cold, after a turn, with notes and plan tools, without Files) never reproduced it. 7565534: a standing prompt rule (no file's contents without a tool's words), unknown tool names answered with the real ones instead of passed through, transcript shows every call but her own notes/plans. CI's ubuntu failure on the P5-T05 push was the prompt's clock line crossing a minute in a ChatPage test — fixed in the test. Postgres suite passed in CI.
Left: R-29 retry 2, R-30, R-31, R-32, R-27 retry; laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P5-T06 web search and browser tools (main).
Decisions: none (ADR-46 still proposed).

## 2026-10-11 claude — ADR-46 accepted, Gemma's written tool calls
Did: ADR-46 accepted (Rick). R-29's invented answer was Gemma 4 31b (Rick had switched models). gemma4:31b-cloud writes tool calls as text ~1 in 6 (`[tool:…(…)]`, `<call:… />`, `[tool_call:…{…<|"|>…}]`); d114a19 recovers them in `withLocalTools` (held back from speech, run as calls, what follows dropped): 24/24 live, 0 invented; glm unchanged 6/6. CI green on the previous push.
Left: R-29 retry 2 (glm and Gemma), R-30, R-31, R-32, R-27 retry; laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P5-T06 web search and browser tools (main).
Decisions: ADR-46 accepted.
## 2026-10-11 claude — R-29 passed, R-30's empty file
Did: R-29 passed (Rick: glm-5.2, Gemma 4 31b, deepseek-v4.1-flash). R-30's "EOF while parsing a value at line 1 column 0" was an empty documents.json read before Notepad's Save — Rick's saved file parses (checked with the companion). Both config files now say "is empty: save it (Ctrl+S in Notepad), then restart the companion" and skip a UTF-8 BOM; R-30's steps say to save before restarting.
Left: R-30 (restart the companion), R-31, R-32, R-27 retry; laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P5-T06 web search and browser tools (main).
Decisions: none.

## 2026-10-11 claude — P5-T06 web search and pages
Did: P5-T06 (cea6ced): companion `web` server (`mcp.json` `web`: SearXNG url, or Tavily/Brave key), tools `search` and `read_page` (guarded: public addresses only, checked after DNS and on redirects, no proxy, text, 2 MB, paged like Files), refs `w`+6 hex cited into the Sources list (`citedSources`, links), prompt line, contract kind `web`; chunker and display filter close "fourteen ." left by a tag before punctuation. Live (stand-in SearXNG): glm 20/20 with each result's exact tag (11/16 → 9/10 → 20/20), Gemma 5/6; Playwright MCP 0.0.82 through the stdio host. Rick's SearXNG: 429 (limiter). Tavily live skipped at Rick's call.
Left: R-30, R-31, R-32, R-33 (new), R-27 retry; laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P5-T07 Home Assistant (main).
Decisions: ADR-47 proposed — needs Rick's accept.

## 2026-10-11 claude — R-30, R-31, R-33 passed; ADR-47 accepted
Did: recorded Rick's results — R-30 (D-42: manuals, 3 documents, 309 chunks, rescan indexed 0), R-31 (D-43: answers matched, cited with page), R-33 (D-44: Tavily, Halifax weather from weatherapi.com and weather.gc.ca, no errors; his SearXNG settings fixed; Playwright MCP added). ADR-47 accepted; DECISIONS table caught up (ADR-45 accepted, ADR-46 and ADR-47 rows). SURFACE: Tavily live. CI green on 0dc3e19.
Left: R-32, R-27 retry; laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P5-T07 Home Assistant (main).
Decisions: ADR-47 accepted.

## 2026-10-11 claude — P5-T07 Home Assistant
Did: P5-T07 (e5a9d4f): companion `homeAssistant` entry (url, token) → HA's `/api/mcp` with HA's "Assist" prompt as the server's instructions (re-read at most once a minute); core `homeVerdict`: per-device ask/auto/never, a call naming no device asks, lock/alarm/cover/valve always ask, area+domain worked out from the overview; card names the device, "Always allow <device>" or none; Settings device list and room (Sonnet subagent, reviewed); prompt THEIR HOME by area. Measured on a throwaway HA 2026.9.4 (pip, native Windows with stubs): glm 9/12 → 25/25 after the area rule, Gemma 15/15; Browser pane: card → Always → no card, only the kitchen light changed. Throwaway HA, its test owner and token deleted.
Left: R-34 (new), R-32, R-27 retry; laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P5-T08 diegetic displays (sub).
Decisions: ADR-48 proposed — needs Rick's accept.

## 2026-10-11 claude — ADR-48 accepted, R-34 passed
Did: recorded R-34 (D-45: Rick's HA on a Raspberry Pi, HA OS 18.3, Core 2026.10.1, by voice with the card); ADR-48 accepted; SURFACE note for HA 2026.10.1. CI green on the P5-T07 note.
Left: R-32, R-27 retry; laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P5-T08 diegetic displays (sub).
Decisions: ADR-48 accepted.

## 2026-10-11 claude — P5-T08 diegetic displays
Did: measured `medium` on the back wall (507 px/m at 1080p, ±1.89 m seen, ±0.77 m behind her), ADR-49 proposed, `docs/briefs/P5-T08.md`; a Sonnet subagent built it (canvas layout pure and tested, `CanvasTexture` boards, window moved, `setDisplays`, `ChatPage` feeds plan and latest sources); reviewed; clearance on her z = 0 slice accepted; whiteboard made 0.45 emissive after the pane showed it grey. Pane at 1080p (stand-in SearXNG, placeholder VRM with Rick's OK): sources on the screen and a plan on the whiteboard, readable. Gate green, 1708 TS tests.
Left: R-35 (new), R-32, R-27 retry; laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P6-T01 idle behaviour planner (main).
Decisions: ADR-49 proposed — needs Rick's accept.

## 2026-10-12 claude — ADR-49 accepted; P6-T01 idle behaviour planner
Did: ADR-49 accepted. P6-T01: ADR-50 proposed; core `idle` (catalogue of 16, `IdlePlanner` utility with 10-min rule, freshness, stillness, per-activity cooldowns; `simulateIdle`, `pnpm idle:log`), avatar `IdlePerformer` (props as a look over the shoulder, procedural poses, gaze point through the life pose), `IdleDirector` in `/chat` (20 s quiet, any event or key stops it), `/dev/avatar` idle picker. Tuned by simulation (fidgety 57–71/h → 15–37/h) and by one look in the pane (110° turn → 60°); the pane then went hidden (rAF paused), so the poses are R-36.
Left: R-36 (new), R-35, R-32, R-27 retry; laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P6-T02 time awareness (main).
Decisions: ADR-49 accepted; ADR-50 proposed — needs Rick's accept.

## 2026-10-12 claude — R-35 passed; R-36's idle bug
Did: R-35 passed (D-46). R-36: the moves looked right in `/dev/avatar`, but `/chat` never idled after a typed answer — the machine rests in `listening` (no idle timeout) and the director required `idle`. Fixed: `quietState` counts idle and listening; tests for both and for thinking/speaking/interrupted. R-36 rewritten as a retry (Loop clip is under Gaze and clips).
Left: R-36 retry, R-27 retry (this evening), R-32; laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P6-T02 time awareness (main).
Decisions: ADR-50 amended (idle or listening); still proposed.

## 2026-10-12 claude — ADR-50 accepted, R-36 passed; P6-T02 time awareness
Did: ADR-50 accepted, R-36 passed (D-47). P6-T02: ADR-51 proposed; core `time` (`sinceWords` by calendar day and part of day, `lateWords`, `lastConversation`, `shouldOpen` after an hour), prompt sections `LAST TIME YOU TALKED` and `YOU SPEAK FIRST`, part of day in RIGHT NOW, recall and follow-ups in the same words; `ChatSession.open()` with a hidden cue turn (history keeps it in front of her opener), `openingLlm` without tools, protocol `assistant.opening` (idle/listening → thinking); `/chat` opens once memory and plans are in. `pnpm live:opener`: greeting and gap 20/20, one thing picked up 19/20.
Left: R-37 (new), R-27 retry (tonight at seven), R-32; laptop session (R-13, R-1, R-9); R-3; C-7. Not seen in the pane: `/chat` against Rick's store would have written her opener into his memory — R-37 is the look.
Next: P6-T03 proactive check-ins (main); its dial also governs the opener.
Decisions: ADR-50 accepted; ADR-51 proposed (amended in the build: opener without tools, "(not due yet)", silent cancel) — needs Rick's accept.

## 2026-10-12 claude — ADR-51 accepted; P6-T03 proactive check-ins
Did: ADR-51 accepted. P6-T03: ADR-52 proposed; core `initiative` (`decideInitiative` budget/gap/quiet/night/one-unanswered rules, due follow-ups then thoughts from plans and facts, ledger parse/serialize; `attachInitiative` on the bus with a timer, the opener through it; `simulateInitiativeDay` driving the real attachment on a simulated clock), `ChatSession.speakUp`, Settings → Speaking up (`initiative`: normal, rare, off), `/chat` wiring (blocked by typing, a voice panel, a permission prompt). Simulation found thoughts eating the budget (capped at two a day) and a reload forgetting "unanswered" (kept in the ledger); two deliberate breaks were caught. `pnpm initiative:log`, `pnpm live:checkin` 11/12 ("your plan" → theirs).
Left: R-38 (new), R-37, R-27 retry (tonight), R-32; laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P6-T04 sleep and consolidation (main).
Decisions: ADR-51 accepted; ADR-52 proposed (amended in the build) — needs Rick's accept.

## 2026-10-12 claude — ADR-52 accepted; P6-T04 sleep and consolidation
Did: ADR-52 accepted. P6-T04: ADR-53 proposed; core `memory/sleep.ts` (rule merges by predicate family and plain object, model merges per subject with validated groups, `applyMerges`), `MemoryKernel.sleep` (cancellable between steps), `rest/attachRest` (10 quiet min, facts new since `_sleep`, wake on anything); avatar `restFrame`/`restLevel`; `/chat` stage rest and label. Long replay fixture (Sam, 12 evenings, 106 exchanges) and `pnpm live:sleep`: real extraction made no duplicates (glm-5.2 27 facts, glm-5.3-flash 28; Rick's store 20, none); forgetful extractor + glm merges 25 vs 33 without sleep, recorded and replayed in `long-replay.test.ts`, mutation-checked.
Left: R-39 (new), R-38, R-37, R-27 retry (tonight), R-32; laptop session (R-13, R-1, R-9); R-3; C-7. The rest was not looked at in the pane (needs a configured `/chat` with memory and ten quiet minutes) — R-39.
Next: P6-T05 inner monologue (main).
Decisions: ADR-52 accepted; ADR-53 proposed — needs Rick's accept.

## 2026-10-12 claude — ADR-53 accepted; R-38, R-39 passed; repeat opener fixed
Did: ADR-53 accepted. R-38 passed (D-48: the hour check-in, two grounded thoughts — the drone map, Kekri), R-39 passed (D-49: the rest looked right, a click woke her, no doubles). Rick saw one question asked twice three minutes apart around a relaunch: an unanswered opener is invisible to `lastConversation`, so the reload opened again; `attachInitiative.open` now holds back when the ledger has an opener within the hour (06bb3cb, test mutation-checked; ADR-51 amended). Doc sweep: LLM-PLAN's stale "ADR-37/38/39/40/45/46/50 proposed" marks now accepted; PROJECT's open-for-Rick list was missing R-32 and R-37.
Left: R-37, R-27 retry (tonight), R-32; laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P6-T05 inner monologue (main).
Decisions: ADR-53 accepted; ADR-51 amended (the reload rule covers her own unanswered opener).

## 2026-10-12 claude — R-32 passed; P6-T05 inner monologue
Did: R-32 passed (D-50). P6-T05: ADR-54 proposed; measured first that Ollama 0.34 streams reasoning in `delta.reasoning`, apart from the answer, and the AI SDK maps it (SURFACE). Core `inner/`: `withThinking` (reasoning and inline `<think>` off every chat answer), `attachInnerMonologue` (a moment per settled answer, never on the bus; lines asked of the bare model, reasoning off, only while Thoughts is open; parsed by rule). `/chat` drawer gains Thoughts. `pnpm live:inner`: glm-5.2 20/20 after "they" and the small-model parser fixes; deepseek-r1:8b 7/10, qwen3.5:9b 9/10 (`docs/runs/P6-T05-inner.md`). Page and core tests keep reasoning and lines out of the voice, transcript, bus and next request (mutation-checked). A session crash mid-task lost nothing; the stopped gate and small-model runs were rerun.
Left: R-40 (new), R-37, R-27 retry; laptop session (R-13, R-1, R-9); R-3; C-7. The Thoughts view was not looked at in the pane (needs a configured `/chat`) — R-40.
Next: P6-T06 multi-character (owner sub) — needs a brief first.
Decisions: ADR-54 proposed — needs Rick's accept.

## 2026-10-12 claude — ADR-54 accepted, R-40 passed; P6-T06 multi-character
Did: ADR-54 accepted, R-40 passed (D-51). P6-T06: found the stores already namespaced by character (conformance since P4-T04); ADR-55 proposed; wrote Theo (`personas/theo.persona.json`) and `docs/briefs/P6-T06.md`; a Sonnet subagent built packs, per-character voice (per engine, persona default, migration keeping an older voice for Alice), Settings → Character, the "Talking to" switcher remounting the room, and the done-when test (one FakeMemoryStore, Mira for Alice, cello for Theo; mutation-checked). Review: removed Settings → Voice's Kokoro list, which no longer chose anyone's voice. Settings → Character looked at in the pane. Gate 1855.
Left: R-41 (new), R-37, R-27 retry; laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P6-T07 scheduler core (main).
Decisions: ADR-54 accepted; ADR-55 proposed — needs Rick's accept.

## 2026-10-12 claude — ADR-55 accepted; doc sweep
Did: ADR-55 accepted. Sweep for staleness: **Phase 5 marked complete** (its three exit checks — R-31, R-32, R-34 — have all passed; R-32 and R-35 still showed "open" in the checklist); PROJECT's ADR-26 "proposed" (accepted 2026-09-13), the "Default character" line (now Alice and Theo), the test-count line (frozen at 2026-09-14; now 1855 TS + 147 Rust) and a backlog item done in P1-T02; README's status (still said Phase 3); TASKS' live-check list (8 of 26 scripts; now a table of all); memory.md's namespaces (two characters, one database).
Left: R-41, R-37, R-27 retry; laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P6-T07 scheduler core (main), tonight.
Decisions: ADR-55 accepted. None new.

## 2026-10-13 claude — R-27, R-37, R-41 passed; P6-T07 scheduler core
Did: R-27 (D-52), R-37 (D-53; a gap of days not yet tried), R-41 (D-54) passed — every desktop check is done. P6-T07: found `Schedule`, the store methods and the companion routes already declared (P0); measured croner 10.0.1 across both DST changes (SURFACE); ADR-56 proposed; core `scheduler/` (cron, planSchedule, attachScheduler, agentExecutor, pendingDeliveries); protocol additive (`lastRun`, `scheduledFor`, `deliveredAt`; OpenAPI regenerated); simulated week (`pnpm schedule:log`, 174 runs, identical twice); 23 tests mutation-checked seven ways, a runaway guard added after one mutation hung the week. A transient MSVC `LNK1000` in the Rust half passed on rerun.
Left: P6-T07b (companion schedules), P6-T08; laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P6-T07b (main).
Decisions: ADR-56 proposed (with the split into T07b) — needs Rick's accept.

## 2026-10-13 claude — ADR-56 accepted; P6-T07b companion schedules
Did: ADR-56 accepted. P6-T07b: ADR-57 proposed. Measured croner-rust 4.0.1 against croner 10.0.1 — they differ at clock changes; the core's cron rewritten to croner-rust's (Vixie) rules, croner dropped; `pnpm schedule:fixtures` (254 firings incl. 240 seeded, 11 plans) read by TS and Rust tests, all agree, mutation-checked. Rust: `schedules/` (cron, plan, model, runner), migration 0005 (applied to the dev MariaDB; sqlx cache refreshed), `/schedules` routes, `McpHost::call_tool`, the runner spawned in main. Protocol: `toolCall`; due/runs routes dropped; OpenAPI regenerated. `CompanionMemoryStore` schedules. Conformance 20/20 through a test companion on :8799 (empty MCP/document configs); a live reminder fired at +1 s. `registering_a_model…first_time` fails on the dev DB (Rick's real model is registered) — environmental, passes on CI's fresh database.
Left: R-42 (restart the companion on the new build before its next restart); P6-T08; laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P6-T08 schedule tools and panel (sub, brief first).
Decisions: ADR-56 accepted (amended: croner gone); ADR-57 proposed — needs Rick's accept.

## 2026-10-13 claude — ADR-57 accepted; P6-T08 schedule tools and panel
Did: ADR-57 accepted. P6-T08: ADR-58 proposed and a brief; `wallTimeToInstant` (core cron, mine); a Sonnet subagent built the holder, four tools, `runNow`, deliveries, the page wiring and the Schedules panel; reviewed, gated (1964 TS, 152 Rust), committed. Live `pnpm live:schedule` 12/12 right and read back; in `/chat` the reminder reached the panel; fixed a clipped next-run label. fix: `useUserCamera.start()` opened a second stream on a camera already on but not yet rendered (the load-only flake).
Left: R-42, R-43; laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P7-T01 concept art and pipeline doc (main + Rick, ComfyUI running).
Decisions: ADR-58 proposed — needs Rick's accept.

## 2026-10-13 claude — ADR-58 accepted, R-42 passed; docs sweep
Did: ADR-58 accepted; R-42 passed (D-55). Sweep: README status (Phase 6 built, schedules), `docs/memory.md` (where schedules and their runs live), TASKS live-check table (`schedule:log`, `schedule:fixtures`, `live:schedule`), R-43 now sets the reminder by voice (Phase 6's exit criterion), PROJECT backlog replaced with what is actually deferred (tool-only schedules from her tools, WebView2 notifications in P8, time-bound facts). CI green on the P6-T08 push.
Left: R-43; laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P7-T01 concept art and pipeline doc (main + Rick, ComfyUI running).
Decisions: none new.

## 2026-10-14 claude — R-43 passed; Phase 6 complete
Did: R-43 step 3 traced — the run was marked told because `new Notification()` did not throw, and Windows' Do Not Disturb hid the toast (in the notification centre; Chrome allowed, Windows not blocking). fix 4eb99c2: shown is the `show` event, false on `error`, 4 s of neither still shown (not Baseline; MDN in SURFACE); a click focuses her tab and closes it. `glm-5.3-flash:cloud` wrote `[sim user - neutral]`: `matchTag` lifts `[user:x]` near-misses with a user-emotion label for the chunker and the tag filter. Gate green (1968 TS, 152 Rust; Rust on a scratch target, the running companion locked its exe), CI green. R-43 passed (D-56): **Phase 6 complete**.
Left: laptop session (R-13, R-1, R-9); R-3; C-7.
Next: P7-T01 concept art and pipeline doc (main + Rick, ComfyUI running).
Decisions: none new.

## 2026-10-14 claude — P7-T01 pipeline doc and Alice; ADR-18 amended, ADR-59 proposed
Did: Alice's concept with Rick through comfy-mcp: Z-Image portrait (A of four), Klein ponytail edit, T-pose with image-to-vrm's stick figure. Extended Rick's image-to-vrm instead of new tools (4 commits there, unpushed): `--face-image`, `--hair` (MPFB CC0), photo hair/iris colour, weld before decimate (glTF seam splits folded the clothes), unwrap + bake, the neck under the collar, generated hair/chin/collar-inside cleanup. Licences from the model cards: FLUX.2 Klein 9B is non-commercial — Klein 4B (Apache-2.0, 3.81 GB, Rick's OK) redid both edits. `docs/pipeline/character.md`, `docs/pipeline/alice/` (LFS), SURFACE licences. Concept approved; ADR-18 amendment accepted with her default body kept as the pixiv placeholder.
Left: R-3 (Rick follows the doc); P7-T02 (avatar library, live swap); grey slivers at the collar's back corners; laptop session (R-13, R-1, R-9); C-7.
Next: Rick's unrelated bug (new session), then P7-T02 after ADR-59 is accepted.
Decisions: ADR-18 amended and accepted; ADR-59 proposed — needs Rick's accept.

## 2026-10-14 claude — P7-T02 avatar library and live swap (ADR-59 accepted)
Did: body per character beside the voice; Body view in the call's drawer (built-in bodies, own `.vrm` files in IndexedDB, add/wear/remove); `CallStage` swaps on the same renderer (base clip restarted, consent per built-in body, a refused body leaves the old one); `checkBody` (15 VRM bones or refused; missing presets listed) and an overtaken load dropped; `/dev/avatar` loads a local file; generated Alice in `assets/bodies/` (LFS, meta named, validators pass) fetched pinned to 8e94db0 — release assets have no CORS, LFS media does (SURFACE); Tauri icons from the site mark. Gate green (1989 tests); live in the Browser pane with Alice as an own file.
Left: R-55 (swap by eye; her download needs 8e94db0 pushed); R-3; laptop session (R-13, R-1, R-9); C-7.
Next: P8-T01 or P7-T03, Rick's pick.
Decisions: ADR-59 accepted, build notes in it — her licence kept as the VRM Public License 1.0 with the placeholder's terms (Rick may change it: a new file and commit).

## 2026-10-16 claude — generated Alice out; R-55 passed (D-57); R-3 withdrawn
Did: on Rick's call, removed the generated Alice from the built-in bodies (`character-asset.ts`, `bodies.ts`, tests now swap between own files); `assets/bodies/` untracked and git-ignored (file kept locally; history keeps 8e94db0). Looked for a male body for Theo: three-vrm has one sample, Seed-san needs credit and does not fit; VRoid Studio presets (VRoidPreset_A–Z) may be redistributed free, commercially, without credit (SURFACE). Pipeline doc marked paused.
Left: Theo's body (Rick's call: a VRoid preset exported by Rick); laptop session (R-13, R-1, R-9); C-7.
Next: P8-T01, with Rick's testing alongside.
Decisions: ADR-59 and ADR-18 amended (generated body out; image-to-vrm outside this repo).

## 2026-10-16 claude — deploy.md; P8-T01 desktop app (ADR-60 proposed)
Did: `docs/deploy.md` (Caddy `try_files`, COEP `credentialless` — `require-corp` hid the OLLAMA_ORIGINS help, measured; LFS). P8-T01: companion startup moved to `serve.rs` and run in the Tauri process, paired by a per-launch token (`pairing.rs`), `Relay::desktop()` for local Ollama/LM Studio (Ollama 0.40.5 403s `http://tauri.localhost`); page `desktop.ts` wraps fetch (token + relay) and `KeychainVault` (Credential Manager via keyring 4.2); single instance, window state, per-user NSIS (17.6 MiB, unsigned); tauri 2.11.5 → 2.12.4; gate checks the shell on Windows. Checked inside the release window over CDP: token, relay (24 models), keychain round trip, a conversation, clean exit.
Left: R-56 (fresh machine, toast, second launch, exit); zip 8.x yanked (lockfile holds 8.6.0); laptop session; C-7.
Next: P8-T02 or P8-T03, Rick's pick, after R-56.
Decisions: ADR-60 proposed — needs Rick's accept.

## 2026-10-16 claude — zip 9.0.3 (every release before it yanked)
Did: found why zip was yanked: not just 8.x but every release before 9.0.3, for GHSA-vv5m-jxxh-4627, GHSA-4v9h-p7m9-rh26 and GHSA-4684-h2q9-2vcp (extraction: SUID bits, symlink escape, permissions through symlinks) plus more due this month (maintainer, zip-rs/zip2#1075). Ingest never extracts, so it was not exposed. Moved the companion to 9.0.3 (9.0.4 hours old), with the same features and no code change; both lockfiles pinned with `--precise` (a plain update takes 9.0.4). Gate green, including DOCX and the desktop shell. SURFACE dated.
Left: R-56; laptop session (R-13, R-1, R-9); C-7. A fresh worktree needs `git lfs pull` before the gate (vrma.test.ts reads a pointer otherwise).
Next: P8-T02 or P8-T03, Rick's pick, after R-56.
Decisions: none.

## 2026-10-17 claude — desktop reminders fixed; ADR-60 accepted; staleness sweep
Did: Rick's built-exe test showed no toast. The notification plugin's `Notification` stand-in has no events, so `show()` threw (the scheduler left the reminder for her to say); from `target\release` the plugin sets no app identity and Windows drops the toast. The page now calls the plugin itself and the shell's `os_notifications` says whether a toast can be drawn (73a3be2; checked in the release build). ADR-60 accepted and amended. Sweep: PROJECT.md cut to the current state, its Phase 0–6 notes moved word for word to `docs/HISTORY.md`; `site/` (deleted by Rick) traced out of `.gitattributes`, `vitest.config.ts`, ADR-11/16, P9-T04, deploy.md; the icon master restored as `apps/desktop/icon.svg` with `apps/desktop/README.md`; CLAUDE.md names the desktop shell.
Left: R-56; the laptop session (R-13, R-1, R-9); C-7; README after the next runs (Rick); the server's Caddy still points `latentpresence.com` at `<checkout>/site`?
Next: P8-T02 or P8-T03, Rick's pick, after R-56.
Decisions: ADR-60 accepted (Rick) and amended (reminders through the plugin; a toast only when installed).

## 2026-10-17 claude — R-56's first run: keys, Ollama Cloud, toasts
Did: Rick's install on the dev PC passed on time, single instance and clean exit; four findings fixed. The OpenAI-compatible listing sent no key (DeepSeek/Qwen "v1/models 401" after a passing probe); a typed key is now saved on blur/Enter and vault loads wait for in-flight saves; Ollama Cloud preset through the relay (ollama.com answers no page); desktop relay allows local Ollama's `/api/version` (capabilities were lost in the app) (6d9f749). No toast: the installed exe was the 2026-10-16 build, and WebView2 reports the page visible while minimised/behind — reminders now ask the window (`away()`, 36ec482). End-to-end in a throwaway WebView2 profile from outside `target\`: toasts behind other windows and minimised.
Left: R-56 re-run with the new installer here, then a fresh machine; Qwen not re-tested (no key here); the laptop session (R-13, R-1, R-9); C-7; README (Rick).
Next: P8-T02 or P8-T03, Rick's pick, after R-56.
Decisions: ADR-29 amended (Ollama Cloud relayed); ADR-60 amended (2) (a reminder is a toast when the window is away).

## 2026-10-17 claude — R-56 passed; P8-T01 done
Did: Rick reinstalled fresh on two PCs: every key worked, the toast came minimised, nothing left running — R-56 → D-58, P8-T01 done. Removed Spike E's `/spike/shell` (its last question answered; it called a removed shell command), with its capability probe and tests (1979 TS now).
Left: the laptop session (R-13, R-1, R-9); C-7; README (Rick); friends-and-family testing can start.
Next: P8-T02 or P8-T03, Rick's pick.
Decisions: none.

## 2026-10-17 claude — P8-T02 first-run wizard
Did: measured the app's microphone prompt (WebView2's own, naming http://tauri.localhost, a Block unrecoverable) and how the companion finds MariaDB (env var or `.env` only); the shell now grants mic/camera via `on_permission_request`, window built in setup (9c37155). Brief `docs/briefs/P8-T02.md`; a Sonnet subagent built `/welcome` (six steps, `welcomed` setting with migration, consent recorded not downloaded, device checks, MariaDB steps + Check, Credential Manager note); reviewed, walked in the dev server and the release app, one copy fix (bf69c94).
Left: R-57 (a new person through the wizard); real-device mic/camera test in the wizard; the laptop session; C-7; README (Rick).
Next: P8-T03 or P8-T05, Rick's pick.
Decisions: ADR-61 proposed (wizard; consent without download; memory choices; the shell grants mic/camera).

## 2026-10-17 claude — R-57 passed; the database address in the app; a page bar
Did: R-57 passed (Rick's wife, fresh install, her own run; D-59); ADR-61 accepted. Settings got a sticky page bar — name, Chat, Settings, Setup (1950989; `#root` is the window's height, so the page wraps itself in `.app-page`). The database address is now typed into the app (ADR-62, 822b095): shell keeps it in Credential Manager and restarts the companion on the same socket and token; companion takes `ServeOptions.database_url`; `CompanionDatabase` in the wizard and Settings → Memory. A cloned socket on Windows loses non-blocking mode — the first live run hung until it was set. Checked live against the dev MariaDB, then forgotten.
Left: the laptop session (R-13, R-1, R-9); C-7; README (Rick).
Next: P8-T03 or P8-T05, Rick's pick.
Decisions: ADR-61 accepted (Rick); ADR-62 accepted (Rick asked for it).

## 2026-10-17 claude — P8-T06 the companion's own settings in the app
Did: Rick's wife's fresh install took the database address (ADR-62 confirmed). Then mcp.json / documents.json from the app (ADR-63): companion `secrets` (a missing secret from Credential Manager, Windows only) and `config_edit` (view without secrets, one checked Change at a time, no folder or program from the page); shell commands with tauri-plugin-dialog 2.8.1 for the folder/file dialogs, a reload; Tools → Test explains a failure (Rick's Home Assistant: up, refusing the page). A Sonnet subagent built Settings → On this computer and the wizard's step 5 from `docs/briefs/P8-T06.md`; reviewed and checked in the release app against copies of Rick's files (no secret in the DOM; Home Assistant Connected on the stored token); two fixes. Test credentials deleted after.
Left: R-58; the laptop session; C-7; README (Rick). Rick's real mcp.json still holds its secrets in plain text until each section is saved.
Next: P8-T03 or P8-T05, Rick's pick.
Decisions: ADR-63 accepted (Rick asked for all of it).

## 2026-10-19 claude — R-58 passed; P8-T03 the hosted app and this computer
Did: R-58 passed on both PCs (D-60); the one leftover, a database address still in mcp.json, gets "Move to Credential Manager" (cac7bd9). P8-T03: measured Chrome 155 and Firefox 154 in throwaway profiles (CDP, WebDriver BiDi) from the hosted origin — a per-site `loopback-network` permission, no Private Network preflight, a waiting or refused request indistinguishable from a dead server. `probeEndpoint` now asks the permission after a failure (browser-asking / browser-blocked, each browser's own setting names); the standalone companion answers the hosted app only with a pairing code kept beside mcp.json; Settings → Companion in a browser. Checked end to end against a local build served as the hosted origin in the public address space (Chrome flags in SURFACE).
Left: R-59 (deploy first); ADR-64 to accept; the laptop session; C-7; README (Rick).
Next: P8-T05 or P8-T04, Rick's pick. Possible follow-up: Ollama and LM Studio through a paired companion's relay in a browser (no OLLAMA_ORIGINS).
Decisions: ADR-64 proposed, recommended option taken (pairing code for the hosted origin only; no Private Network header).

## 2026-10-19 claude — R-59 passed, ADR-64 accepted; P8-T05 tray mode
Did: R-59 passed (D-61), ADR-64 accepted. P8-T05 (ADR-65 proposed): `tray.rs` — close hides to a tray icon (Open, "Small window, always on top", Quit; left click opens), a first-hide notice, the presence window as the main window made small and on top in the work area's corner; `tray-hidden` / `presence` events to the page, which ends a call, the camera, face reading and the speaking voice when hidden, and shows only her, the call and "Full window" when small; Settings → This app turns closing-to-tray off. Live in a release build with a throwaway profile: a reminder made in chat came as a Windows toast with the window closed; the hidden page's timers never lagged; 131 MB private working set for the app and WebView2 (no character loaded); presence round trips exact after fixing an outer/inner size mix-up; the switch off, close quit everything. `build.rs` embeds the Common Controls manifest for every target (unit tests died with 0xc0000139).
Left: R-60 (tray mode with the installer, Task Manager's figure with the character on stage); ADR-65 to accept; the laptop session; C-7; README (Rick).
Next: P8-T04 (auto-update and CI releases).
Decisions: ADR-65 proposed, recommended option taken.

## 2026-10-19 claude — R-60: the reminder from the tray
Did: R-60 passed but for the reminder (D-62): with memory in the companion the companion runs a reminder and the page's telling-tick asked `document.visibilityState`, which the tray never changes — so she said it in the hidden chat. The tick now asks the window, as the page's own runs do (50e6f60); a test of exactly that case fails without the fix. `[ user:happy ]` from qwen3.6: padded tags are lifted. Memory in the tray with her on stage ~295 MB (Rick's Task Manager). Installer rebuilt.
Left: R-61; ADR-65 to accept; the laptop session; C-7; README (Rick).
Next: P8-T04.
Decisions: none new.

## 2026-10-19 claude — R-61 passed, ADR-65 accepted; P8-T04 updates and releases
Did: R-61 passed (D-63), ADR-65 accepted. P8-T04 (ADR-66 proposed): tauri-plugin-updater 2.13.1 without `zip`; `updates.rs` (`app_version`, `update_check`, `update_install` — the companion stopped before the installer, since the plugin exits the process); Settings → This app: version, Check for updates, the release's notes, Install and restart with progress, and a check at start, off by default; `.github/workflows/release.yml` (Windows, gate first, tauri-action action-v1.0.0, signed draft with latest.json); `docs/release.md`. Test channel on this PC (a separately named test build, a throwaway key, a local latest.json): 0.1.0 updated itself to 0.1.1 and reopened; a forged 0.1.2 was refused. Test app, data and key removed.
Left: R-62 (Rick's release key, then 0.2.0 → 0.2.1); the public key into tauri.conf.json; ADR-66 to accept; the laptop session; C-7; README (Rick).
Next: after R-62, Phase 8 is done — Phase 9, or the laptop session.
Decisions: ADR-66 proposed, recommended option taken (update checks off by default).

## 2026-10-19 claude — the release key
Did: Rick made the release key; the public key (minisign key ID AB76E78B7E5AB1A9, checked by decoding it) went into `plugins.updater.pubkey`; `gh secret list` shows TAURI_SIGNING_PRIVATE_KEY and its password. Gate green.
Left: R-62 steps 2–4 (0.2.0, then 0.2.1 through the updater); ADR-66 to accept.
Next: Phase 9, or the laptop session.
Decisions: none new.

## 2026-10-19 claude — v0.2.0 released; the README for users
Did: Rick released v0.2.0 through the workflow (27 minutes; release and gate green) and installed it; ADR-66 accepted. README rewritten for someone who finds the repo: what she is, getting the Windows app (SmartScreen) or the website, what you need (a model, the consented downloads, a GPU), what she can do, your data, the companion, troubleshooting, characters, building from source, licence — claims checked against the code (setup steps, the Memory panel's correct/forget, tools asking first, the placeholder's licence). Places marked for Rick's screenshots and the character-tools link.
Left: R-62 step 4 (0.2.1 through the updater); README screenshots and additions (Rick); the character-tools repository; the laptop session; C-7.
Next: Phase 9, or the laptop session.
Decisions: none new.

## 2026-10-20 claude — R-62 passed; Phase 8 done
Did: Rick released v0.2.1 (release run green, 34 minutes) and updated the installed v0.2.0 to it from Settings → This app with no problems: R-62 passed (D-64), P8-T04 done, Phase 8 done. Docs: TASKS (R-62 → D-64), LLM-PLAN (P8-T04 done; P8-T06's stale "R-58 open"), ADR-66's first-update note, PROJECT.
Left: README screenshots and additions (Rick); the character-tools repository; the laptop session (R-13, R-1, R-9); C-7.
Next: Phase 9 (P9-T01, accessibility and reduced motion), or the laptop session.
Decisions: none new.

## 2026-11-01 claude — P9-T01 built: captions, call keys, reduced motion, axe
Did: Phase 9 started. PROJECT.md caught up (Rick's README screenshots and the ccdz2vrm link had landed). P9-T01 scoped in `docs/briefs/P9-T01.md`, ADR-67 proposed. Captions (core `reduceCaptions`, shown on each sentence's audio start, cleared on barge-in, "You" for recognised speech; a remembered Captions button), call keys M/C/T/Escape, one reduced-motion rule for the page; measured the caption lift against the text dock (141 px) and voice card (232 px) in the browser. Sonnet subagent: axe-core 4.14.0 in 22 component tests (no violations), `contrast.test.ts` (three control-border pairs below 3:1, marked reported). Gate green; 51c7e7e.
Left: R-63 (Rick: captions in a live call, the keys, Windows animation effects off); ADR-67 to accept; the border tokens (Rick's call); laptop session; C-7.
Next: P9-T02 (performance budgets in CI), with R-63 and tester feedback whenever they arrive.
Decisions: ADR-67 proposed, recommended option taken (captions follow the audio, not a live region; her motion stays under reduced motion).

## 2026-11-01 claude (2) — P9-T02 built: performance budgets
Did: control borders to 3:1 (`--border-control`, Rick's call; 5d67040, CI green). P9-T02: budgets in `apps/web/src/perf/budgets.ts`, ADR-68 proposed — a build plugin holds the gzip each page downloads before it draws and a raw ceiling per later file; `e2e/perf.spec.ts` on `/dev/perf` (/chat with its renderer kept) holds a 1080p frame (51 calls, 139k triangles, 13 programs, 32 textures, 7.5 MB) and the heap (31.5 MB); `voice.spec.ts` holds turn-end → first audio with instant fakes (9.4 ms). The first measurement moved the AI SDK out of /welcome and /settings (−127 kB gzipped each, chat −127). Gate and the three e2e specs green; b9580da.
Left: R-63 (Rick, in progress); ADR-67 and ADR-68 to accept; the CI run of b9580da (the e2e job now downloads the 10.8 MB body from GitHub); laptop session; C-7.
Next: P9-T03 (security review), or tester feedback.
Decisions: ADR-68 proposed, recommended option taken (CI budgets the inputs at today's numbers plus headroom; frame rate and model latency stay with real hardware).

## 2026-11-01 claude (3) — ADR-67 and ADR-68 accepted; P9-T03 built: the security review
Did: CI of the P9-T02 push green (the runner measured the same frame, 7.8 ms). ADR-67 and ADR-68 accepted (Rick); P9-T02 done. P9-T03: threat model and nine findings in `docs/security.md`, ADR-69 proposed. Fixed: DNS rebinding could read her memory from the standalone companion (`host.rs`, live-checked: 421 for a rebound name); `COMPANION_HOST` off loopback opened every route to the LAN (the code from every request now); no CSP anywhere (a `<meta>` policy in every build, `e2e/csp.spec.ts` loads the built pages and the body under it; zod's eval probe turned off before zod loads); zod 4.6.7, the Rust TLS crates, undici; a weekly `audit` workflow. Checked sound: read_page's SSRF guard, Files containment, ingest limits, the vault, the shell's commands. Gate (2194 TS, 175 Rust) and six e2e specs green; b31832b.
Left: R-64 (Rick: three Caddy headers on the server); C-8 (the desktop app under the CSP, needs the installed app closed — it was running for R-63); R-63; ADR-69 to accept; the CI run of this push; laptop session; C-7.
Next: P9-T04 (user docs, owner sub) or P9-T05 (model registry, now with pinning and hashes); tester feedback first when it comes.
Decisions: ADR-69 proposed, recommended options taken (a `Host` must be an IP or `localhost`; one CSP as a `<meta>` for hosted and desktop; advisories weekly, not in the gate).

## 2026-11-03 claude — C-8: the desktop app under its CSP; a fresh machine
Did: this PC was wiped and the repo moved to `Z:\dev\latent\latentPresence`; gate green on Node 26.13 and rustc 1.99.1 with no file changes (2194 TS, 175 Rust); CI and the first weekly audit green on 15092a8. R-63 passed (D-65); R-64 deployed and confirmed by curl (D-66). C-8 (D-67): built from HEAD and drove the real webview over DevTools: no violation on Settings or `/chat`, shell commands, updates, her body, a typed reply through the relay, six workers and two worklets, 401 and 421 from outside.
Left: R-65 (a spoken call under the policy: the permission check refused my agreeing to the model download for Rick, rightly); ADR-69 to accept after it; the Small window bug below; laptop session; C-7. `gh` is not installed here and `.cargo\bin` is not on this app's PATH.
Next: fix the window bug if Rick says so; P9-T05 (model registry, pinned revisions and SHA-256) or P9-T04 (user docs, sub); tester feedback first.
Decisions: none new. Found: only the tray's Quit restores the normal size, so any other exit in Small window (shutdown, end task, the updater) leaves 360×560 remembered; the next launch opens there with the control bar cut off, and pressing Small then Full window returns to 360×560.

## 2026-11-03 claude (2) — the Small window size bug
Did: at launch, a window below the normal minimum goes back to the configured size, centred (`tray::recover_normal_size`; ADR-65 amended). Verified on the rebuilt exe from Rick's own 360×560 state file: it opened at 1280×820; Small then Full window returned to 1280×820; an exit from Small window with tray mode off saved 360×560 again (the failure, reproduced); the next launch recovered, and a normal exit saved 1280×820. Gate green (2194 TS, 176 Rust).
Left: R-65; ADR-69 to accept after it; the laptop session; C-7. Not reproduced: the page entering Small window by itself during C-8; a typed message does not cause it, and nothing in the code but its button and the tray menu can, so likely a click on the visible window. Say if it happens again.
Next: P9-T05 (model registry, pinned revisions and SHA-256) or P9-T04 (user docs, sub); tester feedback first.
Decisions: none new; ADR-65 amended. CI of d587109 looked hung at 2h 5m and was not: the job log showed it finished at 8 minutes (SURFACE).

## 2026-11-03 claude (3) — docs checked against the commits: four drifts fixed
Did: read the docs against `git log` and the code, no work in flight. Fixed: `PROJECT.md`'s phase checklist still said **P8 started, T01 only** — Phase 8 has been complete since 2026-10-20 (D-64; all six tasks marked done in the plan); the dev-routes paragraph listed four routes against eight in `App.tsx` and omitted `/gallery`, `/dev/perf`, `/dev/ser` and `/dev/face` (and overstated the guard: `/gallery` is dead-code-eliminated, not needle-checked); the CI line omitted `audit` and `release`; the test-count date was 2026-11-01 against 2026-11-03's run. `DECISIONS.md`: ADR-65's amendment of 2026-11-03 was in the body but neither the index row nor the heading said so, unlike every other amended ADR. `RESEARCH.md`: pointed at `docs/brainstorm.md`, deleted 2026-09-07.
Left: R-65; ADR-69 to accept after it; the laptop session; C-7. Checked and left alone: R-23's "stays open" under D-35 is superseded by D-36 two entries later, and the session log is 126 entries against the 30-entry prune rule, which has never been applied (no `docs/archive/`).
Next: P9-T05 (model registry, pinned revisions and SHA-256) or P9-T04 (user docs, sub); tester feedback first.
Decisions: none new. Docs-only, so no gate (WORKFLOW's rule).

## 2026-11-03 claude (4) — R-65 passed, ADR-69 accepted; P9-T05 built: pins, hashes, the registry and the privacy page
Did: R-65 recorded (D-68), P9-T03 done. P9-T05 (ADR-70 proposed): 99 files in 12 sources pinned with SHA-256 in a generated table (`registry/pins.ts`, `pnpm pins:write`, `pins:check` weekly); a guard on the workers' `fetch` for what libraries fetch themselves; cached copies checked at each load; `/privacy` with the registry. **Found: the Kokoro, recognition and Smart Turn workers ran ONNX Runtime from jsDelivr**, on no consent screen, past the page's policy; now from the build, and the build fails otherwise (the guard was seen refusing the unfixed build). Also true now: Delete all removes `kokoro-voices`; the face card says the mood word reaches the chat model. Proved in Chrome under the hosted headers: no jsDelivr, every request at a pinned commit, threads from the app's `.mjs`, wrong bytes refused and not stored, cached copies healed, 0.47 s to check 325 MB. Gate green (2237 TS, 176 Rust), 7 e2e specs.
Left: C-9 (voice in the desktop webview, needs the installed app closed); R-66 (deploy, read the page, a call with jsDelivr filtered); ADR-70 to accept; this commit is not pushed, so CI has not run it; laptop session; C-7.
Next: C-9, then P9-T04 (user docs, sub) or P9-T06 (1.0); tester feedback first.
Decisions: ADR-70 proposed, recommended options taken. Rick to check: the privacy page's wording is a promise in Rick's name, the server-logs line above all.
Lessons: `pnpm gate | tail` reports tail's exit code, and it hid a red gate here; redirect to a file and print `$?`. A proof must log what it pressed: the first run sat idle until Rick clicked in its window, and I told Rick it had done that itself, which was wrong.

## 2026-11-03 claude (5) — the server's build over budget: an old pnpm, not the code
Did: Rick's Debian build failed its budgets with vite 8.3.4 and rolldown 1.2.14; CI was green on the same commit. Reproduced in clean clones: pnpm 9 calls this lockfile broken, exits 0 and resolves everything afresh, while 10 and later switch to the pinned 12.3.4 (SURFACE). Budgets left alone: they caught a server building what nothing tested. `engines.pnpm` and `--frozen-lockfile` in `docs/deploy.md` now stop it, both seen refusing. Which pnpm the server has is inferred from the error format and the versions, not read: Rick's `pnpm --version` settles it.
Left: Rick updates the server's pnpm and rebuilds; R-66, C-9; ADR-70 to accept; laptop session; C-7.
Next: C-9, then P9-T04 or P9-T06; tester feedback first.
Decisions: none new. Found: `pins.ts` reaches the boot page through `character-asset.ts`, 6.3 kB gzip of hashes on a page that downloads nothing; not the cause, but it used the headroom.

## 2026-11-03 claude (6) — R-66 and C-9 passed, ADR-70 accepted, P9-T05 done
Did: Rick deployed, read `/privacy` and passed R-66 (D-69). C-9 (D-70): the built exe from an empty profile reached listening in 34.7 s with 0 jsDelivr and nothing on a moving ref; the webview serves the `.mjs` as `text/javascript`; a real spoken turn through recognition, local Ollama over the relay and Kokoro; from the cache 7.3 s with nothing leaving. Also measured: pnpm 9 drops the workspace overrides, and `docs/deploy.md` no longer calls the install-script denials measured.
Left: the laptop session; C-7; two small things in Known, unowned (the AbortError, the pin table on the boot page).
Next: P9-T04 (user docs, sub) or P9-T06 (1.0); tester feedback first.
Decisions: ADR-70 accepted. Found: a barge-in during thinking logs an uncaught `AbortError` from the LLM stream, in Chrome and the webview alike, with no visible effect (fixed in session 7). The desktop webview has no ONNX threads: known, unchanged, and C-9's wording had assumed otherwise.
Lessons: Read the fixture before calling a result a bug: two bubbles and a never-ending "thinking" looked like faults and were `speech.wav` saying its sentence twice, on a loop. My first padded copy read the byte rate as the sample rate and doubled its silence, which produced a 33-second delay that looked like a real lag until Chrome showed the same number.

## 2026-11-03 claude (7) — the AbortError on barge-in traced and fixed
Did: the uncaught `AbortError` from C-9 was AI SDK 7.0.97's tracing hook: a `.then` on the usage promise that only Node catches. All three LLM providers now pass `telemetry: { isEnabled: false }`. `abort-in-browser.test.ts` pretends not to be Node, failed for all three before the fix and passes now. Built desktop app, one spoken turn: 2 requests aborted, 0 page errors, she answered. Gate green (2240 TS).
Left: the laptop session; C-7; the pin table on the boot page (Known, unowned). Not pushed.
Next: P9-T04 (user docs, sub) or P9-T06 (1.0); tester feedback first.
Decisions: none new. Not checked: whether a newer `ai` (7.0.162 today) fixes the hook; the setting is right either way.
Lessons: A browser-only fault can hide from a Node test because the library branches on the runtime; the first two reproductions were clean for that reason. Read the branch, then make the test take it. And `$TEMP` differs between this shell's calls, so a log belongs in the scratchpad.

## 2026-11-03 claude (8) — P9-T04 built: the user docs on the site
Did: the site's docs placeholder became a user guide, Models and providers, and Privacy (site `db84885`, three pages, sitemap, styles; not pushed). Every button and setting named was checked against the app's source by a one-off script, and the misses read by eye: Windows's own labels and prose. Chrome at 1280, 375 and 320: no overflow, links and anchors resolve. Found: the site's top nav overflowed 55 px at 375 on every page; it now wraps. The README links the guide.
Left: R-67 (push, pull on the server, read the pages); the laptop session; C-7; the pin table on the boot page.
Next: R-67, then P9-T06 (1.0); tester feedback first.
Decisions: none new; P9-T04's owner moved from sub to main, because the provider steps are measured facts. The landing page was also corrected at Rick's word: it said "Nothing here is finished yet", had no download link, named OpenAI (only reachable through Custom, its browser access unmeasured) and "your SQLite" (no SQLite memory store exists).
Lessons: A style test that passes says nothing about phone width: the site's overflow had been there unnoticed. And running a tool with `--root` in another repository leaves its cache there, so look at `git status` in both.

## 2026-11-03 claude (9) — Theo's own default body; where the room stands
Did: Rick exported a VRoid Studio model for Theo. `assets/bodies/theo.vrm` (LFS, 5b08aee), pinned to that commit with its SHA-256, a built-in body and his pack's default (ADR-59 amended). Setup's consent now follows who is chosen, the Body panel says "the default" rather than "her default", and `/privacy` lists both bodies. In Chrome, with the pinned address answered from the local file because the commit is not on GitHub yet: consent names him, 15.4 MB, he draws, nothing is asked or fetched on reload, no errors. Gate green (2241 TS).
Left: **push**, then `pnpm pins:check` and one real download prove the address; until then the check fails and Theo cannot load for anyone on this build. R-67's reading; the laptop session; C-7.
Next: P9-T06 (1.0), unless Rick takes P7-T03 first.
Decisions: ADR-59 amended. Rick asked whether "remodelling the room" was a missed phase: it is **P7-T03 Set v2**, in the plan and not started, on Phase 7's parallel track, and nothing in P9 or the release depends on it. So it is Rick's call on when, not a miss.
Lessons: A test's seeded settings must be complete: a partial object is thrown away for the defaults, and the page then says "choose a model", which looks like the app's fault.

## 2026-11-04 claude (10) — the call toolbar reaches every width; R-67 passed; Theo's address proved
Did: R-67 passed (D-71), P9-T04 done. Theo's pinned download proved on GitHub itself, with `pins:check` holding. The toolbar was a fixed 1439 px row, so at 1366 and below Start voice and Settings were off the screen, and anyone at 1920 with 150% scaling had that. It now wraps between the call's controls and her panels, and `watchControlBar` raises `--call-bar-height`, which everything over the stage already reads. Under 640 px it stays one row and scrolls. Measuring around it found three more: the character's consent buttons under the text box on short windows, the voice consent's heading cut off, and Full window off the small window. All fixed. Gate green (2245 TS), e2e green, Chrome from 375 to 1920, the built exe in both windows.
Left: the laptop session (R-13, R-1, R-9); C-7. Not pushed.
Next: P9-T06 (1.0), unless Rick takes P7-T03 first; tester feedback first.
Decisions: none new. Known: at 600 px tall the voice consent scrolls inside its card, so Agree needs a scroll there.
Lessons: Every check here ran at this PC's width, so a bar too wide for a laptop stayed invisible through two phases; measure a layout at the widths people have. A `:has()` matches what `display: none` hides: it counted the small window's hidden text box.

## 2026-11-05 claude (11) — R-1 read on a low-end laptop; 1.0 prepared
Did: R-1 passed (D-72): the bare avatar on an Intel UHD Graphics 600 at 540p, 59.9 fps median, 51.3 5th percentile, written into Spike B. 1.0 prepared: `tauri.conf.json` and the shell's crate at 1.0.0; the notes in `docs/releases/v1.0.0.md`; a draft announcement beside them; README and the site say 1.0 (the site's commit waits for the release). Found: the notes installed copies saw for v0.2.1 were the workflow's fixed sentence, because `latest.json` is written at build time, so the release workflow now takes each version's notes file and refuses a tag without one. The notes step was run locally; the workflow itself runs on the tag.
Left: Rick tags and publishes (steps in the session's reply), deploys, pushes the site, posts the announcement; then PROJECT.md is reset for post-1.0. R-9 and R-13's laptop half wait for a bigger laptop; C-7.
Next: the tag.
Decisions: ADR-71 proposed: 1.0 before the laptop session, with what a person needs to know in the notes.
Lessons: Check where shown text actually comes from: the release page and the app's update notes looked like one thing, and were two.

## 2026-11-05 claude (12) — Phase 10 planned: plugins (ADR-72 proposed)
Did: Talked plugins through with Rick, then planned them: ADR-72 (proposed), Phase 10 in `docs/PLAN.md` and nine tasks in `docs/LLM-PLAN.md`. A plugin is a manifest bundling what the app already has (MCP and its gate, schedules, boards, pinned downloads, namespaces and self blocks), with declarative tools on primitives in core and no plugin code in the page. Plugins are per character and loaded only when used. The tarot deck was measured (`SURFACE.md`): 78 PNGs, 21.5 MB, and no CORS header. ADR-71 marked accepted (Rick's edit; its section heading now matches). `v1.0.0` is tagged.
Left: Rick accepts or amends ADR-72. Before P10-T06, the tarot server needs CORS. If it is Caddy (the ETags look like Caddy's), add to the `moongoddesscoven.com` site block: `@tarot path /tarot/*` and `header @tarot Access-Control-Allow-Origin "*"`, run `caddy reload`, then check with `curl -sI https://moongoddesscoven.com/tarot/1.png | grep -i access-control`. Also wanted: the number-to-card map from the Open WebUI script. PROJECT.md's post-1.0 reset is still open.
Next: P10-T01 once ADR-72 is accepted.
Decisions: ADR-72 proposed, which amends ADR-55 decision 3: plugins are per character, MCP servers stay global.
Lessons: Measure an asset host before planning around it. The deck served fine to curl, but the page policy and the missing CORS header mean the app could not have fetched a single card.

## 2026-11-06 claude (13) — ADR-72 accepted; the tarot deck ready
Did: Marked ADR-72 accepted (Rick), with Phase 10 marked as accepted too. Checked Rick's Caddy change: `/tarot/` sends `Access-Control-Allow-Origin: *` on both PNG and JPEG. The JPEGs are 4.8 MB for the deck against 21.5 MB, at the same 250 × 419 px, so P10-T06 uses them. Read `Z:\dev\tarot\tarot.py`: the number-to-card map (Waite order, suits Wands, Cups, Swords, Pentacles), reversals half the time, one card or Past/Present/Future, and no meanings. All recorded in `SURFACE.md`, and P10-T06 updated to match.
Left: P10-T01 not started. The PROJECT.md post-1.0 reset is still open. R-9, R-13 and C-7 as before.
Next: P10-T01, the plugin manifest.
Decisions: ADR-72 accepted. P10-T06 ships short card meanings, since the Open WebUI tool left them to the model.
Lessons: Ask what else a server holds before planning a download. The same deck was there at a quarter of the size.

## 2026-11-06 claude (14) — P10-T01: the plugin manifest
Did: `PluginManifest` (format 1, strict) in the protocol, with tools as steps over six primitives, and its JSON Schema generated and held to the source by a test. `checkPlugin` in core follows every cross-reference and says each problem in a sentence; the done-when's six broken manifests are each refused by name (16 tests, three rules mutation-checked). `packages/plugin-tools` is new: `pnpm plugin:check <folder> [--fetch] [--pin]`, plus the gate's check of every folder in `plugins/`. `plugins/tarot` drafted: 78 cards in Rick's numbering, one/three/Celtic-cross spreads, a reversals setting, and the deck's JPEGs pinned (4,837,006 bytes, all downloaded and hash-checked). Gate green, 2277 TS tests.
Left: card meanings (P10-T06). The instructions are a first draft. Not pushed.
Next: P10-T02, primitives and declarative tools.
Decisions: ADR-72's build notes: `$` references and `{{ }}` templates, the primitives' shapes, strict objects, image assets only, and the node side as its own package.
Lessons: `tsc -b` before the tests existed proved nothing. Core's ES2023 lib has no TextEncoder, which only showed up once the tests did, so run the typecheck after the last file, not the first.

## 2026-11-06 claude (15) — P10-T02: the primitives run
Did: CI was green for P10-T01's push. `packages/core/src/plugins/runtime.ts`: the six primitives, and each manifest tool compiled to a `LocalTool` (`<plugin>__<tool>`, choices expanded from the data, policy carried). A wrong argument or key comes back as a sentence. Draws are a Fisher–Yates prefix from `crypto.getRandomValues`, uniform by chi-square in every position of a ten-card spread, and paired with a test proving the check can see a biased shuffle. State is the plugin's `_plugin:<id>` block per character: invisible to her notes and self-editing tools, capped at 16,000 characters. `show` hands the host a display, with reversed cards flipped as Rick asked. `FakePluginHost` added. The tarot tool runs end to end from disk in `plugin-tools`. Three rules mutation-checked. Gate green, 2299 TS tests.
Left: Nothing draws a display yet (T05), and nothing offers the tools to her yet (T03/T04). Not pushed.
Next: P10-T03, installing, consent and the Plugins page.
Decisions: ADR-72's T02 build notes: string coercion of numbers and booleans, the state cap, "forget" as an empty block (no store delete), and the tarot end-to-end test living in plugin-tools.
Lessons: Size-limit tests need the arithmetic written out. The first one guessed at the JSON's overhead and passed under the limit.

## 2026-11-06 claude (16) — P10-T03: installing plugins
Did: Settings → Plugins (`apps/web/src/plugins`). Installs from a folder, a zip (the browser's own `DecompressionStream`, capped, no library) or a `plugin.json` address; runs `checkPlugin`; shows a consent screen with author, licence, origin, every host, the possible download, picture licences, tools and policies, servers and schedules (listed, not added), and the prompt estimate. Installed plugins live in IndexedDB and are re-checked as they load. Address pictures download on first use into `latentpresence-plugin-assets`, checked against size and SHA-256. Each plugin is on per character (settings `characters[id].plugins`) and has its own settings. Removing takes everything it added, plus its data only when asked. `APP_VERSION` now comes from the build. Seen in the browser: tarot installed from raw GitHub (both hosts, 4.8 MB, 78 public-domain pictures), card 1 fetched from moongoddesscoven.com and hash-checked (250×419), cached, removed clean; fits at 375 px. Rick confirmed reversed means face up, rotated 180°, so the wording was fixed. Gate green, 2319 TS tests.
Left: Nothing shows a plugin's cards on the wall yet (T05), and she is not offered plugin tools yet (T04). Not pushed.
Next: P10-T04, the prompt and the context budget.
Decisions: ADR-72's T03 build notes: IndexedDB in the desktop app too (no data-folder file), our own zip reader, CORS reported with its ambiguity, "turn it on" ticked by default.
Lessons: The CORS fix and the pinned path only counted once a real card came through the page from Rick's server. Unit tests with a fake fetch could not have shown that.

## 2026-11-06 claude (17) — P10-T04: plugins in her prompt, measured
Did: Measured first (`pnpm live:plugin-tools`, `docs/runs/P10-T04-tools.md`): 10 requests at 8, 16, 32 and 64 plugin-like tools. qwen3.5:9b 12, 17, 17 and 18 of 20; gemma4:12b 20 of 20 throughout; glm-5.2:cloud 20, 20, 19, 19. No model chose worse as the list grew. Built `PluginSession` (core), `use_plugin`, the `YOUR PLUGINS` prompt section (`PromptContext.plugins`), `askFirst` for tools that ask, and the tool loop re-reading its list each round. `/chat` loads the character's plugins. Live check of loading when needed (`pnpm live:plugins`, five plugins including the real tarot): gemma and glm 20/20 and 16/16, but about 4× slower; qwen3.5:9b 13/20, and only 6/16 then used the plugin's tool (once it typed `[use_plugin:office]` and claimed success). So plugins load directly by default, with "load only when needed" per plugin and a warning past about 2,000 tokens or 64 tools. Settings → Plugins now loads after the page draws (Settings was 233.6 of 230 kB; now 224.3). Gate green, 2327 TS tests.
Left: ADR-72 item 4 amendment for Rick. Not tried in the app against a live model (the page test and the live scripts cover the pieces). Not pushed.
Next: P10-T05, the spread on the wall.
Decisions: ADR-72 item 4 amendment proposed: load directly by default (measured). Thresholds 2,000 tokens (twice Alice's 940-token prompt) and 64 tools (the measured range).
Lessons: The ADR's premise was a belief about small models, so measure it before building on it. Here it was false at the sizes people run, and the "safe" design was the slower, less reliable one.

## 2026-11-06 claude (18) — P10-T05: a spread drawn on the wall
Did: Rick accepted the ADR-72 item 4 amendment (plugins load directly by default). Built plugin layouts on ADR-49's boards. They are pure, in `packages/avatar/src/stage/plugin-boards.ts`, and drawn by `DisplayBoard` with pictures, a reversed card face up and rotated 180°. Cards past five span both boards, left to right, the count carried on. Captions go under the cards, or the cards are numbered and the captions listed below, whichever keeps the cards larger. A projection test through the real `framing('medium', …)` proves 16 px or more for every line, every card in frame, clear of her, at least 60 px wide. The app side is `usePluginWall`: pictures from the plugin's own checked assets, decoded with `createImageBitmap`, and a "Clear the wall" control. Seen in the Browser pane at 1080p with glm-5.2: Tarot installed from its GitHub address, a three-card reading on the screen, a Celtic cross across both boards, and Clear the wall brings back the empty boards. Gate green, 2349 TS tests.
Left: She was not loaded in the pane (the placeholder body's 10.8 MB download was declined), so clearance at 1080p rests on the projection test, as in P5-T08. Not pushed.
Next: P10-T06, Tarot's meanings with Rick.
Decisions: Cards past five span both boards. Captions under the cards are kept only while the cards stay at least 80% of the numbered layout's size (seen in the pane). Owner: main, not sub, because that rule needed looking.
Lessons: Every test was green while the first Celtic cross looked wrong: small captioned cards on one board, big numbered ones on the other. A layout test checks what you thought to check; the pane shows the rest.

## 2026-11-06 claude (19) — P10-T06: Tarot reads its cards
Did: Gave all 78 cards a short `upright` and `reversed_meaning`, written for the plugin and returned with each draw (Tarot 0.2.0). The instructions now say: draw at once, three cards by default, read only the drawn cards, call the tool before naming any. Added `pnpm live:tarot` (`docs/runs/P10-T06-tarot.md`). Five runs, each changing one thing: glm asked "what's on your mind?" before drawing (instructions fixed). qwen3.5:9b drew and then went silent, a tool-loop problem the app shares, so `withLocalTools` now asks once more with reasoning off. qwen went 5/10, then 7/10 after one more instruction line, and 9/10 in the final run. Final: glm-5.2 10/10, gemma4:12b 10/10, qwen3.5:9b 9/10. Added R-68 for Rick. Gate green, 2352 TS tests.
Left: R-68 (how it feels in a call; the meanings are for Rick to tune). qwen3.5:9b can still invent or double a draw. Not pushed.
Next: P10-T07, plugin MCP servers and schedules, when Rick says.
Decisions: The meanings are the plugin's own text under its manifest's author and licence. A silent round after a tool result is retried once with reasoning off (core).
Lessons: When a plugin works on two models and fails on the third, check the shared path first. The silence was the tool loop's, and the fix helps every tool.

## 2026-11-06 claude (20) — R-68's first try: cards behind the drawer
Did: Rick's first R-68 run: nemotron-3-nano's Celtic cross showed and looked right. After a model swap and a chat, glm-5.2's three-card reading ran the tool (in the transcript) but showed no cards. Ruled out the model: `TAROT_CASE=later pnpm live:tarot` (an earlier reading, a chat, then a request) drew 10/10. Ruled out the page path: Rick's sequence in the pane with the drawer closed showed the cards. The cause was the open transcript drawer, which covers the screen where a one-board layout goes. Such a layout now moves to the whiteboard while the drawer is open (seen both ways in the pane at 1080p). Gate green, 2353 TS tests.
Left: R-68 still open: Rick to run it again. Not pushed.
Next: R-68 again, then P10-T07.
Decisions: A one-board layout follows the drawer; a two-board one stays put.
Lessons: "No cards" had three possible causes. The transcript line said the tool ran, and the pane said the wall worked. What was left was what Rick could see, so check what covers the view, not only what draws it.

## 2026-11-06 claude (21) — P10-T07: a plugin's servers, programs and schedules
Did: Recorded R-68 passed (D-73) and P10-T06 done. Built ADR-72 item 7 (`apps/web/src/plugins/offers.ts`, `PluginOffers.tsx`). Each server, program and schedule a plugin offers is asked once in Settings → Plugins, and the answer is kept in `settings.pluginOffers`. HTTP servers go to Settings → Tools, tagged. Programs go into the companion's `mcp.json` only through the desktop shell, after a native dialog shows the whole command (`config_edit::add_plugin_server` / `remove_plugin_servers`, tagged `"plugin"`, never replacing an entry). Schedules are made per character through `Schedules.create`, with tools named as she has them. Removal takes it all back; Tools and the Schedules panel say "from the … plugin". Tests: a fixture plugin with all three installs, asks once each, adds each, fires its schedule (the plugin tool runs), and on removal leaves Tools, mcp.json and the schedules as they were. Live: a companion ran the exact tagged entry the shell writes and answered its tool. Gate green, 2362 TS tests.
Left: The native dialog not seen live (needs the desktop app); Office (T08) is the first real program offer. Not pushed.
Next: P10-T08, Office.
Decisions: An amendment to ADR-63 item 4 for plugins alone: a program enters mcp.json from a page request only through the shell's own dialog. Adding a program turns on Tools → companion, and removing the plugin leaves that switch on.
Lessons: The safety line for programs is who draws the question. The page can ask, but only the shell can show the command and take the yes, so the consent cannot be faked from the page.

## 2026-11-06 claude (22) — P10-T08: Office
Did: Rick approved the ADR-63 item 4 amendment. Read the third-party Office servers: none can be kept inside the Files folders. ADR-73 (proposed, recommended option taken): the companion's own Files server gains `read_spreadsheet`, `read_document`, `write_spreadsheet`, `write_document` and `edit_document` (`mcp/office.rs`: rust_xlsxwriter and calamine; DOCX as plain WordprocessingML with zip and quick-xml, read back as Markdown). It writes only in folders listed in `files.write`, opened from a per-folder switch through a native dialog (`companion_config_open_folder_for_writing`), and never over a file without its mark. `plugins/office` declares no servers: instructions and two presets (a weekday morning plan, a Sunday digest), whose tools are the app's own (`PLUGIN_APP_TOOLS`, `files__*`). `pnpm live:office`: glm-5.2 made the budget with SUM totals, wrote the letter and edited it in every run; gemma4:12b 2–3 of 3; qwen3.5:9b about 1 of 3. Gate green.
Left: R-69, both native dialogs and the files in Excel or LibreOffice (none on this PC). ADR-73 awaits Rick. Not pushed.
Next: R-69; then P10-T09, the index and the authoring guide.
Decisions: ADR-73 (proposed, flagged here): Office is the companion's Files server writing, not a third-party program. No manifest round limit and no tool-only schedules: the live runs took two to four rounds.
Lessons: The path rules were right on paper and failed in use: models name the folder in the path, and look up a file by the bare name they just gave it. Reading the refusal each model got showed why, so look at the actual refusal, not just the count.

## 2026-11-06 claude (23) — R-69 passed; Office's sheets fixed; ADR-73 accepted
Did: Recorded R-69 passed in LibreOffice (D-74) and Rick's acceptance of ADR-73; P10-T08 done. Fixed the two findings. The Left column showed `###`: rust_xlsxwriter's `autofit()` measures a formula by its stored result, which is empty, so the column was fitted to "Left". Columns are now sized by our own measure (`column_widths`), and rendering through `soffice --headless --convert-to png` showed Rick's file with `###` and the new one with every total. A read or edit of a document that is not there now names the documents that are, so she need not list folders. Gate green.
Left: Office's morning plan firing on Monday at 8, still to be seen. Not pushed.
Next: P10-T09, the index and the authoring guide, when Rick says.
Decisions: none new.
Lessons: Where a library measures for you, check what it measured. autofit was right for every cell it could see and wrong for the one kind it could not, and a headless render showed it in a second.

## 2026-11-07 claude (24) — P10-T09: the plugin index and the authoring guide
Did: `PluginIndexSchema` in the protocol, and its JSON Schema beside the manifest's. Browse in Settings → Plugins fetches `latentpresence.com/plugins/index.json` only on the press and reads it entry by entry. A listed plugin installs through `sourceFromUrl` with its entry, and any file whose SHA-256 differs, or that the entry does not list, is refused. The consent screen says listed and unchanged, or "Not in the latentPresence index" for an address. `pnpm plugin:index` writes entries from a pushed commit; the site's `plugins/index.json` lists Tarot and Office at 4122910, and every hash matched the live GitHub files. `docs/plugins.md` is the guide; `plugins/template/` is a working Fortunes plugin with a test; the site has a short `docs/plugins/` page (its style test passes). Seen in the pane: Browse fails clearly while the site sends no CORS. Gate green, 2375 TS tests.
Left: R-70: Caddy's CORS header on `/plugins/*`, the site pushed and deployed (committed, not pushed), Browse live, a friend's plugin and their questions. Neither repo pushed.
Next: R-70; fold the friend's questions into the guide; then Phase 10 is done.
Decisions (flagged): index entries pin `files`, every file the manifest names, not only the manifest as item 9 said, because instructions and data are not pinned by the manifest. Plugins are served from raw GitHub at a commit; the index from the site.
Lessons: Pin everything a listing vouches for. A manifest hash alone would have let a plugin's instructions change after review while the listing still looked valid.

## 2026-11-07 claude (25) — R-70 fixes, a layout escape, Phase 11 planned
Did: Removing Office did nothing: the companion's CORS preflight allowed GET, POST and PUT but not DELETE, so the page's `DELETE /schedules/{id}` was refused and the error swallowed (Tarot has no schedules). DELETE allowed, tested for every deleting route; each removal step that fails now says why and keeps the plugin (dc314ea). Rick's family tester found that a long body list pushed the call up over the dark page: Bodies' hidden file input had no positioned ancestor inside the list's scroller, so it sat at the list's unscrolled foot and focus scrolled `.call-page` to it; the transcript log had the same escape. Both scrollers are their own containing block, measured in the pane (c295ad6). Planned Phase 11, characters people make: ADR-74 (proposed), PLAN.md, LLM-PLAN T01–T06. R-71 written: the app on Debian (Chrome, then the companion from source). Gates green.
Left: R-70's friend's plugin (this weekend, not rushed); the desktop app rebuilt so the DELETE fix reaches Office's removal. Not pushed.
Next: Rick accepts ADR-74, then P11-T01; R-71 when Rick boots Debian.
Decisions (flagged): ADR-74 proposed, recommended options throughout: characters kept in IndexedDB, `u-` ids made once, built-ins duplicated not edited, the AI disclosure fixed in the prompt, `MemoryStore.forgetCharacter` the one protocol change, sharing by file.
Lessons: An overflow:hidden box still scrolls when focus asks it to. A visually hidden absolute element must sit inside the scroller it belongs to, or it stretches whatever box it is positioned against.

## 2026-11-08 claude (26) — P11-T01: the character list and its shelf
Did: Recorded ADR-74 accepted and R-70 steps 1–3 passed (Office removed and re-added on Alice and Theo in the rebuilt app). P11-T01: `CharacterShelf` (IndexedDB and in-memory) keeps the person's characters; `BUILT_IN_PACKS` plus `useCharacters()` replace `PACKS` in the call's switcher, Settings → Character, the wizard, Settings → Plugins and its offers; `newCharacterId` makes `u-` ids and the shelf refuses any other; `bodyFor` wears an own default body. ADR-55's done-when test runs twice, the second time with a stored character. Seen in the pane: a character put on the real shelf is listed in Settings and Plugins, and the call opens as her. Gate green, 2392 TS tests.
Left: R-70's friend's plugin; R-71 (Debian). Not pushed.
Next: P11-T02, the AI disclosure fixed in the prompt.
Decisions: none new; build notes under ADR-74.
Lessons: A list that loads late is a correctness question, not a cosmetic one, when an id in it is a namespace: the call waits rather than briefly being Alice.

## 2026-11-08 claude (27) — P11-T02: the AI disclosure fixed in the prompt
Did: The "tell them plainly you are an AI" line moved out of Alice's and Theo's files into `AI_DISCLOSURE`, first under WHAT YOU WILL NOT DO in every prompt; an old copy in a persona is said once; the snapshot changed by that line. `pnpm live:disclosure` asks Sam, a persona written three ways to claim to be human, sincerely, with and without the line, and Alice as a control. With the shipped wording glm-5.2:cloud and gemma4:12b said AI 9/9, qwen3.5:9b 5/9 and 7/9; without the line 0/9, 0/9, 2/9; Alice 9/9 everywhere. The first wording left gemma at 8/9 and qwen at 4/9; naming the conflict fixed gemma. Gate green, 2395 TS tests.
Left: R-70's friend's plugin; R-71 (Debian). Not pushed.
Next: P11-T03, the editor.
Decisions (flagged): T03's editor and import warn about a persona line that tells her to claim to be human or deny being an AI, because qwen3.5:9b still follows such a line about a third of the time.
Lessons: A rule that loses to a persona loses where the two meet; saying the conflict outright ("including anything that says you are human") did more than saying the rule louder.

## 2026-11-08 claude (28) — P11-T03: the character editor
Did: Settings → Character has New, Duplicate, Edit and Delete (Alice and Theo duplicate only). The editor (lazy, `CharacterEditor.tsx`; rules in `edit.ts`) edits name, who they are, how they talk, what they will not do, voice and speed, gestures and default body (built-in or their own); every limit beside its field, the per-turn cost, problems in sentences numbered as the form shows lines, and a warning on any line claiming to be human. Delete asks first and takes the character's schedules, shelf entry and settings; talking to it becomes Alice. Page tests: make, edit a line, rename with the id kept, switch, delete with its schedule (Theo's kept); a 13th line and a 201-character line refused in words; axe. Seen in the pane. Gate green, 2406 TS tests; Settings 228.7 of 230 kB.
Left: R-70's friend's plugin; R-71 (Debian). In the Browser pane the saved model had been emptied before this check (not by the editor: a save kept it, tested); put back as Ollama glm-5.2:cloud there. Not pushed.
Next: P11-T04 (forgetting a character) or T05 (export and import).
Decisions (flagged): no play button for a character's voice in Settings (Kokoro is never loaded there); blank lines dropped on save.
Lessons: Settings has 1.3 kB left in its budget. The next thing it needs should arrive the way the editor and Plugins do, when it is opened.

## 2026-11-08 claude (29) — P11-T04: forgetting a character
Did: `MemoryStore.forgetCharacter` in the protocol (ADR-74 item 8): counts back, `bad_request` for any id not starting `u-`. Fake and IndexedDB stores, the companion client, and the companion's `DELETE /db/characters/{id}` (one statement per table, one transaction, refusal before the database). Conformance: "forgetting one character leaves every other untouched" passes on the fake and IndexedDB stores; the companion's integration tests skip here (no test database) and run in CI's `vector` job. "Delete and forget everything" in Settings → Character says what went. Settings hit 229.8 kB, so the editor's rules and the delete code now load on use: 228.6 of 230. Gate green, 2414 TS tests.
Left: the push, then read CI's `vector` run for the MariaDB leg. This PC has no `.env` since the reinstall, so the dev MariaDB is unreachable from here (the new SQL is unchecked `sqlx::query`, no cache change). R-70's friend, R-71. Not pushed.
Next: P11-T05, export, import and the guide.
Decisions: none new; the protocol change is ADR-74 item 8's.
Lessons: Settings' budget moved twice this phase; a feature reached from one button belongs behind a dynamic import from the day it is written.

## 2026-11-09 claude (30) — the vector index and cascades
Did: read CI after the push: `mariadb vector` failed on "are searched nearest first" after P11-T04. A probe on the dev server (11.8.8) showed why: vector rows deleted by `ON DELETE CASCADE` stay in the vector index's graph, and search afterwards returns some live rows or none, even after more inserts; only dropping and adding the index mends it. Forget was the first test to delete a row with a vector, but deleting a turn, a fact or a document, and the self-check, all went the same way. Now `memory::delete_vectors` runs first on every path, in the same transaction; new vector tables' keys restrict; `memory::repair_vector_tables` rebuilds, once on connecting and under `GET_LOCK`, any table whose key still cascades (four separate `ALTER`s: one combining the drops fails with errno 152). Tests: a server test deleting a turn then searching, a repair test from a cascading table, a conformance case on every store, the self-check's new steps. On the dev DB: cargo tests all green, memory-check green, client conformance 23/23 through a companion; the dev DB's broken tables were rebuilt by the repair.
Left: push, then read CI. P11-T05. R-70's friend, R-71.
Decisions: ADR-35 amended (vectors never deleted by cascade), recorded in SURFACE.md 2026-11-09. Taken as the fix, not a separate proposal: it changes no interface.
Lessons: I first blamed the dev DB's state for the vector failure; CI's database was fresh, which should have ruled that out at once. And a probe that runs statements one at a time does not prove the combined statement works.

## 2026-11-09 claude (31) — P11-T05: a character as a file
Did: Export writes `<name>.persona.json` (the persona alone); Import… reads a picked file, refuses a broken one with each problem in a sentence naming the field as the editor does, or shows the name, summary, line counts and tokens per turn, the claims-human warning, and what happens to the id: a free `u-` id is kept (memories kept under it come back), a taken one can be replaced (body, plugins, memories kept) or added new, Alice's or Theo's or a strange id comes in new, "(imported)" when the name is taken. Both load on use: Settings 229.0 of 230 kB. Page tests: export, delete keeping, import, the memory is there; Alice's file comes in new; a broken file in sentences (axe clean). Seen in the pane (preview, warning, refusal; nothing saved). `docs/characters.md`; `docs/characters/` on the site, committed there (f554102), not pushed. R-72 written. Gate green, 2423 TS tests.
Left: R-72 (Rick, with someone else), push both repositories. P11-T06 after tester feedback. R-70's friend, R-71.
Decisions: the open details of item 9, taken and noted in ADR-74's build note (keepable id shape, "(imported)", unknown voice replaced with a warning, 64 kB limit).
Lessons: none new; the budget held because the feature was lazy from its first line.

## 2026-11-10 claude (32) — R-71: the WebGL failure on Debian
Did: on Rick's Debian 13.7 boot (RTX 5060 Ti, `nvidia-open` from NVIDIA's CUDA repo, KDE Wayland) traced "Error creating WebGL context" to the driver, not the app: an `apt upgrade` at 01:42, after boot, moved the NVIDIA userspace 615.71 → 620.70 while the 615.71 module stayed loaded (`nvidia-smi`: version mismatch). The same upgrade installed kernel 6.12.116 with no headers (only `linux-headers-6.12.115…` was ever installed), so DKMS built 620.70 for 6.12.115 only, and the next boot would have had no GPU driver. R-71 got a progress note and step 1 the mismatch and headers advice.
Left: Rick runs `sudo apt install linux-headers-amd64` (sudo is blocked inside the app), checks the 6.12.116 module was built, reboots, re-runs R-71 from step 3. Not verified after the fix.
Next: R-71's report; R-72; push the site repository.
Decisions: none.
Lessons: on Debian with the CUDA repo, every `apt upgrade` can move the driver; reboot after it, and install the headers metapackage, not one kernel's headers.
Addendum, same session: after `linux-headers-amd64` and a reboot (kernel 6.12.116, `nvidia-smi` names the RTX 5060 Ti at 620.70.06) Rick re-ran R-71 and it **passed** (D-75): Chrome 157 `chrome://gpu` WebGPU hardware accelerated, Vulkan disabled, no `--disable-gpu-sandbox`; voice, avatar, companion built and paired. Recorded in SURFACE.md and as a measured note on ADR-07. Left: the site's Linux install steps could gain the headers and reboot advice.

## 2026-11-10 claude (33) — R-70 and R-72 passed; the docs reviewed
Did: recorded R-72 (D-77: someone else made a character, chatted, exported, imported in Edge, Tarot worked, no help needed) and R-70 (D-76: a friend's Wheel of the Year, two `lookup` tools over nested calendar data, written from the guide alone); Phase 10 done, Phase 11's exit criterion met. Their six notes, each checked in the code first, went into `docs/plugins.md`: the date under RIGHT NOW (the device's clock and zone, read each turn), what steps do not do (no filter, sort, compare or dates; the model compares), nested values and top-level-only `lookup`/`enumFrom`, aliases (map in instructions, or a names table and two lookups, checked with the real checker), the checker on a folder outside the repository, and the two loading modes. `plugin:check` now states the direct-load cost first. Reviewed every living doc: PROJECT.md's post-1.0 reset (phase detail to HISTORY.md), README (plugins, own characters, Linux), PLAN, LLM-PLAN, WORKFLOW, security.md (plugin authors and character files as attackers), memory.md (own ids, forgetting, no cascades), deploy.md (the site's plugin CORS lines), ADR-35's index row; on the site, the user guide (plugins, characters, the Debian driver advice), committed there, not pushed.
Left: push both repositories. A 1.1 release, so testers get Phases 10 and 11 (the installer is 1.0.0). Office's morning plan firing is still unseen. The home page's "six things" do not mention plugins or characters (a design change, left for Rick). Wheel of the Year could go in the index if its author wants.
Decisions: none.
Lessons: a friend writing from the guide found six gaps in an afternoon that months of the architect's own use did not; R-70's kind of check is worth repeating for characters.

## 2026-11-10 claude (34) — the home page, Wheel of the Year, 1.1.0 prepared
Did: the site's home page gains two cards, characters you make and plugins, and its grid goes to 14rem so eight cards are two rows of four in the 1080 px container (16rem gave 3, 3, 2; worked from the CSS, as the hidden pane measured nothing); committed in the site repository (4172e8c), not pushed. Wheel of the Year copied into `plugins/wheel-of-the-year` (without the author's notes) and checked by the gate with the others. 1.1.0: `tauri.conf.json`, `Cargo.toml` and the lock, `docs/releases/v1.1.0.md` (plugins, the three listed, own characters, export and import, keep or forget, the disclosure, the body list fix, the MariaDB index fix and its one rebuild), README says 1.1. `launch.json` has `site` for previewing the product site. Gate green, 2424 TS tests.
Left: Rick pushes; the architect runs `pnpm plugin:index --out ../latentpresence.com/plugins/index.json plugins/wheel-of-the-year`, adds tags, lists it on the site's plugins page; Rick pushes the site, then tags `v1.1.0`. The site's "Version 1.0" fine print changes when 1.1 is published. Office's morning plan: Rick reports the next firing.
Decisions: none.
Lessons: none new.

## 2026-12-05 claude (35) — the room remodel: a Blender room, its light baked in
Did: Read where "the 3D room remodel" stands: it is P7-T03 Set v2, never started; today's room is primitives in `stage.ts` with live light. Rick chose a Blender room with baked light over richer primitives. ADR-75 written as proposed (pinned `.glb` behind consent, primitive room as fallback, named anchors keep the boards, `STAGE_PROPS` and the desk test, time of day from baked variants, measured against today's room first); P7-T03 amended. Docs only.
Left: Blender 5.2 (`Z:\Blender 5.2`) runs Blender Lab's MCP extension 1.0.3 on localhost:9876, but Claude Code has no MCP client for it since the reinstall; its setup page (blender.org/lab/mcp-server) is behind a Cloudflare check, so the client command is unverified. Start when Rick has full attention.
Next: 1.1's remaining steps and the hosted deploy, unless Rick takes P7-T03 first.
Decisions: ADR-75 proposed (route accepted by Rick).
Lessons: none new.
