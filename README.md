# BUA Dive · Love

A native macOS desktop agent built with [Love](https://github.com/fire17/Love/blob/05c86c5e0dc443248a389649a0e5e3f22b7bef84/love/README.md). Watch a task move from input to planner, through validation and execution, then inspect the observation that came back. Change the next planner while a task is running.

[Upstream at the fork point](https://github.com/AliSharjeell/BUADive/tree/27cbdc7308e19c7efa09ddf970c5524a9607c167) · [Model and tool evidence](docs/Evidence.md) · [Live scheduling examples](flows) · [Original branch](https://github.com/fire17/BUADive/tree/main)

![The original five-step task completed in Studio using RealTalk](docs/live.png)

## Try it

1. Launch **BUA Dive Love**. It opens in **Studio**, a private set of controls inside the window. It starts with the original four-control task. Nothing is sent until you start a task or dictation.
2. For a connected run, use **RealTalk** with an installed, authenticated RealTalk 1.18 engine. For offline operation select **Local → Validate & apply**. Select **Walkthrough → Sample → Run**. The query is submitted, Turbo flips and the counter moves by one.
3. Follow **Flow** or select a stage. **Trace** shows up to 240 recent events. Choose an event to inspect it, then **Restore state** when idle in Studio. This restores the simulated controls. The history and physical Mac remain unchanged.
4. Open **Inside**. Click a path for its value and graph metadata. The tile grid shows the last observed change in the rendered Studio controls. **Models** compares published Windows measurements with the current selection.
5. Try **Local → Validate & apply**, then enter `draw house; increment; toggle; done`. Use **Rollback** during the run. The accepted plan retains its original planner and the next request uses the restored one. Switch the pacing to **Full speed** or load [Adaptive.love](flows/Adaptive.love).

![Live Love graph with the current subscribers and eight changed tiles](docs/inside.png)

## Working with the agent

- Use **Pause** and **Resume** to hold dispatch. Enter a new task to replace the remaining actions. Prefix it with `+ ` to interrupt a running batch and resume afterwards. Up to eight tasks can be suspended. `scratch that` resumes a suspended task. **Stop** or Esc in the app cancels work and closes dictation.
- **Local** accepts a small grammar, including `type Love; submit; increment`, `צייר בית`, `פתח מחשבון`, `open Downloads` and `search Love language`. Studio simulates actions. Each model receives the appropriate tool inventory for the selected target.
- **My Mac** requires **Validate & apply**. Try `open Calculator; wait 500; read` with Local. Review each action individually. The Mac adapter supports approved application launches, HTTPS URLs, web search, Downloads, listing apps or Downloads names, AX button inspection, pressing a uniquely named button, typing, scrolling, Return and Tab. Input is tied to an app process. Some operations require macOS Accessibility permission. Posted input is a receipt from the OS and may have no visible effect.
- Remote Mac planning stops at the first inspection and discards any predictions that follow it. A remote Mac batch ending in `inspect_ui` can ask for another turn. **Review labels before sending** previews the goal, application, completed tool names and observed button labels. You may decline. Each follow-up has its own action reviews. Up to three follow-ups are allowed. No screenshot is sent.
- **Dictate** asks before using the microphone. It uses RealTalk's transcription service even with Local selected. Partial text is displayed. Final phrases go to the selected planner. Say `stop` or `עצור` to cancel. Turn dictation off to keep a Local session offline.
- **Copy JSON** includes task text, observations and Studio state. Inspect it before sharing. Remote planning sends task text and context to the selected provider. Provider programs use their own credentials, policies and network. A warm session can retain earlier context until retired.

## What changes live

[engine.blood](dive/engine.blood) binds a typed Love graph. `on` connects events to handlers, `emit` submits occurrences and `put` changes state. `bind` can replace a handler without rebuilding its subscriptions. The inspector uses `inspect` and `peek`. [session.blood](dive/session.blood) handles scheduling, cancellation, execution and rollback.

**Validate & apply** checks the binding and executable, exercises an isolated graph with valid and invalid batches, then switches the live graph. This preflight cannot guarantee credentials or model availability. A failed first remote plan restores the preceding binding without resending the task. Changing target clears pending work. Replacing a planner retires an outstanding request or an unshared observation. An already accepted same-target batch continues with its original steps.

The editable [Flow policies](flows) are compiled and exercised at runtime. A pacing service must emit exactly one delay between 0 and 3,000 ms for each of control, launch and observation. All three tests must pass. Rejected changes preserve the active policy. **Undo speed** restores the previous timing. An explicit wait takes priority. New native tools still require recompilation.

## Build and verify

This branch contains Love application, adapter, tests and UI source. The current Love compiler keeps the `.blood` extension for general-purpose code. Editable Flow programs use `.love`. The XO and Flow modules under `vendor/` come from [Love at 05c86c5](https://github.com/fire17/Love/tree/05c86c5e0dc443248a389649a0e5e3f22b7bef84/love). The app uses macOS APIs via FFI and calls separately installed provider programs. There is no upstream Rust binary in the execution path.

Tested on Apple silicon, macOS 14.4. Follow [the compiler build instructions](https://github.com/fire17/Love/blob/05c86c5e0dc443248a389649a0e5e3f22b7bef84/love/README.md#build-the-compiler) at that revision, including the matching standard library store. From this checkout with `lovec` on PATH and `BLOOD_STD_STORE` set to that store, run

```sh
mkdir -p target
lovec test dive --timeout 180
MACOSX_DEPLOYMENT_TARGET=14.4 lovec build --release --target macos-arm64 dive.main -o "$PWD/target/Dive"
./target/Dive --integration
./target/Dive --ui-check
./target/Dive --bench
./target/Dive --demo
```

Run `--integration` from the repository root so it can read the sample policies. The UI check opens a window briefly. `--demo` uses Local. Run without flags for the regular interface. See the [live service checks](docs/Evidence.md#reproduce-the-service-checks) before opting into networked tests.

### Package a local app

Keep the explicit deployment target above for macOS 14.4. This compiler otherwise sets the minimum OS to 15.0 and Finder can refuse the app even when the executable runs from Terminal. Set `LOVE_ROOT` to the matching Love compiler source checkout. After building, the following creates a locally signed app for this Mac.

```sh
APP="$PWD/target/BUA Dive Love.app"
mkdir -p "$APP/Contents/MacOS" "$APP/Contents/Resources"
cp Info.plist "$APP/Contents/"
cp target/Dive "$APP/Contents/MacOS/"
cp assets/Dive.icns "$APP/Contents/Resources/"
cp LICENSE "$APP/Contents/Resources/BUADive-LICENSE.txt"
cp vendor/love/LICENSE "$APP/Contents/Resources/Love-LICENSE.txt"
cp "$LOVE_ROOT/THIRD-PARTY-NOTICES.md" "$LOVE_ROOT/UNICODE-LICENSE.txt" "$APP/Contents/Resources/"
cp -R flows "$APP/Contents/Resources/"
codesign --force -s - --timestamp=none "$APP"
codesign --verify --deep --strict "$APP"
open "$APP"
```

## Scope

This is a working macOS port of the planning, live graph, controls and a subset of desktop tools. Windows and Linux backends, general screen vision, arbitrary drawing and 3D authoring, global overlay and shortcuts, automatic retries across providers, MCP, the installer and updater remain upstream. Studio draws two simple shapes. Its tile diff watches its own controls. The full upstream demo sequence has not been reproduced.

[MIT](LICENSE) · [Love runtime license](vendor/love/LICENSE) · [Flow license](vendor/flow/LICENSE)
