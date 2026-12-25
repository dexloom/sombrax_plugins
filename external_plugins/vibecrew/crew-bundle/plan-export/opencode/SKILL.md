---
name: plan-export
description: >-
  Saves a VibeCrew plan session's plan (the document a council of agents agreed
  on in the Charts tab) as a Markdown file, or prints it, through the bundled
  `vibecrew_api.py plan-export` command. Works on any version and in any
  session state; nothing is promoted to a card. Use when the operator says
  "save the plan", "export the plan", "download the plan as text", "put the
  plan in the vault / Obsidian / this folder", or asks for the text of a plan
  session. Not for promoting a plan to a card (the Charts tab's Promote
  button), for a card's `IMPLEMENTATION_PLAN.md`, or for writing or changing a
  plan.
---

# Exporting a plan session's plan

The user's (or operator's) explicit instructions take precedence over this skill's defaults.

A plan session's document lives in VibeCrew's database. This skill gets it out
as a file without promoting it. The seats of a plan session are read-only and
cannot save it themselves, so the request comes to you.

The client is `python3 ~/.vibecrew/plugins/external_plugins/vibecrew/scripts/vibecrew_api.py`, written
`vibecrew_api.py` below. Exit 3 means VibeCrew is not running: say so and stop.

## 1. Find the session

```
vibecrew_api.py plan-sessions
```

Each row carries `session.id`, `session.title`, `session.state` and
`session.round`. Pick the session by the title the operator named. With no
title given, take the only session, else the most recent `agreed` one. If two
sessions fit equally, ask which; name both titles in the question.

## 2. Decide where it goes

- A file path the operator gave: use it as written.
- A folder the operator gave (a vault folder, a roadmap folder): pass the
  folder with a trailing `/`. The server names the file
  `<title-slug>-plan-v<N>.md`.
- A place named loosely ("the Obsidian KB, roadmap folder"): find the real
  folder first with a directory listing, and name the resolved path in your
  report so a wrong guess is caught. Do not create a new top-level folder in a
  vault on a guess; ask instead.
- No destination at all: print the plan (omit `--out`) and say that it was not
  saved anywhere.

## 3. Export

```
vibecrew_api.py plan-export <session_id> --out <file-or-folder/> [--version N] [--record]
```

- `--version N` exports an earlier version. The default is the latest.
- `--record` appends the consensus record: the seats, every finding and how it
  was settled, and the decision table. Add it only when the operator asks for
  the record, the findings, or "everything".
- Parent folders are created. An existing file of the same name is
  overwritten, so when the destination already holds a different file by that
  name, say so before exporting.

With `--out` the command prints a JSON receipt, `{"path": …, "bytes": …}`.
Without it, it prints the Markdown itself.

## 4. Report

One or two lines: the session's title, the version exported, whether the
consensus record is included, and the full path written. If the session is not
`agreed`, say which state it is in, because the plan may still change.

## Limits

- The file is a copy. Editing it changes nothing in VibeCrew.
- This skill writes exactly one file per request, through `--out`. It does not
  restructure, summarize or rewrite the plan. Asked to rework the plan into
  cards, that is the `product-manager` flow with the exported text as the
  brief.
