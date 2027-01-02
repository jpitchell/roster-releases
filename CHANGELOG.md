# Roster changelog

## 0.11.1 (14) — 2027-01-02

### Improved

- In a linked group, messages from earlier days now show the date as well as the time.
- A request that nobody answers within 24 hours now shows as expired. Before, it still said it was waiting for an answer.

### Fixed

- Linked sessions stay linked, but a conversation between them expires after 24 hours without a message. An agent that replies to an expired one is now told that, and how to start a new one. Before, it was told that the session wasn't available.
- When Roster refuses a linked message, the agent is told that it wasn't sent. If a message may already have gone out, the agent is told not to send it again as a new one.

### After updating

- If you use linked sessions, click Update for the Roster skill in Settings > Session Sharing. Then start new sessions so they load it.

## 0.11.0 (13) — 2026-12-31

### New

- An agent can ask to link its session with up to 8 others at once, and you approve the whole list with one click. Ask the session that coordinates the work to link the others, instead of pasting a prompt into each one.

### Improved

- A link request lists every session and says which group it creates or changes before you approve it.
- The notification for a request with several sessions opens the full list for review. You approve it in Roster.
- Linking the requested sessions yourself also answers the request.
- In a linked group, replies now appear under the request they answer, with their own status and time.

### After updating

- If you use linked sessions, click Update for the Roster skill in Settings > Session Sharing. Then start new sessions so they load it.

## 0.10.0 (12) — 2026-12-30

### New

- Let a Claude Code session hand work to a Claude or Codex worker and get the answer back in the same conversation. A worker is a normal session, in its own worktree by default, that can edit files and run commands without asking you. Workers are off until you turn on Worker Execution, which first shows what they can do. Codex sessions can't ask for workers.
- Use Session Sharing from Antigravity. One Install button in Settings connects both Antigravity Desktop and the `agy` command.
- Link Antigravity sessions with Claude and Codex sessions so they can message each other. You still approve every link.
- Open worktrees and resume sessions in Rex. Choose it in Settings > General > Terminal.

### Improved

- A Claude session now appears on every worktree it worked in, marked Attached, not just the one it's stored under. Remove Worktree counts those sessions too.
- If Codex is waiting for you to approve Roster's hooks, Check Setup now says so and tells you where to do it.
- You can leave a message open on the Collaboration page while other sessions keep updating and receiving messages.

### Fixed

- With a long Claude history, sharing now reads your most recent sessions first, so an active session is less likely to be missed.
- Agents can find sessions for a worktree when its path goes through a link, such as `/tmp`.
- Antigravity messages show only what you typed, without extra tags.
- A linked session no longer shows as Listening after its listener has stopped.

### After updating

- If you use linked sessions, click Update for the Roster skill in Settings > Session Sharing. Then start new sessions so they load it.
- To use Antigravity, click Install next to Antigravity in Settings > Session Sharing, then start a new conversation. In Antigravity Desktop, Roster's tools may not appear until your second message.
- To use workers, open Collaboration, click Show Steps to add Roster's entries to Claude Code, then click Turn On. Start a new Claude Code session afterward.
- If macOS asks whether `roster-mcp-bridge` may use the Keychain, choose Always Allow. Antigravity needs it to connect.

## 0.9.0 (11) — 2026-12-28

### New

- Set up Session Sharing with buttons instead of copied commands. Roster can add its server, hooks and auto-approve rules to Claude Code, its server and hooks to Codex, and install or update its skill for both. It changes only its own entries, and only when you click.
- Roster backs up each existing file before changing it. Backups are in `~/Library/Application Support/dev.jeffpitchell.Roster/Configuration Backups`. They can contain credentials from your own configuration, and Roster never deletes them.
- An agent that creates a link invite can now find out whether you approved it, and start messaging right away.

### Improved

- Live Sessions settings are more compact, with details you can expand. The commands and snippets are still there if you prefer to copy them.
- When several agents read sessions at once, their requests wait briefly for a turn instead of failing as busy.
- An invite code still works if the first try failed because Roster was busy.

### Fixed

- A Claude Desktop session that moved to another worktree can be messaged again, and no longer makes session lookups fail.
- Roster says it quit unexpectedly only when linked messages were actually lost.
- Linking to a session with a very long transcript no longer runs out of time.

### After updating

- If you use linked sessions, click Update for the Roster skill in Settings > Session Sharing. Then start new Claude and Codex sessions so they load it.

## 0.8.0 (10) — 2026-12-26

### New

- The Collaboration page has a new design. Link requests and messages that may not have arrived appear at the top under Needs You, each linked group has its own card, and selecting a message shows its details.
- The menu bar shows what needs you and the state of each linked group.
- Linked sessions can hold threaded conversations. An agent can ask for a reply, wait for it and get the right answer to each question, even when replies arrive out of order.
- Agents can look for sessions across all of a project's worktrees, not just the current one.
- Turn on Live Session Integration to let a Claude Code CLI session pick up a waiting message when it finishes a turn. It's off by default, and you install the hooks yourself.
- Turn on Capture Codex Replies to send a Codex session's final answer back to the linked session that asked for it. It's off by default and needs Codex 0.167.1 or later.

### Improved

- Notifications about link requests and paused groups are clearer, and clicking one opens the matching item.
- Session Sharing settings are shorter, with setup steps you can expand and one-click copy buttons.
- Remove Worktree warns you about ignored files it would also delete, such as `.env`.
- Roster warns you when Claude Desktop's Worktree switch could start a new session on another branch.

### Fixed

- Remove Worktree no longer deletes files that Git was set to hide, or changes you made after confirming.
- You can continue a session from a worktree it's attached to. If Roster can't continue a session, it now says why.
- A linked session that becomes unavailable no longer blocks messages from the others.
- Search indexing no longer freezes Roster at launch.
- Fixed a rare crash while running Git commands.

### After updating

- If you use linked sessions, copy the Roster skill again from Settings > Session Sharing. Then start new Claude and Codex sessions so they load the new tools.
- If you turn on Live Session Integration, run the approval command shown in Settings and choose Always Allow when macOS asks about `roster-hook`.

## 0.7.0 (9) — 2026-12-19

### New

- Index local Google Antigravity Desktop and `agy` CLI sessions alongside Claude and Codex, attaching each session to its Git worktree (and marking secondary worktrees as Attached for multi-workspace sessions).
- View full Antigravity transcripts in the transcript viewer—with grouped tool calls, command runs, file edits, and session details—and include Antigravity transcripts in opt-in in-memory content search.
- Resume Antigravity CLI sessions in Terminal with `agy --conversation`. Antigravity Desktop sessions stay listed with a note that Desktop doesn't support opening a conversation by link yet.
- Label non-main worktrees under `~/.gemini/antigravity/worktrees` as Created by Antigravity in Cleanup.
- Expose Antigravity Desktop and CLI sessions as read-only history through Local Session Sharing MCP (linked session messaging for Antigravity is not yet supported).

## 0.6.0 (8) — 2026-12-14

### New

- When you scroll up in a transcript, a round arrow button appears at the bottom of the
  panel. Click it to jump to the latest entry. It goes away once you reach the end.

### Fixed

- In a long transcript, ⌘↓ and following new entries now reach the very end. Before, they
  could stop a little short, and the transcript would then stop following new entries.

## 0.5.1 (7) — 2026-12-14

### Improved

- Session search is much faster. Matching session titles appear as soon as you type, and
  matches from session contents fill in below them within a moment instead of after
  several seconds.
- Indexing session contents at launch takes a few seconds instead of about twenty, and
  later refreshes re-read only the sessions that changed.
- In the command palette, sessions whose title matches are listed above sessions that
  match only in their contents.

## 0.5.0 (6) — 2026-12-14

### New

- An open transcript now updates on its own when its session changes. If you're reading
  further up, your place is kept; if you're at the bottom, it follows new entries. The
  "Updated — Reload" button is gone.

### Improved

- While Roster indexes session contents at launch, the footer shows a progress bar with how
  many sessions have been read out of the total.
- Earlier entries you loaded with "Load more" stay loaded when a transcript refreshes.

## 0.4.0 (5) — 2026-12-14

### Improved

- Switching back to Roster shows session changes almost at once. Sessions now update first and Git status follows, instead of the whole list waiting for Git.
- Roster keeps the list current while it is in the background. A session change appears within a few seconds, and a new or removed worktree within about a minute, so the list is usually up to date before you switch back. Git status, such as branch state and local changes, still refreshes only when Roster is in front.

## 0.3.0 (4) — 2026-12-13

### New

- A Codex thread that works in another worktree now appears on that worktree's page too, marked "Attached", and keeps that worktree from looking idle. Its pull requests appear in that worktree's Pull requests group. It still counts as one session in counts and search.
- Codex sessions show who started them. Threads another agent created have an "Agent" badge, ones handed off from ChatGPT have a "From ChatGPT" badge, and Session details has a "Started by" row.

### Fixed

- Codex threads started by another agent or handed off from ChatGPT were hidden like subagents. They now appear in Roster.

## 0.2.0 (3) — 2026-12-13

### New

- Claude sessions started through Remote Control or a claude.ai project thread show a "Remote" badge. Session details shows their Remote Control state and has **Open on claude.ai**, also in the row's context menu.
- Roster can list your Codex cloud tasks in a Codex Cloud group on Other Sessions, with each task's status and environment, **Open in Browser**, and **Copy Apply Command**. It's off by default: turn it on in Settings → Sources → Cloud Sessions. It needs the Codex CLI installed and signed in.

### Improved

- For a worktree under `.claude/worktrees`, Roster now explains that Claude Desktop starts new sessions in the project folder instead of the worktree.

### Fixed

- Claude Code terminal sessions no longer show "Untitled session" when the title appears late in the transcript, and titles Claude Code revises or you rename now update in Roster.

## 0.1.1 (2) — 2026-11-14

### Improved

- The sidebar now marks each project's main worktree with a house icon and "Main" before its details, so you can tell it apart without opening it.

## 0.1.0 (1) — 2026-11-11

The first release of Roster: a Mac companion that lists your Git projects and worktrees with the Claude Code, Claude Desktop, and Codex sessions that belong to them, and opens each one in its own app.

### New

- See every project, worktree, and agent session on your Mac in one window, with branch, local changes, size on disk, and recent activity.
- Open a session in Claude Desktop, Claude Code, or Codex, or start a new one in a worktree.
- Read a session's full transcript in Roster and find text in it with ⌘F.
- Search session names, and opt in to full-text and semantic search of conversations. The search index stays in memory and is cleared when you quit.
- Find sessions outside your projects in Other Sessions (⇧⌘F).
- Review worktrees in Cleanup and remove the ones you no longer need, with a confirmation showing local changes and unpushed commits, Undo where nothing was lost, and an option to delete leftover branches.
- Turn on Session Sharing to let Claude Code and Codex read your past sessions through a local MCP server. It's off by default.
- Link sessions so agents can message each other through Roster. Agents can ask to link, and you approve each request.
- Roster checks for updates and installs them for you. You can turn this off in Settings.

