# GEHIRN | A project memory system

I built GEHIRN to keep track of decisions across projects and AI conversations. When I return to a project weeks later, I want to know why I chose an approach, which tests failed and what would justify trying again.

GEHIRN stores that memory in plain Markdown files. I decide what to keep and review updates that AI assistants help draft. The files work in a text editor, even without an AI assistant.

## How the memory works

The [index](GEHIRN.md) gives each project one row. Follow its link to find the current decision, a history of checks and the next step. When a decision changes, mark the old one as superseded and keep the reason. That history helps a new session avoid repeating a failed approach.

In the fictional [seed library example](projects/seed-library.md), the first import counted every packet. A second test used two donations with the same variety name. Four packets disappeared from the preview. The record preserves both results and explains why the owner needs to choose a new rule.

## Create your own GEHIRN

1. Make a folder with a file named `GEHIRN.md` and a subfolder named `projects`. Copy the headings and table from the index, then remove the sample row.
2. Copy the [project template](templates/project.md) into `projects` as `catalog.md`. Write down one outcome, how you will test it and the first action you can take.
3. Add a row like the one below to your index. Open the link in a Markdown preview to check that it leads to your record.

```markdown
| [Catalog](projects/catalog.md) | Ready | 2026-04-01 | Run a preview with two sample rows. |
```

## Use it across sessions

**Start** by opening the index and reading just the relevant record. Compare the latest entry with the actual files before making changes.

**During work**, add a row for each meaningful test. Include the input, expected result and observation. Keep failed tests alongside successful ones.

**Before stopping**, write down the next action and any decision that blocks it. Update the index last. Try reopening the project tomorrow using only those notes.

## Try it with an AI assistant

Give the assistant access to the relevant record or paste the parts you want to share. A new chat can use only the context available to it.

> Read this project record. What changed after the last test? Which decision is still open, and who can make it? Suggest one next step within the agreed scope. Wait for my review before editing anything.
