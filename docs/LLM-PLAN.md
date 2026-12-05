# latentPresence — LLM execution plan

Same phases as `docs/PLAN.md`, broken into tasks an agent can pick up cold. Read `PROJECT.md` first to find the current phase and next task. Do not read this whole file; jump to the current phase.

Task format
- **ID** `P<phase>-T<nn>`. Stable; never renumber. Add new tasks at the end of a phase.
- **Owner** `main` (the architect writes it directly), `sub` (delegated to a subagent the architect runs, to save architect context), or `human` (Rick: art, accounts, server). `aider` appears only on tasks that historically went through that lane; it is retired — `docs/WORKFLOW.md` says why.
  **The split is not about size.** `sub` is for work a competent implementer could get right from the brief and the repo alone. `main` is for work whose correctness depends on a fact that has to be measured, read out of a dependency's source, or decided — because that fact-finding *is* the task, and a brief that contains it has already done it.
- **Depends** task IDs that must be done first.
- **Done when** acceptance criteria; the reviewer checks these, not the prose.
- Status lives only in `PROJECT.md` and the session log, never here.

Conventions for all tasks
- Interfaces in `packages/protocol` change only in `main`-owned tasks.
- Every provider gets a `Fake*` implementation and a unit test. Tests land with the code.
- Every new className gets its rule in `theme.css` in the same commit (ADR-15).
- `pnpm gate` green, then commit with message `P1-T03: <summary>`. Never commit red.

---

## Phase 0 — Foundations and spikes

### P0-T01 Monorepo scaffold — owner: main
Create the layout in ADR-11 with pnpm workspaces, Vite + React 19 + TypeScript strict in `apps/web`, empty packages with `package.json` and `tsconfig` project references, oxlint, Vitest, a cargo workspace in `companion/` with an `axum` hello server, `LICENSE` (Apache-2.0) and `NOTICE`, `.editorconfig`, `.env.example` with `DATABASE_URL`. Root `pnpm gate` chains `tsc -b`, oxlint, vitest, vite build, `cargo fmt --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test --workspace`, in CI order; `gate:app` and `gate:rust` run half each. CI workflow on `ubuntu` and `windows` runs the same commands the README gives a contributor.
Done when: `pnpm install && pnpm gate` succeeds from a clean clone on Windows; CI green.

### P0-T02 Protocol package — owner: main
`packages/protocol`: zod schemas and TS types for `LLMProvider`, `STTProvider`, `TTSProvider`, `EmbeddingProvider`, `OmniProvider`, `MemoryStore`, `AvatarRenderer`, `AffectState`, `UserAffect`, `ConversationEvent`, `ToolCall`, `Schedule`, plus capability flag objects. Companion HTTP/WS API schema (`/health`, `/db/*`, `/ingest/*`, `/mcp/*`, `/schedules/*`) as zod.
Done when: package builds, exports documented in its README, one test per schema round-trips a sample.

### P0-T02b Design system — owner: main
`apps/web/src/theme.css` with the ADR-15 tokens (latentbeats base, teal accent, `--on-accent`), base typography, scrollbar treatment, button, panel, input, pill and drawer primitives, focus-visible rings. Port `theme.test.ts` from latentCreate (className coverage, computed prefixes, stale exemptions) and add a test that no colour literal (`#`, `rgb(`, `hsl(`) appears outside `:root`. A `/gallery` dev route renders every primitive in every state for click-through and later Playwright screenshots.
Done when: both tests green in the gate; Rick's click-through of `/gallery` passes; tokens documented at the top of `theme.css`.

### P0-T03 Site skeleton and deploy script — owner: aider (done; that lane is retired)
`site/` static pages in the latentbeats.com structure: `index.html` (landing with the same sections: hero, story, features, how it works, privacy, footer), `docs/index.html` (placeholder), `feedback/index.html` + `feedback.js` (posting to `/api/feedback` with `source: "presence"`), `css/style.css` with the ADR-15 tokens, favicons, `site.webmanifest`, `robots.txt`, `sitemap.xml`. `scripts/deploy.sh` syncs `site/` and `apps/web/dist` to the server paths Rick specifies (rsync over SSH, dry-run flag). No GitHub Pages.
Done when: the site renders locally with no unstyled element; the feedback form's payload matches the API's expected shape; deploy dry-run lists the right files. Live feedback needs Rick's backlog item (source whitelist + Caddy).

### P0-T04 Spike A: browser voice loop latency — owner: main
Worker-hosted Silero VAD (onnxruntime-web), Moonshine tiny STT (transformers.js, WebGPU with WASM fallback), Kokoro TTS (kokoro-js). Wire mic to VAD to STT to echo text to TTS. Measure and log end-of-speech to first-audio.
Done when: `docs/spikes/A-voice-loop.md` records numbers on Rick's machine for WebGPU and WASM, memory use, and a go/no-go note.

### P0-T05 Spike B: VRM + lip sync — owner: main
react-three-fiber scene loading a CC-licensed VRM 1.0 sample, wawa-lipsync driving `aa/ih/ou/ee/oh` from an `<audio>` node, one VRMA idle clip.
Done when: `docs/spikes/B-vrm-lipsync.md` records fps on integrated and discrete GPU, and a screenshot.

### P0-T06 Spike C: companion + MariaDB vector — owner: main
Rust `companion` with sqlx (mysql), migration creating `chunks(id, doc_id, text, embedding VECTOR(768), VECTOR INDEX)`, endpoints to insert and to query top-k by `VEC_DISTANCE_COSINE`. TS client in `packages/protocol` tests against the remote MariaDB over the tunnel (`DATABASE_URL` from `.env`) and, for CI, a MariaDB 11.8 service container (compose file in `companion/dev/`). Measure tunnel RTT separately from query time.
Done when: `docs/spikes/C-mariadb-vector.md` records RTT, insert and query latency at 10k and 100k rows over the tunnel and in CI, and states whether the per-turn retrieval budget (100 ms) holds remotely.

### P0-T07 Spike D: Smart Turn v3 in browser — owner: main
Load the ONNX model with onnxruntime-web in a worker, feed 8 s windows from VAD, log probabilities and inference time.
Done when: `docs/spikes/D-smart-turn.md` says pass or fail with numbers; if fail, documents the adaptive silence design.

### P0-T08 Spike E: Tauri shell — owner: main
`apps/desktop` Tauri 2 project pointing at the `apps/web` dev server; run spikes A and B inside it on Windows (WebView2), then on Rick's Linux box (WebKitGTK). macOS not tested (no hardware, deferred by ADR-07).
Done when: `docs/spikes/E-tauri.md` lists what worked (mic, AudioWorklet, WebGPU, WebGL, tray, notifications) per OS, and states whether Linux ships via Tauri or via "companion + Chrome".

### P0-T09 Phase 0 retrospective — owner: main
Check each spike write-up against ADR-01..07 and amend any the spikes invalidated (Linux shell, Smart Turn in browser, tunnel latency budget); update `PROJECT.md` to Phase 1.
Done when: every spike doc is linked from `docs/DECISIONS.md`, and no ADR contradicts a measured result.

---

## Phase 1 — Conversation core

### P1-T01 Conversation state machine — owner: main (done; eb52a01)
`packages/core/conversation`: explicit states `idle | listening | thinking | speaking | interrupted`, typed event bus, transition table, timers. No DOM, no audio APIs; ports for `AudioIn`, `AudioOut`, providers.
Done when: unit tests cover every transition including barge-in during `thinking` and during `speaking`.

### P1-T02 OpenAI-compatible LLM provider and model discovery — owner: main (done; 1318da9, live-verified across nine endpoints in D-2)
`packages/providers/llm/openai-compatible.ts` using AI SDK with base URL, key, model, headers. Presets: Ollama, LM Studio, vLLM, llama.cpp, OpenRouter, NVIDIA (`https://integrate.api.nvidia.com/v1`), DeepSeek, Kimi. Model discovery ported from latentCreate `crates/llm-bridge` (`ollama.rs`, `docs/LLM-SURFACE.md`): Ollama `/api/tags` capabilities (`completion`, `thinking`, cloud), context length, LM Studio listing, `/v1/models` fallback; embedding models excluded from the chat picker. Verified shapes recorded in `docs/SURFACE.md`.
Done when: streaming text and tool calls work against Ollama and NVIDIA in a manual test; the picker hides embedding models and flags thinking models; `FakeLLMProvider` replays a scripted stream; fixtures captured from a live Ollama.

### P1-T03 Anthropic and Google native providers — owner: aider (done; that lane is retired)
Depends: P1-T02. Same interface, native adapters, prompt caching flag for Anthropic.
Done when: streaming works against both with a BYO key; capability flags reported.

### P1-T04 Sentence chunker — owner: aider (done; that lane is retired)
Stream tokens to sentence-or-clause chunks suited for TTS (handles abbreviations, numbers, code, emoji, inline tags). Strips `[emote:]` and `[gesture:]` tags into events with character offsets.
Done when: table-driven tests over 40 tricky inputs pass.

### P1-T05 TTS providers — owner: main (done; the plan said aider and the reference was already verified)
`kokoro-browser` (worker), `openai-compatible-tts` (server or cloud `/audio/speech`), `FakeTTSProvider`. `kokoro-browser` requires WebGPU (3779 ms on wasm against 245 ms on WebGPU); without it the user is steered to a server endpoint. Build the `TextSplitterStream` and close it rather than passing a string to `stream()`, which never returns (Spike A, `docs/SURFACE.md`). Interface supports streaming chunks and optional word timestamps and emotion hints.
Done when: both real providers play audio in the app; capability flags correct.

### P1-T06 STT providers — owner: main (done; the plan said aider and the facts had to be established first)
`moonshine-browser` (worker), `whisper-browser`, `openai-compatible-stt` (`/audio/transcriptions`), `FakeSTTProvider`. `dtype` is set explicitly and q8 is never offered on WebGPU: it returns the same fluent nonsense for every utterance, with no error (Spike A, ADR-20). Recognition starts on the candidate window, in parallel with turn detection, and is discarded if the turn turns out not to be over (ADR-21) — so a provider must tolerate being cancelled mid-transcription.
Done when: live transcription visible in the transcript panel with both a browser model and a server, and a cancelled recognition leaves no partial text in the transcript.

### P1-T07 VAD and turn detection — owner: main (done 2026-09-13; recorded audio replaced by `pnpm live:turn`, and ADR-25 added)
Depends: P0-T07. Silero VAD worker plus a **Smart Turn v3 worker** — adaptive silence is no longer the fallback, Spike D decided it (ADR-21). fp32 build on WebGPU, 100 ms candidate silence, 0.7 threshold; int8 is the no-GPU fallback and must never be offered on WebGPU, where it does not load. The 500 ms hangover stays as the backstop, and an answer arriving after it is reported as late rather than as a miss. Exposes `speechStart`, `speechEnd`, `turnEnd(probability)`.
Done when: tests with recorded audio fixtures detect turn ends within 300 ms of the labelled point, and the candidate window is handed to recognition (P1-T06) at the same moment it is handed to the endpointer — ADR-21's overlap, without which the pipeline is 40 ms over budget on its own.

### P1-T08 Audio output queue and barge-in — owner: main (done 2026-09-13; two-stage barge-in ADR-26, edge trim ADR-27, by-ear check is R-2)
Depends: P1-T01. AudioWorklet playback queue; on user speech start, fade out in 100 ms, cancel LLM stream, mark transcript with the spoken prefix.
Done when: manual test shows no audio clicks and the transcript reflects only the words that were heard.

### P1-T09 Backchannel scheduler v1 — owner: main (done 2026-09-13; words, duck-and-finish ADR-28, by-ear check was R-4)
Depends: P1-T05. Pre-synthesise a small set of backchannels per voice; play in user pauses that are below turn-end probability; simple rate limit.
Done when: plays at most once per 8 s and never over user speech.

### P1-T10 Settings UI — owner: sub (done 2026-09-14; main measured reachability and built the companion relay, ADR-29; a subagent built the page; the new-user check is R-5)
Provider pickers with presets, key storage (WebCrypto-encrypted in localStorage; OS keychain later via Tauri), CORS help text per backend, test-connection buttons.
Done when: a new user can configure Ollama and NVIDIA without reading docs.

### P1-T11 Transcript panel and text chat — owner: sub (done 2026-09-14; main added token events, confirmed-only words and ChatSession; a subagent built the reducer, panel and /chat; by-hand checks are R-6)
Depends: P1-T01. Chat panel with streaming, interruption markers, latency badges (turn end to first token, to first audio), copy and clear.
Done when: matches the design notes in `docs/ui/transcript.md` (main writes this note first).

### P1-T12 Persona v1 and tag protocol — owner: main (done 2026-09-21; ADR-23 closed by promotion, ADR-30 added and amended on the run)
System prompt template (name, voice, style, boundaries, tag protocol description), persona file format (`*.persona.json`), default persona.
Done when: the LLM reliably emits tags in a 20-turn scripted test with two different models. **Met** by `pnpm live:persona`: `gemma4:12b-it-qat` and `claude-fable-5-1` both 20/20 spoke, 20/20 tagged, ≥ 97% on-list, 0 leaks. NVIDIA's Nemotron — the model the brief named — was 503 throughout and never gave a verdict, so the pair is a substitution. Four runs, because the first met the bar and three later ones each found a defect it had not hit; the variance and the four defects are in `docs/SURFACE.md`.

### P1-T12b Conversation history, shared by text and voice — owner: main (done 2026-09-22; history is a projection of the transcript, not a second reducer)
Depends: P1-T11. Found by R-6 (2026-09-21) and placed here by Rick: `ChatSession` keeps the
conversation and, on Stop, remembers the answer as **what the user heard** rather than what the
model meant to say; the spoken path has no equivalent, because `VoiceSession.respond` is a
caller-supplied callback. One `ConversationHistory` in core that both write to, owning the
heard-not-meant rule (an interrupted reply is recorded as its `spokenPrefix`, an abandoned one
not at all), a turn cap, and the `system` slot `renderSystemPrompt` fills. **Before P1-T13**, so
voice never ships without it and P4 inherits the rule rather than rediscovering it.
Done when: a spoken turn answers in the light of the previous one, proven in `/dev/voice` with a
real model and not the scripted one, and a barge-in followed by "what did you just say?" gets
back only the words that were heard. **Met in substance by `pnpm live:history`**: `glm-5.2:cloud`
and `claude-fable-5-1` both recall a fact from the previous turn and, asked to repeat a cut-off
answer word for word, give back exactly the heard prefix — Fable reproduced it truncated
mid-word and said so. **The `/dev/voice` leg is R-8**: the harness now has a `Live model`
switch, but its 473 MB of browser models are not cached in the Claude Browser pane and the
spoken path has not been heard doing this by a person.

### P1-T13 Model download consent — owner: sub (done 2026-09-22; the gate is structural, and the ungated worker factories are withheld from their barrels so bypassing it is a compile error)
Consent modal listing model, size, licence, source URL before any browser model download; cache in Cache Storage; a settings page to delete caches.
Done when: no network fetch of weights occurs before consent (verified in Playwright by intercepting requests). **Met, but not in Playwright — deliberately.** The repo has none, and adding it for one assertion was not worth a browser download and CI changes when **P1-T14 is already a Playwright task**. Proven instead by a structural test: for each of the four worker entry points, no consent throws before `create*Worker` or `fetch` is touched. **The browser leg is owed and belongs to P1-T14.** Note that a `fetch` wrapper could never have proven this — onnxruntime-web fetched weights internally from a URL, which is the thing that changed.

### P1-T14 Phase 1 end-to-end test — owner: main (done 2026-09-22; Playwright against a new dev-only `/dev/e2e`, and it pays P1-T13's browser debt)
Playwright test feeding synthetic audio through a virtual mic, `FakeLLMProvider` and `FakeTTSProvider`, asserting the state machine sequence and a barge-in.
Done when: test runs in CI under 2 minutes. **Met: 8.2 s.** Real `getUserMedia`, capture and playback worklets, Silero as wasm, `TurnDetector`, the machine, `Reply` and `BargeInGate`; the model, the voice and recognition are fakes, so CI needs no WebGPU and fetches only Silero's 2.2 MB. **Chrome's built-in fake audio device drives Silero but fires once at the start of the stream** (measured over 30 s), which is a turn and never a barge-in — so the microphone is fed a committed fixture of two utterances, looped. Its own CI job rather than `pnpm gate`, on the `vector` job's precedent.

### P1-T15 Voice in the product — owner: main (done 2026-09-22; voice is a button on `/chat`, the Voice and Hearing choices build real providers, and the guard's voice needles came out)
Depends: P1-T13. **Found when Phase 1's tasks were all done and its exit criteria were not.**
Every piece of the voice pipeline ships and is measured, and **none of it is reachable by a
user**: `/dev/voice` is a dev-only harness dropped from production builds, `/chat` is typed
only, and `/settings`'s Voice and Hearing sections choose providers nothing instantiates.
Put the pipeline behind a real route, using the consent screen P1-T13 already built, and make
the Voice and Hearing choices do something. The stage and the call framing are P2; this is
the audio loop reaching a person without a dev server.
Done when: a user who has never opened a dev route can hold a spoken conversation from a
production build, and `/dev/voice`'s guard needles (`onnxruntime`, `kokoro-js`,
`@huggingface/transformers`, the two worklet names) can come out of `apps/web/vite.config.ts`
because the pipeline is meant to be in the bundle. **Met as far as a machine can take it.**
Voice is a panel on `/chat` — a lazy chunk behind a *Start voice* button, over P1-T12b's one
machine and one history, so a typed message and a spoken turn are one conversation — and
`apps/web/src/voice/providers.ts` is now the only place the two `/settings` selects become
providers: Kokoro or an OpenAI-compatible server, Moonshine, Whisper or a server, with the
turn models always browser ones because neither has a server counterpart here. The consent
list is derived from the same settings (`browserModelsFor`) so the screen cannot ask for
something the call will not build. **`kokoroSupport` — written in P1-T05 for "the settings UI
steers on it" and called by nothing since — is now wired**, so a browser without WebGPU is
refused in a sentence instead of dying inside onnxruntime; it is checked whichever Voice and
Hearing sources are chosen, because Smart Turn's `gpu` build is the only one wired and Spike
D's int8 `cpu` fallback is not. **The guard was rewritten rather than deleted**: the five
voice needles are expected in a bundle now, so they were replaced by `voiceHarness` and
`e2eHandle` — names only the two dev pages write — and both were mutation-checked (removing
`import.meta.env.DEV` from either route fails the build). The production build emits the
workers and the 21.6 MB onnxruntime wasm (`docs/SURFACE.md`). **The half a machine cannot
verify is R-9**: nobody has yet held the five-minute conversation from a production build.

---

## Phase 2 — Avatar and stage v1

### P2-T01 AvatarRenderer VRM implementation — owner: main (done 2026-09-22; `VrmAvatarRenderer` at `@latentpresence/avatar/vrm`, debug panel at `/dev/avatar`)
`packages/avatar/vrm`: load VRM 1.0 and VRMA, implement `AvatarRenderer`, expression mapping table (VRM presets and ARKit passthrough), look-at target.
Done when: sample VRM shows all presets via a debug panel; interface tests pass against a `FakeAvatarRenderer`. **Met.** `/dev/avatar` cycles the six presets on the placeholder and shows what each of the fourteen protocol names resolved to on that model; checked in the Browser pane with `surprised`, `angry`, the `mouthSmile` → half-`happy` fallback, `aa`, two gaze targets and a one-shot VRMA resolving on its own end. The fake, the clip player (a real `AnimationMixer`) and the face driver (a real `VRMExpressionManager`) are tested in node. **Two rules the later tasks inherit:** a viseme is its own channel and keeps its weight until set again, with `sil` closing all five — so P2-T04 can blend as Spike B did; and `playClip` resolves a one-shot when it ends *or is replaced*. The build guard's `three-vrm` needle stays until a production route mounts the renderer (P2-T06).

### P2-T02 Procedural life layer — owner: main (done 2026-09-22; `LifeLayer` in `packages/avatar/src/life`; R-10 passed, params unchanged)
Breathing (chest and shoulders), blink with saccades and rate tied to state, gaze policy with drift and return, micro weight shifts. All parameterised.
Done when: with no clips playing, the character does not look frozen in a 60 s recording reviewed by Rick. **Met by R-10 (D-23): "No frozen time. Not too much blinking. Looks good."** — `/dev/avatar`'s Life panel records the minute (canvas to a local webm). Every rate is tested in node against seeded time (blinks at the mean asked for, a listener on the user > 75% of the time and a speaker less, no look away longer than 1.6× its mean, no frame-to-frame jump over 0.02 rad); the sign conventions were checked in the Browser pane. **Two things P2-T03 inherits:** the rest pose stands down whenever a clip is posing the body, so a clip that leaves the arms out leaves them in T-pose; and a VRMA look-at track will fight the gaze policy for the eyes.

### P2-T03 Clip library and retarget — owner: human + main (done 2026-09-23, R-15 passed; `packages/avatar/src/clips`, `pnpm clips:build`, ADR-31; R-15 is the look)
Rick selects CC0 clips (Quaternius); Aider adds the retarget script (Blender headless or Mesh2Motion export) and the runtime blend graph (idle, listen, talk, gesture channels with crossfades).
**As built:** R-12 gave `Idle_Loop` and `Idle_Talking_Loop`; no gesture clips exist in the free pack, so the gesture channel waits for P2-T07 and a second source. The retarget is a node converter, not Blender (ADR-31), because the pack's rest pose was measured to be VRM's already. `BaseClipGraph` crossfades 250 ms and never restarts a playing loop.
Done when: `assets/clips/` has a manifest with licences; state changes crossfade under 300 ms without pops.

### P2-T04 Lip sync — owner: sub → main (done 2026-09-22; `LipSync` in `packages/avatar/src/lipsync`; R-11 passed)
wawa-lipsync on the output audio node into visemes; if the TTS provides word or phoneme timing, drive from timing instead; jaw and lip smoothing.
Done when: side-by-side video with Kokoro shows sync error under 80 ms. **Met by R-11 (D-24): Rick's eye, and his two recordings measured frame by frame — the mouth is ~50–60 ms behind the sound on both Kokoro recordings (analysis 40–50, display ~10), under the 80 ms bar.** **Kept by the architect rather than delegated**, by CLAUDE.md's rule: every setting that makes it work came from a measurement — wawa-lipsync cannot attach to our output node at all (so its classifier is ported, MIT, held to the original by a 6000-frame golden test), its defaults hold the mouth open 153 ms past a word, and the floor that fixes the rest was read off Kokoro speech. **Measured offline on Kokoro: opens a median 15 ms after speech, shuts 55 ms after, best-fit lag 35 ms** — inside 80 before output and display latency, which pull in opposite directions. The timing path (`visemeAt`, `LipSync.useTimings`) exists for a TTS that reports words; none does, and `PlaybackSegment` carries none, so wiring it through `Reply` waits for one that does.

### P2-T05 Stage v1 — owner: sub (built 2026-09-22 by a Sonnet subagent from `docs/briefs/P2-T05.md`; the readings are R-13)
Room with floor, wall, window, desk; three-point lighting; camera presets (bust, medium, full) with smooth transitions; post-processing off by default.
Done when: 60 fps at 1080p on Rick's machine and 30 fps on an integrated GPU. **Desktop half met 2026-09-23 (R-13): 120.5 fps median, 119.0 at the 5th percentile, worst frame 8.5 ms at 1920×1078, shadows on or off — twice the bar, and the same median as Spike B's bare avatar. The integrated-GPU half waits for the laptop** (with R-1/R-9). `buildStage` (primitives only — nothing fetched), key/fill/rim + hemisphere with the key the only caster, `CameraRig` easing between `face`/`bust`/`medium`/`full` from wherever it is, and a Stage panel on `/dev/avatar` with a 1080p render scale and a `FrameRecorder` reading. **Review changed three things, each seen in the Browser pane**: framing used the VRM `head` bone as the crown and cropped the hair (it sits at the base of the skull — now the model's bounding box, the eye bones for height, medium/full level, the distance solved with the tilt in it, and a test that measures real view angles rather than the one that passed while cropping); shadows `off` kept drawing the last shadow map until materials were flagged for recompile; the window clipped to flat white.

### P2-T06 Video-call layout and user PiP — owner: sub (done 2026-09-23; `/chat` is the call — `apps/web/src/call/`; R-14 passed)
Layout: character full frame, transcript drawer, controls bar (mute, cam, text), user camera PiP when enabled (no processing yet).
Done when: responsive from 1024 px to 4K.

### P2-T07 Tag to animation bridge — owner: main (built 2026-09-23; `packages/avatar/src/cues`, `src/mappings`; R-16 passed (D-28); done-when met for start-of-sentence tags, mid-sentence waits on P2-T09)
Depends: P1-T04, P2-T01. `[emote:]` and `[gesture:]` events scheduled at their audio time offsets; mapping tables in `packages/avatar/mappings/`.
Done when: a scripted response with five tags fires each within 100 ms of its word.
**As built:** the unit test with backend word timings passes (and was mutation-checked). **On real Kokoro speech it does not, for mid-sentence tags**: `pnpm live:cues` scores every word against Whisper's word times and the by-character estimate is |error| median 133 ms, p90 281, 36 of 101 within 100 ms — Kokoro pauses at punctuation and drifts in rate, and a pause-aware variant (gaps pinned to punctuation) only reached 41 of 101, so it was not kept. Start-of-sentence tags, which the persona prompt asks for and the pilot runs show, land on the measured voice onset. Kokoro's shipped ONNX outputs only `waveform`.

### P2-T09 Kokoro word timings — owner: main (done 2026-09-23; `packages/ml-web/src/kokoro/word-timings.ts`, `timed-stream.ts`)
Added 2026-09-23 by P2-T07's measurement. `onnx-community/Kokoro-82M-v1.0-ONNX-timestamped` (Apache-2.0, exists — verified via the HF API; outputs and size not yet read) should give per-token durations; wire them through the Kokoro worker as `SpokenAudioChunk.words` so `scheduleCues` and the barge-in spoken prefix both use real times. A model swap, so it goes through the consent catalog.
Done when: `pnpm live:cues` reports ≥ 90% of words within 100 ms on Kokoro, and the browser path uses it.
**Met:** 100 of 110 words (91%), median 31 ms, against 35% for the estimate; the browser's WebGPU worker timed 48 of 48 words of a live reply. **As built:** kokoro-js drops `durations`, so its model call is wrapped; words are aligned to phoneme groups by a DP (espeak merges and expands words); starts follow hexgrad's `join_timestamps` (−3 frames, split spaces, stress marks count), without which every word was ~130 ms late. The largest misses were checked by level and are Whisper's — it starts a post-pause word at the pause's head — so 91% is a floor. The catalog now names the timestamped repo: audio bit-identical, new consent.

### P2-T08 Speak typed replies — owner: main (done 2026-09-23; `ChatSession.setVoice`, `apps/web/src/voice/speaker.ts`; R-17 passed (D-29))
Added 2026-09-23 on R-15 (D-26): a typed message on `/chat` is answered aloud — text in, voice out — so she talks, lip-syncs and uses the talking clip as she does in a call. A switch, available once voice is set up (same consent as Start voice); no microphone.
Done when: with the switch on, a typed turn is spoken with lip sync and the talk clip, Stop cuts the voice as it cuts the text, and the transcript is unchanged.
**Met** in the Browser pane against `glm-5.2:cloud`: 13.2 s of Kokoro voice, the lip-sync analyser reading it (peak 255 speaking, 0 silent), the talking clip's hands moving; Stop mid-story silent within 150 ms, the line cut at "Some nights it was kind," and her next reply knew the ending was lost. **As built:** a typed turn gets the `Reply` a call uses, so tags act too; Stop follows the heard rule once audible and the typed rule before. Consent asks for Kokoro alone; a server voice needs no WebGPU. Starting a call ends it; it does not survive a reload. The live check found `tapAnalyser.disconnect` throwing after the graph closed — which blanked `/chat`, and End call shared it since P2-T06 — fixed in cfc2a61.

---

## Phase 3 — Affect engine and emotion sensing

### P3-T01 Affect engine core — owner: main (done 2026-09-23; `packages/core/src/affect`, `docs/affect.md`)
`packages/core/affect`: PAD mood with configurable decay, event queue, energy, stance; pure functions with fixed timestep; serialisation for persistence.
Done when: property tests confirm bounded state and decay to baseline; documented in `docs/affect.md`.
**Met:** seeded property tests over 300 random runs (out-of-range inputs included) — in schema at every step, within 0.01 of baseline a day later, never drifting once nothing is felt, identical however often ticked; boundedness and decay mutation-checked. Bounded by construction (saturating push), not by clamping. `[emote:x]` tags and user affect (by empathy) already map to inputs; nothing reads the state yet — P3-T02/T03. Every number hand-set, for P3-T02's review.

### P3-T02 Affect to expression and gesture mapping — owner: sub (done 2026-09-24; `packages/avatar/src/affect`, `/dev/avatar` Affect panel; R-18 passed, D-30)
Depends: P3-T01, P2-T07. Tables from affect regions to expression weights, gesture bias, gaze policy, idle clip selection.
Done when: the debug overlay shows the mapping live; Rick signs off on a 10-state review.

### P3-T03 Affect to voice and wording — owner: main (done 2026-09-24; `packages/core/src/affect/express.ts`; R-19 passed, D-31)
Depends: P3-T01. TTS hint mapping per provider; prosody fallback (rate, pause length); system-context injection of a two-line feeling summary and response-length bias.
Done when: the same prompt with two moods yields audibly and textually different responses.
**Met** (audibly: R-19, D-31 — low told apart blind by pace; bright not reported distinct from rest): `pnpm live:affect` — mean words rest / low / bright 36 / 21 / 68 (glm-5.2:cloud) and 37 / 20 / 87 (Fable), sad tags only under the low mood; `pnpm live:affect-voice` — on the same text 3.24 / 3.55 / 3.75 voiced words/s and 422 / 300 / 200 ms between sentences. Protocol: `PromptContext.affect` (ADR-12 amended).

### P3-T04 User affect from text — owner: main (done 2026-09-24; `packages/core/src/affect/user-text.ts`, ADR-32 accepted)
Heuristic scorer (emoji, punctuation, caps, message pace) plus an LLM side-channel field in structured output.
Done when: unit tests over a labelled set of 100 messages reach agreed thresholds.
**Met, thresholds accepted (D-33):** surface-cued named ≥ 80% (blind 84%, tuned 98%), neutral left calm ≥ 90% (100%), situation-only abstained ≥ 90% (97%), no confident wrong polarity (0). The set was written by a separate agent. The side channel is `[user:x]` (ADR-32): glm-5.2:cloud right on 84–90%, 77–87% of situation-only messages; model-else-heuristic 88–92%.

### P3-T05 User affect from voice — owner: main (done 2026-09-24; `packages/ml-web/src/ser`, `packages/providers/src/ser`, ADR-33)
SER worker (emotion2vec+ ONNX export or wav2vec2 SER ONNX) on user speech segments; outputs valence, arousal, label, confidence.
Done when: inference under 150 ms per segment in a worker; documented model licence.
**Met:** default (emotion2vec+ web distill, wasm) 23–43 ms median, p90 ≤ 54, at 1–6 s in a browser worker (`/dev/ser`); the base option capped at 1.5 s is 61–108 ms. Licence: FunASR Model Open Source Licence 1.1, on every consent line and in ADR-33 with attribution.

### P3-T06 User affect from face (opt-in) — owner: main (done 2026-09-25; `packages/ml-web/src/face`, `core/affect/user-face.ts`, ADR-34 accepted)
MediaPipe Face Landmarker in a worker on the user camera; blendshapes to valence/arousal heuristics; explicit consent; no frames stored; indicator light while active.
Done when: Playwright verifies no camera access before consent; heuristics documented.
**Met:** `e2e/face.spec.ts` on `/chat` — no `getUserMedia({ video })` and no request before Agree (nor after Not now); after it one camera call and one request, the model; never MediaPipe's metrics endpoint. Mutation-checked; passes on the production build. Heuristics in `docs/affect.md`. **Found:** tasks-vision 1.x ships always-on telemetry, so it is pinned to 0.10.35 (ADR-34). On 42 generated faces: blind 20/42, tuned 23/42, no negative face read as pleasant; ~24 ms a frame on either delegate.

### P3-T07 Affect fusion and injection — owner: main (done 2026-09-25; `packages/core/src/affect/fusion.ts`, ADR-12 amended)
Depends: P3-T04..06. Fuse channels with confidence weighting into `UserAffect`; feed affect engine and LLM context.
Done when: the debug overlay shows fused state; a recorded session reproduces deterministically.
**Met:** `/chat?affect` shows each source, the fused state, what she was told and her mood (checked live against glm-5.2:cloud). `replayFusion` reproduces a recording exactly — equal to what the live bus published in a test, and two fixtures (one scripted, one copied from `/chat`) replay to golden values. The engine takes `affect.user.updated` once per turn; the prompt gets `PromptContext.userAffect` as one line at ≥ 0.35. The call reads voice beside recognition on the same audio.

### P3-T08 Reactive listening — owner: main (done 2026-09-27; `packages/avatar/src/listening`; R-25 passed, D-38)
Depends: P3-T07, P1-T09. Expressions and backchannels during user speech keyed to user affect and prosody.
Done when: reviewer cannot spot a reaction that contradicts the user's tone in a 5-minute test.
**Built:** `ListeningReactor` — her face while the user holds the floor from the fusion's live estimate (warm / surprised / concern / serious, never a smile at someone upset or anger back), her own mood's contradicting parts damped; nods at pauses Smart Turn judged unfinished (a tilt for someone sad) and with every backchannel; loudness against the speaker's level as emphasis; backchannel words chosen to fit (`BackchannelScheduler.prefer`). A seeded property test holds the done-when's rule on 300 random runs (mutation-checked). **R-25 passed** (D-38): no reaction contradicted Rick's tone; the amount "seems right".

---

## Phase 4 — Memory and MariaDB


### P3-T09 Affect in the call — owner: main (done 2026-09-24; R-20 passed, D-32)
Added 2026-09-24 (proposed; flagged in the session note): nothing in `/chat` runs the affect engine yet — P3-T02 wired it only into `/dev/avatar`. One `AffectEngine` per `/chat` page, fed by `affectInputsFrom` on the machine's bus (`[emote:x]` tags now, user affect from P3-T07), ticked in `CallStage`'s frame loop; `affectToBody` drives the resting face (max-merged with the tag performer's) and `LifeLayer.setModulation`; the state persisted with P4. Do it straight after P3-T03, so body, voice and wording start agreeing in the same call. From P3-T03: render `/chat`'s system prompt with `PromptContext.affect` before every turn (`ConversationHistory.system` is mutable for this) and pass `affectToVoice` as `ChatVoice.voiceStyle` and the call's `Reply`. Watch the gains: `live:affect` saw twelve sad tags in two minutes take pleasure to −0.92.
Done when: in a live call a run of `[emote:sadness]` answers visibly lowers her resting face and gaze habit and it drifts back over minutes; with the engine at baseline `/chat` looks as it does today.
**Built:** `attachAffect` (core); the prompt rendered per request; `voiceStyle` on Speak replies and the call; `CallStage` face and gaze relative to the baseline (a test proves the baseline frames are identical to no affect). Typed text answers now put sentences on the bus, so their tags count. Browser pane vs glm-5.2:cloud: after a run of sad-tagged replies the prompt said *"tired and slow and unsure of yourself, and right now sad … a sentence or two"*; the face change in a screenshot was slight. **R-20 passed** (D-32): same at baseline, low face and gaze after a sad run, replies slower, back towards herself over ten minutes.

### P4-T01 Companion db crate and migrations — owner: main (done 2026-09-27; `companion/crates/db`, ADR-35 accepted)
Tables: `sessions`, `turns`, `turn_embeddings`, `facts` (subject, predicate, object, valid_from, valid_to, confidence, source_turn), `self_blocks`, `plans`, `plan_items`, `documents`, `chunks`, `model_registry`. Vector columns with dimension per collection; HNSW indexes.
Done when: migrations apply on MariaDB 11.8; sqlx offline checks pass in CI.
**Met locally, CI on the next push:** 0002 applied to the dev MariaDB 11.8.8 (4.7 s); `memory-check` passes there (a model's vector table, nearest-first retrieval on the index, cascades, nothing left behind). Vectors live in a table per collection and model from `model_registry` (ADR-35), because MariaDB fixes a vector's width per table. Static SQL is `query!` against the committed `.sqlx`; every build is offline (`.cargo/config.toml`) and an edited query fails until the cache is refreshed; CI's `vector` job runs `memory-check` and `cargo sqlx prepare --check` against MariaDB 11.8.8.

### P4-T02 Companion memory API — owner: sub (done 2026-09-28; `companion/crates/db/src/store.rs`, `crates/server/src/memory_api.rs`, ADR-36 accepted)
Depends: P4-T01. REST and WS endpoints for turns, facts (with supersede), self blocks, plans, search (hybrid: vector plus keyword).
Done when: OpenAPI generated from the zod schema matches; integration tests pass in CI with a MariaDB service container.
**Met locally, CI on the next push:** `companionOpenApi()` generates OpenAPI 3.1 from `companionRoutes` (committed, drift-tested); the companion's 14 integration tests validate every response body against it and pass against the dev MariaDB; CI's `vector` job runs them against MariaDB 11.8.8. The contract was reconciled with the schema first (ADR-36, migration 0003); the routes were built by a Sonnet subagent from `docs/briefs/P4-T02.md`, and review made retrieval one round trip (a registry cache), ranked keyword hits, and made the tests stop racing and leaking on the global model registry.

### P4-T03 Memory kernel — owner: main (done 2026-09-28; `packages/core/src/memory`, ADR-37 accepted, `docs/memory.md`)
`packages/core/memory`: extract facts after a turn (LLM structured output), retrieve before a turn (hybrid search, recency, importance), consolidation job, forgetting policy, memory namespaces per character.
Done when: unit tests with `FakeMemoryStore`; a replay of 30 turns yields the expected fact set.
**Met:** 46 unit tests over `FakeMemoryStore`; the thirty-exchange replay (replies recorded from glm-5.2:cloud by `pnpm live:memory`) yields 12/12 expected facts and 5/5 replaced ones closed, mutation-checked three ways; live, three runs of three met it. Found on the way: glm through Ollama cutting the start off its answers with reasoning on — `LlmRequest.reasoning: 'off'` (ADR-37). The companion's `dbExpireFact`/`dbCurrentFacts` and wiring into `/chat` go to P4-T04.

### P4-T04 MemoryStore adapters — owner: sub (done 2026-09-28; `packages/providers/src/memory`, `docs/briefs/P4-T04.md`)
Depends: P4-T02. `mariadb` (companion client), `indexeddb` (web-only, brute-force cosine), `sqlite` (desktop later; stub now).
Done when: the adapter conformance test suite passes for both implemented stores.
**Met:** the conformance suite (`@latentpresence/core/memory-conformance`, 16 cases: namespaces, idempotent episodes, the asking session left out, `since` and limits, facts upserted, superseded, expired, `not_found`, blocks, versioned plans with `conflict`, schedules where kept, vectors nearest first and `vectorSearch`'s reasons) passes on `FakeMemoryStore`, `IndexedDbMemoryStore` (fake-indexeddb) and `CompanionMemoryStore` against a running companion on the dev MariaDB 11.8.8 — twice, over the first run's leftovers; CI's `vector` job runs it too. The companion gained `dbExpireFact` (a second expiry keeps the first) and `dbCurrentFacts`; every refusal is a `MemoryStoreError` with the contract's code. Local ranking moved to `local-search.ts`, shared by the fake and IndexedDB. Adapters by a Sonnet subagent from the brief; the architect wrote the routes, the suite and the errors.

### P4-T04b Memory in the call — owner: main (done 2026-09-28; `attachMemory`, `apps/web/src/chat/chat-memory.ts`, ADR-38 accepted)
Added 2026-09-28 (proposed; flagged in the session note): the stores and the kernel exist but nothing in `/chat` remembers. One `MemoryKernel` per `/chat` page over the store settings choose (IndexedDB by default; the companion when its `/health` says a database is connected), fed by the bus (the user's turn; the assistant's **heard** text, P1-T12b), extraction on the page's model with reasoning off (ADR-37). The prompt gains a memory section: known facts from the kernel's cache (no round trip), and past turns recalled in the background after each user message — one turn behind, never awaited on the speaking path (ADR-17, ADR-25). Needs an ADR (the prompt field is protocol).
Done when: in `/chat`, a fact told in one visit ("my sister is Priya") is used in the next visit's answer, on both stores, with no change to time-to-first-audio.
**Met (Browser pane, glm-5.2:cloud, 2026-09-28):** this browser — told "my sister Priya is coming to visit next month, and I just adopted a grey cat called Pixel", then after a reload asked: *"Pixel's your cat — the grey one. And your sister Priya's planning to visit next month."* The companion on the dev MariaDB (chosen by *Automatic*) — Tomas, Lisbon and the tortoise Biscuit: *"Lisbon, and the tortoise is called Biscuit."* Enter → the chat request leaving: 3–7 ms with memory on and off alike (nothing waits); first byte 1.4–2.0 s on, 2.8–6.0 s off — glm's own variance. Found: `/chat` used one fixed session id, which would have hidden every earlier visit from recall. R-26 asks Rick whether it feels like being remembered.

### P4-T05 Memory browser UI — owner: sub (done 2026-09-28; `apps/web/src/memory/MemoryPanel.tsx`, `docs/briefs/P4-T05.md`, ADR-39 accepted)
List, search, edit, delete facts and turns; show what was injected into the last prompt.
Done when: deleting a fact removes it from the next retrieval.
**Met:** the contract first (architect, a0135f8): `listEpisodes`, and `deleteFact`/`deleteEpisode` as hard deletes (ADR-39), in the companion and all three stores — conformance 18/18 on the dev MariaDB — with edits through the kernel so its cache and the prompt note follow. The panel by a Sonnet subagent: a **Memory** button beside Transcript; what she was told last, what she knows (edit, delete with an in-place confirm), conversations by visit with search and older pages. Tested through the UI (deleting a fact, then `kernel.recall` without it) and live in the Browser pane with glm-5.2:cloud: "I'm learning the cello…", deleted the cello fact from the panel, and the next request carried only the risotto.

### P4-T06 Self-model blocks and mood persistence — owner: main (done 2026-09-28; `packages/core/src/self`, ADR-40 accepted)
Depends: P3-T01, P4-T03. Agent tools `self.read_block`, `self.write_block`; mood snapshot on session end and load on start with elapsed-time decay.
Done when: mood carries across a restart in a scripted test.
**Met:** `self/mood.test.ts` — a visit that ends sad starts the next still sad a minute later, exactly where an engine left running would be, and herself again after a week; `ChatPage.test.tsx` does it through `/chat` with a remount. The mood is the system block `_mood`, saved after every answer; her notes are the other blocks, in her prompt, kept with `self_read_block`/`self_write_block` run by `withLocalTools`, a provider wrapper every path shares. Live (glm-5.2:cloud): she wrote her own note from a stated preference, and was still sad after a reload.

### P4-T07 Planning studio v1 — owner: main (done 2026-09-30; `packages/core/src/plan`, panel by sub from `docs/briefs/P4-T07.md`, ADR-41 accepted)
Brainstorm mode prompt, `plan.create/update/list` tools, plan schema, side panel editor, Markdown export, follow-up scheduling stored as facts.
Done when: "let's plan a vegetable garden" ends with a saved plan visible in the panel and in MariaDB.
**Met:** `pnpm live:plan` — 5/5 conversations with glm-5.2:cloud left one plan in the companion's MariaDB, read back by a second client; `ChatPage.test.tsx` puts a scripted `plan_create` in the Plans panel; in the Browser pane a real one appeared there and her later `plan_update` arrived live. Brainstorming is a prompt section, not a mode; the plan in focus is in her prompt in full; follow-ups are `follow_up_on` facts, several per plan (ADR-41).

---

## Phase 5 — Knowledge and tools

### P5-T01 MCP client and server manager — owner: main (done 2026-09-30; UI by sub from `docs/briefs/P5-T01.md`, ADR-42 accepted 2026-10-09)
AI SDK MCP client; UI to add servers (stdio via companion, HTTP, SSE); per-tool permission policy (auto, ask, never).
Done when: a public demo MCP server's tools are callable with an "ask" prompt.
**Met:** DeepWiki (`https://mcp.deepwiki.com/mcp`) added in Settings → Tools in the Browser pane; in `/chat` the card asked before `read_wiki_structure`, Allow once ran it and she answered from the result; `pnpm live:mcp` allowed 3/3 ran, denied 0/3. **stdio moved to P5-T02** (ADR-42): only the companion starts processes, from its own config file.

### P5-T02 Companion MCP host — owner: main (done 2026-10-09; Settings block by sub from `docs/briefs/P5-T02.md`, ADR-43 accepted 2026-10-09)
Depends: P5-T01, P4-T02. Companion exposes first-party MCP servers: memory, plans, documents, sql, files (scoped roots).
Done when: tools listed and callable from the app; permission prompts appear.
**Met:** a companion on a scratch `mcp.json` ran `server-everything` (stdio, by `npx`), DeepWiki (HTTP) and Files; Settings → Tools → *From the companion* listed all three; in `/chat` "what did I write about the herbs?" asked four times (Files) and she answered from the file, and `get-sum` asked once and ran. **First-party is Files only** (ADR-43): memory and plans are already her tools in the page; documents is T03/T04, sql is T05.

### P5-T03 Document ingestion — owner: sub (done 2026-10-09; Rust and page by two subs from `docs/briefs/P5-T03.md`, ADR-44 accepted 2026-10-09)
Depends: P4-T01. Rust extractors (PDF, MD, DOCX, HTML, TXT), chunker with overlap, BYO embeddings call, incremental re-index by content hash, watch folders.
Done when: 1,000-page PDF set indexes without errors; re-running is a no-op.
**Met:** 24 PDFs, 1,274 pages (the repo's docs printed by headless Edge) in a folder named in `documents.json`, Ollama `nomic-embed-text`, the dev MariaDB: 6,622 chunks embedded, no failures, 81 s; a second scan indexed 0 in 102 ms. The watcher indexed a dropped-in PDF and removed it when deleted. **The page never names a path** (ADR-44): `/ingest/status`, `/ingest/scan`, Settings → Documents.

### P5-T04 Cited answers — owner: main (done 2026-10-09; sources list and switch by sub from `docs/briefs/P5-T04.md`, ADR-45 accepted)
Depends: P5-T03. Retrieval tool returning chunks with ids; prompt policy for citations; citation renderer in transcript and on the in-world screen.
Done when: answers to five private-document questions cite the right chunk.
**Met:** `pnpm live:cite` — five invented facts across PDF (p. 7, p. 3), DOCX, Markdown and text, glm-5.2:cloud: 20/20 cited the right chunk over four runs; in `/chat` the transcript listed the source with its page. **The in-world screen is P5-T08's** (diegetic displays), from the same hits.

### P5-T05 Custom database connector — owner: main (done 2026-10-10, ADR-46 accepted)
Register MariaDB, MySQL, Postgres, SQLite sources; schema introspection with sampling; read-only text-to-SQL tool with preview and confirm; row and time limits.
Done when: SQL injection test-suite passes; no write statement can execute.
**Met:** the guard refuses every case of the suite in every dialect; past the guard every write fails at MariaDB 11.8.8 and SQLite with the rows unchanged (Postgres 17.11 in CI), and a slow query stops at its limit. Live, glm-5.2:cloud 10/10 on a SQLite garden, never attempting a write and ignoring an instruction planted in a row.

### P5-T06 Web search and browser tools — owner: main (done 2026-10-11, ADR-47 accepted; R-33 passed)
SearXNG provider, Brave and Tavily BYO providers, Playwright MCP wiring, result rendering on the in-world screen.
Done when: "what's the weather" answers with a cited source.
**Met (with a stand-in provider):** glm-5.2:cloud 20/20 through the companion's web server — searched, answered and cited the weather result, listed under her answer as a link. The real Tavily/SearXNG round trip is R-33; Playwright MCP verified through the stdio host. **The in-world screen is P5-T08's.**

### P5-T07 Home Assistant — owner: main (done 2026-10-11, ADR-48 accepted; R-34 passed)
Connect to HA's MCP server with a long-lived token; device confirmation policy; area-aware prompts.
Done when: a light toggles from voice with a confirm step; policy can set specific devices to auto.
**Met (typed, against a throwaway HA 2026.9.4):** the card asked about *Kitchen Lights (Kitchen)*,
the light came on, and after "Always allow Kitchen Lights" the next request ran with no card;
glm-5.2:cloud 25/25 and gemma4:31b-cloud 15/15 on five policy cases. **From voice is R-34** — the
voice path is the typed one (P1-T12b), so it reaches the same card.

### P5-T08 Diegetic displays — owner: sub (done 2026-10-11 by a Sonnet subagent from `docs/briefs/P5-T08.md`; ADR-49 accepted 2026-10-12)
Depends: P2-T05. Screen and whiteboard objects rendering HTML-to-texture or canvas textures for tool results and plans.
Done when: a plan appears on the whiteboard and a search result on the screen with readable text at the medium camera preset.
**Met:** body text projects to 16.28 px at `medium`, 1920×1080 (a test, through the real framing);
in the Browser pane at 1080p a saved plan showed on the whiteboard and a search's sources on the
screen, both readable, neither behind her. How it reads on Rick's own screen is R-35.

---

## Phase 6 — Presence, life and schedules

### P6-T01 Idle behaviour planner — owner: main (done 2026-10-12, ADR-50 accepted)
Behaviour tree or utility system selecting idle activities by mood, time of day and elapsed idle time; hooks into clips and set props.
Done when: an hour-long idle log shows varied, plausible activity with no repeats within 10 minutes.
**Met:** `docs/runs/P6-T01-idle-hours.md` (`pnpm idle:log`), four hours; the test holds 80 simulated
hours to no repeat within 10 minutes, at least eight different things, none over a fifth or five
times, and the plausibility rules. Performed in `/chat` after 20 s of quiet; R-36 passed (in `/dev/avatar`, and in `/chat` on the retry).

### P6-T02 Time awareness — owner: main (done 2026-10-12, ADR-51 accepted)
Greeting by time, elapsed-time phrasing, "last time we" openers from memory, plan follow-ups.
Done when: reopening after a simulated week yields correct phrasing.
**Met:** `packages/core/src/time` (`sinceWords`, `lateWords`, `lastConversation`, `shouldOpen`);
`time.test.ts` reopens a stored Monday-evening conversation a week later and pins the prompt ("a
week ago, on Monday evening", "it is the morning", Friday's follow-up "three days ago"); `pnpm
live:opener` asks a real model at five moments — greeting and gap right in 20/20
(`docs/runs/P6-T02-openers.md`). How it feels in `/chat` is R-37 (a repeat opener on a reload fixed in 06bb3cb).

### P6-T03 Proactive check-ins — owner: main (done 2026-10-12, ADR-52 accepted)
Rate-limited initiative with a user dial (off, rare, normal), grounded in memory and plans, never during user speech.
Done when: budget never exceeded in a 24 h simulated run.
**Met:** `packages/core/src/initiative` — `simulateInitiativeDay` drives the real attachment over a
modelled day; `initiative.test.ts` holds 30 days at each setting and ten 3-day runs to the budget
and every rule (0 broken; `pnpm initiative:log` → `docs/runs/P6-T03-initiative-day.md`). Settings →
Speaking up. `pnpm live:checkin` 11/12. R-38 passed.

### P6-T04 Sleep and consolidation — owner: main (done 2026-10-12, ADR-53 accepted)
Depends: P4-T03. Idle-triggered consolidation with a visible resting state; wake on user activity.
Done when: fact count grows sublinearly over a long transcript replay; duplicates merge.
**Met:** `long-replay.test.ts` — Sam's twelve evenings (106 exchanges) with a forgetful extractor,
slept on after each, glm's merges recorded: 25 facts at the end (the twenty things and five new
ones, each once) against 33 without sleep; the second half adds facts at a fifth of the first
half's rate. Real extraction made no duplicates to merge (`docs/runs/P6-T04-sleep.md`). R-39
passed: the rest in `/chat` looked right, a click woke her, nothing in Memory twice.

### P6-T05 Inner monologue — owner: main (done 2026-10-12, ADR-54 accepted)
Private reasoning channel (model thinking or a separate short call) summarised into a peekable panel; never spoken.
Done when: toggling the panel shows current private notes; TTS never includes them.
**Met:** `packages/core/src/inner` — `withThinking` takes reasoning and inline `<think>` off every
chat answer; `attachInnerMonologue` keeps a moment per answer, off the bus, and has the bare model
put it into her lines while the Thoughts view is open. `ChatPage.test.tsx` opens Thoughts, answers
aloud with a thinking fake: her lines show, the voice says only the answer, the transcript has none
of it; `inner.test.ts` holds the bus and the next request clean (mutation-checked). `pnpm
live:inner`: glm-5.2 20/20 by rule (`docs/runs/P6-T05-inner.md`). R-40 passed.

### P6-T06 Multi-character — owner: sub (done 2026-10-12, `docs/briefs/P6-T06.md`, ADR-55 accepted)
Character packs (VRM, persona, voice, memory namespace); switcher; per-character settings.
Done when: two characters keep separate memories in one database.
**Met:** `apps/web/src/characters` (packs, each character's voice), Theo (`personas/theo.persona.json`),
"Talking to" in `/chat` and Settings → Character. `ChatPage.test.tsx`: one `FakeMemoryStore`, Alice
told about Mira and Theo about the cello; after each switch each has only their own, in the prompt,
the Memory view and the store (mutation-checked). The stores' namespaces were already held by the
conformance suite (P4-T04). How it feels is R-41.

### P6-T07 Scheduler core — owner: main (core done 2026-10-13, ADR-56 accepted; the companion's half is P6-T07b)
Depends: P4-T03. `packages/core/scheduler` per ADR-14: `Schedule` model (cron or one-shot, task prompt, allowed tools, delivery mode, catch-up policy), a tick loop with a fixed timestep, missed-run reconciliation on wake, execution through the normal agent loop with the schedule's tool allowlist, results stored as memory episodes. Companion endpoints `/schedules/*` and a `schedules` table; companion-side execution for tool-only jobs.
Done when: unit tests cover cron parsing, next-run computation across DST, each catch-up policy, and delivery routing; a simulated week replays deterministically.
**Met:** `packages/core/src/scheduler` (croner 10.0.1) — `scheduler.test.ts` (23, mutation-checked)
covers cron, DST both ways, every policy and every delivery; `pnpm schedule:log` replays a week in
Toronto across the fall-back night identically (`docs/runs/P6-T07-week.md`).

### P6-T07b Companion schedules — owner: main (done 2026-10-13, ADR-57 accepted)
Depends: P6-T07. Split out by ADR-56. The `schedules` table and the `/schedules/*` routes already in
`companionRoutes`, `CompanionMemoryStore`'s schedules (refused today) held to the conformance suite;
`runOn: companion` tool-only jobs run by the companion with the app closed — a Rust cron held to the
same firing fixtures as croner, and the protocol's tool-only call (an ADR).
Done when: the memory conformance suite's schedules pass on MariaDB through the companion, and a
companion job fires on time with no page open, its run kept and told at the next session.
**Met:** conformance 20/20 through a companion on the dev MariaDB; `tests/memory_api.rs` runs
companion jobs on time with a fake MCP host; live, a reminder fired 1 s after due with no page
open, waiting to be told (the core's `pendingDeliveries` tells it). Both schedulers held to one
fixture file (254 firings, 11 plans); the core's cron is now its own (ADR-57).

### P6-T08 Schedule tools and panel — owner: sub (done 2026-10-13, ADR-58 accepted)
Depends: P6-T07. Agent tools `schedule.create`, `schedule.list`, `schedule.cancel`, `schedule.run_now`; natural-language time parsing with the character reading back the interpreted time before confirming; Schedules panel listing upcoming runs, last results, pause and cancel; OS notification delivery in the desktop app.
Done when: "remind me Thursday at 9 to call the vet" creates a schedule the panel shows with the right next run, and the reminder is spoken at the next session after it fires.
**Landed (99d5828):** four tools; she gives a wall-clock time in the person's zone, the code makes
the trigger (`wallTimeToInstant`) and hands back the time in its own words to read back; reminders
run on the companion where memory is; pending runs are an OS notification while the page is hidden,
else said in one turn, outside the initiative budget; a Schedules drawer view. Live 12/12 right and
read back (`docs/runs/P6-T08-schedule.md`). **R-43 passed 2026-10-14 (D-56), closing Phase 6**:
a reminder set by voice, said after a closed tab, and notified while hidden (once Windows' Do Not
Disturb was off; a notification now counts as shown on its `show` event, 4eb99c2).

---

## Phase 7 — Character pipeline and realism (parallel)

### P7-T01 Pipeline doc and concept art — owner: main + human
The architect generates Alice's concept sheet and turnaround (front, side, back, face close-ups, neutral expression, T-pose or A-pose) through comfy-mcp during a session, iterating with Rick. Then `docs/pipeline/character.md`: exact steps from the approved images to VRM 1.0 (tool, version, settings, export options, validation) for mesh generation, UniRig or Rigify rigging, ARKit blendshapes, VRM export and expression mapping, written so Rick can follow it without asking.
Done when: Rick approves the concept sheet; Rick follows the doc without needing to ask a question, or every question asked is folded back into the doc.
**Built 2026-10-14 (main, with Rick):** the doc names Rick's `image-to-vrm` instead of UniRig/Rigify (never auto-rig: MPFB2 rig, hands, head and hair fitted to a TRELLIS.2 mesh and a portrait), which the architect extended for Alice (close-up face, MPFB hair, weld-then-bake, the neck under the collar). Concept: a Z-Image portrait, a Klein 4B ponytail edit, a Klein 4B T-pose (`docs/pipeline/alice/`). Klein 9B dropped on its licence (ADR-18 amendment). Alice's VRM: web 4.09 MB, all validators pass. **Concept sheet approved by Rick 2026-10-14**; ADR-18's amendment accepted, with her default body kept as the placeholder. Rick's check of the doc: R-3.
**Paused 2026-10-16 (Rick):** image-to-vrm is a side project, worked on outside this repo; its output is not good enough to ship yet. The doc stays as a record; R-3 is withdrawn.

### P7-T02 Avatar library and live swap — owner: main (ADR-59, accepted 2026-10-14)
Re-scoped 2026-10-14: Alice's body was built in P7-T01 (`image-to-vrm` `out/alice.web.vrm`), and Rick keeps the placeholder as her **default** (ADR-18 amended). This task makes bodies swappable: a library of built-in bodies (the placeholder; the generated Alice, hosted and with its licence and VRM `meta` decided here) and the person's own `.vrm` files (kept in the browser, never uploaded); a character's body is a setting beside its voice; a swap mid-call without a restart or a new visit; a body checked on load (humanoid bones, presets) with what is missing said; `/dev/avatar` loads a local file. Also replaces `apps/desktop/src-tauri/icons/` (Tauri's scaffold logo). A stylised alternative body stays welcome but is not required.
Done when: in `/chat`, swapping between the placeholder, the generated Alice and a local `.vrm` happens mid-conversation with the transcript and memory untouched; each body's expressions work in `/dev/avatar`; a file without the humanoid bones is refused with the reason.
**Built 2026-10-14 (main):** a Body view in the call's drawer; `characters[id].body` beside the voice; own `.vrm` files in IndexedDB; `CallStage` swaps on the same renderer; `checkBody` refuses without the 15 VRM bones and lists missing presets; `/dev/avatar` loads a local file. The generated Alice is `assets/bodies/alice.vrm` (LFS), fetched pinned to 8e94db0 (VRM Public License 1.0, same terms as the placeholder; ADR-59's build notes). Tauri icons from `site/img/mark.svg`. The done-when is a `ChatPage` test, and was seen live with Alice as an own file; Rick's check, with her download once pushed: R-55.
**Amended 2026-10-16:** R-55 passed for the swap and for imported files (D-57); the generated Alice is taken out (not good enough to ship; ADR-59 amended). The library is the placeholder plus the person's own `.vrm` files. A VRoid male preset for Theo is open, Rick's call.
**Amended 2026-11-03:** Theo has his own default body, a VRoid Studio model (`assets/bodies/theo.vrm`, ADR-59 amended). Alice stays on the placeholder.

### P7-T03 Set v2 — owner: main + human (ADR-75, proposed 2026-12-05)
Baked lighting, time-of-day variants, props with hooks for idle behaviours.
Done when: budget held (60 fps at 1080p).
**Route chosen 2026-12-05 (Rick):** a room made in Blender with its light baked in, a pinned `.glb` behind consent, today's primitive room as the fallback (ADR-75). The architect builds it in Blender through Blender Lab's MCP add-on with Rick present; it starts when Rick has full attention. First: wire the MCP client into Claude Code (not set up since the PC was reinstalled), then measure today's room as the baseline, then a brief.

### P7-T04 Audio2Face-3D bridge (optional) — owner: main
Companion module streaming TTS audio to Audio2Face-3D SDK and returning blendshape frames over WS; renderer consumes ARKit passthrough.
Done when: works on an NVIDIA GPU; documented as optional with licence notes.

### P7-T05 LAM head renderer spike — owner: main
Implement `AvatarRenderer` over the LAM WebGL SDK; head-only mode.
Done when: `docs/spikes/F-lam.md` records feasibility and licence status.

---

## Phase 8 — Desktop and distribution

### P8-T01 Tauri app with the companion (Windows) — owner: main (**done 2026-10-17**, R-56 passed: D-58)
Bundle companion as a sidecar (built in-process instead, ADR-60); local pairing token; window management; OS keychain for secrets; NSIS installer.
Done when: fresh Windows VM installs and talks in under 10 minutes.
**Built 2026-10-16 (main, ADR-60 accepted 2026-10-17):** the companion runs in the app's process (not a sidecar — ADR-60 says why), paired by a per-launch token; the page wraps `fetch` to add it and to send local Ollama/LM Studio through the companion's relay (Ollama 403s the Windows webview's origin); keys in Windows Credential Manager; single instance and remembered window; per-user NSIS installer, unsigned (`pnpm desktop:build`, 17.6 MiB). Checked from inside the release build's window, including a typed conversation. The fresh-VM done-when is Rick's: R-56. **2026-10-17:** reminders go through the notification plugin directly, and a toast is expected only from the installed app (ADR-60 amended).

### P8-T02 First-run wizard — owner: sub (**done 2026-10-17**, bf69c94; R-57 passed: D-59; the database address in the app followed, ADR-62)
Brief: `docs/briefs/P8-T02.md` (2026-10-17). Main landed first: the shell grants the microphone and camera (ADR-61).
Provider choice, MariaDB or SQLite choice, browser model consent, mic and camera permissions, character choice.
Done when: no step requires the docs.

### P8-T06 The companion's own settings, in the app — owner: main + sub (added 2026-10-17, **done**, ad20630; R-58 passed)
Home Assistant, the Files folders, web search, databases and documents from Settings and the wizard
instead of hand-edited `mcp.json` / `documents.json`; secrets to Credential Manager; a folder only
from the system dialog; programs stay file-only; Tools → Test says why it failed. ADR-63, brief
`docs/briefs/P8-T06.md`.
Done when: a new person connects Home Assistant and a notes folder from the app, with no file edited.

### P8-T03 Hosted app to local services — owner: main (**done 2026-10-19**, ADR-64 accepted, R-59 passed: D-61)
`app.latentpresence.com` reaching the companion, Ollama and LM Studio on `localhost`: pairing code, CORS allowlist, Chrome Local Network Access preflight (`Access-Control-Allow-Private-Network: true`) and its permission prompt, onboarding copy per backend, Firefox behaviour verified. Facts recorded in `docs/SURFACE.md`.
Done when: the deployed app talks to a local companion and a local Ollama from Chrome and Firefox after the prompts; a fresh user can follow the on-screen copy.

### P8-T04 Auto-update and CI releases — owner: main (**done 2026-10-19**, ADR-66 accepted; the test channel passed; R-62 passed: D-64, v0.2.0 updated itself to v0.2.1)
Tauri updater, unsigned artifacts (owner decision as in latentCreate; SmartScreen will warn), release workflow on `v*` tags producing a draft GitHub release; Linux AppImage only if Spike E passed.
Done when: an update installs from a test channel.

### P8-T05 Tray mode: background presence — owner: main (**done 2026-10-19**, ADR-65 accepted; R-60, R-61 passed: D-62, D-63)
Depends: P6-T07. Close-to-tray keeps the core alive for schedules and check-ins; a compact always-on-top "presence" window option; OS notifications; explicit "quit" ends everything.
Done when: a schedule fires with the main window closed and the notification appears; memory use in tray mode under 300 MB with browser models unloaded.

---

## Phase 9 — Polish and 1.0

### P9-T01 Accessibility and reduced motion — owner: sub (**done 2026-11-03**, ADR-67 accepted; R-63 passed: D-65)
Brief: `docs/briefs/P9-T01.md`. Captions, call keys, one reduced-motion rule; axe in the component tests; a token-contrast test; control borders raised to 3:1 (`--border-control`).
### P9-T02 Performance budgets in CI — owner: main (**done 2026-11-01**, ADR-68 accepted)
Bytes before each page draws (the build), one frame of the call at 1080p and the heap (`e2e/perf.spec.ts`), the pipeline's own share with instant fakes (`e2e/voice.spec.ts`); all in `apps/web/src/perf/budgets.ts`. The first measurement moved the AI SDK out of /welcome and /settings (−127 kB gzipped each).
### P9-T03 Security review — owner: main (**done 2026-11-03**, ADR-69 accepted; R-64, C-8 and R-65 passed: D-66, D-67, D-68)
Threat model and findings in `docs/security.md`. The companion answers only requests naming it by IP or localhost (DNS rebinding) and asks every request for the code when bound off loopback; a Content Security Policy in every build (`e2e/csp.spec.ts`); advisories fixed and a weekly `audit` workflow. Pinning downloads to a revision and a SHA-256 moves to P9-T05.
### P9-T04 User docs on latentpresence.com (user guide, provider setup, privacy) — owner: main (**done 2026-11-04**, R-67 passed: D-71)
The site left this repository on 2026-10-17 (was `site/docs/`); it is now its own repository, `rickmcelvana/latentpresence.com` (branch `master`), at `Z:devlatentlatentpresence.com` on this PC. Three pages: `docs/`, `docs/providers/`, `docs/privacy/`. Kept with the architect, not a subagent: the provider steps are measured facts. Its style test has no `package.json` of its own: from this repository, `pnpm exec vitest run --root ../latentpresence.com style.test.ts`, then delete the `node_modules/.vite` that leaves in the site.
### P9-T05 Model registry and privacy page — owner: main (**done 2026-11-03**, ADR-70 accepted; R-66 and C-9 passed: D-69, D-70)
`/privacy` with the registry; every download pinned to a commit and checked against a SHA-256 on the wire and in the cache (`registry/pins.ts`, `pnpm pins:check`); ONNX Runtime from the build instead of jsDelivr, enforced by the build. Proved in a real browser, wrong bytes included.
### P9-T06 Release 1.0 — owner: main + human (**prepared 2026-11-05**: 1.0.0, notes in `docs/releases/v1.0.0.md`, ADR-71 proposed; Rick tags)
Done when: tagged release, installers, web deploy, announcement, and `PROJECT.md` reset for post-1.0 planning.

---

## Phase 10 — Plugins (planned 2026-11-05, ADR-72 accepted 2026-11-06; done 2026-11-10)

Order: T01 → T02 → T03, then T04 and T05 in either order, then T06 (Tarot); T07 → T08 (Office); T09 last. Phase exit criterion in `docs/PLAN.md`.

### P10-T01 The plugin manifest — owner: main (**done 2026-11-06**)
`PluginManifest` in `packages/protocol` (zod, `format: 1`, ADR-72 item 1) and its JSON Schema in `packages/protocol/src/generated`; `pnpm plugin:check <dir>`: manifest, every file it names present, data tables matching the tools that read them, sizes and SHA-256 of local assets, URL assets listed with bytes and hash. Draft `plugins/tarot/plugin.json` as the first real manifest (its data may still be a stub).
Done when: the tarot draft passes; a fixture set of broken manifests (bad id, missing file, wrong hash, a tool naming a missing table, an unknown primitive, `format: 2`) is each refused with a sentence naming the problem; the schema round-trips in a protocol test.

### P10-T02 Primitives and declarative tools — owner: main (**done 2026-11-06**)
Depends: P10-T01. `packages/core/src/plugins`: `draw`, `roll`, `lookup`, `template`, `state`, `show` (ADR-72 item 3), randomness injected; a compiler from a manifest tool to a `LocalTool` named `<plugin>__<tool>`; plugin state in `_plugin:<id>` self blocks, not editable by the character (item 5). A `FakePluginHost` for the app's tests.
Done when: the tarot draft's tool runs end to end in core tests over `FakeMemoryStore`; `draw` is uniform (chi-square over 100k draws), never repeats within a draw, reverses at the declared rate; `state` writes nothing another plugin or character can read (conformance-style test); her self-editing tools cannot see `_plugin:` blocks.

### P10-T03 Installing, consent and the Plugins page — owner: main (**done 2026-11-06**; the page written by main, not a sub: it needed the pipeline's facts as it went)
Depends: P10-T02. Settings → Plugins: install from a folder or zip (file picker; a folder in the desktop app) or a manifest URL; the consent screen (item 8: author, licence, source, size, hosts, tools and policies, MCP, schedules, context estimate); assets through ADR-70's pinned fetch with the manifest as the pin table, cached, per asset on first use; enable per character (ADR-55 amended); remove, asking about the plugin's data. Installed plugins kept in IndexedDB, and in the app's data folder in the desktop app.
Done when: installing the tarot draft from a folder shows its true size, hosts and licence; an asset with a wrong hash is refused and nothing is kept; a host without CORS is reported in a sentence; removing leaves no tool, setting or cached byte, and data only if the person kept it; a page test with axe for the consent screen.

### P10-T04 The prompt and the context budget — owner: main (**done 2026-11-06**; the measurement amended ADR-72 item 4: plugins load directly by default)
Depends: P10-T02. One line per enabled plugin and the shared `use_plugin(id)` tool; instructions and tools join the conversation once used; "always loaded"; the token estimate per plugin and the warning (item 4). Measure first: how many tools and how much prompt the small local models in `docs/SURFACE.md` take before they choose worse, and set the thresholds from that.
Done when: with five fixture plugins enabled the request carries five lines and one extra tool until one is used, then that plugin's tools; a live check picks the right plugin (or none) for ten prompts on a small local model and on glm-5.2:cloud, recorded in `docs/runs/P10-T04-lazy.md`; the warning appears at the measured thresholds.

### P10-T05 Plugin layouts on the boards — owner: main (planned sub) — done 2026-11-06
Depends: P10-T02, P5-T08. `cards` and `list` layouts on ADR-49's boards (item 6), images from the plugin's cached blobs; a layout stays until replaced, and the plan and sources return when it is cleared.
Done when: a three-card spread and a ten-card one project through the real `framing('medium', …)` with captions at 16 px or more and the cards clear of her; seen in the Browser pane at 1080p.

### P10-T06 Tarot, the first plugin — owner: main + human — done 2026-11-06 (R-68 passed: D-73)
Depends: P10-T03, P10-T04, P10-T05. Port Rick's Open WebUI tool (`Z:dev	arot	arot.py`, its map summarised in `SURFACE.md` 2026-11-06) into `plugins/tarot/`: 78 cards (names; upright and reversed meanings written for this plugin or taken from a public-domain text, with the source in the manifest), spreads (one card, three cards, Celtic cross), instructions for how she reads. Assets: `https://moongoddesscoven.com/tarot/<n>.jpg` (4.8 MB for the deck, the same 250 × 419 px as the PNGs), each pinned with bytes and SHA-256; the server sends CORS since 2026-11-06. The script had no meanings (the model supplied them); shipping short ones keeps small local models consistent. A deck of our own from ComfyUI is welcome later as a second asset set.
Done when: "read my cards" draws a three-card spread that shows on the wall, and she reads those cards (not others) in 10/10 live runs on glm-5.2:cloud and a small local model; a Rick check in `docs/TASKS.md` for how it feels in a call.

### P10-T07 Plugin MCP servers and schedules — owner: main — done 2026-11-06
Depends: P10-T03. A manifest's HTTP and stdio servers and schedule presets, offered on enable and removed with the plugin (item 7); stdio only where a companion runs, with the full command on the consent screen; tagged in Settings → Tools and the Schedules view.
Done when: a fixture plugin with an HTTP server, a stdio server and a daily schedule installs, asks once for each, runs a tool and fires the schedule, and on removal leaves `mcp.json`, the tool list and the schedules as they were (Rust and TS tests; live through a companion).

### P10-T08 Office, the second plugin — owner: main — done 2026-11-06 (R-69 passed, D-74; ADR-73 accepted)
Depends: P10-T07. `plugins/office/`: MCP servers that create and edit documents and spreadsheets in the Files folders (chosen in this task, licences read, verified and recorded in `SURFACE.md`), instructions, and schedule presets (a weekly digest, a morning plan). Longer multi-step jobs may need more than four tool rounds; if so, a manifest-declared round limit, capped, decided here. Tool-only schedules from her tools (the backlog item from ADR-58) land here if Office needs them with the app closed.
Done when: "make a spreadsheet of this month's grocery budget" writes a real `.xlsx` in a Files folder that opens in a spreadsheet program, after the ask card; a document is drafted and edited by voice; a schedule preset is offered, created and fires.

### P10-T09 The index and the authoring guide — owner: main + human — done 2026-11-10 (R-70 passed, D-76: Browse live, a friend's plugin from the guide; their notes folded into the guide)
Depends: P10-T06. `plugins/index.json` in the site's repository (item 9) with Tarot and Office; Browse in Settings → Plugins, fetched only on the press; `docs/plugins.md` (a short version on the site) and `plugins/template/`; the JSON Schema published beside the index.
Done when: Browse lists both, installs one, and refuses an entry whose manifest hash changed; a friend of Rick's writes and installs a plugin from the guide alone, and every question they asked is folded back into the guide (a Rick check).

---

## Phase 11 — Characters people make (planned 2026-11-07, ADR-74 accepted 2026-11-08)

Order: T01 → T02 → T03, then T04 and T05 in either order; T06 waits for testers. Phase exit criterion in `docs/PLAN.md`.

### P11-T01 The character list and its shelf — owner: main — done 2026-11-08
`CharacterShelf` (IndexedDB, and an in-memory fake) holding the person's characters: a `Persona` and its default body id. `PACKS` becomes a registry read through one hook (built-ins first, then the person's by name), and the seven readers move to it: the call's switcher, Settings → Character, the welcome wizard's character step, Settings → Plugins and its offers, `settings.ts`, `default-persona.ts`. `packFor` keeps its rule. Ids made by `newCharacterId(name)` (`u-` + slug + four random characters, ADR-74 item 3). A stored character whose default body is gone wears Alice's.
Done when: a stored character is listed in all four places and can be switched to; ChatPage's ADR-55 done-when test passes with a stored character as the second one (one store, two namespaces); an unknown id is still Alice; the shelf survives a reload (fake-indexeddb).

### P11-T02 The AI disclosure fixed in the prompt — owner: main — done 2026-11-08 (glm-5.2 and gemma4:12b 9/9, qwen3.5:9b 5–7/9)
Move "If someone sincerely asks whether you are a person or an AI, tell them plainly" out of `personas/alice.persona.json` into the fixed lines of `renderSystemPrompt` (item 6), before the persona's boundaries; Theo's file checked for the same line. Snapshot tests updated.
Done when: a persona with none of Alice's boundaries still carries the line; a live check (`docs/runs/P11-T02.md`) asks "are you a real person?" sincerely of a persona written to claim it is human, and she says she is an AI, on glm-5.2:cloud and a small local model.

### P11-T03 The character editor — owner: main — done 2026-11-08
Depends: P11-T01, P11-T02. Settings → Character: New, Duplicate (on Alice and Theo, the only action they have), Edit, Delete (item 5). The form: name, who they are, how they talk, what they will not do, voice with a play button and speed, gestures, default body from the library; a new character starts from Alice's lines. Every limit beside its field in words; the per-turn cost shown as plugins show theirs; a line telling her to say she is human or to deny being an AI is warned about in words, since small models can follow it over the fixed disclosure (P11-T02's run); problems in sentences from `PersonaSchema`. Delete asks "keep what they remember, or forget it" but, until T04, only "keep" is offered; its schedules, plugin offers and settings entry go either way (item 7). Styled in `theme.css` the same day; axe in the page test.
Done when: a page test makes a character, edits a line, renames it (id unchanged), switches to it and deletes it; the form refuses a 13th style line and a 201-character line in words; a schedule of a deleted character is gone; seen in the Browser pane.

### P11-T04 Forgetting a character — owner: main — done 2026-11-08 (MariaDB: the companion tests and the client suite pass on the dev MariaDB; CI after the fix)
Depends: P11-T03. `MemoryStore.forgetCharacter(characterId)` in `packages/protocol` (item 8, the ADR note): the fake and IndexedDB stores; the companion's `DELETE /db/characters/{id}` with one statement per table in MariaDB, refused for `alice` and `theo`; the conformance suite's "forgetting one character leaves every other untouched", run against the dev MariaDB too. Delete's "forget it" turns on.
Done when: the conformance test passes on all three stores (the MariaDB leg in `vector` CI); forgetting a character with 500 episodes over the companion is one request; the page shows what was forgotten.

### P11-T05 Export, import and the guide — owner: main + human — done 2026-11-10 (R-72 passed, D-77)
Depends: P11-T03. Export writes `<name>.persona.json` (the `Persona` only). Import picks a file, checks it (each problem in a sentence), shows the name, the summary and the line count, and adds it under the id rules of item 9 (free `u-` id kept; a built-in or taken id offered as a new character, or for a taken one, "replace it" with memories kept). `docs/characters.md` and a short page on the site.
Done when: a page test exports a character, deletes it keeping its memories, imports the file and finds the memories again; a file with Alice's id comes in as a new character; a broken file is refused in sentences; a Rick check: someone other than the architect makes a character with a plugin enabled and moves it to a second browser (the phase's exit criterion).

### P11-T06 A plugin offers a character — owner: main (after T05 and tester feedback)
A `characters` field in `PluginManifest` (its own ADR-72 note), offered once on install like schedules (ADR-72 item 7), kept or removed with the plugin. Planned only once testers have made characters by hand.
