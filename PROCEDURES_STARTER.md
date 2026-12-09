# Procedures starter

The procedures nearly every project needs, as a starting point. It pairs with `AGENT_DOCS_STARTER.md`, which says how
the docs and the work are organised, and `CODE_STYLE_STARTER.md`, which says how the code is written. Like them, it is
kept in `starters/`, out of the project's git, and not read once its procedures live in the repo.

## How to use it

1. **Copy each procedure when its job first comes up,** the prototype and modes procedures at setup, since Phase 0 needs
   them, into `docs/dev/procedures/<job>.md`, filling in the project's own names (its test helpers, where its real data
   and backups live, its commands) and leaving out what does not fit.
2. **Add each one's trigger line** to "Starting a session" in `AGENTS.md`. The trigger is what makes a procedure cheap:
   it is read only when its job comes up, never every session.
3. **Each procedure opens with what it holds and what stays out,** as every file in `docs/dev/` does.
4. **A procedure only one project needs** is written when its job is done a second time, not before.
5. **Once every procedure is copied,** this file is no longer read; it stays in `starters/`.

---

## The prototype

**File:** `procedures/prototype.md`. **Trigger:** "Before building or tuning the prototype, in any design pass."

How the prototype is built, and when it is done. The values stay out (they live in the prototype), and so do the
decisions behind them. What the prototype is for and how it follows the product once screens are built is in
`AGENTS.md`, beside the doc map (from the prototype entry in `AGENT_DOCS_STARTER.md`); what vibe mode does with it is in
the modes procedure.

### Why it comes first

A finished prototype lets the owner try the product's look and feel before any real code exists, when a change costs a
minute and not a refactor. Clicking through it brings up the cases the tests need, such as an empty state, a double
click or a day that crosses midnight, so the tests come from the owner's experience and not from guesses. During the
build it answers most questions before they are asked: the agent builds without stopping, and the owner reviews without
surprises. The time spent on it comes back many times over.

### What it is made of

An HTML page by default: it opens anywhere and needs no build. A product without a screen prototypes its equivalent,
such as a terminal transcript for a command-line tool or example calls for a library.

A small prototype is one file. One that will clearly have many screens starts as a folder cut by screen, and one that
grows is cut the same way before it tangles, while that is still cheap: at about three or four real screens, or 1,500
lines. That is a rough guide, not a limit; the project this comes from kept one file past 4,000 lines and cut it at the
end, in its original order into the layout below, its screens still sharing one global scope; a later cut costs more,
since each screen's variables are tangled by then.

```
prototype/
├── index.html      the page: it loads the files in order
├── knobs.css       the look's knobs, grouped by screen
├── knobs.js        the knobs only the code reads
├── shared.css      looks more than one screen wears: the button, the field, the popup
├── shared.js       what more than one screen uses: the data, sums, colours, text
├── toolbar.js      the controls that exist only for trying the prototype
└── screens/        a pair per screen: menu.css and menu.js
```

- **Cut by screen, not by language:** a change to one screen then stays in its pair, and perhaps the shared files. One
  CSS file and one JavaScript file would each still hold every screen.
- **The knobs stay together,** in their two files, so the owner always knows where to look.
- **A screen keeps its variables to itself** and hands out only what others need, through one named object. Screens that
  read each other's freely are the same tangle in more files.
- **It still opens straight from disk:** plain scripts and stylesheets, loaded in order. Browsers usually block
  JavaScript modules opened from disk, so modules need a small server, and are used only if the owner is happy to start
  one each time.

The folder gives smaller changes, diffs that are easier to review and fewer sessions editing one file. It saves few
tokens by itself: in either form the agent searches for the part it needs and reads only that, so a single file has a
labelled banner over each part.

### Complete means every screen

- **Every screen and state the finished product will have,** the rare ones too: the first start, errors and recovery,
  editing, empty states, popups and menus, and anything exported, such as a report with its settings. A screen used once
  a month is still a screen.
- **Clickable, not only painted:** each screen behaves as it will, with its transitions and times, so the owner can feel
  it and the cases show themselves.
- **Done when the owner says so,** after tuning every screen. The design phase ends then.
- **A screen found missing later** gets a design pass before it is built: drawn and tuned in the prototype, its
  decisions written, then built.

### What it leaves out

No accessibility markup: no `aria-` attributes, roles or labels for screen readers. The prototype is for the owner's
eyes and hands, and leaving them out keeps it lean for that; the product adds what it needs when a screen is built.

### Every value is a knob

- Every value worth tuning (colour, size, radius, shadow, time, easing, text) is a named variable at the top of the
  file, or in the folder's knobs files: CSS custom properties for the look, named constants for times and behaviour.
- The owner tunes alone, so a knob must be easy to find: knobs are grouped by screen, and within a screen by the part
  they touch (the button, the bar, the popup), each group under its own banner, and each knob with a short comment
  naming what it changes. A knob the owner has to ask the agent to find is a knob in the wrong place.
- **It sprawls while it searches, and is consolidated before the build.** While the look is being found, a value may sit
  wherever it is quickest to tune. The prototype's last pass, before it is called done, gathers what repeats into a few
  scales (room, corners, text, weights) and shared looks (the button, the tag, the field, the popup), snaps the values
  to them, and is tuned by eye there, where a change costs a minute. The first build phase then starts from them, so the
  code inherits a structure the owner has seen. A screen drawn later sprawls as freely, and joins the scales and shared
  looks as it moves into the product. Why: for code, a second copy proves a shared piece; for the look, the finished
  prototype is the proof, and copies that move over one at a time drift apart unseen.
- A value that follows from others is worked out from them, not written twice.
- Controls that exist only for trying the prototype (a toolbar, a theme switch) sit apart and are labelled as such.

### Clicking through gives the cases

Each walk through the prototype is also a hunt for cases: what happens on an empty state, a double click, a long name, a
narrow window. A case the owner agrees goes to the **Cases** line of the decision it checks, and becomes a test when its
part is built.

### The prototype is the reference

No screenshots or exported copies: a picture goes stale at the first tweak, and the prototype already holds every value.
The agent reads the values from it.

---

## The modes

**File:** `procedures/modes.md`. **Trigger:** "As a mode starts: its part."

How design, learning, vibe and pop-in mode run. What the modes are, and the owner's say over them, is in `AGENTS.md`;
how commits are made in them is under its commits; debug mode's hunt is in the debugging procedure.

### Design mode

Questions, decisions, the vision, building and tuning the prototype; no code. Phase 0 runs in it and ends when the
prototype is complete; so does any later rethink of the design, and every design pass. A **design pass** is a short
stretch of design mode once the build has started, for one thing: settling a phase before it is built, or drawing and
tuning a screen the prototype does not show. Talk a topic through before verdicts and before lists: one topic at a time,
as a conversation; say what you are thinking, reason step by step together, and ask one open question. A phase's design
pass opens with what is left of its **Settle first** as a numbered list of headings, the quickest decision first, so the
owner can pick by their energy.

### Learning mode

Side by side, for a new framework or a part the owner wants to understand. The owner writes the parts they want to learn
by doing, or steers or reviews what the agent writes; the agent does the rest, the tedious parts first (installs,
config, moving code, removing files), explains the why, gives one step at a time and waits for the owner before the
next, and reviews what the owner wrote. Nothing is committed unasked.

### Vibe mode

The agent builds what the owner starts it for: a whole phase, the rest of one, or a few of its steps, named when the
mode starts. Which fits depends on the project: small phases are built whole, while a phase whose steps each need a
design talk of their own is built a few steps at a time. First comes a design pass: owner and agent settle everything
that work needs: the phase's **Settle first** where it touches it, its open questions, its cases, any new folder, and a
check that the prototype shows every screen and state it builds. Then the agent builds without stopping, tests first, in
small batches, each committed once the project's checks pass; the owner reviews through git. A question that blocks
nothing waits for one numbered list at the end; one that would change what is built stops the work at once.

**The prototype is the source of truth for the look:** every value, colour, size, time and behaviour of a screen is
taken from it as tuned. On a value the prototype wins and the agent fixes the decision, since the owner owns the
prototype and the agent the docs; on behaviour or meaning, the agent asks. A screen or state the prototype does not show
stops the work and goes back to design mode; the agent does not invent a look.

Each batch with a screen ends with a short list of what to check by eye in the running product. Afterwards the owner
goes by look and feel, tuning the values or asking for more. Vibe mode ends when the phase or steps it was started for
are built, and never runs on into the next ones. The owner reviews it when they choose, and what the review turns up
decides what comes next.

### Pop-in mode

Vibe mode with features held back for the owner to write, started by the owner by name for a phase or the steps they
name, as vibe mode is. The agent names it with the other build modes at the start of Phase 1, as the project's
`AGENTS.md` says.

At the end of the design pass, when the owner asks, the agent lists the features the work builds, and the owner picks as
many as they want. The agent then builds, as in vibe mode, everything that does not depend on a picked feature, and
stops where something does. For each picked feature it writes the skeleton: the files, the function and method
signatures, each with a short `TODO` comment of its steps (pseudocode where it is complex), what it reads and who calls
it; and it lists the files and their method names for the owner. The agent writes the feature's tests first, as its
spec, unless the owner says when starting the mode that they write them; then the tests get the same skeletons and go on
the list. The agent never asks about the tests.

When the owner says a feature is done, the agent reviews it as in learning mode, commits it as its own commit once the
checks pass, and builds what waited on it. Everything else, the end included, is as in vibe mode.

---

## A phase branch after its merge

**File:** `procedures/branches.md`, or a part of the release procedure once there is one. **Trigger:** "After a phase
branch's pull request is merged, before its next commit."

Merging with rebase gives `main` copies of the branch's commits under new hashes, so a branch that is kept moves onto
`main` before its next commit, or the next pull request lists the old ones again and conflicts:

1. `git switch` to the branch, then `git fetch` and `git status`: the working tree is clean, and the branch is level
   with its remote copy. If it is not, find out why first.
2. `git rebase origin/main` skips each commit `main` has a copy of.
3. `git push --force-with-lease`.
4. `git rev-list --left-right --count origin/main...HEAD` gives `0 0`.

---

## Testing

**File:** `procedures/testing.md`. **Trigger:** "Before writing tests or the code they test, before a refactor of the
core, and at a phase's end."

How a piece of code gets its tests, from the owner's rules to a red test to the code. How a test is written (its shape,
its helpers, what earns it a place) stays out: that is the code style decision. Whether tests come first at all is a
decision of the project; this procedure is for one that says they do.

1. **The owner says the rules.** Before the code is written, the owner says what must hold and what must never happen.
   The agent names what it thinks is missing (an empty input, a boundary, a sequence in the wrong order), and together
   they settle what fits.
2. **Start from what is already agreed.** The **Cases** lines of the decisions the code builds hold the cases agreed in
   earlier talk, and the prototype holds the ones found by clicking through. Read them first.
3. **Write the tests and see them fail,** each for the reason it should, before the code exists. A test that passes
   before its code exists checks nothing.
4. **Write the code until they pass,** and no more than they ask for.
5. **Tidy up the docs:** each case now a test leaves its decision's **Cases** line. Tests are named for the rule they
   check; a test cites its decision by title only when its name cannot carry the reason.
6. **What cannot be tested automatically,** such as how something looks, is checked by hand under the phase's **Done
   when**, or in the check-by-eye list at the end of a vibe batch.

### At a phase's end

Before a phase's branch is merged, and before its release where the project has one, the logic the phase changed is
measured, so no sweep piles up. The project picks a coverage tool and a mutation tool for its languages, as scripts
outside its tidy and test commands, which can also run on one file.

1. **The files:** the logic files the phase's branch changed, from `git diff --name-only main...HEAD` over the logic
   folders; in a project with no remote, and so no phase branches, from the phase's first commit instead. Screens and
   window code are left, since a mistake there shows at once.
2. **Each file through mutation,** one at a time, and every survivor and uncovered line sorted by one question: would a
   caller, through the public surface, notice if this broke? It is **a missing test**, where a decision states the rule
   and the test earns its place (the code style's tests); **equivalent**, where no test could tell the change apart,
   left and named in the commit message by kind; **a behaviour no decision states**, which is not pinned as it stands
   but goes to the owner, who rules on it before the version is raised, since a test would decide it; **code nothing
   depends on**, such as a defensive branch or output no one reads, listed and not propped up with a test; or **code
   about to be rebuilt**, skipped.
3. **Each file read for what it decides,** not only for what the tools flag. A rule kept in a value the code passes (a
   `None` for "none", a constant, a fixed count) is counted as run by coverage and never turned into another value by
   most mutation tools, so neither sees it; each such rule is sorted as a survivor is. A file that takes inputs with
   limits, such as a config, is checked against the input's classes: one test with every input valid at once; one test
   per invalid class, alone, since a second invalid input in the same test can hide whether the first was caught; a
   value below, at and above each limit; and a decision table for limits that depend on each other.
4. **Coverage once,** over all the logic: a new file nothing reaches shows there.

**Test the behaviour, not the mutant.** A test that reads a private field only to kill a mutant pins how the code works,
not what it does. A test written for a survivor is seen to fail with the mutant in place, by running the tool again on
the file. Where the tool does not reach, the code is broken by hand, the tests run, and the code restored. Every
mutation tool has blind spots, such as code it does not mutate, a timeout it counts as caught, or a cache that keeps an
old copy; a clean run says nothing about them, so the project's testing procedure lists its tool's as traps. The same
pass, run before and after a refactor of the core, shows whether the refactor lost a check.

**Redundant tests** are looked for only when a file's tests are tightened, not at every phase's end. A coverage report
that lists, on each line, the tests that ran it shows a test whose lines all list others too, checking the same outcome:
comment it out and run mutation on the file again. If nothing new survives, propose removing it.

---

## Debugging

**File:** `procedures/debugging.md`. **Trigger:** "In debug mode."

The order of a bug hunt and the tools for it. What debug mode is, and who commits the fix, is in `AGENTS.md`.

### The hunt

A fault in a rule, which a test can state and which could quietly break again, goes through the hunt as written. A fault
seen on screen (layout, look, motion) shows itself when looked at, so the eye is its check: steps 2 and 3 apply
unchanged, the report names what to look at instead of a failing test, and the fix ends with a list of what to check by
eye in the running app; no test is written for it.

1. **Reproduce it as a test,** and see it fail for the bug's reason before any code changes. When the bug came from real
   use, start from the data as it stood (a backup, a log, the owner's steps) and replay it in a test. The committed test
   keeps only what the bug needs, written with the project's test helpers, since real data stays on the owner's
   machines. A bug that cannot be reproduced is reported as such, with what was tried; it is not fixed by a guess.
2. **Find the cause from evidence:** read the code the test runs through, add temporary logging or set breakpoints, and
   run the test again. Temporary logging is removed before the fix is done.
3. **Report and wait:** one short message with the cause, the evidence for it and the planned fix; the fix waits for the
   owner's go.
4. **Fix only what the evidence points at,** and see the test pass. Then run the checks for the change (the commands
   table in `AGENTS.md`).
5. **The test stays,** named for the rule the bug broke, so the bug cannot come back unseen.

### When the cause will not show

Reach for these in order, the cheapest first:

1. **`git bisect run`** with the failing test, to find the commit that broke it.
2. **Property-based testing,** when the bug is "sometimes wrong": state the rule and let the tool try hundreds of inputs
   and shrink a failure to the smallest one.
3. **Coverage and mutation testing,** to find the paths no test reaches and the tests that check nothing.

A tool that is not installed is code to add, and is asked for first.

---

## The docs sweep

**File:** `procedures/docs-sweep.md`. **Trigger:** "When the owner signals the session is ending: offer the sweep once;
if the owner takes it, read the procedure." The signal is rarely "we're done": it is a "see you tomorrow", an "I need to
think about this", or a question about where things stand. Until the procedure outgrows a few lines, it can live as one
bullet in `AGENTS.md` instead.

A pass at the end of a session that ties the docs back together. It checks, in order:

1. The roadmap and open questions against what was done, and each **Built by** line: one naming a finished phase or part
   is stale.
2. Decisions from the session missing from their files or the index.
3. New terms for the glossary, and that its index names every term.
4. Anything in the wrong file, by the "where things go" table. How far a step has got, written anywhere but its tags in
   the roadmap, is one.
5. Sizes, against the size limits.
6. The idea files, the one time they are read unasked: built ideas move to decisions, dropped ones go, and the index
   matches the folder.
7. The friction log, reported as counts by kind, each kind with a proposed fix; the owner answers by number, and each
   entry leaves once its fix is made or it is dropped as a one-off.
8. The formatter's check, such as line width, or whatever mechanical check the repo has.

It reports only what needs the owner, and flags borderline calls instead of guessing: whether something is a decision or
still open, an idea or a problem, is the owner's to say. What changed is in the commit message, and what was checked and
found fine is left out; the same goes for any report on docs.

**When the owner leaves.** If the owner says to go ahead and leaves, the sweep does only the mechanical parts: removing
finished items, moving things to the right file, adding terms. A borderline call is left as it is and listed in the
commit message, so it waits for the owner.
