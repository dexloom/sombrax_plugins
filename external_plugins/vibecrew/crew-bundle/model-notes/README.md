# Model notes: per-family prompt overlays

Every VibeCrew agent and skill has one family-neutral base prompt. The files
here are short overlays, one per model family, that hold only the lines where a
family's official prompting guide differs from that base. At launch the app
picks the overlay from the model the run actually uses and appends it (Claude:
`--append-system-prompt-file`; Codex: `developer_instructions`; OpenCode and Pi:
the first message). A stage delegated inside a running agent gets the overlay's
absolute path in its delegation message instead. The app reads these files
straight from the synced catalog checkout; they are not manifest entries.

## Families

The app splits the model id on `/ - . _ :` and matches a whole token,
case-insensitively. `ModelFamily` in CrewLaunch owns the table.

| File | Token | Tuned for |
|---|---|---|
| `claude-opus.md` | `opus` | `claude-opus-5-5` |
| `claude-fable.md` | `fable` | `claude-fable-5-2` |
| `claude-sonnet.md` | `sonnet` | `claude-sonnet-5-5` |
| `gpt-astra.md` | `astra` | `gpt-6.2-astra` |
| `gpt-sol.md` | `sol` | `gpt-6.2-sol` |
| `gpt-terra.md` | `terra` | `gpt-5.6-terra` |

Any other model gets the base prompt and no overlay.

## Lineup check

Checked 2026-11-30 against each vendor's own model and prompting pages. Each
overlay's `sources` lists the prompting guide it was retuned against.

| Model (card name) | Model id | Offered | Result | Pages checked | Checked | Action |
|---|---|---|---|---|---|---|
| Claude Fable 5.2 | `claude-fable-5-2` | Yes: "Active (latest)", released 2026-11-09 | Offered and documented | [overview](https://platform.claude.com/docs/en/models/fable-5-2/overview), [prompting guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5-2), [migration guide](https://platform.claude.com/docs/en/models/fable-5-2/migration-guide) | 2026-11-30 | `claude-fable.md` retuned to `claude-fable-5-2`. The 5.1 and 5 guides stay in `sources` on purpose, for kept lines the 5.2 guide does not change. The guide's code-ownership sentence is left out on purpose: the guide says it adds unrequested changes, and pipeline stages want scoped change. |
| Claude Opus 5.5 | `claude-opus-5-5` | Yes: Claude API, all customers | Offered and documented | [prompting guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-opus-5-5), [migration guide](https://platform.claude.com/docs/en/models/opus-5-5/migration-guide) | 2026-11-30 | Re-reviewed. The guide's advice matches the overlay, so `reviewed` is bumped and the body is unchanged. |
| GPT Astra 6.1 | none | No: [`gpt-6.1-astra`](https://developers.openai.com/api/docs/models/gpt-6.1-astra) returns HTTP 404 | Not found | [model index](https://developers.openai.com/api/docs/models) (lists `gpt-6-astra` and `gpt-6.2-astra` only), [GPT-6.2 Astra](https://developers.openai.com/api/docs/models/gpt-6.2-astra), [Using GPT-6.2](https://developers.openai.com/api/docs/guides/latest-model) | 2026-11-30 | 6.1 is not offered, so the line is covered at its current version instead: new family `gpt-astra` (token `astra`) with `gpt-astra.md` tuned for `gpt-6.2-astra` against the "Using GPT-6.2" guide, whose prompts are labeled GPT-6.2 Astra behavior. The whole-token match also gives the older `gpt-6-astra` this overlay, although its own guide (the GPT-6 variant) describes list-heavy formatting. |
| GPT Sol 6.2 | `gpt-6.2-sol` | Yes: a flagship on the model index | Offered; no Sol-only guide | [GPT-6.2 Sol](https://developers.openai.com/api/docs/models/gpt-6.2-sol), [Using GPT-6.2](https://developers.openai.com/api/docs/guides/latest-model) | 2026-11-30 | `gpt-sol.md` retuned to `gpt-6.2-sol` against the shared "Using GPT-6.2" guide, which on 2026-11-30 covered GPT-6.2 Astra and Sol (the page is unversioned and moves with each release). Lines that came only from the GPT-6 Astra-behavior prompts were removed, because the 6.2 guide does not repeat them. |

Follow-ups, out of scope for this check:

- `gpt-terra.md` is tuned for `gpt-5.6-terra`, but `gpt-6.1-terra` exists. Its guide is <https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6-astra>.
- No vendor guide contradicted a shared `## Task text` bullet, so the five shared bullets are unchanged.

## File contract (the Swift parser depends on it)

- Frontmatter: `family`, `tuned-for` (the exact latest model id), `reviewed`
  (a date), and `sources` (the official guide URLs, one per `  - ` line).
- The body is split on these five `## ` headings and no others:
  - `## All roles`: every run on the family.
  - `## Unattended roles`: added for the orchestrator and the pipeline
    product / planner / coder / reviewer stages. Autonomy openers and
    early-stop lines go here, never in `## All roles`.
  - `## Reviewer role`: added for review stages.
  - `## When effort is low`: added when the run's effort is `low`.
  - `## Task text`: the rules for writing a task *for* this family, drawn
    from its official guide. Never delivered to a running agent: only the
    app's Adjust feature reads it, when the operator picks this family as the
    target for a card's text or a Voice Task draft. `- ` bullet lines only.
    The first five bullets are shared word for word by every family; "All
    models" sends exactly the bullets every file has in common, so keep the
    shared ones identical when you retune a file. An older catalog without
    the section simply offers no rules for that family.
- A family may omit any section. `### ` headings inside a section are fine.
- Keep the body (outside `## Task text`) to 20–40 lines of plain second-person instructions. No bold for
  emphasis, no all-caps words, and no instruction to reveal, explain or show
  reasoning (Claude models decline those with the `reasoning_extraction`
  refusal).
- Overlays tune working habits. They never override an agent's constraints,
  output contract or marker strings; every base agent body says so.

## Keeping them current

When a vendor ships a new version in a family, retune that family's file against
the new official guide and bump `tuned-for` and `reviewed`. Base prompts and the
Swift code stay as they are. A new family means one row in `ModelFamily`, one
file here, and one test row. Record each check as a dated row in Lineup check.
