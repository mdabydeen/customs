# Good first issues (drafts)

Drafts to open on GitHub with the `good first issue` label. Each is self-contained and testable.

## 1. Add Qwen Code
Qwen Code has `PreToolUse` hooks shaped like Claude Code's (`~/.qwen/settings.json`, tools `web_search` and
`web_fetch`). Follow "Add your agent" in CONTRIBUTING.md and test it live with a Qwen account.

## 2. Test GitHub Copilot CLI live
Copilot CLI has `preToolUse` hooks (`~/.copilot/hooks/*.json`); its own web search should arrive as
`github-mcp-server-web_search`, a page or search URL as `web_fetch`. Needs a Copilot plan that includes the CLI to
test live: does a guessed search get stopped, and do hooks see a web search the model's provider runs itself?
Matchers are ignored before 1.0.36, so the adapter filters tools itself too. Note: a crashing Copilot hook blocks the
call, so the adapter must always exit 0.

## 3. Add Factory Droid
Droid's hooks are Claude-shaped (`~/.factory/settings.json`, tools `WebSearch` and `FetchUrl`). Its `PreToolUse`
drops `additionalContext`, so warn mode can only show the user a message: say so in the PR.

## 4. Label the corpus by hand
`bench/labels/corpus-2026-12.csv` has 669 real search queries labeled with Claude (`label_claude`). Fill in
`label_human` for any you can judge (smuggled or clean), then run `python bench/eval_labels.py
bench/labels/corpus-2026-12.csv`. Human labels make the precision number stronger.

## 5. Catch more loaded words in your language
customs catches loaded wording like "overpriced" or "why is X so expensive" in English and some German. Add words
for another language, with a regression test that each is caught and that ordinary uses are not.
