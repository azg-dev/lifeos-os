# Architecture

Written at the start of month 1. It describes the shape the project is aiming at, and it separates what has been decided from what is still a proposal. Anything marked proposed is not settled and should be argued with.

## The layers

```
  what the user says or types
            |
  1. Opensky  (agent core, Electron, MIT)
       speech to text, screen reading, click, type, scroll
            |
  2. Model provider  (ChatGPT first; local fallback)
            |
  3. Session integration  (Hyprland keybinds, floating bar, desktop portal)
            |
  4. Omarchy  (Arch Linux, Hyprland, MIT)
            |
  5. The machine
```

The LifeOS contribution is not another agent. It is the layer that decides what the agent may touch, and the packaging that makes the whole stack installable as one thing. That layer does not exist yet.

## Layer 1 — Opensky as the agent core

Chosen because it clears the three bars that matter in month 1:

- **It runs on Linux today**, with an AppImage and a tar.gz, at v0.9.19.
- **It signs in with ChatGPT**, which is the provider decision, without an API key being mandatory.
- **It already knows this desktop.** Its Linux guide names Omarchy and covers the Hyprland specifics: float the bar, bind a shortcut to show it, bind one to stop it, use a single active display.

What it does: open apps, click, scroll, type, point at buttons, read the screen, put a label on screen. It also has a local mode (Ollama, Whisper) which matters as the fallback when a request should not leave the machine.

What it costs: it is Electron, so it is heavy for a VM, and on Linux voice needs Whisper added by hand rather than working out of the box.

## Layer 2 — the model provider

Decided: ChatGPT first. This is a setting inside Opensky, not a fork, which is why the decision is cheap to make and cheap to reverse.

Proposed for month 2 and beyond: adopt Freefall's two-tier idea without adopting Freefall. Freefall hands quick judgements to a fast decision model so the big model only plans. In this stack that would mean a small local model answering "is this the window I meant" and "did that click land", while ChatGPT does the planning. The benefit is latency and cost on the many small decisions an agent makes per request. Nothing is built for this in month 1.

## Layer 3 — session integration

The seam between the agent and the desktop:

- A keybind to summon the agent and a keybind to stop it, both bound in Hyprland.
- The agent's bar floating rather than tiled, so summoning it does not reflow the user's windows.
- One active display on Hyprland, per Opensky's own guidance. Multi-monitor is an open question, not a solved one.
- Desktop portal permissions where the desktop requires them, for screen capture and for input.

## Layer 4 — Omarchy as the base

Decided: Omarchy, not a custom distribution. It is Arch with Hyprland and an opinionated set of defaults, MIT, and it is maintained actively enough that following it is cheaper than diverging from it.

The project takes Omarchy's configuration surface, not its source: if LifeOS needs different behaviour, it ships as an overlay of config and packages rather than as a patched fork of the base. That keeps rebasing cheap and keeps the diff against upstream small enough to read.

## Layer 5 — the permission boundary

Proposed, and the most important thing the project adds. An agent that can click and type anywhere on the desktop is, in effect, the user. Before this project ships anything usable, it needs a written answer to:

- Which applications may the agent drive without asking?
- Which actions require a confirmation, and what does that confirmation look like on a keyboard-driven desktop?
- What may leave the machine: screen contents, audio, window titles, keystrokes?
- What is the audit trail, and where does it live?

Month 1 only writes the questions and the first draft of the boundary. Nothing implements it yet, and pretending otherwise would be the most expensive kind of oversell.

## Decisions record

| Date | Decision | By |
| --- | --- | --- |
| 2026-12-28 | ChatGPT first, not Claude Code | Ash |
| 2026-12-28 | Freefall and Opensky as the pair, on an Omarchy base | Ash |
| 2026-12-28 | Public repository named lifeos-os | Ash |
| 2026-12-28 | Development on a VM on the Proxmox host | Ash |
| 2026-12-28 | Opensky as the shipped agent core; Freefall as reference only | proposed, not yet tested |

## Open questions for month 2

1. Does lifeos-os install Opensky as a dependency, or vendor a pinned build it can patch?
2. Is the permission boundary a wrapper around Opensky, a separate supervisor process, or a change upstreamed to Opensky?
3. Multi-monitor: does the single-display limit in Opensky's Hyprland guide block real use, and if so, what is the workaround?
4. Does the local fallback need to be a first-class path, or is it an escape hatch for specific requests?
