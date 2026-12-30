# Dive background review

This optional Mac user service watches for completed Dive sessions. It uses the Love toolchain, an installed Codex CLI at `~/.bun/bin/codex` and the current CLI login. Each flagged run can consume up to two Codex requests. Read the [recording and data boundaries](../README.md#run-history-and-background-review-in-09) before enabling it. This is independent of app bundle signing. No cron, interval or user keystrokes are used.

Build and install from the repository root as the logged-in user. To upgrade, unload the jobs first while no review is active. Reinstall after changing the source snapshot. The example assumes a home path without XML metacharacters.

```zsh
set -e
umask 077
support="$HOME/Library/Application Support/BUA Dive Review"
base="$HOME/Library/Logs/BUA Dive Love"
domain="gui/$(id -u)"
mkdir -p "$support/Source/dive" "$HOME/Library/LaunchAgents" target
mkdir -p "$base"/{Inbox,Pending,Retry,Reviewed,Failed}
lovec test review --engine native
MACOSX_DEPLOYMENT_TARGET=14.4 lovec build --release --target macos-arm64 review.main -o "$PWD/target/DiveReviewWatch"
install -m 700 target/DiveReviewWatch "$support/DiveReviewWatch"
for name in session closing gestures launch contact controls engine realtime listen policy background background_open tree conditions windowvision grounding navigate windows markers tabs; do
  install -m 600 "dive/$name.blood" "$support/Source/dive/$name.blood"
done
for job in retry diagnosis review; do
  label="local.buadive.$job"
  pl="$HOME/Library/LaunchAgents/$label.plist"
  sed "s@__HOME__@$HOME@g" "review/$label.plist" > "$pl"
  plutil -lint "$pl"
  launchctl bootstrap "$domain" "$pl"
  launchctl kickstart "$domain/$label"
  launchctl print "$domain/$label"
done
```

All three jobs start at login and reattach on exit. Intake validates receipts before moving them. A busy reviewer processes the next pending file when the current review ends. A local review appears first as `Reviewed/<id>.local.md`. A separate online review has a 45-second timeout. An empty timeout from the first attempt moves the validated receipt to Retry. A separate listener can make one further attempt, also limited to 45 seconds. A timeout marker stays in Reviewed. There is no repeated retry. If the CLI fails or times out the local report remains available. The installed source snapshot is an input to the reviewer. Keep only the listed source files there. The worker never reads the private Runs folder. No model output is executed. If a failed review leaves a receipt in Failed, inspect it and any matching temporary output before retrying. To retry a known valid failed receipt, move any matching temporary output out of Failed and move the receipt back into Inbox.

To stop background review and prevent restart at login, move the user job definitions out of LaunchAgents. This leaves all previous recordings and queued receipts in place. Use Private mode in Dive to stop recording for the current launch.

```zsh
for job in review diagnosis retry; do
  label="local.buadive.$job"
  launchctl bootout "gui/$(id -u)/$label"
  mv "$HOME/Library/LaunchAgents/$label.plist" "$HOME/Library/Application Support/BUA Dive Review/"
done
```
