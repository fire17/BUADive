# What ran, what changed and what was measured

## Original configuration

The reference is [AliSharjeell/BUADive at 27cbdc7](https://github.com/AliSharjeell/BUADive/tree/27cbdc7308e19c7efa09ddf970c5524a9607c167). Both [the default configuration](https://github.com/AliSharjeell/BUADive/blob/27cbdc7308e19c7efa09ddf970c5524a9607c167/crates/buadive-core/src/config.rs#L754-L763) and [the recording instructions](https://github.com/AliSharjeell/BUADive/blob/27cbdc7308e19c7efa09ddf970c5524a9607c167/DEMO.md) select **Antigravity / gemini-helium / Low**. The recording script stages Paint, Blender, Excalidraw, YouTube, Google Docs, WhatsApp Web, Krillion and Chess.com. That script describes intended actions. The author's per-call logs are unavailable.

The [published Windows examples](https://github.com/AliSharjeell/BUADive/blob/27cbdc7308e19c7efa09ddf970c5524a9607c167/README.md#benchmarks) give more direct evidence.

| Recorded task | Published mechanism | Elapsed |
| --- | --- | ---: |
| Windows Calculator | Two model turns, clear and enter arithmetic, verify a UI Automation diff | 11.7 s cold ACP |
| Change course during a YouTube request | Chromium UI Automation wake-up and three turns | 16.6 s |
| Notepad | `open_app` → `wait` → `type_text` and UIA event verification | 21.8 s |
| Read desktop state | `list_apps`, `list_files`, 480p PrintWindow capture and Gemini Helium Low vision | 24.1 s |
| Local scroll, Downloads or URL | No model call | 12 / 60 / 507 ms |

The [voice setup](https://github.com/AliSharjeell/BUADive/blob/27cbdc7308e19c7efa09ddf970c5524a9607c167/README.md) lists local Cohere Transcribe 2 Nano Q4_K_M and Silero VAD. Options include Moonshine Medium, GigaAM v4, Qwen3-ASR, Whisper Small Urdu and Parakeet Ultra. An older benchmark reports a Moonshine Q8_0 load test. The recording instructions do not identify the speech model in the actual recording.

### Published Windows 11 comparison

[Upstream MODELS.md](https://github.com/AliSharjeell/BUADive/blob/27cbdc7308e19c7efa09ddf970c5524a9607c167/MODELS.md) reports Low effort for the same goal. Warm measures planning on an active provider. Cold includes CLI startup, UI discovery and Windows execution. All times are milliseconds.

| Provider | Model | Warm | Cold |
| --- | --- | ---: | ---: |
| OpenCode | `opencode/deepseek-v4.1-flash-free` | 2,108 | 6,516 |
| Codex | `gpt-6.1-terra` | 2,475 | 7,293 |
| Codex | `gpt-6-luna` | 3,063 | 8,206 |
| Antigravity | `gemini-helium` | 3,469 | 9,099 |
| Codex | `gpt-6.2-sol` | 3,650 | 7,858 |
| Codex | `gpt-6.3-astra` | 3,930 | 7,337 |
| Antigravity | `gemini-4-neon` | 4,451 | 8,359 |

## Native desktop trials in 0.8.0

The following single trials used the signed arm64 app on the development Mac. Times cover Dive’s typed request through its completion event or direct launch receipt. They exclude speech, typing and the separate inspection of the target app. Some processes were already running.

| Task | Observation | Elapsed |
| --- | --- | ---: |
| Hebrew arithmetic | Both Calculator and Dive showed 703 for 37 × 19 | 609 ms |
| New TextEdit document | Exact test string read back | 1.22 s |
| Select text by two points | TextEdit exposed the expected substring. Clicking then collapsed it | 126 ms and 86 ms |
| Calculator click by position | Verified digit 7 on the display | 176 ms |
| Free-form Calculator → Clock → Stopwatch | Direct plan took 2.12 s. Both launch receipts were recorded and the Start button remained available | 2.69 s |
| Dictionary discovery and search | Query verified in the field | 378 ms |
| Hebrew native WhatsApp launch | Requested, proposed and observed WhatsApp. Native bundle running | 171 ms |

The Clock watch reported a tab change. A missing tab produced suggestions. In the final package the local resolver matched “Stop-watch” to Stopwatch in a 456 ms task. A Hebrew correction returned to World Clock in 182 ms. The local log attributed recovery and steering to Local. Activity opened and closed without consuming a typed draft. The same session could select mini, RealTalk and direct. The optional adapter also returned a valid Calculator proposal in a separate test.

An exported source tree with a fresh build cache passed 83 Dive tests and 7 DiveLink tests. Both release executables built and the integration checks passed. The signed app retained its designated requirement and reported Mac control enabled after relaunch. A recording with two Hebrew commands exercised transcription and the demo. Without development tool path overrides, the final package reached Ready 7.90 seconds after the creative brief. The output included a 43-mesh GLB, editable drawing, comparison, five-paragraph PDF and DOCX.

The updated build 13 passed 84 Dive tests and 7 DiveLink tests. In an additional native trial, the initial Font Book query was visible but the list still showed all 364 typefaces. The app now checks the process, bundle, search control, focus and literal text before applying a local Font Book filter. From an unfiltered window the updated Dive searched for Avenir in 3.11 seconds. Independent inspection found exactly three matching typefaces. This extra confirmation is specific to Font Book.

Two additional commands ran from Home against guest computer games. In chess, Stockfish returned candidate moves, the direct model chose among them and Dive played White against Martin. The guest scoreboard showed checkmate after 25 half-moves in 66.47 seconds. An independent replay checked legality and matched each white move to the recorded model choice. In Krillion, a blocked start led to a new welcome-screen check and bounded preflight retry. The next guest run reached all seven prompts and finished with 435 points in 41.14 seconds. One answer timed out after a penalty. The later penalty recognition change was checked against the recorded feedback pattern in a test.

Limitations include single-process structural observation, restricted gestures, a scripted cottage workflow and incomplete coverage of arbitrary applications. No current test established first-time user discovery without instructions, speech interruption on a live hardware microphone, live message delivery or speed parity with the Windows video.

## Native desktop trials in 0.7.0

These are single runs on a Mac during development of the signed 0.7.0 build. Timings come from Dive’s request and completion events for typed commands. They include planning and native dispatch. They exclude dictation and independent checks of the target windows. No test here measured parity across arbitrary apps or compared two runs of the same video.

The previous version requested two approvals and posted a whole arithmetic expression as one input event. Calculator showed only the first digit, 3. The updated app presses the native keypad controls and reads the display. A cold TextEdit launch also exposed the Open panel late. Dive now waits for the new blank document and verifies the exact field value.

| Command or goal | Route | Elapsed | Independent observation |
| --- | --- | ---: | --- |
| פתח את המחשבון ותחשב 37 כפול 19 | Local, Calculator running | 0.89 s | 703 on Calculator and in Dive |
| Open TextEdit and type Dive שלום 482 | Local, cold launch | 4.08 s | Mixed-language text in a new document |
| Open Downloads then list buttons | Local | 7.00 s | Finder process bound and control scan returned. This trial included a slow system launch |
| Open Dictionary and search for mountain | Discovered app, cold launch | 6.17 s | Field updated. Wikipedia returned no entries |
| Open Dictionary and select tab Dictionary | Discovered app, running | 0.49 s | Matching entries for mountain appeared |
| פתח Dictionary וחפש glacier | Discovered app, running | 0.16 s | Field verified. The local definition and list entries appeared |
| Multiply 24 by 16 in Calculator, switch to Clock and select Stopwatch without starting it | Direct gpt-realtime-2.1, new connection | 3.70 s | Calculator showed 384. Stopwatch selected with Start still available |
| Return to World Clock, phrased in Hebrew | Direct gpt-realtime-2.1, warm connection | 1.05 s | World Clock selected |

The multi-app request took 2.37 seconds to plan. Its five steps were open_app, calculate, open_app, ui_tab and done. The warm follow-up took 0.91 seconds to plan. The voice check used a Hebrew PCM fixture with two commands. The hardware microphone stayed off. The native suites passed 70 Dive tests and seven link tests.

A verified field value does not guarantee a result from a search service. A PID receipt establishes a running application, and the active tab or document can still change. Some apps lack accessible controls. Label sharing and sensitive actions can still pause a run.

## Signed application checks in 0.6.1

macOS reported that Accessibility was enabled for the earlier ad hoc build while the running application reported a denied grant. After signing with a stable identity and renewing just this app’s grant, Dive detected the change without restarting. An in-app command opened WhatsApp, and a follow-up matched a visible contact in about 115 ms. A subsequent signed update retained its permission. Two typed Hebrew commands with synthetic text then reached a preview inside Dive. The first included switching WhatsApp from Updates to Chats and took 1.02 seconds. The second combined launch, search and message text in a single command and took 0.61 seconds. Both previews were cancelled. Submission was tested with mock receipts only. No test message was sent.

## Direct OpenAI path in 0.6

The default Love [helper](../link/main.blood) uses macOS WebSockets, PortAudio for explicit microphone capture and an independent planner connection. The active models are `gpt-realtime-2.1` at low effort and `gpt-live-transcribe` in bilingual dictation mode. Explicit adapter selection is required to launch RealTalk. No real microphone was used for these checks.

- The [three original runs](direct-plans.txt) took 2.31, 1.91 and 1.26 seconds including validation of the structured proposal at the driver. All three batches executed against the Studio fixture. The [feedback check](direct-feedback.txt) rejected a speculative click after inspection and used the exact label on the second turn.
- A synthetic Hebrew two-command session opened Activity and initiated the house demo. The packaged app generated a drawing, Sculta render, comparison, five paragraphs, DOCX and PDF through the direct provider. The elapsed time from Brief to Ready was 7.66 seconds for that run. The two commands, startup and microphone connection precede the Brief event.
- The read-only accessibility probe counted visible matches in WhatsApp from an authorized development context. The Finder-launched bundle required a separate Accessibility grant. Message submission was simulated with synthetic receipts. No live delivery test was run.
- `--access-check WhatsApp` returns a control count. An optional query counts visible results without sharing names or opening a chat. `--listen-check FILE` tests two phrases in a supplied raw 24 kHz mono PCM sample.

## Earlier RealTalk adapter baseline

The earlier release used **RealTalk 1.18 / gpt-realtime-2.1 / low**. RealTalk handles its own login. Voice input and action planning are separate. Normal RealTalk conversation uses `gpt-4o-mini-transcribe` for input transcription in the inspected setup. The app's Dictate mode uses the engine's dedicated `gpt-live-transcribe` path. No personal profile or key is bundled.

The [fixture](../dive/compat.blood) keeps the goal, UI inventory and tool names in the [original latency test](https://github.com/AliSharjeell/BUADive/blob/27cbdc7308e19c7efa09ddf970c5524a9607c167/crates/buadive-providers/tests/latency.rs). The provider protocol changes from ACP to RealTalk's v1 JSON lines. The adapter supplies the task in a numbered request, asks for a single `propose` call and omits the optional thought field. It matches request and tool identities, acknowledges receipt with `executed=false` and validates the batch before dispatch. Text-only replies fail. Ordinary requests use a smaller `tool` / `arg` schema. A separate gate checks allowed actions per target.

| Step | Required binding | Verified result in Studio |
| --- | --- | --- |
| `type_text` | `e2` with `BUADive`, no Enter | Query contains BUADive |
| `click` | `e3` Submit Query | Submitted value is BUADive |
| `toggle` | `e4` Enable Turbo | On from an unchecked start |
| `click` | `e5` Increment Counter | Count is one from zero |
| `done` | No control ID | Batch completes |

[Three recorded proposals](upstream-plans.txt) conformed and executed in fresh Studio worlds. First plan **3,914 ms**, then **2,525 ms** and **2,842 ms** on the same connection. [A second series with the packaged executable](packaged-plans.txt) passed another three runs at **3,471 ms**, **1,512 ms** and **1,320 ms**. Across both series all six plans passed. The four warm measurements have a median of 2,018.5 ms.

The first timer starts before engine startup. Later timers begin when a new typed request is sent after the previous reply completes. Timers end when a complete proposal arrives, before Studio execution. These observations use a different OS, transport and validation path from the Windows tests. They cannot establish a speed advantage over Gemini. There was no new Helium run.

RealTalk's silent text adapter uses the 1.18 file-input facility with an empty audio source and separate session directories. It leaves the actual model connection enabled. It checks the engine version before activating talk mode. Compatible, completed sessions are reusable for a short period with a 30-second cutoff measured from the last request. The app closes a worker on cancellation or binding change. A synthetic Hebrew recording yielded ten transcript events and the final phrase `פתח את המחשבון בבקשה`. English and Hebrew typed requests both produced `open_app Calculator`. No physical microphone or desktop writes were exercised.

### Where the replacement needed an adapter

In the [two-turn check](feedback.txt), RealTalk predicted a click on `7` in the same batch as the inspection request. The adapter checked the whole plan, cut the batch at `inspect_ui` and discarded the speculative click. A synthetic observation then supplied three digit labels and a plus button. The second live response selected exactly `Seven [7]` in **787 ms**. This checks how the model consumes an observation, with no real Calculator input. On a Mac, a separate review is required before forwarding labels and before a requested button press. Opening a recognized local app and inspecting its controls run directly. The AX executor resolves the button again at execution time.

### Provider choices

| Selection | Adapter | Evidence on this machine |
| --- | --- | --- |
| OpenAI | Direct DiveLink WebSocket | Connected planning, vision and synthetic dictation |
| RealTalk | `realtalk engine --profile` | Connected planning and file-fed dictation |
| Local | In-process grammar and XO | Unit, integration and UI checks |
| Ollama | `127.0.0.1:11434/api/generate` | Connected calculator planning with `qwen3:0.6b` |
| Antigravity | `agy acp`, model selector `gemini-helium-low` | Implemented, unverified live |
| OpenCode | `opencode acp` | Implemented, unverified live |
| Codex | `codex exec` in read-only mode | Implemented, unverified live |
| Claude | `claude -p` with tools disabled | Implemented, unverified live |
| LM Studio | `127.0.0.1:1234/v1/chat/completions` | Implemented, set the loaded model ID |

## Reproduce the service checks

Use the executable built in the [quick start](../README.md). These checks opt in to provider calls and may consume quota. Only the explicit `--rt` and `--rt-voice-check` checks require its authenticated CLI v1.18 on the host. The planner looks in common binary directories including `~/.local/bin` and `/opt/homebrew/bin`.

| Option | Scope |
| --- | --- |
| `--original` | Three live proposals and five-step Studio validation |
| `--feedback` | Two live planning turns over synthetic button observations, no desktop dispatch |
| `--rt` or `--rt "פתח את המחשבון"` | Plan opening Calculator without launching it |
| `--warm` | Three compact-schema Studio proposals for a different task typing Love |
| `--live-sample` | Run the upstream sample once in the GUI |
| `--tour` | Run the sample, show Inside and Trace, change to Local, execute a second task, roll back, close |
| `--voice-check FILE` | Transcribe a supplied raw mono signed 16-bit 24 kHz PCM sample, up to 1 MB |
| `--ollama` | Plan opening Calculator using local Ollama |

## Local performance

[Seven paired trials](paired.txt) on an Apple M3 Max, macOS 14.4. Each pair alternated the order of the two implementations. The comparison isolates BGRA conversion, luma, edges and tile differences from [upstream cv_watch.rs](https://github.com/AliSharjeell/BUADive/blob/27cbdc7308e19c7efa09ddf970c5524a9607c167/crates/buadive-cursor/src/cv_watch.rs) and [Love vision.blood](../dive/vision.blood). The reference used the original numerical bodies, omitting OS capture and adapting error construction to run standalone with Rust 1.93.1, `-C opt-level=3 -C target-cpu=native`. Love used `lovec build --release` with reusable fixed buffers. The Rust reference allocates frame planes.

| Median over seven runs | Rust | Love |
| --- | ---: | ---: |
| p50 time per frame plus diff | 9,019 ns | 5,580 ns |
| p95 time per frame plus diff | 10,579 ns | 7,436 ns |

The median p50 fell by **38.1%** for this component. [A second seven-pair series using the packaged executable](packaged-performance.txt) measured 14,841 ns versus 9,136 ns p50, a **38.4%** reduction. Absolute times varied with system load. The packaged Studio microbenchmark had a median p50 of 6,791 ns. All 28 aggregate digests matched at `2678139778421435230`. The digest checks a summary and does not prove pixel-for-pixel equivalence. Screen capture, rendering, network calls and end-to-end automation are excluded.

[Benchmark implementation](../dive/checks.blood) and `--bench` use 96×54 BGRA, initialized with `(i*31+i/7)%256` using integer division. Keep the original frame as baseline. In each of 21 groups of 500 frames invert one byte at `((group*500+frame)*137)%20736` on the evolving input. Add the dirty mask, changed tile count and each of global, edge and peak MAD multiplied by 100 and truncated. Drop the first group for timing. Sort the other 20 per-frame averages and take entries 10 and 19. Studio's independent microbenchmark measures a local five-operation batch with 100 warmups followed by 10,000 samples. It excludes rendering, OS input and model calls.

## Earlier voice-first build on macOS

The main window starts with its microphone off. The Activity window holds all planner and inspection controls. RealTalk 1.18 reads keyboard preferences from REALTALK_MAIN. Dive gives dictation its own temporary settings with caps_gate and wake_word disabled. Silent workers have a separate file microphone and a simulated light. This does not configure other running copies of RealTalk.

| Exercise | Evidence and limits |
| --- | --- |
| Dictation | The signed build transcribed two synthetic Hebrew phrases in one session via RealTalk. A simulated light started on and then off in separate runs. In both runs its contents and modification time stayed unchanged through shutdown. No hardware key, microphone or OS permission prompt was exercised. |
| Visual project | The recorded run took 20.19 seconds from the first project event to Ready. Love exported editable artwork, a Sculta cottage and GLB, a comparison board, an illustrated five-paragraph PDF and a DOCX. RealTalk selected design details and saw the generated artwork. This is a specific scene generator. |
| Martin | The Love game runner played White in an isolated guest browser. Stockfish 19 ranked legal moves and RealTalk chose from those options. All 28 selections matched the clicks and verified white moves, with 27 replies. The result was 1–0 with Qf8# in 138.53 seconds. Median time between candidate list and model selection was 812 ms. A separate manually operated game was excluded. |
| Krillion | The daily runner submitted seven answers. The seventh result showed 300 points after 67.82 seconds. That run timed out waiting for another prompt. A regression test covers reading the score directly on the seventh result in this revision. |

The games were launched from the executable's game entry points. Command routing was tested separately. The guest browser does not use an existing login. The app exports local documents, uses a local soundtrack and stops short of sharing. Google Docs, YouTube, WhatsApp delivery and end-to-end control of an online drawing editor were not part of the automated test. Display capture requires a local preview and a second command before the frame goes to RealTalk. Live model switches apply to ordinary planner requests. Games and the visual project keep their selected model for the run.

## Text entry and native app routing

The 0.5.0 home window uses an AppKit text field. Pressing Return in the field and clicking Send both reached the native WhatsApp bundle with a Hebrew launch command. An English command with spaces opened Activity. The three observed local WhatsApp launch calls took 68.9, 85.3 and 76.5 ms on this Mac with WhatsApp already running. These timings exclude transcription, input and a cold application start. The tests did not send any messages.

The app now validates the full destination list before the first action. Regression cases cover a two-step browser substitution, stale target display, unrelated application launches, explicit web requests and confirmation variants. After restart, the read-only diagnostic command could retrieve both the current and previous local launch results. Only the in-memory trace contains original commands. No local diagnostic logs are distributed in this repository.
