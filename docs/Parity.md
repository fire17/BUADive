# BUA Dive subsystem audit

The [reference source](https://github.com/AliSharjeell/BUADive/tree/27cbdc7308e19c7efa09ddf970c5524a9607c167) is version 5.0.0. The [Love baseline](https://github.com/fire17/BUADive/tree/7bacbdf9921b1510e68706ef0c702e00a0e73815) is 0.9.2, build 16. This inventory is pinned to those revisions so later changes can be measured against it. No overall parity claim follows from source inspection. See [the trial record](Evidence.md) for measurements and limitations.

## What the comparison covers

Each upstream path below is relative to `crates/buadive-<name>/src/`. Love paths without a directory are under `dive/` and have the extension `.blood`. The seven workspace crates contain 174 Rust source files under these roots, including platform variants and internal tests. A file count measures inventory coverage only.

| Crate | Files | Upstream responsibilities and Mac relevance | Love baseline and missing evidence |
| --- | ---: | --- | --- |
| agent | 37 | `harness.rs` handles steering, context rollover, observation and verification. `controller.rs`, `observer.rs`, `plan_guard.rs`, `settle.rs`, `executor.rs` and `sandbox/macos.rs` cover candidate ranking, action guards, timing, execution and isolated tests. | **Partial.** `session`, `observe`, `policy`, `recovery`, `engine`, `flow` and `checks` support local and model plans. The three-follow-up inspection limit, lack of general postcondition repair and lack of persistent compaction restrict long tasks. `compat` exercises a fixed Studio task. |
| app | 41 | `companion/`, `notch/macos.rs`, `app_control.rs`, `instance/macos.rs`, `package/macos.rs`, `updates.rs` and `mcp.rs` cover setup, foreground experience, commands, deployment and client connections. | **Partial.** `home`, `controls`, `dashboard`, `inside`, `access`, `voice` and `main` implement the simple home window, separate Activity, permission handling and CLI. No equivalent notch, global controls, full onboarding, installer, update flow or MCP server. Upstream exposes desktop_observe, desktop_act, desktop_lens, desktop_status and desktop_stop over stdio and loopback HTTP. |
| core | 15 | `config.rs`, `memory.rs`, `app_notes.rs`, `steer.rs`, `trace.rs`, paths, networking and language modules. | **Partial.** `session`, `providers`, `diagnostics`, `capture`, `voice` and `review/main.blood` provide binding changes, traces, English/Hebrew intake and independent local review. Run history does not provide searchable agent memory, app notes or upstream language coverage. |
| cursor | 34 | `apps/macos.rs`, `input/macos.rs`, `clipboard/macos.rs`, `screenshot/macos.rs`, `lens/macos.rs`, `panel/macos.rs`, `annotate.rs`, `som.rs`, `cv_watch.rs`. | **Partial.** `discover`, `launch`, `gestures`, `show` and `vision` provide launches, narrow input and separate capture. Studio image differences do not establish target-window feedback. No general clipboard tools, annotation layer, numbered targets or pointer overlay. |
| providers | 19 | `engine.rs`, `acp.rs`, `byok.rs`, `decision.rs`, `stream_parser.rs`, `discovery.rs`, `readiness.rs`, CLI and vendor adapters. | **Changed by request, partial.** `realtime`, `providers`, `dashboard`, `link/wire.blood` and `link/messages.blood` use direct OpenAI gpt-realtime-2.1 by default. RealTalk is optional. No evidence for equivalent recovery, discovery or latency across every provider. The model substitution does not supply missing tools. |
| uia | 14 | `engine/macos.rs` exposes AX window snapshots, region/subtree queries, text rows, browser tabs and native actions. `watcher/macos.rs` polls focus every 120 ms. UIA, X11 and Mac AX implementations differ. | **Partial.** `ax`, `desktop`, `watch`, `probe` and `editor` support selected process-bound controls. The baseline remote path forwards up to 12 matching names and roles. General element addressing, subtrees, tab inventory and automatic event-driven replanning remain gaps. |
| voice | 14 | `capture.rs`, `ring.rs`, `resampler.rs`, `silero.rs`, `speaker.rs`, `steerer.rs`, `corrector.rs`, `speech_out.rs` and Mac `echo.rs`. | **Changed by request, partial.** `link/speech.blood`, `link/recording.blood`, `listen` and `voice` provide PortAudio capture, online gpt-live-transcribe, partial holds, final commands and interruption. Speaker verification, offline ASR, correction, feedback suppression and live word-level steering lack equivalent tests. |

The target is an Apple Silicon Mac. Windows and Linux backends, their packaging, and platform-specific games are separate upstream coverage. Preserving Caps Lock, separating Activity, using Sculta and permitting the direct provider without installing RealTalk are deliberate requirements. The Love code calls system frameworks and depends on external programs and libraries documented in [the build guide](../README.md).

## Native tool surface

The dispatch match in upstream `buadive-agent/src/executor.rs` lines 415–2663 contains 37 arms with 45 spellings. This is one executor inventory. Separate provider responses, game logic, MCP endpoints and control-plane commands have their own protocols. Each row covers all its named aliases. “Absent” means no equivalent general desktop tool at the baseline. “Partial” includes narrowly scoped substitutes.

| Upstream tools | Love baseline | Coverage boundary |
| --- | --- | --- |
| `open_app`, `open_url`, `list_apps` | Partial · `desktop`, `discover`, `launch` | Native launch, installed-app discovery and HTTPS. Launch can activate the target. |
| `switch_tab` | Partial · `ax`, `recovery` | Named native tabs. Arbitrary browser-tab discovery is missing. |
| `open_path`, `list_files`, `read_file` | Partial / absent · `desktop` | Downloads listing and opening, no general file preview or arbitrary paths. |
| `list_windows`, `window_control`, `focus_window` | Partial · `closing`, `desktop` | Launch, close and quit. Missing general window enumeration and management. |
| `click`, `type_text`, `scroll` | Partial · `ax`, `desktop`, `editor` | Exact controls, constrained empty editors and scroll events. Posted events alone cannot prove success. |
| `toggle`, `select`, `expand` | Partial / absent · `engine`, `ax` | Studio toggle and scoped selection. No general native toggle or expand route. |
| `hotkey`, `escape`, `press`, `press_key`, `keypress`, `key`, `hold_key` | Partial · `desktop`, `gestures` | Return, Tab, restricted shortcuts and local cancellation. No general key hold. |
| `drag`, `relative_move`, `drag_drop`, `draw_strokes` | Partial / absent · `gestures`, `paint` | Window-relative motion and TextEdit selection. No arbitrary canvas or cross-app drag. |
| `clipboard_copy_files`, `clipboard_read`, `clipboard_write` | Absent | Copying an Activity trace is a separate UI feature. |
| `snippet`, `screenshot` | Partial · `show`, `voice`, `sight` | Explicit display/window description, no general planner-directed region fallback. |
| `annotate_screen`, `highlight`, `clear_annotations`, `show_numbers`, `hide_numbers`, `click_number` | Absent | Selecting a chat row does not implement an independent visual overlay. |
| `app_control` | Partial · `voice`, `controls` | Local commands for listening, pause, Activity and provider selection. |
| `wait`, `watch_dom`, `inspect` | Partial · `watch`, `session`, `observe` | Time-based wait, explicit role/state watch and structured inspection. No full condition-based desktop observation loop. |
| `memory_save`, `memory_search`, `memory_read` | Absent | Private diagnostic history cannot substitute for task memory. |

## One-take demo acceptance

The [recording instructions](https://github.com/AliSharjeell/BUADive/blob/27cbdc7308e19c7efa09ddf970c5524a9607c167/DEMO.md) are a scenario specification. The author's full per-call trace is unavailable. Reproducing an artifact does not demonstrate the same interaction.

| Stage | Baseline behavior | Outstanding proof |
| --- | --- | --- |
| Paint and spoken edits | `paint` builds a layered house in SVG and editable shapes. | Execute novel instructions in an unfamiliar canvas and incorporate a correction mid-action. |
| 3D | `canvas` and `show` generate a Sculta cottage and invoke its CLI. | Carry arbitrary prior geometry and edits into the replacement tool. |
| Excalidraw | `paint` exports comparison assets. | Open a live board, place captures side by side and verify editable objects. |
| Music | `voice` plays a local original track. | No proof of generic web player control or interruption. |
| Document | `article` and `show` build a local illustrated document. | Live editor operation and layout verification are missing. |
| PDF and WhatsApp | Local PDF generation and separate native chat text operations. | Verify attachment in the intended self-chat and leave unsent as requested. No delivery test. |
| Krillion | `krill` and `matchbot` use a dedicated browser route. | Reproduce from voice through score, including recovery from changed UI. |
| Chess | `board`, `fish` and `matchbot` use a dedicated browser route and Stockfish. | Verify app-controlled play and mid-game redirection in a clean session against a bot. |

## Priorities and evidence

1. Test a new target without activating it. Record the initial foreground process, window and focused element. Bind an independent background process, discover controls without target names in code, request one reversible effect, verify the exact target state and restore it. Observe for transient focus changes. Abort on drift or unsupported publication of private content.
2. Repeat across different UI frameworks with missing controls, stale handles, ambiguous matches, dialogs, timeouts, no-op actions and corrections. Log observation, proposal, action, verification and recovery separately. Check that uncertain actions are never replayed.
3. Measure speech start through verified outcome, cold and warm, with the same input and environment. Exercise long-running context, stop, task replacement and resumed work. Use separate confidence labels for synthetic fixtures and live operation.
4. Test the entire scenario with fresh inputs and no special-case routing. Record each difference and rerun the matrix for new releases. An untested behavior stays open.

## Drift check

Run at the fork root in a shell with Git. The first two commands should list seven crates and print 174. The next two should print 37 and 45. Review any upstream change before relying on those line numbers. The last command lists the Love files requiring reevaluation.

```sh
ref=27cbdc7308e19c7efa09ddf970c5524a9607c167
git ls-tree -d --name-only "$ref:crates"
git ls-tree -r --name-only "$ref:crates" | grep -Ec '^buadive-[^/]+/src/.*\.rs$'
git show "$ref:crates/buadive-agent/src/executor.rs" | sed -n '415,2663p' | grep -Ec '^            "[^"]+" (\||=>)'
git show "$ref:crates/buadive-agent/src/executor.rs" | sed -n '415,2663p' | grep -E '^            "[^"]+" (\||=>)' | grep -oE '"[a-z_]+"' | wc -l
git diff --stat "$ref" main -- Cargo.toml crates DEMO.md
git diff --stat 7bacbdf9921b1510e68706ef0c702e00a0e73815 -- dive link review flows
git ls-files --others --exclude-standard -- dive link review flows
```

## Changes since the pinned baseline

- `dive/context.blood` stores six recent action receipts and six compacted facts in the active task. It numbers corrections and marks old receipts as historical. Prompt construction quotes the latest correction separately from untrusted observations. History is bounded and deterministic. There is no background summarization model.
- `dive/localtools.blood` implements explicit local commands. `Remember route: Take the train`, `Recall route` and `Search memory train` operate on up to 128 private notes, each up to 1,024 UTF-8 bytes, in `~/Library/Application Support/BUA Dive Memory`. A duplicate title cannot overwrite a note. Search returns matching titles. To remove a note, delete its text file in that folder. Notes are ordinary private files on the Mac.
- `List files in Documents` lists up to twelve visible names. `Read file ~/Documents/Agenda.md` previews up to 800 UTF-8 bytes from a plain `.txt`, `.md` or `.csv` file of at most 64 KiB. Reads stay under Documents, Downloads or Desktop. Hidden paths, symbolic links and multiply linked files are rejected for reading. Model proposals cannot call these local commands. Returned contents are excluded from the planner and trace. Normal voice transcription and session recording still apply to the spoken command itself.

## 0.10.0 verification on Apple Silicon

The signed app's headless entry points exercised the control loop against real processes. The tests used the same background router, planner, native actions and verification as Home. The tests did not press Home buttons or drive the live microphone. The names below are test inputs. The new background implementation uses no per-app control definitions.

| Task | Observed outcome | Elapsed time |
| --- | --- | ---: |
| Dictionary, find the view for synonyms and return | Realtime chose Thesaurus. Native state confirmed both views. A repeat also passed. | 2.3 s and 2.0 s |
| Activity Monitor, find the energy consumption view and return | Energy selected, CPU restored | 2.0 s |
| Activity Monitor, select Memory | Exact local control, no model request | 203 ms |
| Activity Monitor, wait for Memory to be selected and select CPU | Condition observed, CPU independently verified | 253 ms |
| Grapher, visually select the rightmost then leftmost tab | Two target-only frames, two model turns, 3D and 2D verified | 3.3 s |
| ColorSync Utility, switch to Devices and back to Profiles | Toolbar selection tracked across a change in control IDs | 484 ms |
| Grapher, Hebrew request for three then two dimensions | Two model turns, two verified actions | 2.3 s |
| Dictionary, synthetic speech from a PCM file requesting the synonyms view and return | 10 partial transcripts, verified saved WAV and final event, selected Thesaurus, restored Dictionary | 5.5 s for file playback and recognition, 2.1 s for the task |
| Font Book, search in a previously empty field | A separate run verified the literal field value. A second write to the occupied field stopped locally. | 1.6 s and 115 ms |
| Grapher, wait for an absent control to appear before changing a tab | Timed out, zero dispatches | 1.1 s |

A separate Love process sampled the foreground process 4,109 times over 40 seconds during this suite. No change was observed. The longest gap was 19.8 ms. Shorter changes cannot be ruled out. After installing the signed build, a further 1,441 samples covered the background Home launch and live Dictionary and Grapher retests. The foreground stayed the same. Exact timings are individual observations on this machine. No side-by-side speed comparison was performed.

The direct provider was gpt-realtime-2.1, with gpt-live-transcribe for speech. No Helium or RealTalk session was used. The native tests passed for 132 Dive, 9 Link and 4 reviewer cases. The signed integration test also passed. The installed kqueue watcher processed a new synthetic background receipt after restart.

The stdio MCP client initialized, listed five tools, read status, observed a real window, obtained bounds, selected and restored a tab and cleared its session. Reusing a spent observation was rejected. The local clipboard, window geometry and foreground overlay have logic tests only. No live clipboard writes, real message delivery or system permission resets were attempted.

The silent project run produced editable drawing and comparison files, a 43-mesh Sculta GLB, a DOCX and a one-page PDF with five paragraphs in 8.6 seconds. It exercised the existing scene template. The fresh guest daily game returned 450 points after all seven prompts. A guest chess attempt stopped before the match because the site required browser verification. An older successful match does not establish success in this run.

### Cold launch regression and fix in build 18

A second start of Grapher and ColorSync Utility left each process with zero native windows. Both commands timed out. After adding one bounded nonactivating window request, the same processes completed two tab changes each in 1.2 and 1.7 seconds. After quitting both, the same commands from a cold start took 1.2 and 1.6 seconds. A separate monitor saw the same foreground process across 1,440 and 1,447 samples in the two trials.

The final signed build also handles opening the app separately before specifying a task. Grapher became ready in 221 ms. A separate visual rightmost and leftmost tab task completed in 5.1 seconds with a fresh observation after pixels changed. ColorSync Utility completed the combined startup and navigation in 1.6 seconds. The foreground stayed unchanged across 1,648 samples in 16 seconds. A further 1,029 samples covered the installed Home launch in standby and a successful 2.4 second Dictionary semantic task. These trials cover the apps and starting conditions described here. An app that requires activation or exposes no usable native controls can still block a task.

### What changed and what remains

The [background guide](Background.md) describes the new working surface. In the inventory above, the baseline gaps in local files, memory, window enumeration, nonactivating launch, AX navigation and state waits, numbers, clipboard and MCP stdio now have bounded implementations. The new loop supports navigation through intermediate views and a correction during planning. The live tests establish the specific transitions above. They do not establish arbitrary multi-step planning, general browser DOM support, native editing of novel scenes, arbitrary drags and drawing, hot provider replacement inside an existing game, speaker identification, offline speech, MCP HTTP or desktop parity on Windows and Linux. The upstream recording has no available per-call trace to compare with these trials.
