# Authoring a slide

Read this in phase 4, once the outline is approved.

## The contract

`deckSpecs()` returns an array of slide specs. A spec is:

```js
{
  html: '<h2>My slide</h2>',   // required: the slide's markup
  init: fragInit,              // optional: () => { max, apply(i) }
  cls:  'title',               // optional: extra class on the <section>
  title: 'Osmosis',            // optional: shown in self-check reports
  demo: true                   // optional: marks a demo slide to be deleted
}
```

`init(el)` runs **once, eagerly, at load**, for every slide. It returns:

- `max` - how many steps the slide has *after* step 0. `max: 0` is a static slide.
  `max: 3` means four renderable states: 0, 1, 2, 3.
- `apply(i)` - paint the slide in state `i`.

### The one rule that everything depends on

**`apply(i)` must be a pure function of `i`.** Given the same `i` it must produce the
same slide, no matter what was drawn before.

```js
// WRONG - accumulates. Going backwards breaks, printing breaks, the check breaks.
var shown = 0;
apply: function () { items[shown++].classList.add('show'); }

// RIGHT - derives the whole state from i.
apply: function (i) {
  items.forEach(function (el, k) { el.classList.toggle('show', k < i); });
}
```

Backwards stepping, deep links (`#s=5.12`), printing and `?check=1` all call `apply()`
out of order. An impure `apply` fails in all four.

## Ready-made init functions

| | |
|---|---|
| `staticInit` | no steps. `init: staticInit` |
| `fragInit` | reveals every `.frag` element in order, one per step |
| `stepSlide(cfg)` | builds a whole stepped simulation - see `simulations.md` |
| `digestSlide(cfg)` | the "work it out by hand" companion to a stepSlide |

`fragInit` covers most content slides: put `frag` on anything you want revealed one at
a time and the step count takes care of itself. Leave the opening paragraph un-fragged
so the slide is never blank.

## Escaping

Two helpers, and one rule that makes them mechanical:

- `esc(s)` - for text going between tags.
- `attr(s)` - for text going inside an attribute.
- **A config field whose name ends in `Html` is inserted raw. Everything else must go
  through `esc()`.** So `title` is escaped, `titleHtml` is not.

An apostrophe in a presenter's name will shatter unescaped markup. This is not
theoretical - "O'Brien" is a common name.

## Builders

Use these rather than hand-writing markup; they cannot forget `.frag` or `esc()`.

```js
UI.bullets(['First point', 'Second with <code>markup</code>'])
UI.table(['Term','Meaning'], [['Hypotonic','Lower solute outside']])
UI.cards([['01','Title','Description'], ...], {cols: 3})
UI.mistakes(['Confusing concentration with potential', ...])
UI.chips(['dissolve','diffuse','equalise'], {lit: 1})
UI.note('remember', 'Water moves <b>down</b> its potential gradient.')
UI.note('careful', '...', {kind: 'alt'})          // amber variant
UI.codeblock('line one\nline two', {keywords: ['if','then']})
UI.expect('Expected answer', '3.4 mol/L')
```

All of them take `{frag: false}` to opt out of progressive reveal.

Raw HTML is always allowed for custom layouts - the classes below are the catalogue.

## Shells

```js
head(META)                                   // top bar: logo mark, org, course, session
foot(META)                                   // bottom bar: presenter, page number
trow({num:'03', title:'Osmosis'}, 0, ['Idea','By hand','Walk-through'])
```

`trow(cfg, phase, phases)` is the title row. The third argument draws an optional
progress rail; pass nothing for a plain title. `phases` is free text - `['Causes',
'Events','Consequences']` is as valid as anything.

## Component catalogue

### Layout

| Class | Use |
|---|---|
| `.cols2` | two equal columns |
| `.cols2.wide-r` / `.wide-l` | 440px + rest, or rest + 440px |
| `.split` | 462px + rest - the simulation layout |
| `.panel` | a bordered box. Add `.tint` for the accent wash, `.plain` for no chrome |
| `.stack` | put on a **bare column** that holds an `.expect` or anything using `margin-top:auto` |
| `.scrollwrap` | a growing list that clips and follows itself instead of scrolling |
| `.cards` | grid of cards; `.c3` / `.c2` for 3 or 2 across |

`.panel h3` is an uppercase section label; `.panel h4` is the smaller variant.

### Text

| Class | Use | Budget |
|---|---|---|
| `.lead` | opening paragraph. `<b>` inside gets a highlighter underlay | 3 lines |
| `.bul` + `.bul li .k` | numbered bullet list (built by `UI.bullets`) | 4-6 items, 140 chars |
| `.big-quote` | one large statement, for a section break | 3 lines |
| `.notebar` | a labelled aside. `.alt` makes it amber | 240 chars |
| `.expect` | the boxed "expected answer" at the bottom of a column | one line |
| `.mistake` / `.mistakes` | the classic errors list | 6 items |
| `code` | inline code or a term | |

### Data

| Class | Use | Budget |
|---|---|---|
| `table.tbl` | `td.t` first column, `td.m` monospace | 9 rows x 4 cols |
| `.codeblock` | a block of code, a formula, or a quoted source | 12 lines |
| `.chips` | a small ordered sequence, `.lit` for reached | 6 |
| `.outline` | the dark "result so far" strip | |
| `ol.calc` | the growing worked-calculation list | put in a `.scrollwrap` |
| `.base` | a labelled footnote strip inside a panel | |

### Diagram scaffolds

Three ready-made layouts so common simulations need no custom CSS. Each divides the
panel width between its items, so **the item count is a budget**: in a half-width
panel keep to 3-4 stages or 5 cells; full width takes 5-6 stages or 8 cells. Past that
the labels wrap to three lines and it stops reading as a diagram. Shorten the label
text before adding items.

```html
<!-- a row of values, each with a label under it -->
<div class="row">
  <div class="col"><div class="cell" data-mk="c0">--</div><span class="lbl">Year 1</span></div>
</div>

<!-- a linked sequence -->
<div class="chain">
  <div class="node" data-mk="n0">A</div><div class="arrow"></div><div class="node" data-mk="n1">B</div>
</div>

<!-- a left-to-right process -->
<div class="track">
  <div class="step" data-mk="s0"><b>Proposal</b>Introduced in the lower house</div>
</div>
```

### State classes

Put `data-mk="<id>"` on anything that changes state during a simulation, then let the
tracer mark it. These work identically on a `<div>`, a `<td>` and an SVG `<g>`:

| | Meaning |
|---|---|
| `.is-active` | happening right now - solid `--now` |
| `.is-done` | finished - green |
| `.is-queued` | coming up - accent wash |
| `.is-skip` | visited but not counted - faint dashed |
| `.is-bad` | wrong, rejected, or the error case - red |

### Reveal

`.frag` on any element; `fragInit` shows them one per step. Inside `.bul li` it slides
in from the left instead of up.

## The opening and closing slides

Every deck has both. They use the same large typographic style — `.t-kick` for the
small caps line, `.t-main` for the big statement with `<span>` on the accented part,
`.t-rule` for the short bar, then `.lead`.

The **title slide** takes `cls: 'title'`, which centres it and removes the padding. Put
decorative bleed art in a `.tbg` div and give it `data-overflow="ok"` so the layout
check ignores it.

The **closing slide** is a normal slide with a centred flex column. Its job is not to
summarise — it is to hand the work over:

```js
{
  title: 'Now predict it yourself',
  html: head(META) +
    '<div style="flex:1;display:flex;flex-direction:column;justify-content:center;' +
      'align-items:flex-start;padding-left:14px">' +
      '<div class="t-kick">' + esc(META.course) + '</div>' +
      '<h1 class="t-main" style="font-size:60px;margin-top:12px">Now predict<br>' +
        '<span>it yourself.</span></h1>' +
      '<div class="t-rule"></div>' +
      '<p class="lead" style="font-size:18px;max-width:58ch">Take question 4 from the ' +
        'sheet and work out the direction of flow before you check the answer.</p>' +
      '<div style="margin-top:22px"><div class="chips" style="justify-content:flex-start">' +
        '<span class="c lit"><i>1</i>find the solute concentration</span>' +
        '<span class="c lit"><i>2</i>compare the two sides</span>' +
        '<span class="c lit"><i>3</i>water follows the solute</span>' +
      '</div></div>' +
    '</div>' + foot(META),
  init: staticInit
}
```

Write the heading as an **instruction, not a conclusion**. "Now predict it yourself"
sends the room away with something to do; "In conclusion" sends them away with nothing.
Keep `.t-main` to two lines of at most 28 characters each.

## SVG

For anything the scaffolds do not cover, write inline SVG. Two rules:

- **Use `var(--token)` in `fill` and `stroke`, never a hex literal.** A hex literal
  means the diagram will not follow the theme.
- Put `data-mk` on the `<g>`, not the `<circle>` - the state classes style the group's
  shape and text together.

```html
<svg viewBox="0 0 400 240">
  <line x1="80" y1="60" x2="200" y2="140" stroke="var(--line-3)" stroke-width="2.5"/>
  <g class="node" data-mk="n1">
    <circle r="23" cx="80" cy="60" fill="var(--surface)" stroke="var(--accent)" stroke-width="2.5"/>
    <text x="80" y="65" text-anchor="middle" fill="var(--ink)">A</text>
  </g>
</svg>
```

A `[data-badge-for="n1"]` group containing a `<rect>` and a `<text>` gets filled and
sized automatically from the tracer's badges.

## Fences

The template has four editable regions. Everything else is engine.

| Fence | Holds |
|---|---|
| `1. DECK IDENTITY` | the `<title>` |
| `2. THEME TOKENS` | `:root` - `--accent`, `--now`, and any override |
| `3. EXTRA CSS` | your own rules |
| `4. DECK CONTENT` | `META` and `deckSpecs()` |

If you find yourself wanting to edit component CSS, add a rule in region 3 or override
a token in region 2 instead. The engine regions must survive untouched - the player,
ink layer, print support and self-check all live there.

## Theming

Set `--accent` and the palette re-derives through `color-mix`: borders, washes, ink,
hairlines and the page background all follow. `--now` stays independent on purpose.

**Always ask the user first** (interview question 2). If they name a colour, a logo or
a brand, use it. If they have no preference, **pick a palette that suits the subject -
do not default to the template's blue every time.** A deck about wetlands and a deck
about constitutional law should not look identical.

| Pair | `--accent` / `--now` | Reads as |
|---|---|---|
| Academic blue | `#1B4F9C` / `#E8A317` | general, institutional, safe |
| Ocean | `#0C4A6E` / `#FB923C` | physics, geography, engineering |
| Forest | `#14532D` / `#EAB308` | biology, ecology, agriculture |
| Moss | `#3F6212` / `#C026D3` | environment, botany, sustainability |
| Teal | `#115E59` / `#F43F5E` | chemistry, medicine, data |
| Indigo | `#4C1D95` / `#F59E0B` | mathematics, theory, abstraction |
| Aubergine | `#581C87` / `#14B8A6` | literature, philosophy, design |
| Plum | `#831843` / `#0EA5E9` | arts, music, cultural studies |
| Crimson | `#7F1D1D` / `#0D9488` | history, politics, classics |
| Rust | `#9A3412` / `#0284C7` | archaeology, geology, anthropology |
| Slate | `#334155` / `#F97316` | law, business, professional training |
| Charcoal | `#1F2937` / `#F59E0B` | corporate, neutral, high contrast |

These are starting points, not a fixed set. Any pair works if it satisfies the two
constraints below.

**The two constraints:**

1. `--accent` must be **dark enough to read as text on white** - aim for a luminance
   around 20-35%. A pastel accent makes every heading and border wash out.
2. `--now` must be a **clearly different hue** from `--accent`, and bright. It is the
   "this is happening right now" colour - the current step, the current row, the
   current node. If it blends into the accent, every simulation becomes unreadable.
   Roughly: put them on opposite sides of the colour wheel.

To match a logo, sample its dominant colour into `--accent`, darken it if needed, then
choose `--now` as its complement. To check the result, load the deck and glance at a
simulation slide: the active element should be the first thing your eye lands on.

Full token list is in the template itself, grouped and commented.
