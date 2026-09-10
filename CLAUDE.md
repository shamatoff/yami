# CLAUDE.md

Guidance for Claude Code working in this repo.

## House rules

@~/.claude/modus/rules/no-personal-context.md
@~/.claude/modus/rules/rfc-convention.md

*(The import above resolves to nothing without the modus plugin installed, so the
rule is stated here in full as well — it is the one rule this repo cannot afford to
lose.)*

**This repo holds product information and product code. It holds nothing about the
people who use it.** No names, ages, birth years or relationships — use roles. No
real body, health, money or employment data — where a realistic figure is needed,
invent one and mark it invented. State the *shape* a requirement has, never the
instance: "a user may reject foods by texture rather than by ingredient" is product
information; the same sentence with a child's name in it is not. And this repo never
names, links or paths to any private knowledge base that may hold the personal side.

## Product doctrine

**Yami decides the week's food before the week starts.**

Established 2026-09-08. Amend it deliberately; don't drift past it. It is only
useful if it can say **no** to something we want.

Two consequences do most of the work:

- **The plan is the product; the cooking is not.** What is heavy in a household is
  deciding, shopping and keeping stock — the invisible half. That is what gets taken
  off whoever currently carries it. Who stands at the stove is a separate question
  and moves later.
- **A menu nobody eats is not a plan.** The honest read is what was actually eaten,
  not what was written on Sunday.

### Who this is for

**A five-eater household: two adults and three children, preschool through early
school age.** No allergies or medical food constraints, so every constraint in this
repo is a preference.

**Both adults are users.** One adult is taking planning over from the other; anything
only the planning adult can read has failed.

Two roles recur below and are worth naming once:

- **The planner** — the adult who runs the weekly loop and whose intake targets the
  menu has to hit.
- **The picky eater** — the eldest child, who refuses a growing list of foods.

### What yami plans

Weekday dinners · all weekend meals · the school-age child's box meals.
**Vacation meals are deferred** until the weekly loop works.

**Not planned:** the planner's weekday midday meal, which is self-catered.
Yami does not cook it, but it must know what that meal contributes, because the rest
of the day's protein has to land somewhere.

## Principles

**P1 — One family meal, per-person deltas.** Not five diets. A higher protein target
for one eater is an add-on to the shared dish — an extra portion, a side — never a
separate dish. A handover that multiplies dishes adds work instead of removing it.

**P2 — Prefer the pattern over the list.** A refusal list for a picky child never
stops growing and cannot be planned against. Find the axis instead. Current working
hypothesis: **texture, not vegetables** — soft, cooked, wet and mushy are refused;
raw and crunchy are accepted. One rule replaces a long list, and unlike a list it
*generates* options instead of only forbidding them. Hypothesis, not finding: test it
before building on it.

**P3 — Exposure, never negotiation.** A picky kid gets a safe food on every plate.
The new food appears next to it — small, unremarked, repeated. No deals at the table.
**School boxes carry safe foods only**; exposure happens at the family table where
someone is present to keep it neutral and nothing comes home wasted.

**P4 — One experiment at a time, read-out declared first.** A food system
(gluten-free is the first one queued) is a trial, not a switch: a baseline before, a
fixed window, one variable, and the signals named in advance. Two changes at once
produce a feeling, not a finding. A trial starts with **one eater**, and extends to
the household only if it works and they agree.

**P5 — Yami outputs decisions, never a score.** Three outputs: **this week's menu,
this week's shopping list, this week's one new food.** A composite 0–100 "food
recovery score" was designed, validated and discarded in an earlier project because
it changed nothing. Don't rebuild it.

**P6 — Phase-aware, phase-agnostic.** Yami takes **a calorie target and a protein
target as input** and turns them into food. It never derives them, never stores the
body data behind them, and never decides whether a user is cutting, bulking or
recomposing. Those come from tekio, grounded. Otherwise the menu quietly starts
making training decisions with no evidence behind them.

**P7 — Any number claiming a physiological meaning gets named science behind it, or
it doesn't ship.** Inherited from tekio's `/ground` gate. Portions and protein
targets are exactly this kind of number.

## Rules with teeth

**R1 — Planning is capped at 30 minutes, once a week.** Over that, the system is
wrong, not the planner.

**R2 — One new food per week, maximum. One system experiment at a time, maximum.**

**R3 — Nothing is built or automated until it has run by hand for four weeks.** The
app's scope is whatever the manual loop kept needing — not what was guessed at the
founding.

**R4 — 3–4 cooking sessions a week, not fourteen.** Storage budget is **half a fridge
freezer** — no chest freezer — so the menu leans on 2–3 day fridge leftovers, and any
dish that cannot survive that does not enter the rotation. Weekday assembly window is
**45–60 minutes**.

**R5 — The picky eater gets a role, not a ruling.** One meal a week is theirs to
choose, and they are invited into the shopping list and the cooking. A child who
helped make it eats it more often than one who was served it — *to be grounded under
P7 before it hardens into a rule.*

## What yami is not

Not a recipe database. Not a calorie tracker. Not a barcode scanner. Not a macro app.
Not a second tekio.

## Where things live

- **This file** — the doctrine and the high-level contract. Read before proposing,
  designing or building anything.
- **README.md** — one paragraph, what yami is.
- **Roadmap and specs — `petrovsco/yami.rfcs`.** One RFC per unit of work, numbered
  and never renumbered; the convention is the imported `rfc-convention` rule. This
  repo stays high-level on purpose; tekio's docs tree grew past what a code repo
  should carry, and yami is the correction.
- **The household's own facts — outside this repo, deliberately.** The eaters, their
  refusals, the planner's intake targets and the reasons behind the handover are
  personal data. They live in a private knowledge base that this repo does not name,
  link or path to. If you need them, the user supplies them in session.

## Relationship to tekio

**Separate project, integrated by data — never by code.** tekio is deliberately
single-user and its multi-user question is deferred on purpose. Yami has five eaters
and two adult users. Putting a family surface inside tekio would force that question
open early.

Integration point: yami emits a per-day record, tekio's recovery axis reads it. That
edge does not get built until tekio brief 021 has grounded the targets.

## Grounded inputs (tekio brief 021, 2026-09-08)

The planner's side of the menu is grounded, and the workings live with the science in
tekio, not here. What the doctrine needs from it, and nothing more:

- **P1 holds, and now holds on evidence.** The per-meal protein ceiling that made a
  single large dinner portion look impossible is **not supported**. The planner's
  dinner is a *larger serving of the same dish*, never a separate one.
- **Two meals a day can carry a high protein target.** No third cooked meal and no
  shake are required by the arithmetic.
- **The target is not a surplus.** The menu is not feeding a bulk.
- **Yami is not the lever on body composition, and must not be sold as one.** The
  binding constraint is **training volume**. Eight weeks of 4.4 g/kg protein with
  training unchanged moved nothing (Antonio 2014). Yami's job is to carry the food
  side correctly and not to claim the result.

**The numbers themselves are inputs, not content.** They are supplied per user and
never written into this repo — see P6 and the house rule above.

## Status

**Doctrine stage. No code, by design.** Four manual weeks come first (R3).
