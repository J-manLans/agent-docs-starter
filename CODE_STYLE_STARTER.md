# Code style starter

How code is written and tested, as a starting point for any project. It pairs with `AGENT_DOCS_STARTER.md`, which says
how the docs and the work are organised; this file says how the code itself is written. Neither is copied as is: a new
project starts from both and builds on them.

## How to use it

1. **Before the first file of code,** owner and agent go through this file together and settle the project's code style
   as a decision of its own ("Code style", in the project's decisions). The rules below are the defaults; each one is
   kept, changed or dropped for the project, and a dropped one goes under **Rejected** with its reason.
2. **For each language the project uses,** settle its tools and how it spells each rule, written into the project's code
   style decision.
3. **An owner's style from an earlier project** is a good start. Sort it into three piles: what carries over as is, what
   needs translating to the new languages, and what does not fit, with reasons the owner can overrule.
4. **Keep it a decision, not a manual.** The decision states the rules; how to run the tools goes in the project's
   commands table in `AGENTS.md`. A rule added later is added because its absence cost something.

## Formatting and linting

- **Tools decide formatting, with their defaults.** Style never comes up in review, and the code looks like every
  example a learner finds. Change a default only for a reason the project can name, such as matching the docs' line
  length.
- **One script runs everything** (format, lint, type check), and checks exactly what CI checks, so a clean run at home
  means a clean run in CI. It is named in the commands table.
- **Linting catches mistakes, not taste.** Start from the linter's recommended rules and the language's own checker.

## Types

- **Typed as strictly as the language allows.** Public functions state their parameter and return types; a variable
  states its type when it is not obvious, or in a complex data structure.
- **An override is marked,** and the checker is told to flag a missing mark, so renaming or removing a parent's method
  is caught.
- **A type that matches an interface implements it; it does not inherit to get it.** A subclass that forgets a method
  would inherit an empty one, and nothing would flag it.

## Naming

- **Each language's own conventions,** not one carried across languages.
- **Private is the language's way of saying private,** not a habit from another language.
- **Names and comments in one language** (usually English); only what the user sees follows the user's language.

## Doc comments

- **Everything public has one:** what it is for, its inputs, what it returns, and side effects, if any. It says what the
  thing is and does, and reads correctly when the work is finished: no "for now", no "until phase 3".
- **Private helpers need none;** a clarifying comment where it helps is enough.
- **Types are not repeated** where the language already states them.

## Comments

- **Only where they clarify,** not to repeat what the code says.
- **A comment starts with a capital letter.** A comment of one sentence has no period; a comment of more than one ends
  each sentence with one, the last included: `Reset the step clock`, but
  `Spawn every orb. The field is full from the start.`
- **Work still to do is a searchable `TODO`** (or `NOTE`), never a doc comment that tells its own story.

## Sections

A file with several parts is grouped under short, fixed banners, written in the language's own comment syntax: a line of
`=` above and below a centred name, the closing line starting where the comment opens (in CSS, `=====… */` flush with
the `/*`). A subsection is one line, the same in every section. One level of banner only; a small file with one job
needs none.

```ts
// ================= //
//        API        //
// ================= //

// === Getters === //
```

Default section names, adjusted per project:

- **A module or class with logic:** **Init**, **API**, **Helpers**. The helpers are sub-headed by the section they
  serve: `=== Init ===`, `=== API ===`.
- **A UI component:** in its script **Props**, **State**, **Logic**, **Helpers**; in its styles **Tokens**, **Layout**,
  **States**.
- **A test file:** see "Tests" below.

## CSS

For a product styled with CSS:

- **A look worn twice is written once,** as a shared class or component. The proof that a look repeats is the
  consolidated prototype, not a second copy in the code: the scales and shared looks are written before the first
  screen.
- **A few shared scales, picked in each component.** One design tokens file holds scales of a few steps each, for room
  (padding, margin, gap), corners, text sizes, weights, letter-spacing and line height, plus every colour, each theme
  colour once with its variants side by side (`light-dark(light, dark)`). A component picks steps directly
  (`padding: var(--spacing-md)`), so a part is tuned where it is written, and one step changed moves everything that
  wears it. Room steps come from one base and read as clothes sizes (`xxs` to `xxl`), so "shrink md to sm" says it.
- **A part's own values stay in the part.** A value one component needs and no step fits (a figure's size, a width, a
  time) is written raw where it is used, with a short comment; used several times there, as a local variable at the top
  of the component's outer rule. A token named for one part, used in one place, is a second file to search for nothing.
  Only a value several parts must keep alike, or one the code reads, joins the design tokens file.
- **A small base file** holds the reset, fonts and body, and nothing component-specific.
- **States are states,** not names: a disabled button is `:disabled` or `aria-disabled`, a running one a state class or
  attribute set by the code, and a disabled thing reacts to nothing (no hover, no press).
- **One speed for interface transitions,** a variable, and `prefers-reduced-motion` always respected. Longer animations
  that tell something over time keep their own length.
- **Class names depend on scoping.** Where the framework scopes styles per component (Svelte, Vue, CSS modules), short
  plain names are safe and enough. Where all styles share one global sheet, a naming scheme such as BEM
  (`.block__element--modifier`) prevents collisions.
- **The same section banners** as the code: Tokens, Layout, States.

## Tests

How tests are written; when they are written (first, from the owner's rules, or after) is a decision of the project.

- **As few tests as cover the behaviour.** A test earns its place only if breaking the code it guards turns it red, and
  no other test already does; and only when a plausible mistake would break a rule that someone running the program
  would mind, and would not show at once on screen. A mutant that survives is a place to look, not a test owed: a test
  for every survivor makes the score the aim. No tests of the language or of a library; no repeating a test over values
  that take the same path. Asserts that check one behaviour share one test.
- **Unit tests mirror the source,** one test file per source file, in a `tests/unit/` tree shaped like `src/`. A unit
  test asks whether one file keeps its promise, and may use real collaborators to do it.
- **Integration tests** check that parts across modules hand off to each other.
- **One group per behaviour** (a test class, a `describe` block), its name or docstring a one-line description.
- **A test plays what the code would really see:** values and sequences the program can produce, even when a shortcut
  would be a few lines shorter. A step the program never takes raises more questions than it saves.
- **A value passed through unchanged is a shared constant,** so the test and the code cannot drift. **A value the code
  works out is written out** in the test as the worked example it is, not computed with the code's own formula.
- **Setup that several tests share is written once,** as a shared helper or fixture, as the rest of the code is. Setup
  used by one or two tests of one file stays in that file.
- **A test file's top level is in sections,** each only when used, in this order: **Constants**, **Stand-ins** (classes
  that play a collaborator, and what they record), **Helpers**, **Fixtures**, **Tests**, with no banners between the
  tests.
- **Tests never depend on files a person edits** to use or tune the program; they build their own setup.

## What is project-specific

Left out on purpose, to be added by a project when it needs them: regression tests replaying recorded baselines (a
simulation's tool), diagrams generated from the code, generated documentation, performance budgets, and rules for a
particular framework's patterns. Each comes with the reason the project needs it.
