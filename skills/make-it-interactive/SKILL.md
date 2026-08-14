---
name: make-it-interactive
description: Turn any source - a PDF, PowerPoint, Word doc, Excel/CSV, a web link, images, notes, or just a topic name - into one self-contained interactive HTML lecture deck that simulates the concept step by step so an audience actually understands it. Works for any subject - biology, history, economics, chemistry, language, law, medicine, engineering, business training - not only computing. 1280x720, keyboard-driven, freehand ink annotation, prints to PDF, zero dependencies, one file. Use when the user wants to make slides, a lecture deck, a presentation, a class or lab session, a teaching demo, a workshop, a training module, or an explainer, or asks to convert a PDF/PPT/notes into interactive slides, or wants to animate or visualise how something works. Always interviews the user about audience, branding and length before building.
license: BSD-3-Clause
metadata:
  version: "1.0.0"
  author: Anindya Majumder
---

# Make It Interactive

Build a single HTML file that teaches something by **showing it happen**, one key press
at a time. The audience watches state change: a balance compounding, a reaction
proceeding, a bill moving through a legislature, a sentence being parsed, blood moving
through a heart, a market finding equilibrium, an algorithm running.

The deck is one file. No build step, no npm, no server. Double-click and present.

## Non-negotiables

1. **Never write HTML before the interview answers arrive.** No exceptions, and not
   because "the request was clear enough". A deck built on guessed audience and
   guessed branding gets thrown away.
2. **Never invent teaching content.** Every claim traces to the source. If you had to
   supply something from your own knowledge, mark it `verify:` in the outline so the
   teacher checks it before class.
3. **One file out.** Everything inline. Nothing loaded at runtime except the optional
   Google Fonts link.
4. **Plan before pixels.** The outline is approved before any HTML exists.
5. **Content that does not fit gets cut at planning time**, not discovered mid-lecture.
6. **Every deck ends with a closing slide.** Never let a deck stop on its last content
   slide - that reads as a file that ran out rather than a lesson that finished.

## The five phases

| | Phase | Stop? |
|---|---|---|
| 1 | Read the input. Say in one line what you extracted and how | |
| 2 | **Interview - round 1** | STOP, end your turn |
| 3 | Write the outline and show it | STOP, end your turn |
| 4 | Copy the template, fill in the content region | |
| 5 | Run the self-check, deliver the file and a short checklist | |

### Which reference to read, and when

| Read | When |
|---|---|
| `references/ingestion.md` | Phase 1, before touching a PDF, spreadsheet, link or image |
| `references/simulations.md` | Phase 3, to pick what to animate and how; again in phase 4 |
| `references/authoring.md` | Phase 4 only, before writing any slide |

Do not read `authoring.md` early. It is long and useless until an approved outline exists.

---

## Phase 1 - read the input

Follow `references/ingestion.md`. Two rules matter more than the rest:

- **Say which method you used and what you got.** One line: *"Extracted 18 pages with
  `pdftotext -layout`, about 12,400 words."* Silence after a partial extraction is how
  a confidently wrong deck gets built.
- **If a tool is missing, give both the install command and the paste alternative.**
  Never quietly produce a thinner deck because extraction half-worked.

Then draft a default answer to each of the six questions below **from the source**, and
list the 3-6 things in the material that would benefit from being animated.

## Phase 2 - the interview (mandatory, never skipped)

Ask all six in **one message**. Never drip-feed. Every question carries a default
inferred from the source - if the document header says "CSE220 - BRAC University",
that *is* the default, not `[your institution]`.

Tell the user they can reply `defaults` to accept everything as shown.

> **Before I build, six quick things.** I've filled in a default for each from what I
> read - reply `defaults` to take them all, or just correct the lines you care about.
>
> **1. Audience and level.** Who is in the room, and what do they already know?
> *Default: {inferred}*
>
> **2. Branding.** Presenter name and title, institution or company, course code and
> session label. Reply `none` for an unbranded deck.
> *Default: {inferred}*
>
> **2b. Colours.** Any colour you want the deck built around - a brand colour, a hex
> code, a logo I should match, or a mood?
> *Default: no preference - I'll pick a palette that suits {subject}, currently
> leaning {name} ({accent} with {now} highlights).*
>
> **3. Length.** Minutes of class time, or a slide count.
> *Default: 45 minutes, about 16-18 slides.*
>
> **4. Outcomes.** Three to five things they must be able to DO afterwards, each
> starting with a verb.
> *Default (drafted from your source, edit freely): {list}*
>
> **5. What gets simulated?** These are the parts of your material with real
> step-by-step state worth watching: {A, B, C, D}.
> *Default: {the two or three with the most state}.* More than four rarely fits.
>
> **6. Language, tone and filename.**
> *Default: English; warm-lecturer tone - plain words, short sentences, speaks to
> "you", no marketing voice, no emoji; saved as `{name}.html`. Presenting offline? If
> yes I will drop the webfont link.*

**Rules for asking:**

- **Never re-ask what the user already told you.** If they said "a 30-minute lecture on
  osmosis for first-years", show questions 1 and 3 as *(from your request)* and move on.
- **If the user says "no questions, just build it": still send one message** - the
  filled-in default sheet plus *"reply `go` or correct any line"*. That is the floor.
  It is never zero.
- **If you have a structured question tool, use it**; otherwise print the numbered list
  as plain markdown and end your turn. Branch on what you can do, never on which agent
  you are.
- **If no human can answer** (batch or scheduled run), print the sheet and stop. Do not
  build on guesses.

## Phase 3 - the outline

Write `<name>.outline.md` next to where the deck will go, and show the table.

```markdown
# Osmosis - Biology 101
audience: first-year, know diffusion, not water potential
outcomes: predict direction of water movement | explain tonicity | read a potential diagram
accent: #14532D   now: #EAB308   presenter: ... | length: 45 min

| #  | kind    | title                              | steps |
|----|---------|------------------------------------|-------|
| 01 | title   | Osmosis                            | -     |
| 02 | concept | Water moves, solute does not       | 4     |
| 05 | sim     | A cell in three solutions          | 21    |
| 12 | recap   | The three tonicities on one page   | 4     |
| 13 | end     | Now predict it yourself            | -     |
```

`kind` is one of `title, agenda, concept, compare, sim, data, practice, recap, end`.

**The last row is always `end`.** A deck opens with a `title` slide and closes with an
`end` slide; those two are not optional. The closing slide carries:

- a short closing line in the same large type as the title slide - what they should now
  be able to do, phrased as an instruction rather than a summary
  (*"Now predict it yourself"*, not *"In conclusion"*)
- one paragraph telling them exactly what to do next: the exercise, the reading, the
  problem set, the thing to try before the next session
- three or four short chips restating the method in the order they will use it

Where the outcomes from interview question 4 land: `agenda` near the front promises
them, `recap` collects them, `end` turns them into an instruction. If the deck is a
one-off talk rather than a class, the closing slide carries the takeaway and where to
find more instead of homework.

For every `sim` slide, **write out the steps in the outline** - one line each, in
order. If you cannot list the steps, the simulation is not ready to become code.

Then ask: *anything to cut, add or reorder? Are the simulations too fine or too coarse?
Did I skip anything from your source that must be in?* Mention the outline file is
editable and you can rebuild from it. **Then stop.**

### Budgets - enforce these while outlining, not after

A slide is 1280x720 with about **1200 x 540 px** usable after the header, title row and
footer. That means:

| | cap |
|---|---|
| slide title | 55 characters |
| bullets | 4-6, each under 140 characters |
| table | 9 rows, 4 columns |
| code or formula block | 12 lines, 54 characters each |
| cards | 8 |
| narration note on a sim step | 90 characters |
| steps in one simulation | 25-60, hard cap 120 |
| simulations per deck | 4 |
| slides per deck | 12-40 |

These assume Latin script. For Bangla, Arabic, CJK or Devanagari they are wrong - the
self-check in phase 5 is the only ground truth.

## Phase 4 - build

1. Copy `assets/deck-template.html` to the output filename. **Copy it, do not retype it.**
2. Read `references/authoring.md`, then `references/simulations.md` for any `sim` slide.
3. Edit **only** inside the four fenced regions:
   - `1. DECK IDENTITY` - the `<title>`
   - `2. THEME TOKENS` - `--accent` and `--now`, plus any token overrides
   - `3. EXTRA CSS` - rules of your own
   - `4. DECK CONTENT` - `META` and `deckSpecs()`
   Everything else is marked `DO NOT EDIT`. It is the engine: player, keyboard, ink,
   scaling, printing, self-check.
4. **Replace the four demo slides.** They sit in their own marked fence inside
   `deckSpecs()`. The first and last are the title and closing slides - **replace
   those two rather than deleting them**, since every deck needs both.
5. Set the palette. If the user named a colour, brand or logo, use it. If they had no
   preference, **choose a pair that suits the subject - do not fall back to the
   template's blue every time.** `authoring.md` has a table of twelve starting points
   and the two constraints: `--accent` dark enough to read as text on white, `--now` a
   clearly different, brighter hue. `--now` marks whatever is happening right now, so
   if it blends into `--accent` every simulation becomes unreadable.
6. If the user said they present offline, delete the three `<link>` tags for Google
   Fonts. The fallback stack is already in place.

## Phase 5 - verify and deliver

Open the deck with `?check=1` appended to the URL. It walks every slide and every step
and reports anything clipped by the fixed 720px height, both to the console and to an
on-screen list - clicking a row jumps to that slide and outlines the offender.

- If you can drive a browser, do it yourself and read `window.__deckCheck`
  (`{ok, errors, warnings, issues[]}`).
- If you cannot, say so plainly and ask the user to open
  `file:///path/to/deck.html?check=1` and tell you what it says. It takes five seconds.

**Do not deliver with errors outstanding.** Fixes, in order of preference: cut words,
split the slide in two, move a growing list into a `.scrollwrap`, reveal it
progressively, and only as a last resort override the font size in the extra-CSS region.

Then hand over the absolute path, the outline path, and this checklist:

1. Open it and run `?check=1` once - expect *no clipped content*.
2. Press `End`, then `Home`. Every slide renders.
3. Arrow through the two densest slides. No text touching an edge.
4. Each simulation's last step matches the answer you would write on the board.
5. Your name, title and course code are spelled right.
6. `F` for fullscreen at projector resolution.
7. Drag to draw, press `E` to erase.

### Filenames

`<Course>_<Session>_<Topic>.html` - ASCII, underscores, no spaces. No course code:
`<Topic>_Interactive.html`. **Never overwrite an existing file** - bump to `_v2`.
The outline shares the stem.

### Revising a deck you made earlier

Read the `.outline.md` next to it. Ask one short question - *"Changing X. Keeping the
branding, length and other slides as they are? Anything else while I'm in here?"* -
then edit the outline first and apply a **surgical** edit to that slide's block in the
HTML. Never regenerate the whole deck; the teacher has probably hand-tweaked it.

## Keyboard map (tell the user)

`->` / Space next step &middot; `<-` back &middot; `up` / `down` jump slides &middot;
`P` auto-play &middot; drag to draw &middot; `1-4` pen colour &middot; `E` erase &middot;
`B` blank screen &middot; `D` allow text selection &middot; `F` fullscreen &middot; `H` help &middot;
`Ctrl+P` print to PDF, one landscape page per slide.
