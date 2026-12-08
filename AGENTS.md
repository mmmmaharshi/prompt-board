## Agent skills

### Issue tracker

Issues live in GitHub Issues, managed with the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Five canonical triage roles using the default label names. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `GLOSSARY.md` at the root and `docs/adr/`. See `docs/agents/domain.md`.

For any code search that needs syntax or structure, use ast-grep. Use text search only when the user asks for it.

Follow [coding-standards](https://github.com/mmmmaharshi/skills) on every code change. Install it with `npx skills@latest add mmmmaharshi/skills --skill coding-standards --agent universal -y`.

Store only the prompt text in tweets.json. Drop the intro, the author's results, and the kudos — the goal is a clean prompt library.
There is one classification field: tags. No separate category field. The first tag is the prompt's goal in hyphenated lowercase; the rest are facets.

Tags should be specific facets of the prompt — the technique, the target, the tool it names, and the measurable outcome — not generic labels. Go deeper than two or three broad words.

Never tag model names (Opus, GPT, Claude, Gemini, …). Tags describe the prompt, not the model it was run on.
