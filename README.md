# spinner-verbs

A custom **spinner verbs** pack for [Claude Code](https://code.claude.com) — the little action word that shows in the terminal spinner while Claude is working on a turn (e.g. `Pondering…`, `Marinating…`).

> ⚠️ **Work in progress** — the verb list is currently empty. This repo is scaffolded and ready; the actual verbs are coming next. Because it uses `"mode": "replace"` with an empty list, **don't install it yet** — it'll leave you with no spinner verbs until the list is filled in.

## Requirements

Claude Code **v2.1.23** or newer (the release that shipped `spinnerVerbs`).

## What's in the pack

[`.claude/settings.json`](.claude/settings.json):

```json
{
  "spinnerVerbs": {
    "mode": "replace",
    "verbs": []
  }
}
```

| Field   | Value       | Effect                                                        |
| ------- | ----------- | ------------------------------------------------------------- |
| `mode`  | `"replace"` | Only these verbs are used — Claude Code's ~190 built-ins are dropped |
| `verbs` | `string[]`  | The words the spinner cycles through                          |

## How to use it

Pick a scope and copy the `spinnerVerbs` block into that `settings.json`:

| Scope   | File                          | Applies to                          |
| ------- | ----------------------------- | ----------------------------------- |
| User    | `~/.claude/settings.json`     | Every project on your machine       |
| Project | `.claude/settings.json`       | One repo, shared with your team     |
| Local   | `.claude/settings.local.json` | One repo, just you (git-ignored)    |

For a personal pack, **User scope** is the usual choice. This repo demonstrates **Project scope** so the config lives at [`.claude/settings.json`](.claude/settings.json).

### Related settings

- `spinnerTipsEnabled` — `bool`, toggles the rotating *tips* text (separate from the verb).
- `spinnerTipsOverride` — same `append`/`replace` shape, but for tips.
- `prefersReducedMotion` — disables the spinner/shimmer animation entirely.

## Reference

- [Claude Code settings docs](https://code.claude.com/docs/en/settings.md)
