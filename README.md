# BUA Dive · Love

A native macOS desktop agent built with [Love](https://github.com/fire17/Love/blob/05c86c5e0dc443248a389649a0e5e3f22b7bef84/love/README.md). Watch a task move from input to planner, through validation and execution, then inspect the observation that came back. Change the next planner while a task is running.

[Upstream at the fork point](https://github.com/AliSharjeell/BUADive/tree/27cbdc7308e19c7efa09ddf970c5524a9607c167) · [Model and tool evidence](docs/Evidence.md) · [Live scheduling examples](flows) · [Original branch](https://github.com/fire17/BUADive/tree/main)

## Start

[Background commands and limits](docs/Background.md) · [Subsystem audit and live trials](docs/Parity.md)

Launch **BUA Dive Love** and type in the focused command field. Press **Return** or click **Send**. For speech, click **Start voice**. English and Hebrew commands use the same dispatcher. Typing, spaces and Return leave the mic alone. Your Mac may ask for microphone access. The default target is the Mac. Direct dictation starts only on request. Dive leaves Caps Lock and standalone RealTalk settings alone.

**OpenAI** is the default. DiveLink connects directly to `gpt-realtime-2.1` at low effort for plans and images, and `gpt-live-transcribe` for dictation. It uses `OPENAI_API_KEY` if provided, otherwise the existing local Codex login, read only. The login is never bundled. It must be current and entitled to the requested models. The helper cannot refresh it. Model requests may consume quota. A warm connection serializes independent proposals. The app adds the last verified target name to Mac tasks.

Use `Use mini` to try `gpt-realtime-2.1-mini`. `Use RealTalk` switches to an installed RealTalk 1.18 adapter. `Use direct` restores the standard direct model. When you change speech adapters during dictation the mic reconnects. A running project or game keeps its original model. Restarting Dive selects direct mode.

| English | Hebrew | What happens |
| --- | --- | --- |
| Open WhatsApp | פתח את הוואטסאפ בבקשה | Open the native Mac app. Request WhatsApp Web explicitly to use a browser |
| Show logs | הצג לוגים | Open the private local diagnostics folder |
| Open Calculator | פתח מחשבון | Launch a recognized local app directly |
| Open Calculator and calculate 37 times 19 | פתח את המחשבון ותחשב 37 כפול 19 | Use the native keypad and read back the displayed value |
| Open TextEdit and type Hello | פתח את TextEdit ותכתוב שלום | Create a new document and verify the exact text |
| Open Clock and select tab Stopwatch | פתח שעון ואז בחר לשונית Stopwatch | Select the named native tab and check its state |
| Open Dictionary and search for mountain | פתח Dictionary וחפש mountain | Discover the installed app and verify the query in its search field |
| Show activity | תראה לי מה קורה | Open the independent Activity window. ⌘I toggles it |
| Check access | בדוק נגישות | Check this running process locally |
| Open Accessibility | פתח נגישות | Open macOS settings for control of other apps |
| Find contact Dana | חפש את דנה | Open a unique WhatsApp chat and verify the header |
| Send Dana saying Hello | שלח לדנה הודעה שלום | Send directly to one exact match in WhatsApp |
| Send now | שלח עכשיו | Send the active local draft |
| Start the demo | תפעיל דמו | Create a project in Downloads and review generated artwork with the active model |
| Open PDF | פתח מסמך | Open the most recent illustrated PDF |
| Look at my screen | תסתכל על המסך | Preview the main display locally. macOS may require Screen Recording access |
| Share frame | שתף תמונה | Send only the pending image for a description |
| Allow action | אשר פעם אחת | Confirm a pending sensitive action |
| Draft only Hello | הכן טיוטה שלום | Type into the verified WhatsApp chat without sending |
| What is on my screen? | מה יש על המסך? | Send one frame to the active model for a description |
| Play chess | שחק שחמט | Start a guest browser for the Martin computer opponent only |
| Play Krillion | שחק קריליון | Play a solo daily dive in a guest browser |
| Cancel | בטל | Cancel a task and keep listening |
| Stop | עצור | End the task and listening. Esc works while Dive has focus |

**Activity** holds the controls, provider selection, live events, Love paths and model comparison. Close it to keep working by voice or text. **Trace** keeps 240 recent events. **Inside** shows stored values. Events may contain private data.

### Background control in 0.10

Type or say **Open Dictionary in the background then find the view for synonyms**. Try **In Dictionary, select Dictionary** to return. Home → Examples → Work in the background has editable commands. The control loop resolves the named process, observes the window, acts once and checks the result. Matching a control exactly can avoid a model round trip. Scoped visual requests send the target window to the selected provider. [See instructions and privacy boundaries](docs/Background.md).

### Run history and background review

Say or type `Close WhatsApp`, `תסגור וואטסאפ בבקשה` or `Close Clock`. Dive resolves a single running app, presses its own close button and checks that a window went away. `Quit Clock` asks macOS for a normal quit. Apps can leave a background process. Dive reports that distinction and never dismisses save dialogs. `Open Clock and go to Stopwatch` uses local navigation. Private label sharing, screenshots, uncertain targets and sending a message can still need user input.

* The signed home app records a voice session from Start until Stop or exit. It also records completed keyboard tasks. `Show runs` opens `~/Library/Logs/BUA Dive Love/Runs`. Open a run’s `index.html` for elapsed times, actions, delays, errors and a local audio player. `events.jsonl` contains the detailed Activity events, including recognized commands, responses and potentially private control labels. It can include discarded speech. Screen video is off.
* The direct microphone saves raw 24 kHz mono WAV, including pauses and conversations heard while listening. It stops saving audio at 64 MiB per recording, about 23 minutes. The optional RealTalk adapter supplies transcripts only. Each text file is limited to 16 MiB. Dive skips new recordings below 256 MiB free. A save error can mean an incomplete recording. These private files are local, unencrypted at the app level and retained until removed. They do not change the provider’s normal online transcription or planning. `Private mode` stops the mic and disables new run recordings until relaunch or `Record runs`. Redacted support logs continue.
* On normal completion, Dive atomically publishes a receipt to `Inbox`. Three user jobs watch separate directories with kqueue. The first drains Inbox and queues anomalies in Pending. The second starts a read-only, ephemeral Codex reviewer per flagged receipt. The third retries once after an empty timeout. It uses the local CLI login and can consume model quota. Ordinary successful runs need no model review. The trigger is a failure, two or more review prompts or a wait of at least three seconds from input to first decision or dispatch. These heuristics can miss wrong outcomes and can flag intentional safeguards.
* The review prompt contains counters, up to 96 validated timing, phase, tool and error records, and two source files from an installed snapshot. It excludes run recordings, user text, contact names and screen data. Codex also uses its normal CLI context. Intake immediately writes a local assessment to `Reviewed/<id>.local.md` on a flagged run. A successful Codex review adds a diagnosis and suggested fix under `Reviewed/<id>.md`. `Show reviews` opens that folder. Review happens in a separate process. It cannot resume an existing conversation, execute suggestions or deploy changes. Failed contains in-progress claims and failed receipts. Match the numeric ID to Runs for local investigation. A crash during a run can leave partial files with no completion receipt.
* The background services are a separate local installation, independent of Dive’s windows. See [watcher setup](review/README.md) for installation, health and removal.

### Try the controls

Click **Examples** or say `Show examples`. Pick a row to edit it in the command field. A draft you have already typed stays in place. Use `Next`, `Previous` or `Close examples` by voice. Commands in the list are independent. Run them one at a time.

1. Say `Open Clock`, then `Watch Clock`. Ask for `Select tab Stop watch`. Dive can reconcile a unique label when spacing, hyphens or case differ. A missing label can produce suggestions. It never picks an unrelated tab.
2. Say `Actually, select tab World Clock` or `בעצם, בחר לשונית World Clock`. A correction replaces pending work. It cannot undo steps already taken. A partial interruption can temporarily hold dispatch while transcription finishes.
3. Say `Stop watching`. A watch samples up to 32 accessible control roles and states in a single process for up to ten minutes. Changes appear on Home and in Activity. This misses many visual changes. It never streams pixels. Screen preview and sharing remain separate commands.

For text selection, try `Open TextEdit and type Hello from Dive` and `Shortcut cmd+a`. Click and drag coordinates use **macOS points from the window’s top left**. For example, `Click 20 95` and `Drag 7 95 to 70 95` depend on the position of the text. TextEdit uses the app’s character offsets to verify the caret and selection. Start a selection drag on unselected text. `Move 60 95` posts motion to the target process without warping the system cursor.

Gestures require explicit local commands and a supported app. Clicks cover selected Calculator keys, Clock tabs and editable fields. Drag is limited to TextEdit selection. Find and Select All shortcuts are limited to supported editors and viewers. Avoid switching documents during a command. Never assume an event marked “posted” took effect.

### Mac control

A literal request can run locally, including pairs such as opening an app and searching, navigating to a named toolbar tab or reading controls. The same Love graph validates local and remote plans. For other phrasing the active model can plan a batch. Only the literal parser can discover an installed app outside the catalogue. After a launch, Dive waits for the relevant window or control to appear. An incomplete scan, an unreadable field or a plan containing only waits and done cannot establish success. A search receipt confirms the query text in the field. Check the resulting page to establish whether it found an entry. For a literal Font Book search, Dive also checks the native field and confirms the filter using Return. It checks for a filter token. The number of matches is separate.

Opening an application is local. Additional exact application names are resolved in /Applications and the system Applications and Utilities folders. The dispatcher checks the bundle, executable and running process. Some apps and pseudonyms are unsupported.

To control fields, enable **BUA Dive Love** in System Settings → Privacy & Security → Accessibility. Finder-launched apps have their own permissions. Use `Check access` to check the running process. A blocked contact lookup shows **Open Accessibility**. Dive checks again automatically while waiting. A newly requested lookup can resume for two minutes. Writes and sends are never replayed on a permission change. If the switch is on but Dive is denied, verify that the current copy is listed. Changing the app’s signing identity can require a new grant.

**Explicit send commands can send immediately.** With WhatsApp open, try `Find contact Dana`. Opening a chat can mark it read. Dive selects the matching row and checks the chat header. To test without sending, use `Draft only Hello` after lookup. This writes a real unsent WhatsApp draft. A single dictated word stays in Dive until you say `Send` or `שלח`.

After a verified lookup, `Send her I’m on my way` or `שלח לו אני בדרך` sends without another prompt. A fresh `Send a message to Dana saying Hello` defaults to WhatsApp when no app is bound. For a partial name or multiple results Dive asks which recipient to use. **Selecting a recipient completes that send request.** Model-suggested text stays local. A changed chat, conflicting draft or duplicate name stops submission. Dive checks the exact text before pressing Send once. An empty composer indicates submission only. Live delivery has not been tested.

### Local troubleshooting

Open **Activity → Trace → Local diagnostics**, or run the executable with `--diagnose` to read the most recent transitions from the current and previous logs. The read-only command does not activate any provider or rotate the logs. The home app creates private local files in `~/Library/Logs/BUA Dive Love/`, rotated on launch and at 1 MiB. Check the requested app, proposed destination, receipt, elapsed time and error category for the failing step. A launch request is complete when the registered application process is observed.

The two rotating support files omit free text, audio, URLs, screenshots, clipboard data, file names, and button labels. The in-memory Activity trace and manually exported trace can include actual content. The diagnostic files stay on the Mac.

**Studio** is an isolated test target in Activity. Select Studio and Validate & apply, then Sample and Run. Try a provider change during a Studio task, then Rollback. Restore state replays the simulated Studio controls. It cannot undo physical changes to the Mac.

![Live Love graph](docs/inside.png)

## Visual demo

The model chooses a tree count and door finish. Love generates editable SVG and Excalidraw shapes. The model reviews the drawing, then Love constructs the house in Sculta. The local Sculta CLI returns GLB and a rendered preview. Another vision turn checks the result before assembling an embedded Excalidraw board. The model writes five short paragraphs from that board. Dive exports PDF, Markdown and DOCX. Inspect Events.jsonl for timings. This project is specific to a cottage. It never uploads documents or sends messages.

## Games

A dedicated ChromeDriver guest session uses visible controls. It never attaches to an existing profile. Against Martin, Love reconstructs positions from piece classes, asks Stockfish for legal candidates and asks the active model to choose a move. It checks the site and position, uses the board’s move target and verifies both moves. Browser changes or dialogs can halt a run. The CLI accepts a new folder path with `--play-bot` or `--daily`. A game writes Game.jsonl. Legacy `--chess` and `--krillion` request advice only.

## External tools

- Only for the optional RealTalk adapter, sign in to RealTalk 1.18. For images install the separate rtvision host in the application Resources directory or set DIVE_RTVISION to its absolute path. The host wraps the 1.18 picture API. It reads a bounded, approved PNG in a temporary directory. Voice, text and local desktop commands work independently of this Python integration.
- For the demo install Node 18+, sculta-3d 0.4.7, rsvg-convert and pandoc. Set DIVE_SCULTA to the absolute path to sculta-3d/bin/sculta.mjs or put the full package under Resources/sculta-3d. An optional Resources/Afterglow.mp3 plays with afplay.
- Games use Google Chrome and [ChromeDriver matched to Chrome](https://developer.chrome.com/docs/chromedriver/downloads/version-selection). Chess also needs [Stockfish](https://github.com/official-stockfish/Stockfish/releases/tag/sf_19). Set DIVE_DRIVER and DIVE_FISH, or install chromedriver and stockfish in Resources/tools or a supported local executable directory.
- The packaged test on this Mac includes the vision host and some local tools. Providers, OS permissions, Chrome and matching versions remain prerequisites. The source tree does not bundle external executables.

## Working with the agent

- Use **Pause** and **Resume** to hold dispatch. Enter a new task to replace the remaining actions. Prefix it with `+ ` to interrupt a running batch and resume afterwards. Up to eight tasks can be suspended. `scratch that` resumes a suspended task. **Stop** or Esc in the app cancels work and closes dictation.
- **Local** accepts a small grammar, including `type Love; submit; increment`, `צייר בית`, `פתח מחשבון`, `open Downloads` and `search Love language`. Studio simulates actions. Each model receives the appropriate tool inventory for the selected target.
- Switching targets in Activity requires **Validate & apply**. Try `open Calculator; wait 500; read` with Local. Routine local launches, inspection, scrolling and waits run directly. The dispatcher checks application identity and rejects unrelated model launches. Dive writes a requested literal directly in a newly verified blank TextEdit document. Explicit commands like `Click Start`, `Press Tab` and `Type Hello` can run directly in a bound app. Sensitive or inferred actions can still require review. Exact navigation tabs, calculator operations and literal in-app search can run directly. The Mac adapter supports application launches, HTTPS URLs, web search, Downloads, listing apps or Downloads names, AX control maps, field focus, in-app search, list selection, pressing a uniquely named button, typing, scrolling, Return and Tab. Input is tied to an app process. Some operations require macOS Accessibility permission. Posted input is a receipt from the OS and may have no visible effect.
- Remote Mac planning stops at the first inspection and discards any predictions that follow it. A remote Mac batch ending in `inspect_ui` or `ui_map` can ask for another turn. For the same app process and active goal, Dive automatically forwards up to twelve matching control names and roles to the selected model. It omits field values, identifiers, unrelated labels and screenshots. Three follow-ups are allowed.
- **Start voice** and **Dictate** enable the microphone. By default Dive streams speech directly to OpenAI, including when using the Local planner. The optional RealTalk adapter uses its own dictation engine. Partial text is displayed. Final phrases go to the selected planner. Say `stop` or `עצור` to cancel. Turn dictation off to keep a Local session offline.
- **Copy JSON** includes task text, observations and Studio state. Inspect it before sharing. Remote planning sends task text and context to the selected provider. Provider programs use their own credentials, policies and network. A warm session can retain earlier context until retired.

## What changes live

[engine.blood](dive/engine.blood) binds a typed Love graph. `on` connects events to handlers, `emit` submits occurrences and `put` changes state. `bind` can replace a handler without rebuilding its subscriptions. The inspector uses `inspect` and `peek`. [session.blood](dive/session.blood) handles scheduling, cancellation, execution and rollback.

**Validate & apply** checks the binding and executable, exercises an isolated graph with valid and invalid batches, then switches the live graph. This preflight cannot guarantee credentials or model availability. A failed first remote plan can restore the preceding binding without resending the task. Switching away from RealTalk disables automatic rollback into it. Changing target clears pending work. Replacing a planner retires an outstanding request or an unshared observation. An already accepted same-target batch continues with its original steps.

The editable [Flow policies](flows) are compiled and exercised at runtime. A pacing service must emit exactly one delay between 0 and 3,000 ms for each of control, launch and observation. All three tests must pass. Rejected changes preserve the active policy. **Undo speed** restores the previous timing. An explicit wait takes priority. New native tools still require recompilation.

## Build and verify

This branch contains Love application, adapter, tests and UI source. The current Love compiler keeps the `.blood` extension for general-purpose code. Editable Flow programs use `.love`. The XO, Objective-C and Flow modules under `vendor/` come from [Love at 05c86c5](https://github.com/fire17/Love/tree/05c86c5e0dc443248a389649a0e5e3f22b7bef84/love). The app uses macOS APIs via FFI and calls separately installed provider programs. There is no upstream Rust binary in the execution path.

Tested on Apple silicon, macOS 14.4. Follow [the compiler build instructions](https://github.com/fire17/Love/blob/05c86c5e0dc443248a389649a0e5e3f22b7bef84/love/README.md#build-the-compiler) at that revision, including the matching standard library store. From this checkout with `lovec` on PATH and `BLOOD_STD_STORE` set to that store, run

```sh
mkdir -p target
# Apple silicon Homebrew PortAudio provides the native audio library.
brew install portaudio
lovec test dive --timeout 300
lovec test link --timeout 300
MACOSX_DEPLOYMENT_TARGET=14.4 lovec build --release --target macos-arm64 link.main -o "$PWD/target/DiveLink"
export DIVE_LINK="$PWD/target/DiveLink"
MACOSX_DEPLOYMENT_TARGET=14.4 lovec build --release --target macos-arm64 dive.main -o "$PWD/target/Dive"
./target/Dive --integration
./target/Dive --ui-check
./target/Dive --bench
./target/Dive --demo
```

The packaged `--integration` check reads its bundled sample policies. Run the standalone binary from the repository root so it can find the same policies. The UI check opens a window briefly. `--demo` uses Local. Run without flags for the regular interface. See the [live service checks](docs/Evidence.md#reproduce-the-service-checks) before opting into networked tests.

### Package a local app

To keep a stable app identity, set `DIVE_SIGNING_IDENTITY` to your signing identity before packaging and use the same identity for subsequent updates. Without it, the commands below produce an ad hoc test build tied to that version. See [Apple’s guide to code identity](https://developer.apple.com/documentation/technotes/tn3127-inside-code-signing-requirements).

Keep the explicit deployment target above for macOS 14.4. This compiler otherwise sets the minimum OS to 15.0 and Finder can refuse the app even when the executable runs from Terminal. Set `LOVE_ROOT` to the matching Love compiler source checkout. After building, the following creates a locally signed app for this Mac.

```sh
APP="$PWD/target/BUA Dive Love.app"
mkdir -p "$APP/Contents/MacOS" "$APP/Contents/Resources"
cp Info.plist "$APP/Contents/"
cp target/Dive "$APP/Contents/MacOS/"
mkdir -p "$APP/Contents/Resources/tools" "$APP/Contents/Frameworks"
HELPER="$APP/Contents/Resources/tools/DiveLink"
PA=/opt/homebrew/opt/portaudio
LIB=libportaudio.2.dylib
cp target/DiveLink "$HELPER"
cp "$PA/LICENSE.txt" "$APP/Contents/Resources/PortAudio-LICENSE.txt"
cp "$PA/lib/$LIB" "$APP/Contents/Frameworks/"
chmod u+w "$APP/Contents/Frameworks/$LIB"
install_name_tool -id "@rpath/$LIB" "$APP/Contents/Frameworks/$LIB"
install_name_tool -change "$PA/lib/$LIB" "@executable_path/../../Frameworks/$LIB" "$HELPER"
codesign --force -s - --timestamp=none "$APP/Contents/Frameworks/$LIB"
IDENTITY="${DIVE_SIGNING_IDENTITY:--}"
codesign --force -s "$IDENTITY" --identifier io.github.fire17.BUADiveLove.DiveLink --timestamp=none "$HELPER"
cp assets/Dive.icns "$APP/Contents/Resources/"
cp LICENSE "$APP/Contents/Resources/BUADive-LICENSE.txt"
cp vendor/love/LICENSE "$APP/Contents/Resources/Love-LICENSE.txt"
cp "$LOVE_ROOT/THIRD-PARTY-NOTICES.md" "$LOVE_ROOT/UNICODE-LICENSE.txt" "$APP/Contents/Resources/"
cp -R flows "$APP/Contents/Resources/"
codesign --force -s "$IDENTITY" --timestamp=none "$APP"
codesign --verify --deep --strict "$APP"
open "$APP"
```

## Scope

Apple Silicon macOS test build. Windows, Linux, general drawing and 3D editing, a global always-on overlay, arbitrary browser automation, full cross-provider failover and the HTTP MCP transport are outside this port. Projects and games use the selected realtime adapter. Normal planner, target and scheduling bindings can change while Dive runs. The standalone Agent Wayz Love viewer follows development of this port. Activity follows the running app.

[MIT](LICENSE) · [Love runtime license](vendor/love/LICENSE) · [Flow license](vendor/flow/LICENSE)
