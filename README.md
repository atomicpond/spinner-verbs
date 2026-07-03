# spinner-verbs

Copy-paste **spinner verb** packs for [Claude Code](https://code.claude.com) — the little action word that shows in the terminal spinner while Claude is working on a turn (e.g. `Pondering…`, `Marinating…`).

Each pack swaps that word list for a themed one. Pick a vibe from [`packs/`](packs/) and paste it into your `settings.json`.

## Requirements

Claude Code **v2.1.23** or newer (the release that shipped `spinnerVerbs`).

## Install

Each file in [`packs/`](packs/) is a complete, valid `settings.json`. Open one, copy its contents, and paste into your own `settings.json` — pick the scope you want:

| Scope   | File                          | Applies to                       |
| ------- | ----------------------------- | -------------------------------- |
| User    | `~/.claude/settings.json`     | Every project on your machine    |
| Project | `.claude/settings.json`       | One repo, shared with your team  |
| Local   | `.claude/settings.local.json` | One repo, just you (git-ignored) |

For a personal pack, **User scope** is the usual choice. Every pack uses `"mode": "replace"`, so only its verbs are used — Claude Code's ~190 built-ins are dropped. (Swap to `"append"` if you'd rather mix a theme in with the defaults.)

## Packs

Browse them all in [`packs/`](packs/):

| Pack | Vibe |
| ---- | ---- |
| 🔴 [HAL-9000](packs/hal-9000.json) | Serene, first-person, faintly homicidal. |
| 🖥️ [Courage's Computer](packs/computer-courage.json) | Condescending British snark — insults you, then answers anyway. |
| 🎂 [GLaDOS](packs/glados-portal.json) | Passive-aggressive test-chamber AI. The cake is a lie. |
| 🕺 [Claptrap](packs/claptrap-borderlands.json) | Hyperactive robot, forever defeated by a single flight of stairs. |
| 🦎 [Gex](packs/gex-playstation.json) | TV-addled PS1 gecko — tail whips and nonstop dated one-liners. |
| 🗽 [Liberty Prime](packs/liberty-prime-fallout.json) | Fallout's giant war robot — anti-communist bombast at full volume. |
| 🪖 [G.I. Robot](packs/gi-robot-creature-commandos.json) | Creature Commandos' earnest WWII bot, single-mindedly hunting Nazis. |

## Related settings

- `spinnerTipsEnabled` — `bool`, toggles the rotating _tips_ text (separate from the verb).
- `spinnerTipsOverride` — same `append`/`replace` shape, but for tips.
- `prefersReducedMotion` — disables the spinner/shimmer animation entirely.

## Reference

- [Claude Code settings docs](https://code.claude.com/docs/en/settings.md)
