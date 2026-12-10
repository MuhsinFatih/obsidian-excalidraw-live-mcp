# obsidian-excalidraw-live-mcp

![Claude answering questions on an Excalidraw board in Obsidian, live](assets/demo.gif)

A [Claude Code](https://code.claude.com) skill for drawing **together** with Claude on an
Excalidraw board in Obsidian. You write or sketch on the board, and Claude watches and
answers on the board, live. You don't have to switch to the chat.

This repo holds the `excalidraw-live` skill and this setup guide. The drawing itself goes through the
[`mcp-obsidian-excalidraw`](https://github.com/MuhsinFatih/mcp-obsidian-excalidraw)
MCP server and Obsidian plugin, which you install alongside it.

## How it fits together

```
 You draw in Obsidian ──► Obsidian plugin (bridge on 127.0.0.1:14790)
                                │  publishes your edits / executes drawing calls
                                ▼
 Claude Code ◄── watch.js (run by the Monitor tool) ── reports your edits
      │
      └──► obsidian-excalidraw MCP server ──► plugin ──► the open board
```

- **The plugin** runs inside Obsidian and draws through the Excalidraw plugin's own
  scripting API (ExcalidrawAutomate). It also watches the board and queues your edits.
- **The MCP server** (`server.js`) gives Claude the drawing tools (`addRect`,
  `connectObjects`, `getElements`, `startSession`, …).
- **`watch.js`** streams your edits to Claude. Claude runs it with its Monitor tool, so
  each batch of edits wakes it up.
- **This skill** teaches Claude the workflow: start a session, read the events, answer on
  the board in your style, and clean up after itself.

## Requirements

- Obsidian **desktop** (macOS, Windows or Linux) with the
  [Excalidraw plugin](https://github.com/zsviczian/obsidian-excalidraw-plugin) enabled
- [Node.js](https://nodejs.org) 18 or newer
- Claude Code (CLI or desktop app)

## Setup

### 1. Get the MCP server and plugin

```bash
git clone https://github.com/MuhsinFatih/mcp-obsidian-excalidraw.git ~/dev/mcp-obsidian-excalidraw
cd ~/dev/mcp-obsidian-excalidraw
npm install
```

The skill expects the repo at `~/dev/mcp-obsidian-excalidraw`. If you clone it elsewhere,
use your path in the steps below.

### 2. Install the Obsidian plugin

The plugin isn't in Obsidian's Community plugins store, so you copy it into your vault.
`main.js` is prebuilt, so there's no build step.

```bash
VAULT=~/path/to/your/vault
mkdir -p "$VAULT/.obsidian/plugins/mcp-obsidian-excalidraw"
cp ~/dev/mcp-obsidian-excalidraw/plugin/mcp-obsidian-excalidraw/{main.js,manifest.json} \
   "$VAULT/.obsidian/plugins/mcp-obsidian-excalidraw/"
```

Then in Obsidian:

1. Open **Settings → Community plugins**. Turn off *Restricted mode* if it's on.
2. Click **Reload plugins**, then turn on **MCP Obsidian Excalidraw**.
3. A notice says the bridge started on port 14790.

<!-- screenshot: Community plugins list with MCP Obsidian Excalidraw enabled -->

Check that the bridge answers:

```bash
curl http://127.0.0.1:14790/health
```

You should see `{"status":"ok","eaConnected":true}`.

The plugin also adds two buttons to the Excalidraw tools panel, **Summon Claude** and
**Claude on-off**, and a `✳ Claude: …` item in Obsidian's status bar.

<!-- screenshot: Excalidraw tools panel showing the Summon Claude and Claude on-off buttons -->

### 3. Register the MCP server with Claude Code

```bash
claude mcp add --scope user obsidian-excalidraw -- node ~/dev/mcp-obsidian-excalidraw/server.js
```

Keep the name `obsidian-excalidraw`: the skill refers to the server by that name.
`--scope user` makes it available in every project.

Check it:

```bash
claude mcp get obsidian-excalidraw
```

### 4. Install the skill

```bash
git clone https://github.com/MuhsinFatih/obsidian-excalidraw-live-mcp.git ~/dev/obsidian-excalidraw-live-mcp
mkdir -p ~/.claude/skills
cp -R ~/dev/obsidian-excalidraw-live-mcp/skills/excalidraw-live ~/.claude/skills/
```

To pick up updates with a `git pull` instead of copying again, symlink it:

```bash
ln -s ~/dev/obsidian-excalidraw-live-mcp/skills/excalidraw-live ~/.claude/skills/excalidraw-live
```

### 5. Start drawing

1. Start a **new** Claude Code session. MCP servers and skills load when a session starts.
2. In Obsidian, open an Excalidraw drawing.
3. Ask Claude: *"Let's draw together on my Excalidraw board."*

Claude calls `startSession`, which pins the session to the drawing you're on. Then it
runs the watcher with its Monitor tool. The status bar changes to
`✳ Claude: watching · 📌 <drawing>`.

Now write a note on the board. A faint `✳ thinking…` badge appears next to it, and
Claude answers beside it.

<!-- screenshot: a note, the thinking badge, and Claude's reply -->

For a one-off change you don't need a live session. Ask directly, for example *"add a box
for the ingress controller to my kubernetes drawing"*.

## Using it

| You want to… | Do this |
|---|---|
| Get a reply right away | Press **Cmd/Ctrl+Enter** on the board, which also closes the text box. Otherwise edits go out after a short pause (3 s by default). |
| Ask about one spot | Click **Summon Claude** in the tools panel, drag the marker next to what you mean, and Claude answers there. |
| Only be answered when you ask | Set **Watch mode** to *Summon marker only* (see below). |
| Stop Claude for a moment | Click **Claude on-off** or the status bar item. Edits made while paused are never sent. |
| Work on a different drawing | Ask Claude to switch, or run *"Pin Claude to this drawing"* from the command palette. |
| End the session | Ask Claude to stop watching. |

Several Claude sessions can run at once, each on its own drawing.

### Settings

In **Obsidian → Settings → MCP Obsidian Excalidraw**:

| Setting | Default | What it does |
|---|---|---|
| Watch mode | Everything | *Everything* sends every edit. *Summon marker only* waits for a Summon Claude marker. |
| Debounce (seconds) | 3 | How long to wait after your last edit, so one message covers a burst of edits. |
| While you're editing | Wait | *Wait* sends when you finish an edit. *Draft* lets Claude start answering while you type, with its reply drawn faded until you finish. *Send* ignores editing state. |
| Drawing (default for new sessions) | Pinned | *Pinned* keeps a session on its own drawings. *Follow* uses whichever drawing you used last. |
| Thinking badge | On | Shows `✳ thinking…` while Claude works on your edit. |
| Enabled | On | Master switch. |

You can also ask Claude to change these for the current session.

<!-- screenshot: the plugin's settings tab -->

### Status bar

| Status | Meaning |
|---|---|
| `✳ Claude: watching` | Claude is listening and your edits are sent |
| `✳ Claude: thinking…` | An edit was sent and Claude hasn't drawn yet |
| `✳ Claude: no listener` | No watcher is running. Ask Claude to start watching again. |
| `✳ Claude: paused` | Sending is off |
| `✳ Claude: 📌 <drawing> is closed` | The pinned drawing isn't open in any tab |

## Optional: the rest of your vault

The `obsidian-excalidraw` server only works on drawings. For notes, search, tags and so
on, add [MCP Connector](https://github.com/istefox/obsidian-mcp-connector) from Obsidian's
Community plugins store and register it with Claude Code from its **Access control**
settings. It can also run the Excalidraw plugin's commands, for example to create or open
a drawing, which pairs well with this setup.

## Security

- The bridge listens on `127.0.0.1` only and refuses requests that come from a browser
  (any `Origin` header) or use a host name other than `localhost`/`127.0.0.1`. Web pages
  can't reach it, and neither can other machines on your network.
- Any program running on your machine **can** reach it, and the `eaScript` tool runs
  arbitrary JavaScript inside Obsidian, which can read and write your files. Only run
  software you trust while the plugin is enabled.
- Board text is treated as you talking to Claude. The skill tells Claude to confirm in chat
  before anything that reaches outside the board, such as files, settings or messages.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `curl …/health` fails | The plugin isn't enabled, or Obsidian isn't running. |
| Status bar says `no listener` | The watcher stopped (Monitor times out after 30 minutes). Ask Claude to resume watching. |
| Claude has no `startSession` tool | The session's MCP server is out of date or didn't start. Reconnect it from `/mcp`, or start a new session. |
| Claude reads one drawing but draws on another | Same cause: an outdated server process. Reconnect it. |
| "None of this session's pinned drawings is open" | Open the drawing in any tab (a background tab is fine), or ask Claude to pin another. |
| Nothing happens after an update | Rebuild and re-copy the plugin (below), and reconnect the MCP server. |

### Updating

```bash
cd ~/dev/mcp-obsidian-excalidraw
git pull
npm install
npm run build
cp plugin/mcp-obsidian-excalidraw/main.js "$VAULT/.obsidian/plugins/mcp-obsidian-excalidraw/"
```

Then turn the plugin off and on in Obsidian, and reconnect the MCP server from `/mcp`
(or start a new Claude session).

## Credits

The MCP server and plugin are based on
[MultiUpGame/mcp-obsidian-excalidraw](https://github.com/MultiUpGame/mcp-obsidian-excalidraw)
(MIT), extended with localhost hardening and the live board watch.

## License

[MIT](LICENSE)
