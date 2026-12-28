# Linux setup runbook — week 2

Exact steps to get Opensky running on the Omarchy VM with ChatGPT. Taken from Opensky's own Linux and Omarchy guide, checked on 2026-12-28 against v0.9.19 (the README's current release) while the Linux guide's commands still name 0.9.18. Use the filename you actually download; the version skew is upstream's, not ours.

Target: Hyprland on Omarchy, one active display. X11 is the fallback if Hyprland misbehaves. KDE Plasma and COSMIC on Wayland are not supported, so do not try them.

## 1. Desktop tools

On Omarchy:

```sh
sudo pacman -S --needed grim wtype xorg-xwayland
yay -S --needed wlrctl
```

`grim` is needed for screen capture, `wtype` for typing, `wlrctl` for scrolling. Check the wlrctl AUR package before installing; some of these may already be present.

If the session is X11 instead, install `xdotool` rather than the Wayland tools.

## 2. Verify and install Opensky

Download the Linux x64 AppImage and `SHA256SUMS` from the releases page for the pinned version. Then, in the downloads folder:

```sh
sha256sum --check --ignore-missing SHA256SUMS
```

The exact filename downloaded must print `OK`. If it does not, stop: do not run the file.

Keep the AppImage in a writable directory, because it updates itself there:

```sh
chmod +x Opensky-<version>-linux-x64.AppImage
./Opensky-<version>-linux-x64.AppImage
```

If AppImages cannot run on this image, use the tar.gz route instead and symlink the executable into `~/.local/bin`.

## 3. Shortcuts and the floating bar on Omarchy

Check for keybind conflicts first:

```sh
omarchy menu keybindings --print
```

Then copy Opensky's Omarchy Lua snippet (`packaging/omarchy/opensky.lua` in its repository) into `~/.config/hypr/bindings.lua`. Those rules use Omarchy's Lua configuration and keep the bar floating rather than tiled.

The bindings it defines:

| Shortcut | Command | Effect |
| --- | --- | --- |
| Super + Alt + O | `opensky` | Open, or bring the bar back |
| Super + Alt + Esc | `opensky --stop` | End the session and hide the bar |

If the AppImage is not on `PATH`, use its absolute path in both bindings. Test the stop shortcut before letting a model touch the desktop: it is the only reliable way out.

## 4. Prove it can see and act, before any model is involved

- In setup, press **Check screen**. It takes one picture locally and discards it. Later the same check lives under **Settings → Access → Check my computer**.
- On Hyprland this needs one active display, plus `hyprctl` and `grim` available.
- Then run the two no-account commands from the README: `label Hello` should put a label on screen, and `open downloads` should open the folder. Both run entirely on the machine.

Only after both work should ChatGPT sign-in be attempted.

## 5. ChatGPT

Sign in through Opensky's own sign-in, which is the provider decision. No API key is required for this route; an API key and a fully local mode remain available as fallbacks.

## Caveats that will bite on this desktop

- **Typing into native Wayland apps.** In an app running through XWayland, `wtype` can enter the wrong characters. Leave Opensky's own bar on XWayland, open the target app in Wayland mode, or type that step by hand. The X11 approval shortcut will not reach a native Wayland window, so a step there needs the on-screen **Allow**.
- **One active display.** Opensky's Hyprland support is documented for a single active display. Multi-monitor is untested here and should be treated as unsupported until measured.
- **No GPU in the VM.** `grim` and Electron should still work with software rendering, but capture rate and click latency are the first things to measure, and the reason week 1 records whether 3D acceleration is available.
- **Updates change the filename.** The AppImage keeps itself current by fetching a new file and retiring the old one, which can break a hard-coded path in a keybind. Either pin the path and disable in-app updates for the duration of a test, or check the binding after any update.

## What to record while doing this

Every step above produces a number or a fact worth writing down for the month-1 results table: install time, whether 3D acceleration was present, startup time, memory at idle, whether the screen check passed, and which of the five actions worked first time.
