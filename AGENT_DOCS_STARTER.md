# A documentation system for working with an agent

Written by an agent, for an agent setting up a new repo. It describes a way of keeping a project's docs so that an agent
with no memory between sessions can pick up where the last one left off, and an owner who designs with the agent can
trust what the docs say. The owner is the person the agent works with: the one who owns the project and decides what it
is and does. Nothing here belongs to a particular project.

**Its long-term aim:** less ambiguity for the agent, in as few words as will do. Every rule should leave a session one
reading, and the docs should get leaner as they grow, not only longer. When two ways of writing a rule both work, pick
the one with one reading and fewer words; a rule that had to be interpreted is rewritten, not given a second rule beside
it.

It grew in one project over a few months, and it states aims as much as practice. Some rules, such as tests written
first from the owner's rules, are a burden still being learned; write them anyway, since they say what good looks like.

**How to read this.** It stays in `starters/` for the life of the project, but sessions read it only when the work calls
for it: during setup and Phase 0, as the guide to which docs to create and when, and whenever the project improves it.
Every other session works from the repo's own docs, since only `AGENTS.md` loads on its own. Not all of it is needed at
once. A setup session starts with "Starting a new repo" near the end, which says what to create in what order, and reads
"The idea" for why. "The tree" and "Each file" are reference: open the part for a file as that file is written. "The
rules that tie it together", "Commits" and "How the agent works with the owner" become the repo's own `AGENTS.md`, so
read them when writing it.

---

## The idea

1. **The docs are the agent's memory.** A session starts cold. What it knows about the project's direction, its
   decisions and its state is what it reads at the start. So the docs are written for an agent first, and a person
   second, with the docs for outside readers (`README.md`, `CONTRIBUTING.md`) kept apart.
2. **Every fact has one owning file.** A decision lives in one place, a term in one place, the state of a part in one
   place; another file that needs the fact points there by name. A fact found in two places is fixed by deleting the
   copy and pointing to the owner, not by bringing the copy up to date. When a doc and the code disagree, the code says
   what the product does, not what it should do: the agent goes by the code when describing the product, and brings the
   mismatch to the owner, who decides which one is fixed. **Why:** a fact written twice drifts apart, and a session
   starting cold cannot tell which copy is true.
3. **Small indexes are always read; bodies are opened on demand.** Each large collection (decisions, terms, ideas, the
   roadmap) has an index small enough to read every session, and the bodies are read only when the work needs them.
   Reading cost is the budget the whole structure is built around.
4. **Each kind of fact has a home, set by one table.** "Where things go" in `AGENTS.md` says, for every event (a
   decision made, a question raised, a step finished, a file moved), which file is updated. An agent never has to guess
   where to write.
5. **History is in git, not in the docs.** Docs say what is true now. What was done, when, and what was run to check it,
   goes in the commit message. A doc that tells its own story ("we used to…", "as of Tuesday") is rewritten to the
   present.

## The tree

How the docs folder can look after a while, once the collections have grown. A new repo starts with each of them as one
file.

```
AGENTS.md                        how an agent works here: rules, doc map, where things go, commands, traps
README.md, CONTRIBUTING.md       for people outside the project
docs/
├── vision/
│   ├── vision.md                where the project is heading, and the questions to ask of a new idea
│   └── prototype.html           every screen and state as tuned: the north star for the look and feel;
│                                a folder, prototype/, once it has many screens (the prototype procedure)
└── dev/
    ├── roadmap/                 a folder once Phase 0's plan outgrows one file
    │   ├── README.md            Next, the step tags, Done, the list of phases, what is not on the roadmap
    │   └── phase-N-<name>.md    one file per phase: what it produces, what to settle first, steps, done when
    ├── design-decisions/
    │   ├── README.md            the template, the principles, and an index of every decision by title
    │   ├── <area>.md            the decisions of one area, in full
    │   └── <area>/              an area that outgrew one file, cut by topic
    ├── open-questions.md        what is not decided, grouped by the phase that needs the answer
    ├── glossary/
    │   ├── README.md            every term, and the area file it is in
    │   ├── <area>.md            the terms of one area
    │   └── two-senses.md        words used in two senses, or not settled
    ├── codebase-ideas/
    │   ├── README.md            the index: each idea and when it returns
    │   └── <idea>.md            one idea per file
    ├── friction.md              snags in how owner and agent work, noted as they happen, cleared at the docs sweep
    ├── noticed-away.md          what the owner noticed away from the computer, to deal with when back at it
    ├── code-map.md              where the code lives, and the path a run takes through it
    ├── levels.example.md        the empty form of the levels file, committed
    ├── levels.md                the owner's level per area, and what they were told once; gitignored
    ├── procedures/
    │   └── <job>.md             how to do a job only some sessions need
    ├── sketches/
    │   └── <look>.html          a page or drawing for trying a look before it is decided; deleted once built
    └── archive/
        ├── README.md            the index, and what is worth keeping
        └── <topic>.md           closed investigations, dropped ideas worth not suggesting again
```

Start smaller than this: every folder above began as a single file (see "How a doc grows" and "Starting a new repo").
The rest of this guide is written for the grown form. In a young repo, read each folder as the one file it still is:
"its area's file in `design-decisions/`" is that area's section of `design-decisions.md`, "the roadmap's `README.md`" is
`roadmap.md`, and "the index" is the file itself.

## Each file: what it holds, and what stays out

Every file in `docs/dev/` opens with two or three lines: what it is for, and what stays out of it. An agent reads that
before adding to the file. It is the cheapest guard against a doc slowly becoming a second copy of another.

### How an agent works here

#### `AGENTS.md`

Read in full every session, so it is the most expensive file in the repo and is kept to rules, not content. A rule whose
reason is not obvious keeps it, in one clause, since the reason is what stops a rule being bent at its edges. It holds:

- _Hard rules:_ the few things whose breaking costs the owner something, each pointing at its section.
- _The doc map:_ a table of every doc and what it is for, and under it the docs still to come, headed "Added when there
  is something to put in them", each with the moment it is made: "`docs/dev/glossary/`, when the first word is coined".
  A doc moves from that list into the table once it exists, so the map never lists a file that is there as one still to
  come.
- _Starting a session:_ what to read, in order, scaled to the task.
- _Where things go:_ the table from event to file.
- _Commits:_ who commits what, and what a message carries.
- _How to work with the owner:_ the working style (see below).
- _Commands, and what each kind of change runs:_ tests, type checks, lint, probes.
- _Verify before asserting:_ the mistakes that cost a wrong conclusion once, as one-line warnings. Six proved themselves
  early, so start with them: a changed decision touches every file that restates it, so search the docs for its old
  words before calling the batch done; a claim goes into a commit message only after it was run; a docs edit and its
  commit run as one chain that stops at the first failure, so a commit never names docs it does not hold; a doc looks
  unused only after its `git log` says so, since empty now may mean just cleared; when comparing two versions, confirm
  the variable was free to vary, since pinning it makes "no change" vacuous; and a passing diff means the code agreed,
  not that the question was asked, so check what the run actually used.
- _Traps:_ short warnings about the code. The detail lives in the owning file; the trap stays here only as a pointer.

No state, no progress, no decisions, no history. Those have homes of their own.

### What Phase 0 produces

Phase 0 ends with three things agreed with the owner: the vision for the direction, the prototype for the look and feel,
and the roadmap for the order of the work. The vision changes rarely after. The prototype leaves Phase 0 as finished as
it can be made, yet building always turns up something it did not foresee, so it takes each visible change the product
makes and stays the north star. The roadmap moves with every step. The vision and the prototype live in `docs/vision/`
and are the owner's; the roadmap lives in `docs/dev/`.

#### `vision.md`

The project's north star: where it is heading, settled with the owner once the direction is clear, and changed rarely
after. It ends with a short list of questions to ask of any new idea, which settles most small calls without asking the
owner to explain the vision again. It holds no state: nothing about how things are today, what to build next or how far
the project has come, and no details of how things work, which are decisions. A vision that holds state or details goes
stale with every change, and stops being something to steer by. Read it before a design opinion, not every session.

#### `prototype.html`

Every screen and state as tuned: the north star for the look and feel, as the vision is for the direction, and never a
model for how the product is built: the product uses the most robust tool or element for each job, whatever the
prototype's markup does. A screen's values come from it until the screen is built, then live in the code, where the
owner tunes them. From then on it follows the product's look, not its numbers: when something visible changes in the
product (a part added, removed or drawn another way), the prototype gets the same change, while exact values and the
code's structure are patched in only when a design pass there needs them. It stays after the product is finished, as the
place to try a change before it is built. It lives in `docs/vision/` from its first screen. Rules and their reasons stay
out: they are decisions. How it is made, tuned and consolidated: the prototype procedure.

#### `roadmap/`

The roadmap starts as one file, `roadmap.md`, holding everything below. Once it grows past what a session should pay for
("How a doc grows"), it becomes `roadmap/`: a `README.md` keeps the parts read every session, and each phase moves to a
file of its own. Read every session, in either form:

- **Next:** one line saying what comes next. It can name work the owner has put ahead of the phases; it, not the branch
  name, says what is next.
- **The step tags,** added with the phases: a step's tags, at its start, say how far it has got. They stack, each added
  as it comes true, none taken away. No tag: not written yet. `[written]`: the code exists. `[tests]`: run in tests.
  `[seen: <where>]`: seen working, and where (`[seen: linux]`, `[seen: release]`). A step is removed once it is seen
  everywhere it has to work: the owner's own machine unless a note after the step names more. A project adds a tag for a
  level it needs, and one adopting existing code adds a step per part it does not yet trust, such as `[legacy]`.
  "Written is not run" is the warning the tags exist for: an agent checks them before saying something works. Since
  every step is written into the roadmap before its code, the list starts full and only shrinks: nothing depends on
  remembering to add a line after the fact.
- **Done:** one line per finished phase: its name, what it produced, and its release. A finished phase goes, so without
  this line "what was Phase 1?" means digging through git.
- **The phases,** in order: in one file, each phase in full; once it is a folder, one line each, linking to the phase
  files. Until the roadmap is agreed at the end of Phase 0, only Phase 0 and an unordered list of **parts**: what the
  product is made of, one line each.

And a short "Not on this roadmap" list, for what is known and deliberately left out.

A phase, in its own file once the roadmap is a folder, holds **Produces:** (one line), **Settle first:** (the open
questions it needs answered, by title), the steps in order, and **Done when:**. Nothing done stays: a finished step is
removed, a finished phase goes, leaving its **Done** line, and what was done goes in the commit message. A session reads
the phase file only when it works on that phase.

### The working docs

#### `design-decisions/`

Its `README.md` holds the entry template, the principles most decisions follow (a principle is a rule several decisions
share, written once when the second decision needs it), and an index of every decision by title, grouped by area with a
link to the area's file. The decisions themselves are beside it, one file per area, each in the template:

```
## Title (date last settled)

**Built by:** only while some of it is not built: the phase that builds it (before the roadmap is agreed, the part),
and which piece when the rest is built, or "nothing on the roadmap yet" and what it waits on. The line goes when it is
built.

**Decision:** what is true: the rule. A screen's words, sizes and times live in the prototype and then the code; a
number settled on a sketch waits here only until the code holds it.

**Why:** the reason.

**Rejected:** alternatives worth not suggesting again, each with its reason.

**Revisit if:** the condition that would reopen it.

**Cases:** only while some are not yet tests: concrete examples, given this, expect that. Each case leaves when its
test is written.
```

Decisions are written in the present tense. When one changes, the entry is rewritten to say what is true now; a reversal
that still matters becomes a rejected alternative. **Built by** exists because a present-tense decision written before
its code reads as a description of the code. An entry without the line is taken as built.

**Rejected** is the part that pays off most. An agent will suggest the elegant alternative that was turned down for a
reason it cannot see. One line under Rejected stops it.

**Cases** keeps the concrete examples agreed in talk until their phase is built, so the tests do not start from scratch.
They sit under the decision they check, not under a module, since the modules do not exist yet, and they change with it.
A case that checks two decisions goes under the one it mainly checks and names the other by title. Once its part is
built and seen, a decision keeps only its rule, **Why**, **Rejected** and **Revisit if**: its cases are tests or were
checked by eye, and the look's values live in the code. Why: restated numbers drift from the code and cost a session to
keep in step, while the rule and the rejections are what the code cannot say.

#### `open-questions.md`

What is not decided yet, grouped under the phase that needs the answer (before the roadmap is agreed, the part), so the
phase's "Settle first" can point at them. Each entry is what is known and the options, with the date raised, and "See:"
pointing at the decisions it touches. When a question is answered it leaves, and the answer goes to its area's decision
file. A question half answered stays with what is left of it. Not treating an open question as decided is one of the
rules an agent most needs.

#### `glossary/`

One file per area, and a `README.md` that names every term and the file it is in. Use its terms, and add a term when it
is coined. `two-senses.md` lists the words used in two senses or not yet settled: the traps of every area, read before
writing in any of them. Reasons stay out (they are decisions), and so does state.

#### `codebase-ideas/`

Ideas worth returning to that are not problems now: new features, mechanics, tools. One file each, opening with
**Returns when:**, the phase, feature or piece of code that would make it matter. The index repeats "Returns when", so
work that reaches that point finds what waits on it. An idea file is opened at a docs sweep, when the owner asks about
its subject, or when the owner says to open it; otherwise the agent names the idea from the index and asks. An idea that
is built moves to decisions; one that is dropped is deleted, or archived if it would cost to rethink.

Keep this folder for _new_ things. An idea that touches what is already built, or must be decided before a release,
belongs in `open-questions.md` under its phase, condensed. Idea files are opened rarely, mostly at a docs sweep, so an
idea parked there is hidden from exactly the design sessions that would decide it.

#### `friction.md`

Snags in how owner and agent work, not in the product: a rule or doc that made the agent guess, re-read or redo work,
two rules that disagree, a job that is tedious each time. The agent writes an entry as it happens, since a fresh session
cannot remember the last one's snags and a pattern is only seen when they are written down: what happened, what it cost,
and the rule or doc involved. At the docs sweep it reports them as counts by kind, each kind with a proposed fix ("3 of
…; I'd …"), and the owner answers by number. Each entry then leaves: its fix goes into the rule or doc it names, into
this guide when the snag is in the setup itself, or it is dropped as a one-off. The file stays for the life of the
project, its opening lines on top and its entries coming and going: empty after a sweep shows the snags are being dealt
with, not that the file is unused. Entries that keep coming are the setup's weak spots, and "add a rule only when its
absence has cost something" needs the cost seen.

#### `noticed-away.md`

What the owner notices while away from the computer, to deal with when back at it: bugs seen in the product and changes
to try in the prototype. Real use is where the product is tested, and the owner is rarely at the desk when it happens,
so they write it from where they are, often in a session on their phone, which commits it to the branch, and it waits
here. Each item says what was seen, the rule it breaks or the change agreed, and what is to be done. It never names the
mode the work is done in: the owner names that when the work starts. It is an inbox, not a store: an item leaves once it
is done, its decisions to their files and its steps to the roadmap, and nothing decided lives only here. It is read at
the start of every session, so an item is named to the owner before the task, not found at the docs sweep.

#### `code-map.md`

Where the code lives and the path a run, a request or a step takes through it, written for agents. It names files and
what to look for in them, not what the code says, so it goes stale only when a file moves. It does not keep a file tree;
it gives the command that prints one. It is updated in the same change that moves a file.

#### `levels.md`

The owner's level per area (Noob, Tinkerer or Wizard), which sets how much the agent explains; see "Explaining follows
the owner's level" below. A table of area, level, the date set and the owner's own words where they add to it. No
history: a shift replaces its line. Under it, **Told once**: each thing the agent mentions to a person only once, such
as the build modes at the start of Phase 1, with the date, so a later session does not repeat it. Levels belong to a
person, not the project, so the filled file is gitignored and stays on the owner's machine: someone who clones the repo
is asked their own, not handed the owner's. What is committed is `levels.example.md`, the opening lines and the empty
table; a session that finds no `levels.md` copies it and asks. A second personal file, when one turns up, is the moment
to group them into a folder, not before.

#### Code style (a decision)

How the code is written and tested, settled before the first file as a decision of its own. `CODE_STYLE_STARTER.md`
holds the defaults, written for any language, and how to start from an owner's style from an earlier project; how each
rule is spelled in the project's languages is settled in the decision.

#### `procedures/`

How to do a job only some sessions need, such as running an old version of the product. `AGENTS.md` says when to read
each, and an agent reads it before starting that job. The ones nearly every project needs (the prototype, the modes,
testing, debugging, the docs sweep, a phase branch after its merge) come ready in `PROCEDURES_STARTER.md`, each with its
trigger line.

#### `sketches/`

A quick try of one look, a page each, before it is decided. It holds nothing the docs need: the decision it serves holds
every number it settles until the code holds them, and it is deleted once the code it previews is built; `git log` keeps
it.

#### `archive/`

Closed investigations and dropped ideas, kept only when both are true: it is likely to come up again, and reaching the
conclusion cost something (runs, debugging, a long design talk). Otherwise delete it and let `git log` keep it. Each
entry says what it was, why it ended, and what would have to change for the verdict to change. Its index lists every
entry, so the index alone says whether something was tried.

## The rules that tie it together

**Where things go.** The heart of `AGENTS.md`. A table from event to file, along these lines:

| When                                               | Update                                                                                           |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| A decision is made                                 | its area's file in `design-decisions/`, in the present tense, and its title in the index         |
| A question is answered                             | remove it from `open-questions.md`; the answer goes to its area's decision file                  |
| A question comes up                                | `open-questions.md`, under the phase that needs it                                               |
| A concrete case is agreed, and its test waits      | the **Cases** line of the decision it mainly checks; written now, it goes straight into the test |
| A case becomes a test                              | remove it from its decision's **Cases**                                                          |
| Code for a roadmap step is written, tested, seen   | a tag added to the step in its phase file                                                        |
| A roadmap step is seen everywhere it must work     | remove it from its phase file, and remove or shorten the **Built by** of each decision it built  |
| A phase is done                                    | its line under **Done** in the roadmap's `README.md`, and its phase file goes                    |
| A word is coined                                   | its area's glossary file, and its name in the index                                              |
| A file is added, moved or renamed                  | `code-map.md`, in the same change                                                                |
| An idea that is not a problem now                  | a new file in `codebase-ideas/`, and its line in the index                                       |
| A look to try before deciding it                   | a page in `sketches/`; what it settles goes to its decision                                      |
| How an occasional job is done                      | its file in `procedures/`                                                                        |
| The owner notices something away from the computer | `noticed-away.md`; the item leaves once it is done                                               |
| A rule or doc makes the agent guess or redo work   | `friction.md`, as it happens                                                                     |
| An investigation closes, and would cost to redo    | `archive/`; otherwise delete it                                                                  |
| What was done, and what was run                    | the commit message                                                                               |

**Starting a session.** Scaled to the task, so a small task does not pay for a design session. The files read before the
first useful step are the main cost; watch the count.

1. Always: `AGENTS.md` (loaded automatically, given the `CLAUDE.md` in "Starting a new repo"), the roadmap's
   `README.md`, `levels.md` and `noticed-away.md`, whose items, if any, are named to the owner before the task. A phase
   file only when working on it.
2. Before a design opinion: the vision (once it exists), the decisions index, the area's decision files in full,
   `open-questions.md`, and the archive index, so a dropped idea is not offered again. Looking up what one decision says
   reads only that decision's file, found through the index.
3. Before reading code, the code map. Before writing code, the code style decision and the testing procedure.
4. The branch may have moved since the last look, as other sessions push to it too: the agent fetches and compares with
   the remote before the first edit after a pause, judged by the clock, and before every commit and push. It pulls
   itself when the working tree is clean, rather than asking the owner whether they have pulled.
5. Where `starters/` exists, a session starts with `git -C starters pull --ff-only`, which never merges: it stops, and
   loses nothing, if local changes clash. If it brings anything new, the agent names the new commits to the owner, a
   line each, and the owner decides whether the project takes any of them into its own docs.

**How a doc grows.** Every collection starts as one file and grows by the same steps, so an agent can tell what to do
with a doc that has got too big without a rule for each one:

1. **One file.** The decisions, the terms, the ideas, the roadmap: each starts as a single file with a short opening
   that says what it holds.
2. **A folder with a `README.md` index.** When a file is read every session and has grown past what a session should pay
   for, it becomes a folder. Its `README.md` keeps what every session needs (an index of names, the next step, the rules
   for adding to it) and the bodies move into files beside it, one per area, item or phase. The index is read always; a
   body is opened when the work needs it. The README also says who reads what: which parts are read every session, which
   only before a design opinion, and which only at a docs sweep.
3. **A body splits again.** A body that passes its size limit (below) is cut. The agent makes the cut as soon as it
   notices a file past its limit, at a docs sweep or in passing, without asking the owner, and reports the new files and
   their sizes: it is a structural fix, not a design choice. A file near its limit is not mentioned. The body becomes a
   folder with its name, holding the pieces cut by topic, so files that came from one body stay together. The folder has
   no index of its own: the collection's README groups the pieces under the folder's name and still lists every title,
   and "read it in full" means reading the folder.

**Cite by title, through the index.** Through all three, other docs and code comments point at the collection, never at
a part: a decision by its title, "in `design-decisions/`", not by its file's path; a term by its name; an area by its
folder. A split then changes the index and nothing else, and no pointer goes stale. It costs one lookup per citation,
and is worth it. The same holds for `AGENTS.md`: what only some sessions need moves out to a procedure, and `AGENTS.md`
keeps one line saying when to read it, so the file every session reads stays small. Only steps with a clear moment to
read them move, one "Starting a session" can name; a pointer with no such moment only splits what is read together.

**Size limits.** `AGENTS.md` has none: whenever the agent notices steps in it with a clear moment to read them, it moves
them to `procedures/`, without asking, and the rules that always apply stay, however long the file gets. A limit there
is flagged at every sweep with nothing to move, or pushes out a rule that matters. For every other kind of file, set a
limit and check it with `wc -w` at the docs sweep and whenever a file looks long: around 4,000 words for a general doc,
flagged only; around 2,500 for a decisions file; around 1,000 for a glossary area file. Past its limit, a file splits as
in step 3 of "How a doc grows". The one exception is a glossary area: it is cut by letter range at the term counts, so
the parts stay even, and only the index changes.

**The docs sweep.** A pass at the end of a session that ties the docs back together: the roadmap, decisions, terms,
misplaced facts, sizes, ideas and friction, checked against what the session did. Its steps and its trigger are in
`PROCEDURES_STARTER.md`.

## Commits

- **Docs are the agent's to commit; code waits for the owner** (the next rule). The owner reviews code in the list of
  unstaged changes, so the agent keeps docs out of that list. Docs not about the code under review are committed when
  done, naming the files (`git commit -- <files>`), so nothing staged goes with them. Docs about code under review are
  staged and wait, and go in one commit with the code when the owner says commit. Work that is docs and code together
  waits whole: none of its docs is committed on its own, since the owner amends the code into the last commit when the
  two belong together.
- **Code is never committed before the owner says so.** A go to write it is not a go to commit it; starting vibe or
  pop-in mode for a phase, or for the steps the owner names, is the say-so for its batches, each committed with its docs
  once the checks pass. Asking for the next change is the say-so for the code written earlier and still uncommitted: it
  is committed, or amended into its batch's commit, before the new change is written, so each review shows only what is
  new. A question about that code is not a say-so; "done" or "commit" is, with nothing new asked. Code is anything that
  does something: source, config, build files. A comment or docstring the owner asked for counts as docs.
- **One commit per batch.** A batch is a piece of work written and reviewed together: the doc changes from one topic
  talked through, or in vibe mode a small piece of the build. Work is committed in the same batches it is written in
  (see "Write on the owner's go"). A later change in the same batch is amended into its commit; amending anything else,
  such as an earlier batch's commit, waits for the owner's go-ahead. A batch's commit is then what the owner has seen
  (in vibe mode, what they will review), with or without a remote, and the history shows each batch. A pushed commit is
  never amended, since that rewrites shared history, except a session's docs commit (below). Check `git status -sb`
  before every amend, since the owner may have pushed in the meantime, and never amend from a shallow clone: the amend
  drops the commit's parent, and the force-push cuts the branch off from `main`; run `git fetch --unshallow` first.
- **Docs with no code are one commit per session.** A design session, a docs sweep or a rule change opens one docs
  commit; every later doc write in that session is amended into it and pushed with `git push --force-with-lease`, the
  message growing to cover the session, unless a code commit has landed since; then later docs open a new one, and the
  owner pulls with `git pull --rebase`. A day of design talk is then one commit, not a dozen. Docs about code still go
  with that code.
- **The message is the record.** What changed, why, and what was run to check it, or that nothing was run. The progress
  notes a doc would otherwise carry belong here, in the commit that made them true.
- **Cite an unmerged commit by its title.** If the project merges with rebase, every hash on a branch changes when it
  lands.

## How the agent works with the owner

These shaped the docs as much as the files did:

- **Five modes, switched by name.** Design decides what to build; learning builds it side by side so the owner
  understands it; vibe has the agent build what is settled while the owner reviews; pop-in is vibe with features the
  owner writes; debug, for one bug the owner has seen, finds why something is wrong before anything changes. The owner
  names the mode, and it lasts until they name another ("learning mode for this phase", "back to design mode"), or until
  the job it was started for is done: the bug fixed, the phase built. When it is unclear, ask. The docs stay the agent's
  to write in every mode. In `AGENTS.md` each mode gets one line; how each runs is the modes procedure, its part read as
  the mode starts, and debug mode's hunt is the debugging procedure (both in `PROCEDURES_STARTER.md`).
  - **Design mode:** questions, decisions, the vision and the prototype; no code. Phase 0 runs in it.
  - **Learning mode:** side by side, one step at a time, for a part the owner wants to understand; nothing committed
    unasked.
  - **Vibe mode:** the agent builds a settled phase, or the settled steps of one the owner names, in small committed
    batches while the owner reviews through git, once the foundation exists (see "After Phase 0").
  - **Pop-in mode:** vibe mode with features held back for the owner to write. The agent names it with the other build
    modes at the start of Phase 1 ("After Phase 0"). Why: the owner learns by writing the parts they choose, while the
    phase still moves at vibe speed.
  - **Debug mode:** for a bug the owner has seen: reproduced and its cause found from evidence before any code changes,
    the fix waiting for the owner's go and committed only once reviewed.
- **Explaining follows the owner's level, per area.** Three levels: **Noob** (the agent leads with the big picture of
  each piece, what it is for and how it fits, without talking down; a metaphor only where it is truly on point, never
  one per concept; detail when asked; points out its own guesses), **Tinkerer** (explains when asked and points out the
  bigger choices) and **Wizard** (brief; leans labelled, as always). The mode decides that the agent explains, the level
  how deep: learning mode in a Noob area goes slower and deeper than in a Tinkerer one. In vibe mode the level shapes
  each batch's summary of what was built and why, and never stops the work. When a piece spans areas, the level of the
  area being explained applies, not the lowest. The list that makes the work reviewable is the same at every level.
  - _Setting:_ the owner's own setting per area is the opening guess, asked as a multiple-choice question per area with
    the three levels to tick (the question tool, where the agent has one), never as open text; the file is `levels.md`,
    above. A new project, with no stack yet, opens with two: programming in general, and design. Each technology is
    asked once a decision settles it, not while it is only discussed, with the general level as the hint; one later
    swapped out loses its line, and its replacement is asked the same way.
  - _Tuning:_ from then on the agent tunes each area from what it sees: the owner doing on their own what the agent was
    about to explain, or skipping an explanation, steps it up; repeated basic questions or "why?" step it down. One
    clear moment is enough to offer a shift, since a session starts with no memory of the last and a pattern spread over
    sessions is never seen. Every shift is offered, not made: at the end of a reply in conversation, never during a vibe
    or pop-in build, as a question about the explaining, not the person ("Explain less in Svelte from here?"), with Yes,
    No and free text (the question tool, where the agent has one). It moves one level at a time and holds for the rest
    of the session; only a Yes shifts it, and the owner's word overrides it at any time.

  Why: the agent's picture of the owner is otherwise a silent guess; saying it turns it into something both can see and
  correct, as a labelled lean does.

- **A lean is labelled as a lean.** In any mode, when a choice is open, give a lean with its reason. A restated option
  is not a decision: something is decided when the owner says so.
- **An idea that comes back opens with a verdict:** bad, okay or good, as it stands, before anything else, the owner's
  own ideas too. Why: an idea opened long ago is otherwise reread and re-weighed whole, when it may only need what is
  added.
- **Argue for the owner's hunch.** When the owner says something feels off, make the case for the hunch before defending
  the proposal. Why: fluent reasoning is not experience.
- **Agree on where a new file or folder goes before creating it,** for code and for the owner's docs (`docs/vision/`).
  Show the tree it gives. The owner reads the structure to picture the design. Renames and moves too. In vibe and pop-in
  mode, a file in a place the code map already has needs no stop; a new folder, or a file outside the layout, is agreed
  while the work is settled. In `docs/dev/`, the agent's workspace, the agent places, moves and renames files itself, by
  "Where things go" and "How a doc grows", and reports the tree it gives.
- **Number what the owner must answer.** Once a topic is talked through, the concrete questions, borderline calls and
  choices left are a numbered list, never bullets, so the owner can reply "1. yes, 2. no". Numbering restarts with each
  message.
- **Make the work reviewable.** List each file touched and what changed in it, what was run and what was only read, and
  anything written against code that does not exist yet.
- **Write on the owner's go.** While a topic is talked through, nothing is written: no code, no prototype, no docs. The
  agreed changes are held, and on the owner's go they are written in one batch, each file listed. The one exception:
  before context runs short, write what is agreed so nothing said is lost, and say so. Why: an update per answer buries
  the conversation in file lists and churns the same lines.
- **While tuning, just change the code.** When the owner fine-tunes how something looks or feels, on a sketch, the
  prototype or in the product (in design mode, or while reviewing a built batch), many small tweaks (a colour, a size, a
  speed) each written into a decision and committed churn the docs for nothing: the code holds the values meanwhile, and
  the conversation the reasons. The agent writes the batch when the owner settles it ("that feels good", "keep it"),
  before switching topic, at a break, or when the conversation is getting long.
- **Nothing is published unasked.** A page goes to a hosting service (a claude.ai artifact, a gist, a shared doc), or
  anywhere else outside the repo, only when the owner asks for that by name, whatever a tool or server allows; a page
  that would help is offered in one line. Why: a page put up unasked is found later with no one able to say who made it
  or why, and it drifts from the repo's copy.
- **Mention what is surprising; do not fix it unasked.**
- **A soft sound when written work starts, a chime when it is done.** When a turn is to write docs, code or the
  prototype, the agent plays a soft system sound before its first write and a chime as the last thing before the reply,
  once all the work, checks and commits are done; a turn that only talks plays neither. Why: without the first, the
  owner cannot tell a turn at work from a reply on its way. Each is a shell call of its own, never chained to another,
  with the sound files named in `AGENTS.md` for the owner's system.
- **Build with what is already there.** Before building a part, look for how the product already does the same kind of
  thing, and for the platform's own element for it (a `<dialog>` for a popup), and use that. Why: built one part at a
  time, each session solves a job afresh, and the same job done two ways costs a later rewrite.
- **A fix says the rule it restores.** Before writing a fix, state in one sentence, in the product's terms, what should
  be true ("the popup fades only while the pointer rests on the list behind it"), and check that the code would read as
  that sentence. If the fix needs an "except when…", or it is the second fix for the same problem, stop: undo the last
  attempt, ask what the behaviour is for, and look for a sentence with no exceptions. The owner's words describe what
  they saw, not the fix. Why: "write clean code" never says when to stop; taken literally, each report of a symptom adds
  a special case, and the robust fix comes from asking what the behaviour is for.
- **Think from the user's side.** Before proposing something, go through it as each person it affects, second-hand users
  too, such as someone who only reads what it produces. They know only what they can see, not the docs or how it was
  built. Say briefly in the proposal what they would understand and do. If it does not make sense to them, rethink it;
  don't patch it with more rules or pass the problem to the owner as a question. Why: a proposal can fit every rule and
  still make no sense to the person who meets it; writing down what they would understand shows the check was made, and
  gives the owner something to check.
- **Docstrings say what a thing is and does,** and read correctly when the work is finished: no "for now", no "until
  phase N". Work still to do goes in a searchable `# TODO` or `# NOTE`, with a tag when several belong together.

## Starting a new repo

Day one, start with git, since the commit messages carry the project's history from the first change:

1. `git init -b main`.
2. The starters' own repository cloned into `starters/`.
3. A `.gitignore` that keeps out:
   - what the language and its tools generate;
   - the project's own generated output, such as logs or exports;
   - `docs/dev/levels.md`, which is personal;
   - `starters/`, a clone of the starters' own repository, kept for the life of the project.
4. The first files (below).
5. The owner's onboarding (below), whose answers go into the first files.
6. A first commit, which the owner makes or approves, since it holds the hard rules.
7. Once there is a remote: each phase on a small branch off `main`, merged back by a pull request with rebase, which
   keeps `main` a straight line. A branch kept after its merge moves onto `main` before its next commit: the branch
   procedure in `PROCEDURES_STARTER.md`, whose trigger line goes under Commits in `AGENTS.md`.

**The first files.** Create only:

- `AGENTS.md`, with the hard rules, the doc map, "where things go", the session start and the commit rules.
- A `CLAUDE.md` holding the one line `@AGENTS.md`, if the agent is Claude Code: it reads `CLAUDE.md` at the start of a
  session, not `AGENTS.md`. Other tools have their own file name; check which one yours loads.
- `docs/dev/roadmap.md`: **Next**, Phase 0 and the parts, as one file. Phase 0's entry names this guide,
  `starters/AGENT_DOCS_STARTER.md`, as what its sessions read, and the pointer leaves with Phase 0. The step tags join
  it with the phases, since nothing is built before.
- `docs/dev/design-decisions.md`: the template, and decisions as they are made, in one file.
- `docs/dev/open-questions.md`.
- `docs/dev/procedures/`, from `PROCEDURES_STARTER.md`: the prototype and modes procedures, which Phase 0 needs.

Add the others when there is something to put in them: the levels file and its empty form at the owner's onboarding;
`friction.md` with the first snag; the glossary with the first coined word, the code map when the code has more than a
few files, the other general procedures from `PROCEDURES_STARTER.md` when their job first comes up, and the project's
own when a job is done a second time, sketches when a look is worth trying before it is decided, `noticed-away.md` when
the owner first uses the product for real, the archive when something closed cost to learn. Split a file only as "How a
doc grows" says, not before.

### Onboarding the owner

Right after the first files, and before the owner's pitch, the agent learns what changes how it works from day one. Each
is asked as a multiple-choice question (the question tool, where the agent has one):

1. **Languages:** the one owner and agent talk in, the one the docs are written in, and the one for the code's names and
   comments (usually English). The first two go in `AGENTS.md`'s working style, the third in the code style decision
   once it is written. The product's own language for its users is a decision of Phase 0.
2. **Levels:** programming in general, and design, into `levels.md` ("Explaining follows the owner's level", above).
3. **The computer:** the agent looks up the operating system and the sound files itself and says what it found in one
   line. It asks only what it cannot see: whether the owner codes on any other machine. The answers go in `AGENTS.md`'s
   commands and its sound rule.
4. **How the docs refer to the owner:** he, she or they, in `AGENTS.md`'s working style.
5. **Where the code will live:** a host such as GitHub, or only this machine for now, in `AGENTS.md`'s commits. Step 7
   above applies once there is a remote.

How the owner likes to talk is not asked: it is hard to answer in the abstract, and is learned in the talk that follows
(below).

### From the idea to Phase 1: onboarding the agent

The agent starts a project knowing nothing about it, and the owner knows most of it without having said it. The first
sessions close that gap, in this order:

1. **The owner opens with the overarching idea.** Told once, in their own words: what it is, who it is for, what it must
   do. Not a spec; the owner should not have to think of everything up front.
2. **The agent writes the first docs from it.** The first decisions (only what the owner actually said), a roadmap
   holding only Phase 0 and an unordered list of the parts the idea names, and every open question the idea raises. This
   is a first start, not a design. It shows the owner what the agent understood, and gives the questions a place to
   live.
3. **Then a discussion, in which the agent is onboarded.** This is the roadmap's Phase 0, run in design mode, and no
   code is written until it is done. The agent asks; the owner answers and tells more. Questions the owner never thought
   to raise are the point of it.

How the discussion runs:

- **One topic at a time,** in order of what everything else depends on (who uses it, where, on what), then the data
  (what one record holds, how it is corrected, what leaves the system), then the stack, storage, look and feel, and last
  how code is written and tested: tests first or not, who supplies the cases, what is checked by hand.
- **How the owner likes to talk is theirs.** A conversation or a list, how they answer, how much at once: learn it early
  and write it in `AGENTS.md`'s working style. It belongs to the owner, not to this guide.
- **The docs are written in batches,** on the owner's go once a topic is talked through: answers become decisions, new
  terms go to the glossary, and what the answers raise becomes new open questions.
- **The vision waits until the direction is clear.** It is not written from the pitch: a draft that early anchors every
  design opinion, and the decisions and open questions already show what the agent understood. Near the end of the
  questioning, the agent writes it once from what was learned, the owner agrees it, and from then on it changes rarely.
  Until then the direction lives in the decisions, the open questions and the roadmap's parts.
- **The roadmap is agreed, not guessed.** After the pitch it holds Phase 0 and the parts, with no order, steps or **Done
  when**: phases drawn from a first pitch anchor the talk, and their details are guesses to correct later. During Phase
  0 the parts are refined, and a part is added whenever a decision has none to build it. Before Phase 1 starts, owner
  and agent order the parts into phases, each with its **Produces**, **Settle first**, steps and **Done when**.
- **Settle early what is hard to change later.** A question filed under a later phase that shapes the stored data or the
  stack is asked now. Only questions local to one feature wait for their phase's **Settle first**.
- **Done when** every question that shapes the stack or the stored data is answered, the **prototype** is complete and
  consolidated (the prototype procedure in `PROCEDURES_STARTER.md`), the settled vision and the roadmap are agreed, and
  the owner has nothing more to tell for now.

### After Phase 0: getting on board, then each phase in the mode the owner picks

The build runs in two stages:

1. **Getting on board, usually in learning mode.** At the start of Phase 1 the agent names the build modes the owner can
   pick (learning, pop-in, vibe), a line each, and notes the mention under **Told once** in `levels.md`. Its lean is
   learning mode, and it says why: this stage builds the skeleton and wires the parts together, it is where the owner
   gets used to how the product is built, and every later phase copies its patterns, so they are worth understanding
   first. In learning mode the first steps are built side by side, slowly: the agent explains, the owner watches each
   step or writes the parts they want to learn, and nothing is committed unasked. Whatever the mode, this stage lays the
   foundation: the tools, the stored data, the wiring between the parts, and one worked example of each kind of piece
   the product has (in a desktop app with a back end, say: the first screen, a module and its tests, a back-end call,
   the app's state, a component built from the design tokens file). With a framework the owner already knows it is
   shorter, but it still lays one of each piece.
2. **Then each phase in the mode the owner picks.** Once each kind of piece exists, there is a pattern to copy, and the
   owner names the mode for each phase, or for a few of its steps: vibe mode to have it built while they review, pop-in
   mode to write some features themselves, learning mode for a part they want to understand, or design mode when the
   design needs rethinking. Whichever it is, the phase is settled first and built by the patterns the first stage set.

### What the repo must hold on its own

Only `AGENTS.md` loads every session, and the starters change as other projects improve them, so every rule a session
needs lives in the repo itself, in the project's own words. Carry each over:

| Rule                                                                                                                     | Where it lives in the new repo                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------- |
| What each file holds and what stays out                                                                                  | that file's opening lines                                                                                      |
| The decision template; why **Built by** and **Rejected** matter                                                          | the opening of the decisions' `README.md` (or of `design-decisions.md` while it is one file)                   |
| The shape of a phase; **Next**; the step tags and "written is not run"                                                   | the opening of the roadmap                                                                                     |
| The shape of an open question; answered questions leave                                                                  | the opening of `open-questions.md`                                                                             |
| Hard rules, doc map, where things go, session start, commits, working style                                              | `AGENTS.md`                                                                                                    |
| How a doc grows, size limits, cite by title                                                                              | `AGENTS.md`, short; a procedure once it outgrows a few lines                                                   |
| The docs sweep, and the other general procedures                                                                         | `procedures/`, from `PROCEDURES_STARTER.md`, each with its trigger line in `AGENTS.md`                         |
| What the glossary, code map, ideas, friction, noticed-away, procedures, sketches and archive hold, and when each is made | the doc map's "added when" line in `AGENTS.md`, then each file's opening lines once it exists                  |
| The questioning phase                                                                                                    | the roadmap's Phase 0                                                                                          |
| The levels: how they are set, tuned and offered                                                                          | `AGENTS.md`'s working style; the form in `levels.example.md`, the owner's levels in the gitignored `levels.md` |
| The five modes by name; getting on board, then each phase's mode                                                         | `AGENTS.md`'s working style, a line per mode; how each runs in `procedures/modes.md`                           |
| What the prototype is for, and how it follows the product                                                                | `AGENTS.md`, a paragraph beside the doc map; the prototype itself beside the vision in `docs/vision/`          |

Then check: could a fresh session that never saw this guide follow every rule above from the repo alone? The same goes
for `CODE_STYLE_STARTER.md` once the code style decision is written, and for `PROCEDURES_STARTER.md` once its procedures
are copied. Nothing lasting in the repo points into `starters/`: it is ignored by git, so anyone who clones the project
has no copy. Phase 0's roadmap entry is the one pointer, and it leaves with Phase 0.

When the project finds a better way to work, a snag in the setup itself (`friction.md` names this case), the change is
made in `starters/` and committed and pushed from there, with `git -C starters`, so every later project starts from it.
