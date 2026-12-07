# cybercheck-node

**What it is:** the source for an appliance image: a Raspberry Pi (Pi OS Lite, built with pi-gen) with an Android phone plugged in over USB. The phone is shown on the Pi's screen as an ordinary window (scrcpy), and the whole desktop is driven with pointer and keyboard events. **What it does:** the owner writes the card, edits one file (`cybercheck.conf`) with Wi-Fi name, Wi-Fi password and a pairing code, and the box joins the network, mirrors the phone and reports status back to the same card in plain English. The "node" program and the "tunnel" that would do the real work are container images that are not in this repo. **Status:** superseded. It is an August 2026 prototype (the original two commits are from 2026-08-28 and 2026-08-29, followed by README-only commits on 2026-09-29). The pieces in the repo work as libraries (14 config and status checks pass), but the product pieces are missing.

## Where it fits

This is the older CyberCheck line (the business-owner "box" idea), not the current Ghost box. The old README banner, kept here as a fact, says a Ghost box now uses `Boxes` (the screen) and `nextgent-ghost-image` (the installer), and that this image should not be run on a Ghost box: its mirror script, udev rule and docker service would start a second adb owner. `Boxes` carries copies of `runtime/agent/`, `image/` and `boot/` (as `box/agent/`, `box/image/`, `box/boot/`). I did not open `Boxes` to verify that. The design is the opposite of the A NEXT GENT approach: here the desktop is driven by xdotool and the phone is a mirrored window, while Ghost drives the phone over ADB with approvals by SMS.

## How it works

1. `image/build.sh` clones `RPi-Distro/pi-gen` (branch `arm64`, overridable with `PI_GEN_REF`), skips stages 3 to 5, copies in `image/stage-cybercheck`, writes a pi-gen config (image `cybercheck-node`, Bookworm, hostname and user `cybercheck`) and runs `./build-docker.sh`. The `.img.xz` ends up in `deploy/`.
2. The custom stage installs packages (`00-packages`: adb, scrcpy, openbox, xdotool, scrot, NetworkManager, an X server and others). `01-run.sh` then installs the config file onto the boot partition, the scripts, four systemd units and a udev rule, installs Docker with `curl https://get.docker.com | sh`, lets non-root start X, and enables boot, session and mirror units. `cybercheck-node.service` is deliberately left disabled until the network is up.
3. On every boot `cybercheck-boot.service` runs `first-boot.sh`. It reads `cybercheck.conf` from `/boot/firmware`, sets the Wi-Fi country, joins Wi-Fi with `nmcli`, pings `1.1.1.1` for up to about 60 s, writes `cybercheck.status` (CANNOT START, NO INTERNET or STARTING) and on success enables `cybercheck-node.service`.
4. `cybercheck-node.service` runs `docker compose up -d --pull always` in `/opt/cybercheck`. The compose file starts two containers: `node` (image `ghcr.io/culturereset/cybercheck-node:stable`, owns the USB bus and adb, keeps the adb keys in a volume so "Allow USB debugging" is answered once) and `tunnel` (image `ghcr.io/culturereset/cybercheck-tunnel:stable`, outbound-only, shares the node's network).
5. `cybercheck-session.service` starts X11 with `xinit` and `cybercheck-session.sh` (openbox, screensaver and blanking off). The udev rule `99-android.rules` starts `cybercheck-mirror.service` when a handset appears. `cybercheck-mirror.sh` waits for `adb devices` to show `device`, then execs scrcpy with the fixed window title "CyberCheck Phone".
6. Inside the node container (code not here) the agent libraries would be used: `config.js` (`parseConf`, `validate`, `normaliseCode`, `load`), `device.js` (`devices`, `mirroring`, `check` which maps adb states to NO USB, NO PHONE, NOT ALLOWED, ASLEEP, NOT ON SCREEN, READY), `status.js` (`render`, `write`) and `executor/desktop.js` (click, move, drag, type, key, windows, focus, screenshot, `step` and `runSteps`, all through xdotool and scrot).
7. `scripts/health.sh` is a manual check on the box: power (`vcgencmd get_throttled`), phone, containers, internet, disk.

## What's inside

| Path | Contents |
|---|---|
| `boot/cybercheck.conf`, `boot/cybercheck.conf.example` | The one file the owner edits (identical, both with blank values): `wifi_name`, `wifi_password`, `country`, `pairing_code`, optional `label` and `platform_url` (default `https://api.cybercheck.io`) |
| `image/build.sh` | pi-gen wrapper that builds the flashable image |
| `image/stage-cybercheck/` | The pi-gen stage: `00-packages`, `01-run.sh`, and `files/` with the four systemd units, `cybercheck-session.sh`, `cybercheck-mirror.sh`, `99-android.rules`, `first-boot.sh`, `docker-compose.yml`, `cybercheck.conf.example` |
| `runtime/agent/` | `config.js`, `device.js`, `status.js`, `executor/desktop.js`, `package.json`. No `index.js`, although `package.json` names it as `main` |
| `runtime/docker-compose.yml` | Same as the stage's `docker-compose.yml` (verified identical) |
| `scripts/first-boot.sh` | Same as the stage's `first-boot.sh` (verified identical); `scripts/health.sh` |
| `docs/DESIGN.md` | Why: owner edits one file, box dials out, adb key persisted, real Pi OS, desktop is the target, X11 over Wayland, no emulator, no SSH by default |
| `docs/FLASH.md` | What to buy (Pi 4 or 5, official power supply, data cable), build, write, set up, troubleshoot |
| `tests/agent.test.mjs`, `tests/desktop.test.mjs` | 14 config/status checks; desktop executor test using Xvfb, xdotool and scrot (skips if missing) |
| `package.json`, `.gitignore` | `npm test` and `npm run health`; ignores `*.img*`, `work/`, `deploy/`, `boot/cybercheck.status` |

## Run / deploy

- Build (Linux with Docker; on a non-ARM host first run `docker run --privileged --rm tonistiigi/binfmt --install arm64`): `./image/build.sh` (20 to 40 minutes).
- Write: Raspberry Pi Imager, or `xzcat deploy/cybercheck-node-*.img.xz | sudo dd of=/dev/sdX bs=4M status=progress conv=fsync`.
- Set up: edit `cybercheck.conf` on the `bootfs` partition, insert the card, plug in the phone, tap Allow on the USB debugging prompt.
- Tests: `npm test`. Result when I ran it: the 14 config/status checks passed, and the desktop test was skipped because Xvfb, xdotool and scrot are not installed here.
- Environment variable names: `CYBERCHECK_CONF`, `CYBERCHECK_STATUS`, `ADB_BINARY`, `DISPLAY`, `NODE_IMAGE`, `TUNNEL_IMAGE`, `PI_GEN_REF`. No ports are opened (the tunnel is outbound only).

## Last month

No commits since 2026-11-07. The full history on the default branch (`claude/review-codebase-zips-hck9hd`) is 6 commits: 2026-08-28 "The node: a Pi with a phone plugged into it", 2026-08-29 "Turn the box around: the desktop is driven, the phone is the way in" (both by the repo owner), and four README-only commits on 2026-09-29. Other remote branches: `claude/repo-code-analysis-y4n1k7`, `docs/product-readme`, `docs/repository-readme-overview` (not inspected).

## Gaps and risks

- The node's entry point (`runtime/agent/index.js`), `scripts/healthcheck.js` (used by the compose healthcheck) and the two container images (`cybercheck-node`, `cybercheck-tunnel`) are not in the repo. How pairing with the platform works is therefore not visible here. The config is validated but nothing in the repo uses the pairing code.
- Superseded by `Boxes` and `nextgent-ghost-image`; running it on a Ghost box would conflict over adb.
- The same files are duplicated (`runtime/docker-compose.yml` and `first-boot.sh` copies, `boot/cybercheck.conf` vs `.example`).
- The default branch is not a `main` branch, and per the old README's branch note it lacked the README and fixes held on `claude/repo-code-analysis-y4n1k7`.
- The image build pipes `get.docker.com` into a shell and the compose file pulls `:stable` tags with `--pull always` (unpinned). Wi-Fi password is stored in plain text on the boot partition by design.
- No committed secrets seen (the conf files have empty values).
