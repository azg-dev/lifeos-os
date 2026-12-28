# Month 1 — get the agent running on the OS, and measure what it can actually do

Goal for the month: an Omarchy VM that boots, runs Opensky signed in with ChatGPT, and completes five ordinary desktop actions both by voice and by text, launched from a keybind, with every gap written down.

Nothing in month 1 forks upstream code. If a change is needed, it is a config change, a wrapper script or a documented patch, and it is recorded as such.

## Week 1 — the VM and the base OS

- Provision the VM on the Proxmox host. Suggested starting point: 8 vCPU, 16 GB RAM, 100 GB disk, UEFI, with 3D acceleration if the host's GPU can be passed through, otherwise software rendering and lower expectations for screen capture.
- Install Omarchy on it, following the upstream installer. Record the exact release and commit installed.
- Verify the desktop works before adding anything: Hyprland session starts, terminal opens, a browser installs, audio and microphone work (the microphone matters later).
- Snapshot the VM once it is clean, so every later experiment can be rolled back.

Exit criteria: a snapshot named `omarchy-clean`, and a note recording the release, the commit and what did not work.

## Week 2 — Opensky on Linux, no voice yet

- Install Opensky 0.9.19 on the VM from its release AppImage, verify it against the release `SHA256SUMS`, and install the Linux desktop tools its guide lists.
- Follow the Hyprland section of Opensky's Linux guide: float the bar, bind a shortcut to show it and one to stop it, single active display.
- Sign in with ChatGPT through Opensky's own sign-in. If the sign-in needs a browser round trip, that is expected; note where it lands.
- Run the three commands from the README that need no account first (`label`, `open downloads`) to prove the app can act on the desktop at all, then the ChatGPT-backed ones.
- Text only this week. Voice is a separate risk and belongs in week 3.

Exit criteria: a text request that opens an application, and a text request that types into a window, both done by Opensky on the VM with ChatGPT as the model.

## Week 3 — voice, and the five actions

- Add voice: on Linux, Opensky expects Whisper to be added by hand, or an AI that understands speech. Try the Whisper route first and record which one worked.
- Define the five actions the month is judged on, then run each by voice and by text, twice, and record success, latency and what went wrong:
  1. Open an application and bring a specific window to the front.
  2. Read something off the screen and say it back.
  3. Type a sentence into a specific window.
  4. Click a named control in a browser page.
  5. Chain two steps in one request, where the second depends on the first.
- Record cost per action if Opensky or ChatGPT reports usage; if not, record token counts where visible.

Exit criteria: five actions, each attempted by voice and by text, with a results table and a list of every failure with its cause.

## Week 4 — write down what the OS has to add

- The gap list: everything Opensky cannot do on this base, and whether the fix is configuration, a wrapper, a patch to Opensky, or a LifeOS component.
- The permission question: Opensky can click and type anywhere. Decide what the OS should gate, and write the first version of that boundary down, even if nothing implements it yet.
- The packaging question: does lifeos-os ship Opensky as an installed dependency, or vendor a patched build? Recommend one, with reasons.
- Feed the two-tier routing idea from Freefall into a month-2 design note: a fast model for the "is this the right window" judgements and a big model for planning.

Exit criteria: `docs/GAPS.md` and `docs/DECISIONS.md` updated, and a month-2 scope that follows from what month 1 actually found rather than from what it hoped.

## Out of scope this month

- No forking or patching Opensky source.
- No custom kernel, no hardware packaging, no installer of our own.
- No Freefall integration.
- No changes to the Proxmox host itself.

## Risks

| Risk | Effect | Mitigation |
| --- | --- | --- |
| VM has no GPU acceleration | screen capture and clicking are slow or unreliable | test early in week 1; if it fails, plan for GPU passthrough before week 3 |
| ChatGPT sign-in expects a desktop browser | sign-in blocks the whole flow | week 2 is deliberately text-first so the block surfaces before voice work starts |
| Opensky is Electron | heavy on a VM, slow to start | measure startup and memory in week 2, record it rather than judge it |
| Linux voice needs manual Whisper | voice path is a project of its own | time-boxed in week 3; if it fails, text-only is still a valid month-1 result |
| Upstream moves fast (both repos pushed today) | work drifts from a moving target | pin the Opensky release and the Omarchy commit, record both |

## Definition of done for month 1

A stranger can read this repository, provision the same VM, install the same versions, and reproduce the five-action table, including the failures.
