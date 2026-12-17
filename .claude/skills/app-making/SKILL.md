---
name: "app-making"
description: "The process for building an app that feels made rather than generated, and for making sure the thing you built is the thing that reaches a person — real visual identity instead of stock component colours, working polish instead of decorative polish, the first-run and offline states that usually ship broken, and the branch/deploy gap that quietly serves an older app than the one you finished. Use this whenever you are building, redesigning, or refining any app, web app, PWA, dashboard, or interactive tool, and whenever someone says their thing \"looks AI-generated\", \"looks like a template\", \"feels like vibecoded junk\", \"looks basic/ugly\", or asks to make something feel like \"a real app\" or \"polished\". Also use it before shipping any app you built, as a pre-flight pass. Do not wait to be asked for a \"design review\" — if you are writing UI, this applies."
---

# Making an app that feels made

Two failures, not one.

The first is the one people can see. Generated-looking apps are rarely
generated-looking because of one bad decision — they look that way because a
hundred small defaults were never revisited: the stock success green, the empty
state that swallows the screen, the label that needs a tooltip on a device with
no hover, the destructive button with no undo. Each is individually defensible.
Together they read as *nobody looked at this*.

The second is invisible and more common: **the app you finished is not the app
that is being served.** The good work is on a branch the deploy doesn't watch;
the site root still serves last month's version; the README describes a feature
that only exists somewhere else; the "fix" commit touched the wrong file. Across
five real projects this happened in **all five**, including the two that were
otherwise well engineered. It outranks every visual problem in this document.

So the two highest-value habits, in order:

1. **Check that what you built is what ships.** Branch, root, live bytes.
2. **Look at what you built, in the state a real person first meets it.**

Most of what follows was found one of those two ways, not by reasoning about
code.

Run the work itself with the `working-method` skill: a task list before you
start, and nothing marked done until it is tested and live. Two more skills do
the judging this one leaves out: `human-taste-review` (a critic who never saw
the code or the plan) and `macro-scope-check` (is the change the size that was
asked for). A project's own versions of either come first.

---

## 0. Ship the thing you built

Do this first, and do it again before you call anything done. It costs about two
minutes and it is the most frequently violated rule here.

### The branch that deploys is the branch that matters

Open the deploy workflow and read the trigger. Then check that the work is on
that branch.

```
git log --oneline <deploy-branch>..<your-branch>   # work that will not ship
git log --oneline <your-branch>..<deploy-branch>   # work you are not building on
```

The real failure looks like this: a workflow that says `branches: [master]`, and
sixteen thousand lines of the actual application — persistence, tests, a CI job,
the README that describes it — sitting on a branch called `improvements`. The
public URL serves a two-commit prototype. Everything works locally. Nothing is
wrong with the code. It is simply not the code anyone can reach.

A smaller version is just as costly: three finished polish commits stranded on a
side branch while the deploy runs on `main`. The reverse also happens: a
workflow that deploys from `main` *and* from a working branch makes every push
to that branch a production release. One trigger, one branch.

### What does the site root actually serve?

If the app lives in a subdirectory, something else is answering at `/`. Check
what. In one project the root served an abandoned app from three months earlier
— which also pulled a CDN stylesheet at `@latest` and two font hosts, on a site
whose flagship app ships a test proving it makes zero off-origin requests.

### Verify the deploy landed, don't trust the report

A deploy action reporting success means the platform accepted the deployment,
not that the CDN is handing out the new files. A stale site looks completely
normal from outside, so the deploy should assert its own outcome: stamp
something version-identifying into an artefact, then fetch that artefact from
the live URL and check it.

```yaml
- name: Check the deploy actually landed
  run: |
    for i in $(seq 1 10); do
      curl -fsS "$URL/sw.js" | grep -q "$GITHUB_SHA" && exit 0
      sleep 30
    done
    echo "::error::deploy reported success but $URL is not serving $GITHUB_SHA"
    exit 1
```

This is the only mechanism in five projects that catches "we shipped a version
we didn't think we shipped", and every one of those projects did that at least
once.

### Make the machine hold the invariant, not a comment

A note in a file saying *"remember to bump this"* or *"new modules MUST be added
to PRECACHE"* is a bug with a delay fuse. Every project that hand-maintained a
cache constant had an incident with it. The fixes that worked:

- **Generate it.** Emit the service worker *after* the build, with the precache
  manifest read from what was actually written to disk. Nothing to maintain,
  nothing to forget.
- **Or test it.** If the list must be hand-written, assert both directions: every
  module is listed, and every listed path exists. (One dead path makes
  `cache.addAll` reject as a whole, so the app is *entirely* offline-broken
  rather than partly.)
- **Or stamp it.** Substitute the commit SHA at deploy time so the bytes always
  change and the worker always reinstalls.

Anywhere you are about to write "remember to", write a check instead.

### Documentation rots faster than you think

In four of five projects the README made a claim the code contradicted: a test
count off by 251, a rank ladder renamed a commit earlier, two *different* wrong
numbers for the same suite in one file, a README describing features only
present on an undeployed branch.

Two rules that hold:

- **Numbers in prose go stale immediately.** Either generate them or don't write
  them. "297 unit tests" was true; the browser count was wrong twice in the same
  document while the commit message beside it had the right one.
- **Cite a file and a symbol, never a line number.** In one project the same
  citations rotted three times in a single session. A confidently wrong line
  number pointing at unrelated code is worse than no citation. Write
  `predict.js showFertility`, not `predict.js:400`.
- **A change ripples.** Everything that describes the old behaviour (help
  screens, onboarding copy, prompts the app hands out, docs, tests) changes in
  the same commit. Grep for the old behaviour's own words before calling it
  done. In one app a prompt described an order of steps the app had dropped
  weeks earlier, because nobody searched.

---

## 1. The method

### Make the app drivable, then give it one verify command

You can only check what you can reach. Build the hooks in early: a populated
demo account and a brand-new one, each one call away; seeded randomness; a
clock that can be set; animations a script can skip. Then write a `verify`
skill in the repo (`.claude/skills/verify/SKILL.md`): the one command that
builds, boots the app into each known state, shoots every screen at phone width
in both themes, and clicks through the main flows. Run it before every commit,
so keep it fast; a slow check is a skipped check.

Two projects grew screenshot, comparison and preview scripts one at a time, and
later sessions kept missing them. A verify skill is where they go, so the next
session finds them on its first turn.

### Build for the class, not the example

When the person gives an example (one course, one chart, one screen), it
stands for a class of cases. Build for the class and test it on a case they
did not mention. A walk-through of what could go wrong ("what happens on the
third miss?") is feedback on the design, not a spec to build. In one project
building exactly the example was the most repeated miss in a month of feedback.

### Enter the app as a stranger

This is a *method*, not a checklist item, and it is where most real findings
come from. Screenshot every screen at a real device size and open the images —
for **two accounts**, always:

- **A populated account** — the app doing its job.
- **A brand-new account** — the first thing a real person ever sees.

The new-account pass finds more than the populated one, and almost nobody runs
it. That is where you find the screen that hides itself, the "you are behind"
message aimed at someone who has done nothing yet, and the primary button still
labelled with placeholder text.

The difference this makes is measurable. One project fixed six empty states one
at a time across three weeks, as each was noticed. Another fixed the entire
class in one pass, because it ran the new-account sweep deliberately rather than
waiting to trip over them. Same defects; one afternoon versus three weeks.

### Look at pictures — but know what looking cannot find

Rendering and looking finds a colour that doesn't belong, a control with dead
space beside it, a label that wrapped mid-phrase, a drawing framed like a broken
image. It cannot find anything in a space too large to render.

If the state space is combinatorial — *N* themes × 2 modes, every route × every
fixture, every colour pair against a contrast threshold — **write the script.**
A real example: an app with 14 themes in light and dark checked all 28
combinations by measuring rendered pixels against WCAG 1.4.3 and 1.4.11, because
its palette was generated by OKLCH expressions only a CSS engine can resolve. A
second app, reviewed carefully by screenshot on the same day this rule was
written, still ships one accent whose light and dark values are byte-identical
while its eight siblings were re-tuned — because no screenshot happened to cover
that theme in that mode.

Screenshots are for judgement. Scripts are for coverage. Don't use one for the
other.

### Test the states your harness never creates

Your test suite runs one way: online, on a live server, with a populated
fixture, at a root path. Bugs live in every state it *doesn't* create. Go
through them deliberately:

| State | How it breaks | How to test |
|---|---|---|
| Offline / no signal | Blank screen on launch | `context.setOffline(true)`, reload |
| First run, no data | Empty states, "behind" messaging, dead CTAs | Clear storage, complete onboarding, screenshot every tab |
| Deployed sub-path (`/repo/`) | Asset 404s, blank page | Build and preview with the real base path |
| Reload after work | State that was never persisted | Do something, refresh, check it's still there |
| Permission denied | Silent fallback paths | Withhold clipboard/notification permission |
| Long content | Wrapped filter rows push content off-screen | Fixture with many items |
| Dark mode | Colours defined only in one theme block | Toggle and screenshot |
| Restored backup | Fields that skip validation on the way in | Import a hand-edited export |

### Prove the fix works

A fix that doesn't fix anything is the most common single failure in this
corpus — four projects out of five, in three distinct shapes. Learn to recognise
all three.

**Shape 1 — the fix that runs but does nothing.** An Undo button added to a
toast, rendered perfectly, completely inert: the toast layer had
`pointer-events: none` so passing messages wouldn't eat taps. Visible, styled,
dead. Caught only by a test that actually clicked it.

> **So: click the thing.** Don't assert it rendered; assert it *worked*.

**Shape 2 — the fix that handles one of N.** A commit titled *"Remove injected
adblock360.com script tags"* removed three script tags and left twelve
references and 2.5 MB of payload in the file; the next commit the same day put
the count back up. Another commit claiming four logic fixes changed exactly one
line of CSS — and that line introduced a typo (`bickground:`) which survived 41
days in the shipped app.

> **So: after fixing, grep for the pattern again and count.** If the fix was
> "remove X", `grep -c X` must be zero. If the commit claims four fixes, the
> diff must touch four things.

**Shape 3 — the rule that was written and never implemented.** A docstring
saying focus "is trapped there" when nothing trapped it, and fourteen controls
behind an open sheet stayed tabbable. A comment saying "the daily-single guard
already intended this" beside a guard that didn't. A design rule stated on day
one — *the mascot reacts to logging* — that the mascot never once obeyed. A
service-worker `update-available` listener that was dead code because nothing
ever posted the message.

> **So: every stated rule needs a test or it is a wish.** When you write "X
> always happens", the same commit should contain the thing that fails when X
> doesn't.

**Play with it; don't touch it once.** People tap twice, drag halfway, hold,
scroll to the bottom, zoom, and come back an hour later. One project tested a
hold-to-arrange gesture with a perfectly still mouse, and it failed for its
owner on the first try. Test the way the owner tests: on a phone, zoomed in,
both themes, scrolled to the bottom, several taps in a row.

**And: the test that passes either way.** After writing a regression test, break
the fix and confirm the test fails. A test that passes with and without the fix
is worse than no test — it is a false guarantee.

Make failing tests fail *fast*. A test that hangs waiting for something that
will never arrive stalls CI for its full timeout instead of reporting a problem.
Race an explicit deadline and fail with the reason.

### Don't make sweeping source edits you can't see the effect of

Two separate projects did a mechanical whole-file transformation for hygiene —
replacing every non-ASCII character with `\u` escapes "for encoding safety" —
shipped it without opening the app, and paid. One had to revert the entire thing
nine days later in a P0 hotfix that also restored a `$$` selector helper broken
by a `$`-escape inside a `replace()` call. The other applied the same change
twice, a day apart, because an upload clobbered it in between.

If a change touches every line of a file and you cannot state what it improves
for a user, it is not a fix. If you do it anyway, run the app afterwards.

---

### Prove the logic before you build its screen

If a feature's value depends on behaviour over time — a schedule, a
recommendation, a budget split, anything that claims to help the user do
better — model it before building any UI: a small simulation, a script over
real data, a policy run against a stand-in user. If the policy doesn't move
the numbers, the screen won't either. In one study app this killed four
plausible features before they cost a screen and found two that did help.

Two rules make it honest. The stand-in user must not be the app's own model
(scoring an app against itself measures self-agreement), and a result counts
only if it holds under more than one stand-in. Then re-check the shipped
feature through the same doors a user presses: a policy that poked the app's
internals directly looked strong, and the real button did nothing until a
timing rule was fixed.

### Let the owner hold it before it merges

Feel (swiping, motion, a layout in the hand) can only be judged by trying it.
Publish a preview build of the branch that the owner can open on a phone, one
link that each round replaces, with before/after screenshots beside it.
Merging after that is cheap; fixing feel after a merge costs a whole round.

---

## 2. The visual tells

These are the things that make people say "AI-generated". Each has a *why* —
understand the reason and you'll catch variants this list doesn't name.

### Stock semantic colours dropped into a considered palette

The loudest tell. Someone picks a thoughtful palette, then reaches for a pure
web green for success, a fire-engine red for danger, a school-bus amber for
warning — traffic-light colours from no palette at all. They land on the busiest
surfaces (progress bars, status text, list rows), so they dominate.

Seen in two projects, in the most literal form: `#0ca30c` for `--good` over a
sage palette in one; `#00e676` (a stock material green) alongside `#e94560`,
`#ff6b6b` and `#ffb347` in another.

**Fix:** derive status colours *from* your palette. Keep the hue's meaning
(green reads as good) but match the saturation and value of everything around
it. A muted herbarium green, an ochre, a brick — still instantly readable, no
longer borrowed. Define them per theme, not once.

### Colour literals instead of tokens

Count them. One project had **145 hard-coded hex values in its components and
zero CSS custom properties**; another had 42 in a stylesheet with none. That
count is not a style preference — it is a hard ceiling on what the app can ever
do. No theming, no dark mode, no consistent status derivation is possible from
that starting point, and retrofitting is a rewrite.

The number that matters is *literals outside the token definitions*. Inside the
`:root` block they are the palette. Anywhere else they are debt.

### Saturated hues used for large areas

A vivid hue across a few square millimetres is *identity* — a chip, an icon, a
dot. The same hue stretched across a full-width progress bar is a highlighter.
Five rows of it and the page looks like a stationery set, shouting over the
content it belongs to.

**Fix:** keep the hue at full strength for small identity marks; pull it toward
a neutral for anything filling real area. `color-mix()` toward a recessive
neutral does this in one line.

### Colours derived from a token whose role flips between themes

Subtle and easy to ship. If you damp a hue by mixing it toward a "secondary ink"
token, remember that token is *dark on a light background and light on a dark
one*. The same mix then desaturates in one theme and brightens in the other — so
the bars you carefully quietened come back louder in dark mode than they ever
were in light.

Mix toward a token that means the same thing in both themes (a recessive
neutral, defined per theme), not one whose value inverts. And check every
theme-mode pair with a script, not by eye — see §1.

### Gradients, emoji, confetti, blurred drop shadows, everything pill-shaped

Purple-to-blue gradients especially. These are decorative work that a border, a
rule, a weight change or a label does better and more quietly. Every one of them
is doing a job that structure should be doing.

### Illustration that reads as clip art

Icon-grade geometry (a circle, a rounded rect, a smiley) scaled up and used as
illustration. The tell is a thick uniform keyline around flat fill.

Both projects that drew original artwork converged on the same four rules, from
opposite directions. They are more actionable than "pick a visual language":

1. **No primitives.** Every shape is a path of placed curves. Nothing is a
   `<circle>`, `<ellipse>` or `<rect>`, because nothing drawn by a person is a
   perfect circle.
2. **No mirror symmetry.** A shape that is exactly its own reflection reads as
   machinery. Make the two loops of a bow different sizes.
3. **Three line weights, not one.** Outer silhouette heaviest, forms inside it
   lighter, interior marks lighter again — which is what an inked drawing does,
   and what makes a flat shape sit in front of another one.
4. **No faces on objects.** A face turns a motif into a character, which is a
   different and much larger commitment than you meant to make.

Then hold one construction contract and state it in the file: *every outer
contour is weight A at every size; an interior mark is weight B; nothing is
weight B merely because it is small.* Illustration must obey the same rules as
the icon set — if your icons are open paths in one weight of `currentColor`,
your illustration cannot be a keyline-plus-fill cartoon. The counter-example: a
project using 193 icons from a vendored set with a fixed 2px stroke, alongside
bespoke SVGs at **thirteen different stroke widths from 0.5 to 6**.

**Measure rather than eyeball.** Endpoints that should meet a contour and float
four units clear read as "rough" at a glance without the viewer being able to
say why. A script that samples path geometry and reports gaps and sharp tangent
changes finds these reliably.

**Budget honestly.** In both projects that attempted original artwork, it took
more commits than any other single concern — five in one, **eleven over four
days** in the other. Do not mistake the first version for the finished one, and
write the contract before drawing rather than after the second redraw.

### Things in front that don't occlude what's behind

If overlapping shapes use transparency, draw order tints but doesn't hide. A
body shows through the shell it's inside. Use masks or explicit depth layers
when something is supposed to be solid.

### Art framed in a bordered, filled box

A drawing inside a sunken rectangle with a hairline border is the exact styling
of an image that failed to load. Let illustration sit on the page.

### Copy that reads as generated

Words give an app away faster than colours do. The tells: em dashes
scattered by habit (the best-known one; one app had about fifty in its
screens and toasts), buzzword taglines ("grow your knowledge",
"supercharge"), and labels that need a sentence to explain them. The dash
itself is fine; the reflex is the tell. Default to a period, a comma or a
colon, and keep a dash only where it reads better or does a design job. Name controls by what the person does, not by your data
model: "Open a saved reply" became "upload a file instead"; a filter row
headed "Subjects" was actually showing tags. Grep the built strings, not
only the source you remember writing, and review every dash that is left.

### Internal concepts shown as UI

Enum names, theme keys, and system labels rendered as prominent chips. They
exist in your data model, so they got a component. Ask what the *user* gains
from seeing it. Often the answer is nothing, and the fix is to demote it, not
delete the feature.

### Implementation notes as user-facing copy

Your explanation of how you built the control, printed in the settings screen
where the description of what it does belongs. If a sentence would only make
sense to the person who wrote the code, it is a comment that escaped.

### Controls that hug their content

A three-option segmented control sized to its labels leaves a band of dead panel
to the right, which reads as a row that failed to draw. Either fill the
container or make the shrink deliberate and obvious.

### Features bolted on rather than built in

A new feature that gets its own tab, card or screen when an existing part could
hold it. Each one is defensible; together they make an app that feels
assembled. Before adding, find the part it could join and judge it three ways:
clean (breaks nothing else), efficient (adds no clutter or bloat), effective
(does the job at least as well as standing alone).

### One crude component doing five jobs

The same block bar used for progress, for budget, for comparison, for
share-of-total. Notice when a component's *resolution* is wrong for a job: a
ten-cell bar cannot separate two values four percent apart, so a panel whose
entire purpose is comparison can't do it. Scale to the largest item, not the
total, when the question is "which of these is biggest".

---

## 3. Polish that has to work, not just appear

Decorative polish is cheap and reads as fake. Working polish is what makes
something feel professional. Each item has an **applies when** test — check it
against the app you are actually building rather than adding everything.

### Undo for anything destructive
**Applies when:** any control deletes, overwrites, or clears something the user
created — **and** that thing survives a reload.

A confirm dialog interrupts everyone to stop a rare mistake. Undo costs nobody
anything and fully recovers. If the control sits on every row of a long list,
undo isn't optional — a mis-tap on a phone is a certainty, not a risk.

Capture what you removed *before* removing it, so undo restores exactly that,
including linked records that must travel together.

**The precondition is not optional.** One project has the best undo architecture
of the five — a real history stack with drag batching — protecting a canvas the
deployed build never persists. A refresh destroys everything undo was guarding.
Undo over volatile state is theatre; persistence comes first.

### Ask in the app's own voice, not the browser's
**Applies when:** you are reaching for `confirm()`, `prompt()` or `alert()`.

This is a trust problem before it is an aesthetic one. A native dialog is
stamped with the origin, so a passcode prompt reads as *"example.github.io wants
your passcode"* — precisely the shape of a phishing prompt, on the one screen
where being trusted matters. The text is truncated on a phone, so a three-
sentence explanation shows one sentence. And `confirm` gives one undifferentiated
OK, so two confirmations back to back are not twice the friction — they are the
same dismissal reflex, twice.

Build on your own sheet: focus trapped, Escape closes, focus returns to the
opener, and **the confirming button carries the verb** — "Erase everything", not
"OK" — so the last thing read before tapping is what is about to happen.

### Empty states that show what exists
**Applies when:** any screen can render with no data.

The failure is an early return that swallows the whole screen. Gate only the
part that genuinely needs data. A new account usually *has* real content —
identity, level, settings, whatever it earned during setup — and hiding it turns
the most motivating screen into a blank page on day one. Say what will fill the
space, in terms of the action that fills it.

For a canvas or editor, seeding a small realistic document is a legitimate
alternative and costs one constant.

### First-run copy that doesn't blame the user
**Applies when:** the app computes pace, progress, streaks, or targets.

Anything derived from history reads as failure when there is no history. "Behind
an even pace" is a verdict delivered to someone who hasn't been given a chance
to act. State the facts, drop the judgement, name the first step.

### Labels that survive a device with no hover
**Applies when:** shipping to phones (so: almost always).

A `title` attribute is not an explanation on a touchscreen. If a label needs a
tooltip to make sense, the label is wrong. Name the thing.

### Primary actions named for what they do
**Applies when:** always, but check the empty case specifically.

On a populated screen a vague CTA hides among content. On an empty screen it is
the only control, and "Log something" reads like placeholder text nobody
replaced.

### Controls that don't crowd out content
**Applies when:** filters, tabs, or chips scale with user data.

One chip per item means the control row grows without limit. Wrapped, it pushes
the actual content off the screen — the tools for reading the content displacing
the content. Scroll them on one line, with an item half-visible at the edge to
say there is more.

### Navigation slots are a budget
**Applies when:** you have a tab bar or a rail.

Every tab costs a fraction of the primary navigation permanently. Frequency of
use decides what earns one: a help screen read a handful of times does not
deserve a quarter of the tab bar — it belongs behind a header control and a link
from settings. Write down the trade when you make it, because the pressure is
always to add.

### Every screen has a way back; everything that opens can close

Two real misses in one afternoon of a person testing on a phone: a settings
page whose only way back was the small wordmark in the corner, and a "show
tags" toggle that expanded but had no way to collapse. Give every page a
visible "← back" in the same place, and every disclosure a way to fold
again. Walk the app touching only what a stranger would see.

### Filter chrome that buries the content on a phone

A row of filter chips grows with the data. Five courses carried twenty-one
tags, and on a phone the tag row filled the whole first screen above one
course. Count what a filter can grow to. Lead with the short, meaningful
grouping (there, the course codes), fold the long one behind a single line,
and look at the screen with real data at 390px wide.

### Feedback you can feel, motion that behaves like things
**Applies when:** anything animates or confirms an action.

- Answer every tap within about 400 ms; silence reads as broken.
- Confirm success with a moment, not only a word: the thing that changed grows,
  settles or moves to where it went. A "Saved" label alone is easy to miss.
- Grow or move the same element rather than swapping it for another.
- The more often something is used, the less it animates. The fiftieth time, a
  flourish is a delay.
- Things overlap as they would in life: leaves start falling while the branch
  still shakes. Nothing waits for the last animation to finish.
- Screenshot at rest. A frame caught mid-transition reads as a bug.

### Numbers that are only balanced once
**Applies when:** the app has an economy, a progression, thresholds or targets.

One project shipped seven separate reprice/rebalance commits — a top-end cost
cut from 250k to 27k, a streak tier retuned "so imperfect users can reach the
bonus", a level cap raised so two full trees were reachable. Every one of those
was discoverable by playing the app for ten minutes before shipping. Tuning
numbers is not a design activity you can do in a spreadsheet; play the loop at
the values you chose, from zero, before anyone else does.

---

## 4. Make it an app

**Not conditional. Apply it to every app that runs in a browser and is used on a
phone.**

A thing that lives at a URL and a thing that lives on a home screen are
different products to the person using them. Installing is what makes it feel
owned.

### Onboarding leads with installation

Put the install instructions *before* setup, not after. On iOS, a Home Screen
web app gets its own storage container, separate from Safari — so anyone who
sets up in the browser and installs afterwards arrives at an empty app with no
explanation and no way back. Say plainly that setup belongs in the installed
app.

Draw the steps rather than describing them: "tap the Share button" only helps
someone who already knows which one that is. Inline the platform's own glyphs
next to the sentences naming them. Number them in real sequence.

Show it only where it's true:

- not already installed (`display-mode: standalone`, or `navigator.standalone`
  on iOS, which is the only signal Safari gives)
- not desktop, where home-screen install isn't the norm and the storage split
  doesn't apply
- not inside a frame, where "tap Share in Safari" names a browser the reader
  isn't looking at
- iPadOS reports a desktop user agent — detect it by touch points

Never a dead end: always offer "Continue anyway".

And check the metadata actually supports installing at all: one project shipped
a manifest, icons and an onboarding overlay while omitting
`apple-mobile-web-app-capable`, so adding it to a Home Screen didn't even
produce a standalone app.

### A real app icon

iOS will not accept an SVG for `apple-touch-icon`. With no raster icon it
screenshots your page and uses that — so the install you just asked for looks
broken the moment it lands. Ship a PNG. 180×180 is the canonical size; 192 works
and is fine to reuse from the manifest. The rule is *raster, not SVG*.

### It opens without a connection

An installed app that needs a network round trip to boot shows a blank screen in
a tunnel. If its data is local, that's absurd — it's refusing to show you
something already on the device.

A service worker that precaches the shell fixes it. Serve the document
**network-first** so deploys still land on the next launch, and serve
content-hashed assets **cache-first** since a changed file is a different URL and
a hit can never be stale. Delete old caches on activate, or they accumulate on
every deploy and eat the storage budget the app's own data lives in.

Cache-first for the document is also defensible when the app has no remote data
at all — but only if the worker's own bytes are guaranteed to change on every
deploy (see §0), because that is the sole signal a browser uses to reinstall it.

Verify all three: an offline cold launch renders; shipping a new build lands on
one reload; exactly one cache remains afterwards.

### Nothing is hidden under the status bar

Use `viewport-fit=cover` **and** `env(safe-area-inset-*)`. One without the other
is worse than neither, because it looks done: a project with three
`env(safe-area-inset-bottom)` rules and no `viewport-fit` has inset code that
resolves to zero, in a commit whose message lists "safe areas" as fixed.

And check the pair against your status-bar style. `black-translucent` extends
the web view under the status bar — so `black-translucent` with no
`viewport-fit=cover` and no insets anywhere puts your header under the clock.
That is shipped, today, in one of these apps.

Test on a notched device profile. Controls at the top of the screen are the ones
that get eaten.

---

### The edges: tab titles, link previews, a 404

Small, cheap, and missed by everyone because they live outside the screens
you test. Set the tab title per screen ("Cell Signaling · Arborous", not
the app name on every tab). Give shared links a preview card: `og:title`,
`og:description`, an absolute `og:image` at 1200×630 drawn in the app's own
style, and `twitter:card`. On static hosting, add a `404.html` that sends
people to the app instead of the host's error page. A plain meta
description, not a slogan.

---

## 5. Conditional infrastructure

Check each against the app you're building.

### Local-only data needs a way out
**Applies when:** state lives in `localStorage`/IndexedDB with no account or
server.

Clearing site data — or iOS evicting storage from an app left unused — takes
everything.

Start with the case that is worse than a bad backup flow: **no export at all.**
One project autosaves work to `localStorage` and offers no download, no backup,
no restore, and no undo on its "Clear all" button. Clearing site data destroys
everything with no warning and no recovery. Before tuning a nudge, check that a
way out exists.

Then: export and restore aren't enough on their own, because nothing ever tells
anyone to use them, and the person who most needs a backup is the one who never
opened the settings screen. Prompt, but set the bar high enough that it never
fires when there's nothing to lose. Quiet below a handful of records, quiet when
nothing changed since the last backup, otherwise ask occasionally. Say what a
wipe would actually cost in concrete terms ("138 entries") rather than showing a
warning triangle. Count "changed since" from when a record was *created*, not
its display date. Treat restoring as a backup — at that moment the user
demonstrably holds a copy.

Two more that came up independently:

- **Offer a copyable-text backup as well as a download.** Downloads are blocked
  in sandboxed embeds and some in-app browsers, and a `<textarea>` always works.
- **Don't claim a backup succeeded unless you checked.** "Saved" printed
  optimistically is a lie the user only discovers when they need the file.

### Two tabs are one user
**Applies when:** state is a single blob written back to `localStorage`.

Both tabs load, both write, and the last one to save silently destroys the
other's work. Only one project of five handled this: a staleness check that
compares what's stored against what this tab loaded, before writing. Cheap, and
the failure is invisible until it costs somebody a day.

### Derive state rather than storing it
**Applies when:** anything is computed from a log of records — totals, levels,
streaks, progress, completion.

Storing a running total beside the records that produce it creates a whole class
of "the number says 12 but the bar says 9" bugs, and makes an imported backup
land in a state that has to be reconciled. Derived state cannot drift, and a
restore lands correct for free.

### Money is integers
**Applies when:** the app handles currency.

Store minor units. `1.005 * 100` is `100.4999…` in binary, so parse by splitting
the string rather than multiplying a float. Derive every total from the
underlying records.

### Linked records travel together
**Applies when:** one user action creates multiple rows (a transfer, a split).

Deleting one half invents or destroys value. Give the pair a shared id and act
on the set — including in undo.

### Escape everything that came back from storage
**Applies when:** you render user text with `innerHTML`.

Escaping the input path is not enough. A restore-from-file path can reintroduce
anything, so the escape belongs at the render site. One project fixed "the one
render path using raw `innerHTML`" and left two interpolations of a field that
is constrained in the UI but arbitrary in a hand-edited backup.

### Clean other people's markup with a library, not your own rules
**Applies when:** you render HTML or SVG that someone else could have
written — a shared file, an import, a generated diagram.

A hand-written denylist (drop `<script>`, drop `on*`, drop `href`s that start
with `javascript:`) always has a way round it: a tab or newline inside
`java script:` that browsers ignore, an `<animate>` or `<set>` that swaps a
link in after cleaning. Use a maintained allowlist sanitizer (DOMPurify with
its SVG profile) and keep your own transforms after it. On static hosts that
can't send headers, add a Content-Security-Policy `<meta>` as a second layer.

### Keep instruction files single-purpose
**Applies when:** the repo has a `CLAUDE.md` or `AGENTS.md`.

Coding agents read these as standing orders. One app kept the prompt for a
*different* job (generating content files) in `CLAUDE.md`, so every coding
session was also told it was the content generator; one saved a user's
private file in the repo and a session check pushed it to a public branch.
Put product prompts in their own file (`prompts/…`), keep `CLAUDE.md` for how
to work on the code, and git-ignore the file types that hold user content.

Lasting rules about the code belong in that `CLAUDE.md`, where every session
and every reviewer reads them, not in chat memory or a notes file outside the
repo. Rules about the *person* (how they like to be asked, what needs their
yes) belong in one account-wide place, not copied into each repo, where the
copies drift and contradict each other.

### Reviewer rules come from real misses
**Applies when:** the repo is reviewed with `/code-review` or Claude's GitHub
review.

Keep a `REVIEW.md` at the root: one rule per kind of bug that actually got
through, each with a condition you can see in a diff and the reason it exists.
Add a rule when a miss recurs; prune one that has not fired in months. It is
read from the base branch, so a change cannot rewrite the rules that judge it.
Project context stays in `CLAUDE.md`; `REVIEW.md` says only what a reviewer
should flag, skip, or always check.

### Deploy gates run what you actually ship
**Applies when:** there's CI.

Running unit tests and then deploying means the browser suite is a habit, not a
gate. Run it against the built artefact at the real base path — a wrong base
path is invisible everywhere else.

Then check §0: the gate is worth nothing if it runs on a branch that doesn't
deploy, or if the deploy isn't verified live.

*Two setup traps, in case you hit them:* bind preview servers to `127.0.0.1`
explicitly, since `localhost` can resolve to `::1` first while your tools ask for
IPv4 and you get a confusing connection-refused; and grant permissions the happy
path needs (clipboard, etc.) or you'll test the fallback branch and misread it as
a product bug.

### Don't commit generated files, patches, or captured junk
**Applies when:** always, and check the file sizes.

Three real cases: build artefacts (`vite.config.js` beside its `.ts` source)
committed by a `tsc -b`; a 265 KB patch file of a branch's own changes committed
into that branch; and — the expensive one — 2.5 MB of a browser extension's code
captured into `index.html` across three saves, shipped live for fourteen days
and comprising 85% of the file.

`git status` before committing, and glance at `git show --stat`. A file that
grew by a megabyte did not grow by a megabyte of your work.

---

## 6. Before you call it done

Work through this against the real, built app.

**Does the thing you built ship?**

- [ ] The deploy workflow's branch is the branch your work is on
- [ ] `git log --oneline <deploy-branch>..HEAD` is empty
- [ ] The site root serves the app, not something older
- [ ] The live URL serves a version-stamped artefact carrying this commit
- [ ] No numbers in the README that a command contradicts
- [ ] No `git show --stat` line you can't account for

**Does it work?**

- [ ] The verify command ran, and its screenshots were opened
- [ ] Screenshotted every screen, populated **and** brand-new, and looked at them
- [ ] Played with it like the owner does: several taps, scrolled, zoomed, both themes
- [ ] Every combinatorial space (themes × modes, routes × fixtures) checked by script
- [ ] Every empty state shows what genuinely exists
- [ ] Every destructive action is recoverable — and the recovery was *clicked*
- [ ] State survives a reload before you rely on undo
- [ ] Data has a way out, and something tells the user to use it
- [ ] Installs to the home screen, with a raster icon, and opens offline
- [ ] Nothing sits under the status bar on a notched device
- [ ] Every stated rule in a comment or docstring has a test behind it
- [ ] New tests were confirmed to fail without the fix
- [ ] Every "remove X" fix re-grepped for X and got zero
- [ ] Logic that claims to help the user was simulated before it got a screen, and re-checked through the real UI
- [ ] Everything that described the old behaviour was updated (grepped the old words)
- [ ] The owner had a preview to try on a phone before merge
- [ ] Every task on the list is tested and live, or reported as open with why

**Does it look made?**

- [ ] No colour on screen that isn't from the palette, in either theme
- [ ] Zero colour literals outside the token definitions
- [ ] No gradient, emoji, confetti, or blurred shadow doing structural work
- [ ] Illustration obeys the same construction rules as the icon set
- [ ] No copy that explains the implementation
- [ ] Every label makes sense without hover
- [ ] No native `confirm`/`prompt`/`alert` anywhere
- [ ] Every tap answers within ~400 ms, and success is felt, not only said
- [ ] No buzzword taglines, and every em dash a user reads is there on purpose
- [ ] Every page has a visible way back; every disclosure closes again
- [ ] Filters and chrome still leave content on the first phone screen, with real data
- [ ] Tab titles name the screen; shared links show a preview card; there is a 404 page

When reporting the work, say what you verified and how, and name anything you
couldn't check. "I tested this in Chromium; real iOS Safari is still unchecked"
is worth more than a confident summary that quietly rests on an assumption.
