# core-agentic

My [Claude Code](https://code.claude.com/docs) plugin: skills that take a task from an idea to reviewed code.
A skill is a Markdown file with instructions that the AI agent follows.

Part of [core](https://github.com/ValentinHoracek/core).

## Two kinds of skills

- **Hero** skills run a whole process and call other skills in the right order.
- **Atomic** skills do one job: they read a file, do the work and write a result file. This makes them easy to test and reuse.

## Skills

| Skill | Type | What it does |
|---|---|---|
| `dotnet-solution-architect` | hero | Takes a .NET requirement through spec, plan, tests, code, review and merge |
| `issue-builder` | hero | Turns a labeled GitHub issue into a pull request, or asks a question when the issue is unclear |
| `pr-reviewer` | hero | Reviews a pull request and writes one comment with a verdict |
| `dictation-spec-writer` | atomic | Turns dictated notes into a draft of the requirements |
| `decision-recorder` | atomic | Records a technical decision and the reasons for it |
| `replan` | atomic | Checks a plan against its spec and decisions before the work starts |
| `hard-verification-gate` | atomic | Runs build, tests, architecture rules and a container check, and reports pass or fail |
| `reviewer-micro` | atomic | Reviews lines of code: null safety, error handling, async, resources |
| `reviewer-macro` | atomic | Reviews structure: module boundaries and the direction of dependencies |
| `reviewer-ops` | atomic | Reviews security, CI, Docker and dependencies |

## From issue to pull request

`issue-builder` and `pr-reviewer` run in the cloud, without me at the computer:

1. I write a GitHub issue and add the label `ai: build`.
2. `issue-builder` writes the code and opens a pull request.
3. `pr-reviewer` reviews it and comments with a verdict.
4. I read both and decide whether to merge.

## Good to know

- `dotnet-solution-architect` also needs the `superpowers` plugin. The two cloud skills need nothing else.
- The skills are written in Simplified Technical English (ASD-STE100), so an instruction has only one meaning.
- The rules for writing skills are in [AGENTS.md](AGENTS.md).
