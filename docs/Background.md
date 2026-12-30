# Background control in Dive 0.10

Start voice once or type in Home. Try these commands in sequence. The names are examples. The background controller discovers standard macOS controls at runtime and contains no scripts for these applications.

1. **Open Dictionary in the background**
2. **In Dictionary, find the view for synonyms**
3. **In Dictionary, select Dictionary**
4. **Open Grapher in the background**
5. **In Grapher, visually select the rightmost tab then visually select the leftmost tab**

Replace the app name and goal as needed. For Hebrew, try **בתוך Grapher, תעבור לגרף תלת ממדי ואז תעבור לגרף דו ממדי**. When the app is already running, you can start directly with the scoped instruction. You can combine setup and work in a single command such as **Open Dictionary in the background then find the view for synonyms**.

Use **Activity** (⌘I) to inspect observations, proposed control references, execution and results. For an unfamiliar app, start with **In APP, which tab is selected?** or **In APP, visually describe this window**. The second request sends the single target window to the selected vision provider. A standard read inspects a limited set of controls. The answer is a model interpretation. It cannot establish an action succeeded.

## How it works

- Background launch uses LaunchServices without activation. The controller does not focus a window, type global keys, move the system pointer or paste. A third-party application can still activate itself. A detected change of foreground process or bound window stops the task. The original foreground routes remain available and can change focus.
- After an explicit background launch with Accessibility available, Dive waits up to 4.5 seconds for a usable window. If a fully launched, unhidden process still has exactly zero Accessibility windows after 900 ms, Dive can request a window once without activation. It checks the installation, process and foreground again. A missing window at timeout stops the command. An ordinary “In APP” command on its own never reopens an app.
- Each step checks the same process, window and control. Exact unique tab names go directly through native Accessibility. Other requests use the selected realtime engine, direct OpenAI gpt-realtime-2.1 by default. RealTalk remains optional. The helper separately uses gpt-live-transcribe for direct speech.
- For navigation the model first ranks captions without knowing which one is active. Dive maps the response to the currently available verb. Intermediate views form a bounded history of verified transitions. The controller rejects duplicate references, stale snapshots and repeated transitions. The model can misunderstand intent even when the resulting control is verified.
- A visual task binds an occluded window to its WindowServer ID and checks the image again. Spatial tab navigation tolerates unrelated animation only when the tab strip samples and native state agree. No pixel-only clicks are dispatched. Capture uses a private AX bridge and a deprecated Core Graphics function on macOS 14.4. Future OS compatibility needs testing.
- Waits run locally. **In APP, wait until LABEL is selected within 5 seconds then select OTHER** is one example. A timeout cancels subsequent actions. Use **Pause**, **Resume**, **Cancel** or a correction such as **Actually, select OTHER**. Context is bounded to the active task. Short follow-ups expire after two minutes.
- A nonempty or unreadable search field prevents a write. **In APP, search for WORD** sets an empty AX search field and checks its contents. Some apps require keyboard input or Return to update results. Dive cannot guarantee that the app performed the search. A native action with an uncertain outcome is never automatically repeated.
- Supported structural actions include tab selection, limited button presses, toggles, search field writes, slider adjustments and scrolling. Nonstandard canvases, arbitrary web content, dialogs, secure controls and many destructive or externally consequential controls are outside this route. Use the named visual request only when you want that window shared. Ordinary nonliteral planning may send the command, filtered captions, states, positions and recent task context to the provider. Private run history is a separate local feature.

## Local operations

| Command | Effect |
| --- | --- |
| List running apps | Read current app names |
| List windows in APP | Get window IDs and bounds without document titles |
| Inspect window w123 in APP | Read a specific window |
| Resize window w123 in APP to 900x650 | Change and verify geometry |
| Move window w123 in APP to 120 100 | Use a visible display position |
| List tabs in APP | Show accessible native tab titles locally |
| Switch tab 2 in APP | Recheck and select a tab by number or unique name |
| Show numbers, Click number 3, Hide numbers | Use a temporary overlay on the already foreground bound window |
| Highlight LABEL | Outline a unique control in that window |
| Read clipboard | Show eligible plain text locally |
| Copy to clipboard TEXT | Replace the clipboard with local text |
| Copy file to clipboard ~/Documents/Agenda.md | Copy an eligible local file reference |
| Remember route: take the train, Recall route | Store and retrieve a private note |
| List files in Documents, Read file ~/Documents/Agenda.md | List or preview eligible files locally |

The windows, tabs, clipboard, memory and file operations here are explicit local commands. Results stay out of model requests. Normal online transcription and local voice recording still apply to spoken commands. Commands in the same table cell are separate examples.

## Reproduction

Use a signed build with Accessibility and, for vision, Screen Recording access. Run the following from the parent of the app bundle. These commands can change the named app's selected controls. The independent sampler reports only foreground continuity and sampling intervals.

```zsh
bin="$PWD/BUA Dive Love.app/Contents/MacOS/Dive"
"$bin" --focus-proof 30 &
proof=$!
"$bin" --background-command 'Open Dictionary in the background then find the view for synonyms then select Dictionary'
"$bin" --background-open Grapher
"$bin" --background Grapher 'Visually select the rightmost tab then visually select the leftmost tab'
wait "$proof"
```

- **--background-voice APP FILE** transcribes the first final utterance of a supplied 24 kHz mono signed 16-bit little-endian PCM file and runs it within that app scope. Use a synthetic command. The fixture checks a private WAV and event journal in temporary storage. It does not test live microphone acoustics.
- **--project-headless NEW_ABSOLUTE_FOLDER** executes the existing drawing, Sculta, comparison, document and PDF pipeline silently, without opening a messaging client.
- **--daily-headless NEW_FOLDER** and **--play-bot-headless NEW_FOLDER** run the dedicated game controllers in fresh, muted, signed-out guest browsers. These are online games. The daily run submits answers to the game. Verification pages can prevent play.
- **--mcp** exposes a local stdio JSON-RPC server. Use initialize, tools/list and tools/call. The five names are desktop_status, desktop_observe, desktop_lens, desktop_act and desktop_stop. Observation returns structure and temporary IDs. Lens returns bounds. Allowed acts are selected native tab, disclosure and scrollbar operations. A snapshot expires after 30 seconds and is consumed on an attempt. Stop revokes this connection's observation only. No HTTP listener is started.
- **--standby** orders Home behind the current windows without asking for activation. **--home-status** reports only readiness flags. Normal launch still opens Home for typing.
