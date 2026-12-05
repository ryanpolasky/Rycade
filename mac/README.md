# Rycade Mac mini

Turns the Intel Mac mini into the cab: local offline frontend, kiosk at login, power slider, Cloudflare-only SSH/VNC, and an outbound firewall that keeps it off the internet.

## First run

Log in as `rycade` with a monitor, keyboard and mouse attached. Open `mac/setup.sh` on GitHub, click **Raw**, copy that URL, then:

```sh
/bin/bash -c "$(curl -fsSL '<raw url>')"
```

It asks for: sudo, a GitHub browser login (to clone this repo), the `rycade` login password (auto-login), a VNC password, and the `rycade` tunnel token from Zero Trust > Networks > Tunnels. Expect a few macOS permission popups (Input Monitoring for `rycade-power`, Screen Sharing). For the Rycade volume bar, add `~/Rycade/bin/rycade-power` once under System Settings > Privacy & Security > Accessibility (over SSH, `open "x-apple.systempreferences:com.apple.preference.security?Privacy_Accessibility"` jumps there), then `launchctl kickstart -k gui/$(id -u)/com.rycade.power`. Reboot when it finishes.

After that it's installed as `rycade`:

| command | does |
| --- | --- |
| `rycade` | re-run the whole setup (idempotent) |
| `rycade doctor` | health check |
| `rycade update` | pull through GitHub-only mode, then `refresh` with the new script. The GitHub token is saved to `~/.git-credentials` (0600), so it never prompts over SSH |
| `rycade refresh` | reinstall `rycade-net`, rebuild `rycade-power` if its source changed and sign it with the cab's fixed cert, re-assert auto-updates off and silence update alerts, restart what changed, reload the kiosk |
| `rycade --dry-run` | print what would change |

## Network

`rycade-net` runs pf with a default-deny outbound policy, re-enforced every 30s by `com.rycade.net`.

| mode | allowed out |
| --- | --- |
| `close` (default) | DHCP, DNS, NTP, Cloudflare tunnel edge on 7844, `arcade.ryanpolasky.com:443` for score uploads |
| `open [30m]` | the above + GitHub (hosts resolved when opened) |
| `full [30m]` | everything |

Open modes always expire. The LAN (incl. mDNS, so AirPlay speakers like a HomePod work) is always allowed both ways; only the internet is locked down.

High scores: arcade games keep their own tables (mame2003-plus hiscore.dat). New entries go to Caddy's `POST /api/scores`, which forwards to the Worker with every browser header stripped: only `{game, entries: [{initials, score}]}` and the key in `~/Rycade/score.key` leave the box.

## Remote access

- Browser SSH: https://rycade-ssh.ryanpolasky.com, browser VNC: https://rycade-vnc.ryanpolasky.com (Access: ryanpolasky@hotmail.com only)
- sshd trusts the Access short-lived cert CA; the `ryanpolasky` principal logs in as `rycade`. Passwords are off.
- From a PC: `cloudflared access ssh-config --hostname rycade-ssh.ryanpolasky.com --short-lived-cert >> ~/.ssh/config`, then `ssh rycade@rycade-ssh.ryanpolasky.com`

## Cab mode

The kiosk opens `http://127.0.0.1:8787/?cab=1` (Caddy). `cab.js` then decodes and pins all art and loads every demo clip into memory as a blob, uses the vendored fonts, turns off the phone remote, and listens for `rycade-power` events.

`rycade-power` watches the Pico's Rycade Cabinet keyboard. Power-off (F18), or the frontend's idle Sleep setting (`POST /power/sleep`, default 1 hr with no input in the menu), mutes and sleeps the display, and the Mac stays awake. Power-on (F17), any pad button, or the volume slider (with Accessibility) wakes it and plays the boot scene. With Accessibility granted, it takes the volume keys and applies a Rycade 0-10 level saved in `~/Rycade/volume` instead of changing macOS output volume. Without that permission the keys stay native and macOS handles them. Off survives restarts: it's saved as `~/Rycade/off`, so the weekly restart or a power cut boots straight back to dark and silent until you press on.
It's signed with a cab-local certificate in `~/Rycade/sign`, so its Input Monitoring permission survives rebuilds.

Put ROMs in `~/Rycade/roms/{arcade,genesis,snes,nes}`; optional `~/Rycade/roms/overrides.json` maps a ROM filename to an EmulatorJS core. LIVE (F19) or Escape exits an in-page game back to the menu.

Kiosk guard: with Input Monitoring, `rycade-power` detects a 1.5s LIVE hold even during games or outside Chrome. It dismisses notifications and re-hides the cursor, brings a background kiosk Chrome to the front without restarting it, or restarts the kiosk if Chrome is no longer running. Chrome's updater jobs are disabled and its outdated-build prompt is suppressed, since the firewall leaves it no update path. The menu closes overlays on a repair and checks fullscreen after load, on wake and on resize. It only requests a restart if it isn't fullscreen and no game is running or flushing saves (automatic restarts are limited to once per 10 minutes). Browser CSS hides the cursor in the menu and same-origin game frames; the helper also parks it in the bottom-right corner and hides it natively while kiosk Chrome is frontmost and logs cursor API failures. The kiosk launcher waits for the display to be awake before starting Chrome, since Chrome launched onto a sleeping display never enters fullscreen. `rycade-power` keeps a black window just above the desktop, so a kiosk restart or that wait shows black instead of the wallpaper.
