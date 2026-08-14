# Make It Interactive

Turn anything you teach from into **one interactive HTML file** that simulates the
concept step by step — so the room watches it happen instead of reading about it.

Give your AI agent a PDF, a PowerPoint, lecture notes, a spreadsheet, a link, a
photograph of a whiteboard, or just a topic. It interviews you about your audience and
your branding, agrees an outline with you, and hands back a single file you can
double-click and present.

Works for **any subject** — biology, history, economics, chemistry, law, language,
medicine, engineering, business training. The point is not code; the point is showing
a process one step at a time.

## Install

```sh
npx skills add AnindyaMajumder/Make-It-Interactive
```

That installs into `.agents/skills/` and links it into whichever agents you have —
Claude Code, Codex, Cursor, Kiro, Qwen Code and others. Add `-g` to install for every
project.

## Use it

Just ask, in your own words:

```
use make-it-interactive on ./lecture-notes.pdf
make an interactive deck about osmosis for first-year biology students
turn this chapter into slides, 30 minutes, and animate the titration
revise slide 7 of BIO101_Week3_Osmosis.html — the simulation runs too fast
```

It will always ask you a short set of questions first, and always show you the outline
before it writes anything. Reply `defaults` to accept its suggestions and `go` to build.

## What you get

One `.html` file. No install, no server, no internet needed at presentation time.

- **1280×720 slides** that scale to any projector or screen
- **Step-by-step simulations** — the right arrow advances one move at a time, with a
  plain-English sentence explaining each one
- **Draw on the slides** — drag to annotate, the ink glows and fades after three seconds
- **Auto-play** for unattended running
- **Print to PDF** — `Ctrl+P` gives one landscape page per slide, all steps revealed
- **Themed from one colour** — set your institution's colour and the whole deck follows
- **A built-in layout check** — add `?check=1` to the URL and it reports any slide
  whose content is clipped

### Keyboard

| | |
|---|---|
| `→` / Space | next step |
| `←` | back |
| `↑` `↓` | previous / next slide |
| `Home` `End` | first / last slide |
| `P` | auto-play |
| drag | draw an annotation |
| `1`–`4` | pen colour |
| `E` | erase |
| `B` | blank the screen |
| `D` | allow text selection, so students can copy |
| `F` | fullscreen |
| `H` | all shortcuts |

Touchscreen: tap the right side to advance, the left side to go back.

## How it works

Three steps, and you are in control at two of them:

1. **It reads your source** and tells you what it extracted.
2. **It asks you six questions** — audience, branding, colours, length, outcomes, and
   which parts deserve a simulation. Every one comes with a suggested default.
3. **It writes an outline** — a slide-by-slide table saved next to the deck as
   `<name>.outline.md`. You approve or edit it, *then* it builds.

The outline file stays on disk, so later you can edit it directly and ask for a rebuild,
or ask for one slide to be changed without touching the rest.

## Requirements

A web browser. That is it.

Richer inputs use tools you may already have — `poppler-utils` for PDFs, `libreoffice`
for Office files, `python3` for spreadsheets. If one is missing the skill tells you the
install command *and* offers to work from text you paste instead. There is never an
`npm install`.

## Notes per agent

- **Claude Code** — discovered automatically; uses the interactive question UI for the interview.
- **Codex** — add a line to `AGENTS.md`: *"Use the make-it-interactive skill for slide
  and lecture-deck requests."*
- **Cursor, Kiro, Qwen Code** — discovered automatically; if not, invoke it by name.

On agents without PDF or image reading, the skill falls back to command-line extraction
or asks you to paste. It never assumes a particular agent's tooling.

## What is in here

```
skills/make-it-interactive/
├── SKILL.md                    the workflow and the interview
├── assets/deck-template.html   the engine — open it directly to see a working demo
└── references/
    ├── authoring.md            slide contract, component catalogue, theming
    ├── simulations.md          how to turn a concept into a step-by-step animation
    └── ingestion.md            reading PDFs, Office files, spreadsheets, links, images
```

To see what the output looks like before generating anything, open
`skills/make-it-interactive/assets/deck-template.html` in a browser — it ships with
four working demo slides: a title, a content slide, a step-by-step simulation and a
closing slide.
