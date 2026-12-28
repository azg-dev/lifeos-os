# lifeos-os

An opinionated desktop OS where the agent is part of the system rather than an app you open.

**Status: month 1 of 3. Scaffold only.** Nothing here boots yet beyond the plan.

## What it is built from

| Piece | Upstream | Licence | Role |
| --- | --- | --- | --- |
| Base OS | [omacom/omarchy](https://github.com/omacom/omarchy) — Arch Linux + Hyprland, 49.1k stars | MIT | The desktop, the window manager, the install |
| Agent core | [saadkamal/opensky](https://github.com/saadkamal/opensky) — Electron desktop agent, v0.9.19, 9.3k stars | MIT | Voice and text control of the desktop: open, click, scroll, type, label, screenshot |
| Architecture reference | [walidboulanouar/freefall](https://github.com/walidboulanouar/freefall) — voice and screen agent, v0.3.2, 45.6k stars | MIT | Not shipped as a dependency. Its two-tier model routing is the idea worth taking |
| Model provider | ChatGPT first | — | Signed in through Opensky's existing ChatGPT sign-in, with a local model as the fallback |

## Why this shape

Opensky already runs on Linux, already signs in with ChatGPT, and already documents Omarchy by name: its Linux guide covers floating the bar on Hyprland and binding shortcuts to show and stop it. That is the integration seam, and it means month 1 is configuration and measurement rather than a rewrite.

Freefall is the better-known project but the harder base: it is Mac-first, its Linux build is a preview, and it carries 2.5k open issues. Its genuinely good idea is architectural, a fast decision model for quick judgements with a big model doing the planning, and that can be adopted later without adopting the codebase.

## Layout

```
plan/          the 3-month plan, month by month
docs/          architecture, decisions, gaps
```

## Decisions already taken

- **ChatGPT first, not Claude Code.** Ash, 2026-12-28. Opensky supports it natively; this is a provider choice, not a rewrite.
- **Public repository**, named lifeos-os.
- **Freefall and Opensky as the pair** to build on, with Omarchy as the base.
- **Development happens on a VM on Ash's Proxmox host**, not on a daily-driver machine.

## Security note, carried over from upstream

Freefall's own README warns that look-alike sites and repos use its name, and that only its GitHub release assets and its official installer are genuine. The same discipline applies here: this project takes no binaries from anywhere but the upstream release pages, and any build it ships is checked against the release's published checksums.

## Licence

MIT, matching both upstreams. Attribution to the Omarchy, Opensky and Freefall authors stays in place, and any file derived from one of them keeps its original notice.
