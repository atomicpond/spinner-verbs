# Claude Code — Spinner Verbs Reference

Reference notes for building a custom `spinnerVerbs` config repo for Claude Code.

## What it is

`spinnerVerbs` is an official `settings.json` key that customizes the action word (e.g. "Pondering…", "Marinating…") shown in the terminal spinner while Claude Code is working on a turn. [1]

## Schema

```json
{
  "spinnerVerbs": {
    "mode": "append",
    "verbs": ["Pondering", "Crafting"]
  }
}
```

| Field   | Values                  | Effect                                                        |
| ------- | ------------------------ | -------------------------------------------------------------- |
| `mode`  | `"append"`               | Your verbs are added to Claude Code's built-in defaults        |
| `mode`  | `"replace"`              | Only your verbs are used; defaults are dropped                 |
| `verbs` | `string[]`               | The words/phrases the spinner cycles through                   |

Source: official settings reference. [1]

## Related settings

- `spinnerTipsEnabled` — boolean, default `true`. Toggles the separate rotating *tips* text (distinct from the verb). [1]
- `spinnerTipsOverride` — same append/replace pattern as `spinnerVerbs`, but for tips: `{ "tips": [...], "excludeDefault": bool }`. [1]
- `prefersReducedMotion` — disables spinner/shimmer animation entirely, for accessibility. [1]

## Where the config lives

`spinnerVerbs` goes in `settings.json`, which follows Claude Code's standard scope system: [1]

| Scope   | File                           | Shared with team?              |
| ------- | ------------------------------- | -------------------------------- |
| User    | `~/.claude/settings.json`       | No                               |
| Project | `.claude/settings.json`         | Yes (committed to git)           |
| Local   | `.claude/settings.local.json`   | No (gitignored)                  |

For a personal verb pack, use User scope. For a shareable pack — which fits a GitHub repo people copy into their own projects — Project scope (`.claude/settings.json`) is the natural target.

## Example configs

**Full replace:**
```json
{
  "spinnerVerbs": {
    "mode": "replace",
    "verbs": ["Reticulating splines", "Vibing", "Frobnicating"]
  }
}
```

**Append to defaults:**
```json
{
  "spinnerVerbs": {
    "mode": "append",
    "verbs": ["Schlepping", "Yeeting bytes"]
  }
}
```

## Caveat: the default word list isn't official

Anthropic's documented, supported surface is the `spinnerVerbs` setting itself — the built-in default list (~185–190 gerunds: "Pondering," "Marinating," "Julienning," etc.) is compiled into the client and isn't published in official docs. [1] A few community projects have reverse-engineered or catalogued it, which is useful if you want an "append" pack that doesn't duplicate the built-ins:

- A 191-entry dictionary of past and present default verbs. [5]
- A tool that extracts the current default list directly from the installed CLI binary, per version. [6]
- Two ready-made "verb pack" repos with copyable append/replace JSON. [3][4]

## Feature history

Previewed by the Claude Code team ahead of release, then shipped in **v2.1.23**. [2][7]

## Sources

1. Claude Code official docs — Settings reference (`spinnerVerbs`, `spinnerTipsEnabled`, `spinnerTipsOverride`, settings scopes): https://code.claude.com/docs/en/settings.md
2. Boris Cherny (Claude Code team), feature announcement: https://www.threads.com/@boris_cherny/post/DUB4mtmEskQ
3. wynandw87, `claude-code-spinner-verbs` — 2,500+ verb pack (GitHub): https://github.com/wynandw87/claude-code-spinner-verbs
4. stoodiohq, `spinner-verbs` — themed verb packs (GitHub): https://github.com/stoodiohq/spinner-verbs
5. `claude-code-book/spinner-verbs-dictionary` — dictionary of default verbs (GitHub): https://github.com/claude-code-book/spinner-verbs-dictionary
6. jaehongpark-agent, `claude-code-spinner-verbs` — binary extraction tool (GitHub): https://github.com/jaehongpark-agent/claude-code-spinner-verbs
7. Joe Njenga, "Claude Code 2.1.23 Is Out With Spinner Verbs" (Medium): https://medium.com/@joe.njenga/claude-code-2-1-23-is-out-with-spinner-verbs-i-tested-it-ae94a6325f79
8. dev.classmethod.jp, "I felt soothed by Claude Code's Spinner Verbs" — config examples, notes on unpublished defaults: https://dev.classmethod.jp/en/articles/claude-code-spinner-verbs/
