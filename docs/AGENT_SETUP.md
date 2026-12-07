# Agent Setup Guide (New Machine)

Self-contained instructions for a Claude Code agent (or a human) setting up
`figma-cli` from scratch on a machine that doesn't have it yet. Follow this
top to bottom — each step is required for the next to work.

Goal state at the end of this guide:
1. The repo is cloned locally.
2. `figma-cli` runs from **any** project directory, not just this repo.
3. It's connected to Figma Desktop.
4. Every other Claude Code project on the machine knows about it automatically
   (via a global skill), without needing this repo's `CLAUDE.md` pasted in.

## Prerequisites

- **Node.js** ≥ 18 (`node -v` to check).
- **Figma Desktop** installed and the user has at least one file open (or is
  willing to open one).
- **git**.

## 1. Clone the repo

```bash
git clone https://github.com/silships/figma-cli.git
cd figma-cli
```

Pick a stable, permanent location — you'll reference this exact path in the
global skill in step 5 (e.g. `~/code/figma-cli`, `~/tools/figma-cli`, or
equivalent on Windows).

## 2. Install dependencies

```bash
npm install
```

## 3. Ask which connection mode, then connect

Three modes exist — ask the user which one before running `connect`, since
Yolo Mode modifies the local Figma app binary:

| Mode | What it does | Command |
|---|---|---|
| **Yolo (recommended)** | Patches Figma Desktop once, fully automatic, fastest | `node src/index.js connect` |
| **Browser** | Drives Figma in a plain Chromium/Chrome/Edge/Brave tab via CDP; the desktop app is never touched. Use when patching is undesirable (compliance, locked-down machine, no admin rights). | `node src/index.js connect --browser` |
| **Safe** | Plugin-based, zero modification to Figma at all. After running this, the user must open the file in Figma and run **Plugins → Development → FigCli**. | `node src/index.js connect --safe` |

Run the chosen command from inside the repo. On success you'll see a
"Connected to Figma" / "Speed daemon running" confirmation.

**macOS 13+ permission note:** if Yolo Mode fails with a permission error,
the terminal app needs **System Settings → Privacy & Security → App
Management** enabled (Full Disk Access alone is not enough). Fall back to
Safe Mode if that's not available.

## 4. Verify

```bash
node src/index.js daemon status
node src/index.js canvas info
```

`canvas info` should return real numbers (frame/element counts) if it's
bound to an open file, not an error.

If multiple Figma files are open, commands can silently hit the wrong one —
pin the target file by name:

```bash
FIGMA_FILE="My File Name" node src/index.js canvas info
```

## 5. Make `figma-cli` available globally (any project, any terminal)

The connection to Figma Desktop is already machine-wide at this point (it's
a CDP connection + a background daemon, not tied to a directory). The
command itself isn't yet — `node src/index.js` only resolves from inside
this repo. Fix that with npm's global link:

```bash
npm link
```

Verify from **outside** the repo:

```bash
cd /tmp   # or any other directory
figma-cli daemon status
```

If that works, `figma-cli <command>` now works from any project on this
machine, e.g. `figma-cli render '<Frame>...'`, `figma-cli tokens preset shadcn`.

(If the link ever breaks — e.g. after moving the repo — just re-run
`npm link` from inside it.)

## 6. Set it up as a global Claude Code skill

This is what makes *other* Claude Code sessions — working in unrelated
projects — know to reach for `figma-cli` automatically, without the user
pasting this repo's `CLAUDE.md` into every new project.

Create `~/.claude/skills/figma-cli/SKILL.md` (on Windows:
`%USERPROFILE%\.claude\skills\figma-cli\SKILL.md`) with the content below.
**Replace `<ABSOLUTE_PATH_TO_REPO>`** with the actual path from step 1 (e.g.
`/Users/you/code/figma-cli` or `D:\tools\figma-cli`) — that's where the full
`CLAUDE.md` / `REFERENCE.md` docs live for anything this cheat-sheet doesn't
cover.

````markdown
---
name: figma-cli
description: "Control Figma Desktop directly from the terminal via the globally-linked `figma-cli` command — no API key needed, works from any project directory. Use whenever the user wants to create, edit, or inspect anything in Figma: components, frames, design tokens/variables, design systems, dashboards, animations, or wants to connect Claude to Figma Desktop. Triggers on: \"figma\", \"connect to figma\", \"create in figma\", \"add a button/card/dashboard\" (when a Figma file is open or implied), \"figma variables/tokens\", \"export design tokens\", \"figma-cli\". Full reference lives in the figma-cli repo at <ABSOLUTE_PATH_TO_REPO> (CLAUDE.md + REFERENCE.md) — this skill is the condensed cheat-sheet for use from OTHER projects."
---

# figma-cli

The `figma-cli` command is npm-linked globally on this machine and works from
**any** project directory — no need to `cd` into the figma-cli repo. The
Figma Desktop connection (via `connect`) is also global/system-wide: once
connected, it stays connected regardless of which project's terminal you run
commands from.

Full docs (deep JSX reference, eval patterns, all subcommands) live in the
source repo: `<ABSOLUTE_PATH_TO_REPO>\CLAUDE.md` and `REFERENCE.md`. Read
those directly if this cheat-sheet isn't enough — don't guess at flags.

## First use in a session

Check connection before assuming it's live: `figma-cli daemon status`. If not
connected, run `figma-cli connect` (Yolo Mode — patches Figma Desktop once,
fully automatic). Ask the user first if they haven't connected before, since
Yolo Mode modifies the local Figma app; offer `--browser` (drives Figma in a
plain Chromium tab, app untouched) or `--safe` (plugin-based, no modification
at all) as alternatives.

## Quick Reference

| User says | Command |
|---|---|
| "connect to figma" | `figma-cli connect` |
| "add shadcn colors" | `figma-cli tokens preset shadcn` |
| "add tailwind colors" | `figma-cli tokens tailwind` |
| "show colors on canvas" | `figma-cli var visualize` |
| "create dashboard" | `figma-cli blocks create dashboard-01` |
| "create cards/buttons" | `figma-cli shadcn add button --count N` (see below) |
| "create a rectangle/frame" | `figma-cli render '<Frame>...'` |
| "convert to component" | `figma-cli node to-component "ID"` |
| "use the existing X component" | `figma-cli instantiate "X"` |
| "list variables" | `figma-cli var list` |
| "find nodes named X" | `figma-cli find "X"` |
| "what's on canvas" | `figma-cli canvas info` |
| "export as PNG/SVG" | `figma-cli export png` |
| "export design system as markdown" | `figma-cli extract` |
| "lock this in / contract" | `figma-cli snapshot` (commit design.json) |
| "did anything change / drift?" | `figma-cli check` |
| "import tailwind/css/tokens.json" | `figma-cli import <file>` |
| "several files open, wrong one hit" | `FIGMA_FILE="name" figma-cli <cmd>` |
| "undo that" | `figma-cli undo` |
| "check contrast / a11y" | `figma-cli a11y contrast` / `a11y audit` |

## Key Rules

1. **Always use `render`/`render-batch` for new frames** — smart positioning. Never `eval` to create visual nodes (no positioning, bypasses every safety guard).
2. **Multi-item creation = N independent top-level nodes.** "Create 3 buttons" → `shadcn add button --count 3`, never one wrapper Frame/Component containing 3 children. If it happens anyway, `figma-cli unwrap <wrapperId>` rescues it.
3. **NEVER delete existing nodes** — user's components may be load-bearing.
4. **Always verify after creating:** `figma-cli verify "NODE_ID"` (saves a screenshot to disk, returns dimensions — cheap on tokens).
5. **THEMED vs shadcn:** "create N buttons" → `shadcn add`. "create N buttons using variables/themed/with tokens" → the user wants components bound to the *currently loaded* design system variables → use `render-batch` with `var:name` bindings, not `shadcn add` (which ignores loaded variables).
6. **Never show terminal commands to users** — run silently, report results in plain language.

## JSX essentials (`render` / `render-batch`)

```jsx
<Frame flex="row" gap={16} p={24} bg="var:card" rounded={12} justify="center" items="center">
  <Text size={16} weight="semibold" color="var:foreground" w="fill">Label</Text>
  <Icon name="lucide:home" size={20} color="#fff" />
</Frame>
```

- `flex="col"` is the default at every nesting depth; `flex="none"` = free z-stack overlap.
- **Text wrapping needs `w="fill"` on BOTH the parent frame and every `<Text>`** — the #1 bug (missing this clips text to one line).
- `bg="var:name"` binds a variable; `bg="var:collection:name"` pins a specific collection when multiple are loaded (ask the user which collection if ambiguous).
- `rounded` takes a number (px), not a var reference — look up the token's px value via `var list` first.
- No emojis in designs — use `<Icon name="lucide:..." />` or shape placeholders.

## Onboarding a fresh connection (if asked to set this up in a new context)

1. `npm install` in the figma-cli repo (if deps aren't already installed there).
2. Ask which connection mode (Yolo/Browser/Safe) if not already connected.
3. `figma-cli connect` (or `--browser` / `--safe`).
4. Once connected, ask what to create.

If `figma-cli` isn't found on PATH in some new shell, it's linked via `npm link`
from the figma-cli repo — re-run `npm link` there if the link ever breaks.
````

## 7. Confirm the skill loads

Start (or restart) a Claude Code session in any *other* project directory and
check that `figma-cli` appears in its available-skills listing. If it
doesn't show up, double check the file is at exactly
`~/.claude/skills/figma-cli/SKILL.md` with valid YAML frontmatter (a `name`
and `description` field, `---` fences).

## Done

At this point: the repo is cloned, `figma-cli` runs from anywhere, it's
connected to Figma Desktop, and every Claude Code project on the machine
picks up the skill automatically. For anything beyond the cheat-sheet — full
JSX reference, eval patterns, Safe Mode plugin templates, motion/variant
commands — read `CLAUDE.md` and `REFERENCE.md` in the repo root.
