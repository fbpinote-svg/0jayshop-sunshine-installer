# 0JayShop Sunshine installer (test channel)

This branch installs the **test version v1.3.0-beta.22** (new control panel and
web page). The stable version is on the `main` branch.

An existing install keeps its settings; a copy of them is left next to the
install folder (`...-config-backup-<time>`). `-Mode clean` starts from zero.

Install the shop's Sunshine build on a client machine with one line, straight
from GitHub. Nothing to carry but the command.

```powershell
iwr -useb https://raw.githubusercontent.com/fbpinote-svg/0jayshop-sunshine-installer/beta/install.ps1 | iex
```

Run it in an **elevated** Windows PowerShell (Start menu, type PowerShell,
right-click, Run as administrator).

## What it does

1. Downloads the program from this repo's release.
2. **Checks its SHA256 against a value pinned inside `install.ps1`** — a tampered
   or intercepted download is refused before the machine is touched.
3. Saves the settings, removes any previous Sunshine, lays the new build down, runs the portable
   installer and the service. The portable installer puts in all four drivers
   the shop needs: virtual display (ZakoVDD), virtual mouse (Zako Virtual
   Mouse), gamepad (ViGEmBus) and virtual mic (VB-CABLE), and since v1.1.0
   also usbip-win2 for USB sharing.
4. Lists those four drivers as OK / MISSING / NOT WORKING (exit code 3 when one
   is not OK).
5. Checks that the virtual display can actually create monitors (the
   `IndirectKmd` problem) and offers the known fix.

## The shop config is not in this repo

The program published here is **generic**: no shop IP map, no web login. The real
config is two small files you keep on a USB stick. To seed them while installing:

```powershell
& ([scriptblock]::Create((iwr -useb https://raw.githubusercontent.com/fbpinote-svg/0jayshop-sunshine-installer/beta/install.ps1))) -ShopConfig 'E:\shop-config'
```

`-ShopConfig` points at a folder (or a `.zip`) that holds `sunshine.conf` and
`sunshine_state.json`. The same two files work on every machine — each one picks
its own profile by matching its IP. Without `-ShopConfig` the machine installs
and shows the first-run web setup instead.

## Switches

| Switch | Meaning |
|---|---|
| `-ShopConfig <path>` | seed the real shop config from this folder or zip |
| `-Target <path>` | install into this folder (default: the existing install, else `C:\Users\AdminDemo\Sunshine`) |
| `-Mode clean` | do not keep the settings of the existing install |
| `-DryRun` | show what would happen, change nothing |

## Diskless machines

Switch to **Super Mode** before installing, or everything is lost on the next
reboot. Do not install while a customer is streaming.

## License

The program is Sunshine (GPL-3.0), via Sunshine-Foundation and
foundation-sunshine. This installer script is under the same license.

Two parts of the program are under AGPL-3.0, with their source:

- 0JAY Web Bridge (playing in the browser, `tools\web-bridge`), based on
  moonlight-web-stream: `0JAY-Web-Bridge-57037ed-source.zip` on the
  [v1.2.0 release](https://github.com/fbpinote-svg/0jayshop-sunshine-installer/releases/tag/v1.2.0).
- 0JAY Remote (remote desktop, `tools\0jay-remote`), based on TailRemote by
  Lewis Orton: `tools\0jay-remote\0JAY-Remote-source.zip` inside the program,
  also served at `/source` of the remote desktop page.

## Rolling out to the whole shop

The same config works on every machine (each picks its profile by its own IP),
so the same one-liner installs any of them. Embed the config in the command with
`-ShopConfigB64` (two gzip+base64 strings: `sunshine.conf`, then
`sunshine_state.json`). The config rides inside the pasted command, never on
GitHub; only the generic program is downloaded here.
