# Simulating a concept

This is the heart of the skill. A static slide *tells* someone how something works. A
simulation *shows it happening*, one key press at a time, with a sentence explaining
each move. That is the difference between a deck people sit through and a deck people
understand.

## What deserves a simulation

Anything with **ordered intermediate state**. Ask: *if I explained this at a whiteboard,
would I be drawing and erasing?* If yes, it is a simulation.

| Subject | What to animate |
|---|---|
| Biology | water crossing a membrane; a nerve impulse; mitosis; blood through the heart |
| Chemistry | a titration curve reaching the endpoint; electrons filling shells; le Chatelier shifting |
| Physics | a projectile's velocity components; a wave superposing; charge redistributing |
| History | a treaty's clauses triggering the next crisis; a supply line collapsing month by month |
| Economics | a market clearing after a tax; compound growth; a bank's reserves multiplying |
| Law / civics | a bill through each chamber; a case up the appeal ladder; a contract's conditions firing |
| Language | a sentence being parsed; a verb conjugated across tenses; a sound shift over centuries |
| Medicine | a drug's concentration curve; a differential diagnosis narrowing |
| Geography | a river meander cutting an oxbow; a weather front moving |
| Business | an order through a fulfilment pipeline; a budget consumed quarter by quarter |
| Computing | an algorithm running; a request through a stack; a data structure changing |

**What does not need one:** definitions, comparisons, lists of causes, a timeline with
no causation. Those are `concept` and `compare` slides. Do not animate for the sake of it -
a deck with four good simulations beats one with ten weak ones.

## The three pieces

1. **A tracer** - you run the real process in JavaScript and record every state as you go.
2. **A stage** - HTML or SVG showing the thing, with `data-mk="<id>"` on every part
   that changes.
3. **`stepSlide(cfg)`** - turns the recording into a slide. You write no player code.

## Tracer

```js
var T = Tracer({ data: function () { return balance; } });
```

`data` is optional. If the thing you are animating holds values that change (an array,
a table, a running total), return a **copy** of them here and every step keeps its own
snapshot.

| Call | Effect |
|---|---|
| `T.mark(id, state)` | set an element's state: `'active'`, `'done'`, `'queued'`, `'skip'`, `'bad'` |
| `T.unmark(id)` / `T.clear()` | remove one / all marks |
| `T.badge(id, text)` | attach a small label to an element |
| `T.emit(v)` | append to the running output list |
| `T.set(k, v)` / `T.unset(k)` | show a named value in the variables pane |
| `T.push(label, id)` / `T.pop()` | enter / leave a nested stage |
| `T.step({...})` | **record the current state as one step** |

`T.step()` takes:

- `note` - the sentence shown under the stage. **The most important field in the whole
  skill.** Write it the way you would say it out loud, in plain words, under 90
  characters. Not "increment balance by interest" but "the interest stays in, so next
  year earns interest on the larger amount".
- `focus` - the `data-mk` id of whatever is happening right now.
- `line` - which line of the rule/formula/code pane to highlight, or omit for none.
- `paper` - optional. Steps carrying this appear on the `digestSlide` companion as the
  line a student would write down.

### The one pitfall

`T.step()` copies marks, output and variables one level deep. **Anything mutable you
are changing in place must be copied in `data`.**

```js
// WRONG - every step ends up showing the final state
var T = Tracer({ data: function () { return rows; } });

// RIGHT
var T = Tracer({ data: function () { return rows.map(function (r) { return r.slice(); }); } });
```

The symptom - every step looking identical to the last one - reads like a rendering bug
and is actually a recording bug. Check this first.

## stepSlide

```js
stepSlide({
  meta: META,
  num: '04', title: 'A cell in three solutions',
  steps: T.steps,

  scriptTitle: 'The rule',
  script: { lines: ['water moves from high potential', 'to low potential', 'until they equalise'] },
  // or script: null with asideHtml: '<p class="lead">...</p>' when there is no rule pane

  stageTitle: 'The cell',
  stage: {
    html: renderCell(),
    paint: function (el, s, i) {          // OPTIONAL - only when values change
      el.querySelectorAll('.cell').forEach(function (c, k) { c.textContent = s.data[k]; });
    }
  },

  panes: { stack: false, out: true, vars: true },
  outLabel: 'Water moved', varsLabel: 'Right now',
  footLabel: 'Final state', footValue: 'isotonic'
});
```

**Most simulations need no `paint` function at all.** Put `data-mk="<id>"` in the stage
markup, call `T.mark(id, 'active')` while recording, and the engine applies the state
classes. You only need `paint` when the *values themselves* change - a number ticking
up, a cell being rewritten.

`panes` controls the three lower boxes. Turn off what you do not need; two panes look
better than three half-empty ones.

## The `script` pane is not just for code

It is the left-hand reference that stays on screen while the stage animates, with one
line highlighted per step. It can be:

- a chemical equation, one line per stage
- the steps of a legal procedure
- a grammar rule and its exceptions
- a formula, broken across lines
- an actual code listing

Set `scriptTitle` to whatever fits: *The rule*, *The reaction*, *Procedure*, *The law*,
*Pseudocode*. If there is no such reference, pass `script: null` and use `asideHtml`
for a quotation, a photograph, or a short explanation instead.

## Recipes

Each is the shape of the tracer loop. The stage markup uses the scaffolds from
`authoring.md`.

**A value changing over periods** (compound interest, population growth, drug
concentration, budget burn-down). Stage: `.row` of `.col` cells, one per period.
Loop over periods; mark the current cell `active`, previous ones `done`; `T.emit` the
change; `T.set` the running total.

**A process with named stages** (a bill becoming law, mitosis, the water cycle, an
order pipeline). Stage: `.track` of `.step` blocks. Mark each stage `active` as it is
reached, `done` behind, `bad` if the process can fail there. The `note` carries what
happens at that stage and what can go wrong.

**A sequence being walked** (a linked list, a supply chain, a sound shift, a chain of
causation). Stage: `.chain` of `.node` + `.arrow`. Mark the current node; `T.badge` it
with whatever it contributes.

**A table filling in** (a truth table, a conjugation, a payoff matrix, a dynamic
programming grid). Stage: `table.tbl` with `data-mk` on each `<td>`. Fill cell by cell;
`focus` the cell being computed, `queued` the cells it depends on. This is a very
strong pattern - the dependency highlighting is what makes it click.

**A diagram with parts lighting up** (a circuit, an organ system, a map, a network, an
apparatus). Stage: inline SVG with `data-mk` on each `<g>`. Mark parts as the process
reaches them. Add `[data-badge-for]` groups for values that appear on the diagram.

**Two things compared side by side** (isotonic vs hypertonic, common law vs civil law,
two policies). Stage: two copies of the same diagram in a `.cols2`, ids prefixed `a_`
and `b_`. Step through both at once and let the divergence be the lesson.

**A quantity finding equilibrium** (a market clearing, a chemical equilibrium, a
thermostat). Stage: SVG with a moving marker. `T.set` the two competing quantities each
step so the audience watches the gap close.

## The by-hand companion

For anything students must be able to reproduce on paper, add a `digestSlide` before
the full walk-through. It uses the same `T.steps` and shows only the steps carrying
`paper`, building the written working line by line beside the diagram.

```js
digestSlide({ meta: META, num: '04', title: 'Work it through on paper',
              steps: T.steps, stage: { html: renderCell() },
              hint: 'Write the balance beside each year before you look.',
              outLabel: 'Running total' });
```

Three slides per big idea - **the idea**, **by hand**, **the full walk-through** - is a
strong pattern. Use `trow(cfg, phase, ['Idea','By hand','Walk-through'])` to draw the
progress rail across all three.

## Length

25-60 steps is right for a 4-minute simulation. Under 15 and it is not a simulation,
it is a reveal - use `.frag` instead. Over 120 and the audience is lost; cut the example
down (six values, not twenty) rather than skipping steps, because a simulation that
skips is worse than none.

Pick the **smallest example that still shows the interesting behaviour**. The reference
deck this skill came from used a six-node tree, not a fifty-node one.
