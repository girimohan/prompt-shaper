# Prompt Shaper

Prompt Shaper turns rough, vague or rambling prompts into clear briefs that Claude Code can act
on in one pass. Each brief states the goal, where to look, what to do, what must not change and
how to check the work is done. Clear briefs mean fewer clarifying questions, less searching
through the project and fewer redos.

## Install

```
/plugin install prompt-shaper --marketplace girimohan/prompt-shaper
```

## Commands

- **`/prompt-shaper:shape <prompt>`** rewrites your prompt into a brief and stops. It does not do
  the task. Reply `go` to run the brief, edit it first, or copy it into another coding tool.
  Runs on Haiku to keep the cost low.
- **`/prompt-shaper:go <prompt>`** writes a short brief and then carries out the task straight
  away, using your current model. It stops to ask only when a question has no safe default, and
  shows the plan first for large or risky changes.
- **`/prompt-shaper:check <prompt>`** scores your prompt on six points (goal, location, current
  state, constraints, done-when, scope) and lists what to add. It does not rewrite the prompt.
  Runs on Haiku.

The shaper does not invent facts. Anything you did not say becomes an **Assumption** (with the
default it picked) or a **Question**. Error messages, code and names are kept word for word.
File paths it looked up are marked `(found)`; ones it could not confirm are marked `(guess)`.

## Examples

**1. Vague bug report**

```
/prompt-shaper:shape login is broken again pls fix, it worked yesterday
```

Returns a bug brief: the goal ("users can log in again"), the likely files, steps to reproduce
and check recent changes, a done-when checklist, and one question about what the failure looks like.

**2. Rambling feature idea, done in one step**

```
/prompt-shaper:go add dark mode with a toggle in settings, remember the choice, and fix the charts in dark
```

Prints a short brief (goal, files, plan, done-when, assumptions such as "persist in
localStorage"), then builds the feature and checks each done-when item.

**3. Learning to write better prompts**

```
/prompt-shaper:check make the api faster
```

Returns a six-row table with "Goal: ⚠️ partial — faster by how much?", "Location: ❌ missing",
and fill-in-the-blanks such as `Which endpoint? → ___` and `Current vs target response time → ___`.

## What it reads, runs and sends

- **No network access, no data stored.** The plugin is three Markdown instruction files. It
  contains no scripts, hooks, MCP servers or connectors, and it never fetches anything.
- **`shape`** may use up to 5 local Glob, Grep or Read calls to turn names you mention into real
  file paths in your project. It does not edit files or run commands.
- **`check`** uses no tools.
- **`go`** carries out the task you asked for with Claude Code's normal tools and permission
  prompts, exactly as if you had typed the brief yourself.
- Your prompt is processed by Claude in your own session like any other message.

## Cost

`shape` and `check` run on Haiku. All three commands load only when you call them, so the plugin
adds nothing to your context otherwise. Savings come from fewer clarifying round trips and less
searching; for prompts that are already specific, you don't need it.

## Support

Report problems or ideas at https://github.com/girimohan/prompt-shaper/issues.
A guide to writing prompts for coding agents is in the repository's `docs/PROMPT-GUIDE.md`.

## License

MIT
