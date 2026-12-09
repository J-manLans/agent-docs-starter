# Agent docs starter

A way of keeping a project's docs so that an AI agent with no memory between sessions picks up where the last one left
off, and you can trust what the docs say. It grew out of [TimeFold](https://github.com/J-manLans/TimeFold), which shows
it at work.

The files are written for the agent:

- `AGENT_DOCS_STARTER.md`: the doc system, and how to set up a repo with it.
- `PROCEDURES_STARTER.md`: the steps of occasional jobs, such as a release.
- `CODE_STYLE_STARTER.md`: how code is written and tested.

## Starting a project

1. Fork this repo, so the changes you make are yours to push.
2. Make your project folder, and clone your fork into it: `git clone <your fork> starters`.
3. Tell your agent: "Read `starters/AGENT_DOCS_STARTER.md` and set this project up from it."

The agent keeps `starters/` out of your project's git, and builds the project's own docs from it.

## As you go

When something in it does not work for you, ask the agent to change the starter and push it. Your next project starts
from the better version.

Released under the MIT licence.
