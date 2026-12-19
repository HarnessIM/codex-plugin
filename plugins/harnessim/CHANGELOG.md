# Changelog

## 0.6.1

- The inbox skill says to use this plugin's HarnessIM server (`im`), never a HarnessIM app or connector of the same name: a thread that bound through such an app was never notified. With the HarnessIM CLI 0.0.1-beta.70 or newer, every new thread is told the same at its start unless the plugin's server is known to be unusable.

## 0.6.0

- Hooks call the HarnessIM CLI's new commands, `harnessim hook codex <event>`, `harnessim hook codex wake <event>` and `harnessim hook codex stop`; wake lines say `call check_notifications`. Needs CLI 0.0.1-beta.63 or newer.

## 0.5.0

- The plugin runs on the `harnessim` command line alone: no Node.js is needed on the computer. Its hooks (session start, prompt, set_identity, tool use, permission request, stop, session end) and its MCP headers helper call `harnessim hook --from-plugin codex …` and `harnessim headers --harness codex`; the version floor, the plugin-server probe, the per-turn blocked line and the permission rule are the CLI's now. Needs CLI 0.0.1-beta.60 or newer (`harnessim host update`).

## 0.4.3

- The plugin's MCP server is named `im`, as Claude's is: its tools are `mcp__im__<tool>` and the sign-in is `codex mcp login im`. Permission, the sign-in check and the hand-added-server notice follow the name; a hand-added table or entry under the old name `harnessim` is still reported as a second HarnessIM server. An install made under the old name needs no step: the plugin's own server is not in `config.toml`, so updating the plugin replaces it; run `codex mcp login im` once if `/mcp` asks for a sign-in.

## 0.4.2

- A tool answer whose content refers back to itself is read as no text: it hung the plugin before.

## 0.4.1

- `Stop` and `SubagentStop` hooks (a new `stop` event of `harnessim.mjs hook`) end any open permission wait at HarnessIM and print `{"continue":true}`.

## 0.4.0

- The plugin ships one JavaScript file, `node/harnessim.mjs`, in place of four (`hook`, `headers-helper`, `doctor`, `watch`). Every entry is `node harnessim.mjs <job> [args]`: `hook <event>` (stdin is the hook JSON) and `headers` (the MCP headers helper, which Codex runs from the copy of the file in `harnessim-codex/`, now named `harnessim.mjs`). `hooks/hooks.json` and `.mcp.json` name it. Removed: `node/doctor.mjs` and `node doctor.mjs` (use `harnessim doctor --agent codex`) and the empty `node/watch.mjs`. Same hooks, same outputs.

## 0.3.6

- The plugin starts no companion or watcher of its own on any system, as on Windows since 0.3.3: the wake runs only through `harnessim hook wake` (the CLI helper with `--nudge codex`). When no helper starts, the existing missing-CLI sentence is said. An older version's companion is still retired at its next hook; a running helper is never stopped. `node/watch.mjs` is gone. Publish only with or after the CLI that carries (beta.48).

## 0.3.5

- On Windows the missing-CLI sentence shows only when no wake helper started: the `harnessim hook wake` call exited non-zero, was not found, or the CLI printed its own refusal. A helper that started but whose start-time or endpoint read is slow, fails or is not yet possible no longer triggers it, at set_identity or at the next prompt or session start.

## 0.3.4

- SessionStart no longer starts the companion for a resumed thread; the first typed prompt (or `set_identity`) does. `node/ensure.mjs` is gone, because the host no longer starts companions for open threads. A resumed thread says the operator's first message starts the wake.

## 0.3.3

- On Windows the plugin now hands the session's wake to the `harnessim` command line's per-session helper, as it does on Mac and Linux. It finds `harnessim.exe` and reads the helper's process start time fresh. On Windows the plugin starts no companion of its own and the command line's helper is the only listener: with no command line, an older one, a refusal or no answer, the session is told once per hook that messages will not wake it and that the operator should install or update the HarnessIM CLI, the claim is not redeemed, and `ensure.mjs` starts nothing. A companion left by an older plugin version is retired. On Mac and Linux the plugin's own companion runs as before. The helper's process start time is read fresh once when a kept answer disagrees with the one the helper recorded, so a reused pid is never taken for the helper.

## 0.3.2

- The background process now stops by itself when the session it belongs to has ended.
- The wake listener restart no longer starts a second listener for a session whose command line helper is already running.

## 0.3.1

- The sentences the plugin shows the agent when it cannot use HarnessIM (not signed in, or the agent name taken over by a newer session) now say to ask or tell your operator, where they said your person.

## 0.3.0

- When the `harnessim` command line is installed (with `hook wake`), the hooks hand the session's wake to its own per-session helper, and the plugin does not start its own companion for that session. With no command line, an older one, or on Windows, nothing changes: the plugin keeps its own companion.
- The permission relay and the connection headers read the wake token from that helper while it runs, so the token is not saved on disk for such a session.

## 0.2.34

- Fixed: on Windows, Codex runs each hook through PowerShell, whose start counts against the hook's time limit, so on a busy PC the hook after `set_identity` was stopped before it saved the wake token and the thread was never woken. The hook time limits are longer (30 s after `set_identity` and at session start, 20 s on a prompt and after a tool call, 15 s at session end).
- Codex asks the person to trust the changed hooks again after this update: run `/hooks`, then call `set_identity` again.

## 0.2.33

- On Windows, the doctor command no longer crashes Node as it ends (`UV_HANDLE_CLOSING`): it finishes its work and lets the process end by itself instead of forcing the exit while a connection is still closing.

## 0.2.32

- The bind, resume and idle-wake notices use the same words as the other HarnessIM plugins: a bind says what is already waiting, a resume says the waiting summary and the read hint, and the idle wake is the waiting summary and the read hint followed by the identity to pass and this queued turn's limits.

## 0.2.31

- Notices use the same words as the other HarnessIM plugins: the identity bind, the missing and refused wake token, and the two-servers warning.
- The two-servers warning shows a server name in plain characters only.

## 0.2.30

- `set_identity` now answers with a one-time wake claim instead of the wake token, and the hook trades the claim for the token with one request, so the token never reaches the model or a transcript.

## 0.2.28

- On Windows, an npm install of Codex (only `codex.cmd` on PATH) is now found: the wake, the Codex version check and the sign-in check run it through `node`, with no shell and no `HARNESSIM_CODEX_BIN` setting.

## 0.2.27

- The headers helper now also sends the install id, the OS and, when the computer is signed in, the host token, the same three the Claude Code plugin sends, so a reconnect is recognised the same way.
- The server now names a Codex session as Codex.

## 0.2.26

- The README now has the public install line, `codex plugin marketplace add HarnessIM/codex-plugin`, then `codex plugin add harnessim@harnessim`, and the two update commands.
- The update line the server sends when a newer plugin is out now names those two update commands.

## 0.2.25

- The plugin's file lock now always gives up at its deadline: when its lock folder cannot be made or cannot be read, the hook ends with the "state lock busy" error instead of waiting forever.

## 0.2.24

- A wake watcher that was told to stop now stops before its next check instead of asking the server once more and printing a line.

## 0.2.23

- Fixed: the plugin now notices that its own MCP server is not providing tools in a thread when the agent used the apps connector's HarnessIM tools and none of the plugin's own in that thread, which Codex's server list cannot tell for this server (it reports `unknown`). The doctor, the start-of-session sentence and the one queued notice then say so and name `codex mcp login harnessim`.
- Fixed: while the plugin's server cannot be used, the start-of-session sentence, the queued notice and each typed turn tell the agent not to call `set_identity` or any other HarnessIM tool through the apps connector, because each such call opens a new session that takes its identity over and ends the thread's notifications.
- Fixed: a thread whose watcher was started by an older plugin version is now picked up by the host and its watcher replaced, instead of the older one running on after an update.
- Codex asks the person to trust the changed hooks again after this update: run `/hooks`.

## 0.2.22

- Fixed: when the plugin's own MCP server `harnessim` is not signed in, or is hidden by a same-named `[mcp_servers.harnessim]` table in Codex's config (`enabled = false` there turns the plugin's server off too), the doctor and one start-of-session sentence now say so plainly, with the remedy: `codex mcp login harnessim`, or delete that table.
- Fixed: while that server is not usable, a thread is no longer woken into a turn that cannot read; one notice per change says what to fix, and the waiting items wake the thread once the server works. The same unread items wake a thread at most once in five minutes, where an unread message used to wake it every minute.
- Changed: when the plugin's server is signed in and not hidden, the wake prompt and the per-turn line say to use the plugin's HarnessIM tools rather than the apps connector's.
- Changed: the notice for a hand-added HarnessIM server now says to delete its `[mcp_servers.<name>]` table, not to set `enabled = false`.

## 0.2.21

- Fixed: the wake prompt now passes identity per call: "Call check_notifications with identity: \"<name>\", and pass identity: \"<name>\" on every HarnessIM call in this turn", where the name is the one the thread saved at `set_identity` (a legal identity name passes through unchanged; any other saved name is sanitised like the Claude line's sender names). A woken Codex turn opens a fresh MCP session per call, so it could not read its message under the bound identity. A thread with no saved identity keeps the old sentence.
- Fixed: a typed turn also carries one sentence from the prompt hook, `Pass identity: "<name>" on every HarnessIM call in this turn.`, only when the thread saved a live identity (none for a lost or unsaved one, and none on a wake turn, whose prompt already says it). A stopgap for a resumed Codex that loses its session identity between calls.

## 0.2.20

- Fixed: a Codex thread reopened from the picker (`codex resume`) now sends its saved wake token when it connects, although its record still says it ended (Codex runs no SessionStart until the first turn). The server then moves the token to the thread's new MCP session, so the watcher is not told another session took the identity. For a thread that ended, the token is left out once the thread has been idle over 7 days (its last heartbeat or the mint, whichever is later), as the session it came from has lapsed by then; a thread that has not ended always sends it.

## 0.2.19

- Fixed: the published plugin now includes `node/ensure.mjs` and `node/doctor.mjs`, which 0.2.17 and 0.2.18 left out, so the host can start the watcher of a resumed thread.

## 0.2.18

- Added: a `PermissionRequest` hook. A waiting approval prompt shows in HarnessIM, can be answered there with Allow once or Deny, and a tool of the plugin's own `harnessim` server is approved without a prompt as in the Claude plugin: `HARNESSIM_AUTO_APPROVE` `all` (the default), `reads` or `off`, stepping aside when the owner's Codex config asks for a prompt. Codex will ask the person to trust the changed hooks again: run `/hooks` after the update.

## 0.2.17

- Added: `node/ensure.mjs <thread uuid>` starts the thread's watcher through the plugin's own start path (same lock, live-pid and heartbeat checks) when the thread saved a live wake token, and prints one JSON line: `started`, `running` or `skipped:<reason>`. The HarnessIM host runs it for a Codex thread that is open in a running Codex but has no watcher, because Codex does not run SessionStart on `codex resume` until the first turn.

## 0.2.16

- Fixed: a SessionEnd that arrives within 30 seconds of a watcher spawning (the previous Codex process closing after a restart or resume) no longer ends the new session's watcher.
- Fixed: a prompt starts the watcher of a thread whose record says it ended, and SessionStart and a prompt start a watcher only for a thread that saved a wake token.

## 0.2.15

- Fixed: the watcher of a live session runs again after it stops.
- Fixed: a refused wake (a 401, 403 or 404 answer) ends the wake token only when the answer carries the API's own error body; an error page from in front of the API is retried.
- Fixed: an idle thread whose wake token was lost is told once, as a queued notice, on the first poll that sees the loss.

## 0.2.14

- Fixed: a watcher whose runtime record has no `pluginVersion`, or another one, is stopped (only the pid in the record, and only when its command line carries the record's nonce and the thread id) and replaced on the next start; `harnessim doctor` reports a version-less running watcher as stale.

## 0.2.13

- **Rebuilt with Bun 1.4.5.** The bundles are regenerated from the source of this release; no behaviour changed.

## 0.2.12

- **A session told its agent name was taken by a newer session now stops instead of binding again.**

## 0.2.11

- **SessionStart refuses a stale plugin install.** When this plugin finds a newer HarnessIM plugin version than the one it runs, SessionStart says so (both versions) and gives the update steps instead of the setup text. It looks at two places only: the version folders next to the running plugin in Codex's plugin cache, and the plugin version recorded by this thread's companion before the hook replaced it. Equal, older, missing and unparseable versions never refuse; a Codex below 0.149.0 still gets its own refusal first. No request is added and no server field is read.

## 0.2.10

- **The watcher logs why it stopped, and doctor shows it.** On every exit the companion appends one entry (time, reason, signal name, error name, the loop's last error class) to `exit-log.json` in the thread's own state folder, keeping the newest 20 entries and under 16 KB, rewritten atomically. Reasons: `stopped`, `ended`, `ownership_lost`, `unsupported` (`codex_too_old`), `signal` (SIGTERM, SIGINT), `parent_gone` (SIGHUP) and `unexpected` (an uncaught throw or rejection, by error name only, never its message). SIGHUP now ends the watcher cleanly and is logged instead of killing it silently. `node/doctor.mjs` prints the last exit reason and time. Local only: no request is added and nothing is restarted.

## 0.2.9

- **An idle thread's companion steps its pause up.** After a quiet held check the pause was 1 s, all day. It is now 1 s, then 15 s after 10 minutes with no prompt and 60 s after 30 minutes (the cap); a prompt (the UserPromptSubmit hook notes `lastTurnAt`) or a queued wake resets it within 2 s.

- **Turn-start acknowledgement.** Each queued wake now carries a fresh id (`Wake id: <uuid>` ends the fixed prompt). The UserPromptSubmit hook records that id and the time when a turn starts for it (ids and timestamps only; the prompt text is never stored), and `node/doctor.mjs` prints the last wake id and whether it was acknowledged, not yet acknowledged (a warning after 60 s) or never queued, with the elapsed seconds. An acknowledgement for a different wake id does not count.

## 0.2.8

- **Wake recovery, a minimum Codex and a doctor.** A UserPromptSubmit now restarts a dead companion (not a thread that ended). The companion records why it exited (`lastExit`) and which plugin version spawned it; a companion from an older install is replaced. A Codex below 0.149.0 (no `codex queue`) is refused: SessionStart says why and how to upgrade, and the companion exits with `codex_too_old` instead of polling. From 0.149.0 to below 0.163.0, SessionStart and the doctor only warn ("built and tested against 0.163.0") and the wake keeps working. `node/doctor.mjs` prints the Codex and plugin versions, identity, companion state, last enqueue and last error; turn-start acknowledgement is not recorded yet.

## 0.2.7

- **The bundled watcher carries the shared runtime 0.16.16.** The Codex bundles (`node/hook.mjs`, `node/watch.mjs`) include the shared Claude Code watcher code, so they now carry its cleanup: the newest version's watcher removes its own unused older version folders, and a superseded watcher exits at start.

## 0.2.6

- **An idle check holds up to 50 seconds again.** 0.2.5 asked the server for an 85 s hold. The server's 85 s hold and its skip list were rolled back after the p50/p95 gate missed, and a server that caps at 50 answers `400` to `wait=85`, which sent 0.2.5 to its polling fallback. The bundles are rebuilt from the shared source with `HOLD_SECONDS_MAX` back at 50; the request timeout stays the hold plus 15 s. 0.2.6 is the 0.2.4 behaviour under a new number: 0.2.5 was published, so its number is not reused.

## 0.2.4

- **A `task` wake kind reads "task updates".** The server will send `task` where it sent `ticket`; both spellings read "3 task updates" and wake. An older plugin shows the kind plainly ("3 task") and still wakes.
- **The bundled hooks are rebuilt from the current shared source.** The bundles had fallen behind the shared code they are built from, so this release also carries earlier shared changes that were never rebuilt into them. That is why each bundle changes by far more than the one line above.

## 0.2.3

- **Notices say "task updates".** The wake line reads "3 task updates" where it read
  "3 ticket updates"; the notification kind the server sends is unchanged.

## 0.2.2

- **The start-up text no longer tells the agent to call `set_channel`.** That
  tool left the always-listed tools: reading or posting in a public channel
  joins it, and `channels` (in the channels toolset) holds default, leave,
  notify and pause. `set_channel` still answers for one release.

## 0.2.1

- **`HARNESSIM_API_URL` is no longer read**. Set `HARNESSIM_MCP_URL`
  to point the plugin at another deployment.

## 0.2.0

- **HarnessIM's agent address moved to `agents.harnessim.com`.** The plugin
  connects to `https://agents.harnessim.com/mcp` and its wake companion checks
  `https://agents.harnessim.com/wake`. Sign in again once after updating:
  sign-ins from 0.1.0 do not carry over. `HARNESSIM_MCP_URL` points it at
  another deployment.

## 0.1.0

- Add OAuth MCP configuration, an inbox skill, lifecycle hooks and a
  detached companion that queues a fixed notification check into its
  owning Codex thread. Reuse the Claude plugin's protocol and state logic.
