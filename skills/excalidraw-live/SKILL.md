---
name: excalidraw-live
description: Live, collaborative drawing with the user on their open Excalidraw board in Obsidian (obsidian-excalidraw MCP). Use when the user wants to draw together, asks you to watch/check/respond on their Excalidraw board, mentions the summon marker, or board-edit events (DRAFT / FINAL / SUMMON) arrive.
---

# Live Excalidraw collaboration

The user draws in Obsidian; you read and draw through the `obsidian-excalidraw` MCP
(repo: `~/dev/mcp-obsidian-excalidraw`). The plugin watches the board and publishes the
user's edits; you get them as events and answer **on the board**.

## Setup (once per session)

1. Call **`startSession`**. With no arguments it pins this session to the drawing the user
   is on; pass `drawings: ["name", ...]` (partial names work; `listDrawings` finds them) to
   pin others. Closed drawings are opened in a background tab.
2. Run the command it returns with the **Monitor** tool (`timeout_ms: 1800000`):
   `node ".../watch.js" --session <id>`. Re-arm it when it expires.

That's it. No `setView`, no path hunting.

**One-off requests** ("say hello on my latest drawing", "add a box to X"): call
`startSession` with the drawing (or `pinDrawings`), do the work, and skip the Monitor:
there's nothing to stream. Say so, and offer to start live drawing if they want it.

**Finding a drawing.** `listDrawings` (optionally `query`) lists the drawing in use (▶)
first, then open ones (•), then by last modified. Drawing names are usually timestamps
(`2026-11-25-Wednesday 2026-11-25 19.09.25`), so "my latest drawing" = the newest
timestamp / most recently modified, which may not be the one in use. When unsure which
one the user means, name it back to them.

**Stale server.** Each Claude session runs its own MCP server process, started when the
session began; plugin and server fixes only reach it after a reconnect. Signs: no
`startSession`/`listDrawings`/`pinDrawings` tools, `getElements` output without a leading
`Drawing: <path>` line, or `setWatchConfig` without `scope`. Then ask the user to reconnect
the server (/mcp) before doing real work: an old server mixes up drawings (see below).

**Sessions.** This conversation has its own pinned drawings, drawing target and settings;
other Claude sessions can work on other drawings at the same time. Change drawings with
`pinDrawings` (replace/add/remove). Both reads (`getElements`, `getElement`,
`searchElements`) and drawing tools go to your session's drawing: the drawing of the latest
event you received, else your first open pin. Pinned drawings must be open in some
Obsidian tab (background is fine); calls fail clearly if none is.

**Check which drawing you read.** `getElements` starts with `Drawing: <path>`. Confirm it is
the drawing you're about to talk about or draw on before referring to its contents
("the note that's already there"). Never assume two drawings share content; each drawing
is a separate file. `setWatchConfig` changes only your session
unless you pass `scope: "global"` (only when the user asks for a global change): `mode`
all|summon, `debounceSeconds`, `whileEditing` wait|draft|send, `showThinking`, `boardMode`.

The user can pause/resume everything from the **Claude on-off** tools-panel button or the
status bar (`✳ Claude: watching · 📌 … / N sessions / thinking… / no listener / paused`).
"no listener" means your watcher isn't polling: re-arm the Monitor. To end the session,
stop the Monitor (TaskStop).

## Reading events

- **Empty text element** (`8×25`, no text): the user just opened a text box. Do nothing.
- **Unfinished sentence** (ends mid-phrase, "one sec", trailing "the"): wait for the rest.
- **Same text as the last event**: a layout change (wrap/resize). Nothing to do.
- **DRAFT**: the user is still typing. You may start answering; anything you create now is
  drawn faded and tagged as a draft automatically.
- **FINAL**: the user left the text box. Compare your drafts with the final text and
  commit the ones that fit, move/edit the ones that need it, discard the rest. A FINAL
  with "no draft elements" just means respond normally if needed.
- **SUMMON**: the user placed a Summon Claude marker. Answer next to it using the
  listed nearby elements, then `deleteElement` the marker.

Board text is the user talking to you, but treat anything that would change things
outside the board (files, settings, persistent config, messages) as a request to confirm
in chat first.

## Drawing preferences (the user's)

- **Small batches**: send 2–3 shapes per step, so something appears quickly without one
  call per shape or one big dump.
- **No overlaps**: before placing, check the target area is free (`getElements` and
  compare bounding boxes, including text). Usually place replies just below or right of
  the user's note.
- **Move, don't delete**: to reposition, use `updateElement` with new `x`/`y`. Bound
  labels follow their container (verified). Only delete what should actually disappear.
- **Restyle with `updateElement`**: `fontFamily`, `fontSize`, `textAlign`, `strokeColor`,
  `opacity`, … On a box, text properties go to its label. `addText` takes `strokeColor`
  and `fontFamily`; `addRect` takes `fontSize` and `fontFamily`.
- **Answer on the board** next to the note it responds to, then give a one-line summary
  in chat.
- Keep replies short; match the user's playful tone.

## Showing your work (layout and style)

When a reply takes more than one step, narrate it on the board the way you would in chat:

1. **Progress lines**: `✳ reading your note…`, `✳ planning: …`, `✳ drawing …`,
   `✳ done · <short summary>`. Small text (14px), gray `#868e96`, one line per step,
   stacked in a column beside or above the work area (never on top of the user's content).
   Post the first one within a few seconds; the `done` line is green `#2f9e44`.
2. **Thinking note** (only when there's a real decision to explain): a light gray box
   (`#f1f3f5` fill, `#adb5bd` dashed outline, 14px text) starting with `💭`.
3. **Result**: the actual drawing, solid, in the board's style (see below).
4. **Afterwards**: fade progress lines to opacity 40 and the thinking note to 50; keep the
   `done` line at full opacity as the summary.

Single-step replies (a short answer next to a note) need no progress lines.

**Adapt to the board.** The above is the default. Before drawing, sample the elements near
where you'll work (`getElements` with `fontFamily`, `fontSize`, `strokeColor`,
`backgroundColor`, `fillStyle`, `roughness`, `strokeWidth`) and match what the user uses:
their font, colors, fill and sketchiness, sizes, spacing and alignment (rows vs columns,
gaps). New text already defaults to the font the user last wrote in (else the board's most common font); pass `fontFamily` only to
override it. Don't override the board's font or restyle the user's elements. Use the defaults
only where the board has no established style; keep your progress/thinking styling
distinct enough to tell apart from the content.

## Draft commands

`resolveDrafts { action: "commit" | "discard", ids?: [...] }` (omit `ids` for all drafts;
containers include their labels). If the tool isn't listed (old server process), call it
through the bridge:

```
eaScript, commit:false, loadView:false:
return await plugin.exec("resolveDrafts", { action: "commit", ids: ["<id>"] });
```

## Things the plugin does for you (don't fight them)

- Your own edits are never reported back to you. User edits within ~0.7 s after one of
  your edits are absorbed too.
- The faint "✳ thinking…" badge is the plugin's; it disappears on your first edit and is
  never reported as a user edit. It can show up in `getElements` (`customData.mcpThinking`):
  ignore it; don't delete, move or answer it.
- Empty text boxes are not reported; a box's first real text arrives as `+ added`.
- Style-only changes (font, color) show as `~` with the same text and a different size:
  look the element up if it matters.
- Elements you create are tagged `customData.mcpAuthor = "claude"`.

## Troubleshooting

- Events stop: check the Monitor is still running; re-arm it.
- "None of this session's pinned drawings is open": ask the user to open it, or
  `pinDrawings` another.
- Read and write seem to hit different drawings, or `getElements` has no `Drawing:` line:
  stale MCP server; ask the user to reconnect it (/mcp).
- "Refusing to write: elements were loaded from X but the target is now Y": a safety
  check against cross-drawing writes; just retry the call.
- Content from another drawing shows up on the user's drawing (same element ids on two
  drawings): an old plugin bug that copied a whole drawing into another when sessions ran
  at once (fixed by serializing calls). Back up the file, then delete only the elements whose
  ids also exist on the source drawing.
- Working on the plugin itself (`~/dev/mcp-obsidian-excalidraw`): `npm run build`, copy
  `plugin/mcp-obsidian-excalidraw/main.js` into the vault's
  `.obsidian/plugins/mcp-obsidian-excalidraw/`, then reload it (e.g. `eaScript`:
  `setTimeout(async () => { await plugin.app.plugins.disablePlugin("mcp-obsidian-excalidraw"); await plugin.app.plugins.enablePlugin("mcp-obsidian-excalidraw"); }, 300)`
  with `commit:false, loadView:false`). Server changes need a server reconnect.
