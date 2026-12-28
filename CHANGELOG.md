# Changelog

## 2026.12.28

### Noctalia's own defaults follow updates too

- **What Changed:** a changed Kiro default for the bar, the dock or the idle times now reaches existing users as well.
- **Technical Details:** the session wrapper runs `drop-old-copy` from `kiro-noctalia`, which sets an untouched old copy in the home aside; the
  defaults are in `/etc/xdg/noctalia/` now.
- **Files Modified:** `usr/bin/kiro-hyprland-noctalia-session`

### Updates now reach people who already use this edition

- **What Changed:** a new key or a fix in Kiro's Hyprland config reaches existing users with the package update, at their next login.
  Until now it reached new installs only. Own changes go in the new `custom.lua`, which updates never touch.
- **Technical Details:** same as `kiro-hyprland-dms` 26.12-07: the user's `hyprland.lua` is a short loader that reads the package's copy in
  `/usr/share/kiro/kiro-hyprland-noctalia/`, then `custom.lua`, then `appearance.lua`. The session wrapper swaps it in at login only when the
  user's file matches a version Kiro shipped, with a backup in `.kiro-before-layered-<date>/`; an edited file or a link stays, with a note.
  Noctalia's own settings (`kiro-noctalia`) are not part of this.
- **Files Modified:** `usr/bin/kiro-hyprland-noctalia-session`, `usr/share/kiro-hyprland-noctalia/loader.lua`, `hyprland.lua`, `custom.lua`,
  `README.md`, `CLAUDE.md`, `CHANGELOG.md`; recipe `PKGBUILD`

## 2026.12.26

### Super + Ctrl + Shift + V: Virtual Machine Tweak Tool

- **What Changed:** Super + Ctrl + Shift + V opens the Virtual Machine Tweak Tool (Erik), next to G for the Gaming Tweak Tool, the same key on every Kiro
  desktop. With Virtual Machine Tweak Tool Premium installed it opens Premium.
- **Technical Details:** the key was free here. New users get it; existing users keep their own configuration.
- **Files Modified:** `hyprland.lua`, `keybindings.txt`, `CHANGELOG.md`

## 2026.12.21

### What Changed
- **Super+Ctrl+Space opens the Variety wallpaper selector**, the same key as on ohmychadwm, every X11 TWM
  and the full desktops (Erik: "should be on all wayland"). Alt+W no longer opens it: Super+Ctrl+Space is the
  only selector key now. Ctrl+Alt+W (fastfetch-tweak-tool) is unchanged.
- Hyprland Noctalia had no Variety selector key yet (Super+Shift+W stays: Noctalia's own wallpaper panel). Super+Ctrl+Space was "Swap with master"; that key is gone, not moved (Erik).

### Files Modified
- `etc/skel/.config/kiro-hyprland-noctalia/hyprland.lua`
- `etc/skel/.config/kiro-hyprland-noctalia/keybindings.txt`

## 2026.12.20

### What Changed
- **Super+Ctrl+Shift+G opens the Gaming Tweak Tool.** The key runs `gaming-tweak-tool`; when the paid Premium is installed the same command opens Premium. It sits next to Super+Ctrl+S (kiro-keybindings) and is listed in the keybindings cheatsheet.

### Technical Details
- Added in the same syntax as the existing `kiro-keybindings` (Super+Ctrl+S) binding, directly after it; no existing Super+Ctrl+Shift+G binding was present. Cheatsheet line: `super + ctrl + shift + g  gaming-tweak-tool (Steam, GameMode, game tweaks)`.

### Files Modified
- `etc/skel/.config/kiro-hyprland-noctalia/hyprland.lua`, `etc/skel/.config/kiro-hyprland-noctalia/keybindings.txt`

## 2026.12.08

### What Changed
- **Config folder created at login** when it is missing (a desktop installed after the user was made never got it from skel), through kiro-seed-config from kiro-system-files.
- Alacritty gets the noctalia colours and see-through at login; a broken import is repaired.
- Super+Shift+D opens the app launcher too; brightness keys limited to the backlight.

### Technical Details
- Promoted from the testing twin kiro-hyprland-noctalia-nemesis (8baa3e4): its tested files copied in, not merged, so the twin's docs and package name stay there.
- Tested on the twin on picard and riker (logins as new and existing users, break test, ATT install test 2026-12-08).

### Files Modified
- `etc/skel/.config/kiro-hyprland-noctalia/hyprland.lua`
- `etc/skel/.config/kiro-hyprland-noctalia/keybindings.txt`
- `usr/bin/kiro-hyprland-noctalia-session`

## 2026.12.02

### What Changed
- **noctalia keeps the notifications at login; mako can no longer take them.** mako comes along through
  kiro-wayland-dotfiles and D-Bus starts it when an app sends a notification before noctalia is up. mako then held
  `org.freedesktop.Notifications` for the whole session: toasts in mako's style and an empty notification centre
  (riker, 2026-12-01: 5 of 9 fresh DMS logins, through kiro-news). A `mako.service` drop-in now refuses mako while
  this edition runs, like the Impasto and Caelestia editions. Other editions on the same machine keep mako.

### Technical Details
- `usr/lib/systemd/user/mako.service.d/kiro-hyprland-noctalia.conf`: `ExecCondition` with `pgrep -f
  "[k]iro-hyprland-noctalia/hyprland[.]lua"`: the session wrapper starts Hyprland with that config. The `[k]` and
  `[.]` stop pgrep from matching the `sh -c` line itself (a plain pattern always matched and refused mako in every
  session); no backslash, since systemd parses escapes in Exec lines.
- Tested on riker (Hyprland DMS SSD, 2026-12-02) with fresh users per session: inside each session the condition of
  the own edition refuses mako (exit 1) and the other edition's allows it (exit 0); `systemctl --user start
  mako.service` leaves mako stopped and `qs` keeps the name.

### Files Modified
- `usr/lib/systemd/user/mako.service.d/kiro-hyprland-noctalia.conf` (new)

## 2026.11.03

### What Changed
- Ctrl+Alt+H runs `kiro-premium-hint hyprland` (kiro-wayland-dotfiles) instead of an inline `sh -c` with an English
  notify-send. The notification about the premium app is now translated in 13 languages, and it gains the "Get KiroTux" button that opens the KiroTux page.

### Technical Details
- Same behaviour: the premium app opens when it is installed; otherwise the notification shows with its
  "Get KiroTux" button. The text and logic live once in kiro-wayland-dotfiles, which this edition depends on.

### Files Modified
- etc/skel/.config/kiro-hyprland-noctalia/hyprland.lua

## 2026.10.24

### What Changed
- **Hyprland now starts through `start-hyprland`.** The session wrapper ran Hyprland directly under uwsm, so Hyprland 0.56 logged "launched without start-hyprland" and had no watchdog. `start-hyprland` runs Hyprland with `--watchdog-fd`, so a crashed or hung compositor can be recovered. Reaches every install with the package update; nothing to do in `~/.config`. Tested on the RTX 2060 test box with a fresh KiroTux Hyprland Noctalia install: 4 logins (3 fast logout/login), every time with working portals (ScreenCast, FileChooser) and Noctalia up.

- Cleanup: `Ctrl+Alt+Return` (terminal) was bound twice; the stray copy under the screenshot binds is gone, the one in the Ctrl+Alt launcher group stays. No change in behaviour.
### Technical Details
- `exec uwsm start -- Hyprland --config …` → `exec uwsm start -e -D Hyprland -- start-hyprland -- --config …`. `start-hyprland` passes everything after `--` to Hyprland and adds `--watchdog-fd`.
- `-e -D Hyprland` keeps `XDG_CURRENT_DESKTOP=Hyprland`, so xdg-desktop-portal still picks the Hyprland backend.
- The uwsm unit is now `wayland-wm@start\x2dhyprland.service` instead of `wayland-wm@Hyprland.service`; nothing in this package refers to the old name.

### Files Modified
- `usr/bin/kiro-hyprland-noctalia-session`
- `etc/skel/.config/kiro-hyprland-noctalia/hyprland.lua`
- `CHANGELOG.md`

## 2026.10.23

### What Changed
- **Keyboard layout switch moves to both Ctrl keys; Alt+Shift+N/P/T/F change the wallpaper.** With two layouts, Alt+Shift switched the layout the moment both keys were down, so Alt+Shift+N switched the layout and changed the wallpaper too. The layout switch is now left Ctrl + right Ctrl, the same on every KiroTux edition (kiro-wayfire, kiro-hyprland-dms and kiro-niri-dms got it first). Alt+Shift+N/P/T/F run the same Variety commands as Alt+N/P/T/F, so the keys match the editions where Alt+Shift+N recolours. New installs only. Existing users: change `grp:alt_shift_toggle` to `grp:ctrls_toggle` in `~/.config/kiro-hyprland-noctalia/hyprland.lua` and copy the four `ALT + SHIFT` binds from `/etc/skel`.

### Technical Details
- `kb_options = "grp:ctrls_toggle,compose:caps"` in `hyprland.lua`; four `ALT + SHIFT` Variety binds after the Variety block; keybindings.txt lists them and Ctrl+Ctrl. keybindings.txt had no Variety section although `hyprland.lua` binds Alt+N/P/T/F; it has one now. Config checked (Lua syntax / `niri validate`), duplicate-chord scan clean for the new keys. Kirotux Hyprland Premium still says Alt+Shift on its Keyboard page until its keyboard fix (it reads the keys from Hyprland's `kb_options`) ships.

### Files Modified
- `etc/skel/.config/kiro-hyprland-noctalia/hyprland.lua`, `etc/skel/.config/kiro-hyprland-noctalia/keybindings.txt`

## 2026.10.19

### What Changed
- Added the keybindings that ohmychadwm and the X11 editions got today, wherever the key was free (all of them were here):
  - Super+K shows keybindings (Super+Ctrl+S still works)
  - Super+Ctrl+L locks the screen (Super+Alt+L and Ctrl+Alt+R still work)
  - Super+Ctrl+A opens pavucontrol
  - Super+Ctrl+Shift+A opens an AI agent (`claude` in your terminal). Claude Code is not part of Kiro; without it the terminal closes straight away
  - Super+Shift+F file manager, Super+Shift+B browser, Super+Shift+N code editor, Super+Shift+M spotify
  - XF86AudioMicMute mutes the microphone
  - Alt+volume keys change the volume by 1%

### Technical Details
- Lock uses noctalia's `session lock` (the `lock` helper), not `archlinux-betterlockscreen`, which is X11-only.
- File manager, browser, editor and the AI agent's terminal use the `files` / `browser` / `editor` / `term` variables, so they follow the apps picked in Kirotux Hyprland Premium. Spotify is a plain `run("spotify")` and does nothing when Spotify is not installed.
- Mic mute and the 1% steps use `wpctl`, like the existing volume keys, so noctalia's OSD still shows.
- Super+W and Super+Up/Down from ohmychadwm were not ported: Super+Up/Down already focus up/down here.
- This edition is the first Wayland one to get them; the others follow after a VM test.

### Files Modified
- `etc/skel/.config/kiro-hyprland-noctalia/hyprland.lua`
- `etc/skel/.config/kiro-hyprland-noctalia/keybindings.txt`


## 2026.10.14

### What Changed
- Moved the edition to noctalia v5. noctalia-shell v4 (Quickshell) broke on Qt 6.12: noctalia-qs was built against Qt 6.11, so every themed widget got an undefined colour and the bar rendered as empty pills. v4 is unmaintained upstream and [cachyos] now ships v5 under the noctalia-shell name without shell.qml. Native noctalia v5.2.1 from Arch [extra] was live-tested on a real-metal test box and works.

### Technical Details
- `hyprland.lua`: the IPC helper now builds `noctalia msg <command>` (launcher/control-center/wallpaper via `panel-toggle`, `settings-toggle`, `session lock`); autostart runs `noctalia`.
- Added a window rule that floats the v5 Settings window (`dev.noctalia.Noctalia`, 1080x920, upstream's recommendation).
- Volume/media/brightness keys stay on wpctl/playerctl/brightnessctl. Recipe depends on `noctalia`.

### Files Modified
- etc/skel/.config/kiro-hyprland-noctalia/hyprland.lua
- etc/skel/.config/kiro-hyprland-noctalia/keybindings.txt
- usr/share/wayland-sessions/kiro-hyprland-noctalia.desktop
- README.md, CLAUDE.md

## 2026.10.13

### What Changed
- Caught up with the kiro-hyprland-dms fixes, ahead of the KiroTux Hyprland Noctalia ISO:
  - **Cursor size is 24 everywhere** (was 12 in `hyprland.lua`, 24 in GTK, dconf and noctalia).
  - **Ctrl+Alt+H without the premium app** shows a notification with a **Get KiroTux** button that opens
    https://kiroproject.be/kirotux.html. Before, it only said the app comes with the KiroTux ISOs.
  - The session runs **`kiro-kvantum-default`** at start, so Qt apps get KvGnomeDark (matching adw-gtk3-dark)
    unless the user picked an installed Kvantum theme.
  - **Super+E / Super+F2 open Sublime Text** (`subl`, which the ISO ships) instead of VS Code.
  - **Super+Shift+X opens `archlinux-logout`**, like Super+X. `kiro-powermenu` needed rofi, which isn't on the ISO.
  - **btop is more transparent than the terminals** (0.80/0.75): its keys start it as `alacritty --class btop`,
    which the Alacritty rule didn't match. The Alacritty rule now matches the class exactly.
  - `keybindings.txt` has the header line saying users can edit it to match their own binds.

### Technical Details
- Ported line by line from kiro-hyprland-dms (2026.10.04, 10.08, 10.09); the Ctrl+Alt+H line is the same
  `notify-send -A get="Get KiroTux"` construction. The unused `powermenu` local is gone.
- Changes ship in `/etc/skel`: new installs get them; existing users keep their `~/.config` copy (no overwrite).

### Files Modified
- `etc/skel/.config/kiro-hyprland-noctalia/hyprland.lua`
- `etc/skel/.config/kiro-hyprland-noctalia/keybindings.txt`
- `CHANGELOG.md`

## 2026.10.10

### What Changed
- Source repo moved from `~/KIROTUX/kiro-hyprland-noctalia` to `~/KIRO/kiro-hyprland-noctalia` and its recipe to `~/KIRO-PKG-BUILD-APPS/kiro-hyprland-noctalia`: ATT installs it from nemesis_repo, so it is a Kiro package, not KiroTux-only. Paths and links in the docs follow. The package itself is unchanged.

### Files Modified
- `CLAUDE.md`, `CHANGELOG.md`

## 2026.10.05

### What Changed
- Keybindings now follow the active keyboard layout: `resolve_binds_by_sym = true` in the `input` block. With `us,be`
  (or `be,us`), Hyprland used to read every bind as if the first layout were active, so after Alt+Shift you typed
  AZERTY but Super+letter binds stayed on their QWERTY key positions. Now Super+A is the A printed on the key in
  whichever layout is active. Workspace binds use `code:` keys (physical positions) and are unchanged. Tested on a
  QEMU install of kiro-hyprland-dms.
- `hyprland.lua` now ends with an **appearance loader**: `pcall(require, "appearance")` loads `appearance.lua` from
  the same folder when it exists. The upcoming Kirotux Hyprland Premium app writes the user's look there (only the
  values they changed), so it never edits `hyprland.lua` itself. No file = this edition's own look, as before.
- **The keyboard layout now follows the installer.** `kb_layout` used to be hardcoded, so a user who picked German
  in Calamares still typed US/Belgian in Hyprland. `hyprland.lua` now reads `XKBLAYOUT` / `XKBVARIANT` from
  `/etc/vconsole.conf` (written by `kiro_final` from the installer's choice); without it (live ISO) the old value stays.
  Kirotux Hyprland Premium can still override it per user in `appearance.lua`.
- **Ctrl+Alt+H opens Kirotux Hyprland Premium** (theme, icons, cursor, font, window look, wallpaper, keyboard,
  presets). The key used to start `hyprland-tweak-tool`, which no ISO ships any more. This edition is used with and
  without the app: where it isn't installed, the key shows a notification "Get Kirotux Hyprland Premium … Comes with
  the KIROTUX ISOs." instead of doing nothing (only on the key press, never by itself).
- `import-gsettings.sh` (runs at every login) now keeps a **Light** choice: it went `prefer-dark` unconditionally, so
  choosing Light in the app was undone at the next login. It also copies the cursor size into gsettings.
- **Default apps follow Kirotux Hyprland Premium.** Right after the `local term/files/browser/editor` lines, before
  any key is bound, `hyprland.lua` reads `kirotux_apps.lua` (written by the app) and uses the terminal, file manager,
  browser and editor picked there. Without the file nothing changes.
- **Super+F1 opens the browser variable, Super+F2 the editor variable** (they were fixed to `firefox` / `code`), so
  they follow the chosen apps too. Ctrl+Alt+F stays Firefox, like every Ctrl+Alt+letter key.
- Added `local browser = "firefox"` (this edition had no browser variable).
- **The Qt style variables now come from this config**, not from `/etc/environment`: the Wayland ISOs keep only
  `EDITOR` there from now on (`GTK_THEME` and `BROWSER` caused trouble: transparent GTK 4 windows, a browser default
  that couldn't be changed). `QT_STYLE_OVERRIDE=kvantum` is set with `hl.env`, next to `QT_QPA_PLATFORMTHEME`.

### Technical Details
- Added after `kb_options`. Hyprland's default (`false`) resolves symbol binds against the first layout in `kb_layout`.
- Proven on a QEMU kiro-hyprland-dms install (Hyprland 0.56.2): `package.path` starts with the config folder, a
  second `hl.config` merges, every reload re-reads the file, a missing file is silent, and a broken one is reported
  while the rest of the config still loads (`pcall`). The loader must stay the last lines so the user's choices win.
- `installer_keyboard(fallback)` (Lua `io`) above `hl.config`; `kb_layout = kb_layout`, `kb_variant = kb_variant`.
  Checked against `XKBLAYOUT=be`, quoted multi-layout values with variants, an empty value and a missing file.
  On the QEMU dms install (installer: Belgian) Hyprland went from `us,be` to `be`, no config errors. Fallback here: `us,be`.
- `import-gsettings.sh`: `color-scheme` follows `gtk-application-prefer-dark-theme` in `gtk-4.0/settings.ini`
  (`false`/`0` = light, anything else or no file = dark, as before); `gtk-cursor-theme-size` → `cursor-size`.
  Both new reads are `|| true`-guarded for the script's `set -euo pipefail`. Tested on the QEMU dms install.
- Bind added after Ctrl+Alt+E (replacing the `hyprland-tweak-tool` line where it still existed): `sh -c 'command -v
  kirotux-hyprland-premium && exec kirotux-hyprland-premium; exec notify-send …'`. Tested on QEMU both ways (window
  opens; DMS shows the notification, text fits). `keybindings.txt` says it comes with the KIROTUX ISOs.
- `do local ok, apps = pcall(require, "kirotux_apps") ... end` after `local keybindings`; a missing file is silent.
  Tested on the QEMU dms install: Hyprland picked up `terminal = "alacritty", editor = "/usr/bin/subl"`, no errors.
- `hl.env("QT_STYLE_OVERRIDE", "kvantum")` after the `QT_QPA_PLATFORM` line. Tested on the QEMU dms install: a
  program started in the session gets both Qt variables from Hyprland; no config errors.

### Files Modified
- `etc/skel/.config/kiro-hyprland-noctalia/hyprland.lua`
- `etc/skel/.config/kiro-hyprland-noctalia/scripts/import-gsettings.sh`
- `etc/skel/.config/kiro-hyprland-noctalia/keybindings.txt`

## 2026.09.05

### What Changed
- **Print now leaves a file behind.** The screenshot binds ran `grim … | wl-copy`, which put the
  image on the clipboard and nowhere else — no file, no notification, so the key looked dead next to
  chadwm's scrot bind that writes into `~/Pictures`. Both binds now call the shared
  `kiro-screenshot region` / `kiro-screenshot screen`, which saves a timestamped PNG in
  `~/Pictures/Screenshots`, still copies to the clipboard, and notifies with a thumbnail.

### Technical Details
- The helper is `/usr/bin/kiro-screenshot`, shipped by `kiro-wayland-dotfiles` — already a dependency
  of this package. The same clipboard-only line had been copy-pasted into twelve editions, so it now
  lives in exactly one place instead of being fixed twelve times.
- `hyprland.lua`: `run("kiro-screenshot region")`. noctalia has no popout-hiding IPC of its own, so
  the helper's DMS handshake is a no-op here (guarded by `command -v dms`) and the grab is plain.
- **Build `kiro-wayland-dotfiles` first**: it provides the binary this edition's binds call.

### Files Modified
- `etc/skel/.config/kiro-hyprland-noctalia/hyprland.lua`
- `etc/skel/.config/kiro-hyprland-noctalia/keybindings.txt`

## 2026.07.07

### Keyboard: US default + Alt+Shift layout toggle

**What Changed**
- Flipped the layout order `be,us` → **`us,be`**: US QWERTY is now the default at login, Belgian AZERTY the secondary layout.
- Added **`grp:alt_shift_toggle`** to the xkb options (now `grp:alt_shift_toggle,compose:caps`) so **Alt+Shift** switches `us`↔`be`. Before, the second layout was loaded but had no switch key — unreachable.

**Technical Details**
- `grp:alt_shift_toggle` matches the CachyOS Calamares reference (`keyboard/Config.cpp` defaults the group switcher to it when a second layout exists). `compose:caps` (Caps = Compose) unchanged. `input.kb_layout` / `kb_options` in `hyprland.lua`.

**Files Modified**
- `etc/skel/.config/kiro-hyprland-noctalia/hyprland.lua`

## 2026.07.04

### Fix app-launcher icons rendering as magenta/black placeholders

**What Changed.** Added `hl.env("QT_QPA_PLATFORMTHEME", "gtk3")` to `hyprland.lua`.
noctalia-shell 4.7.7 is a Qt6/Quickshell app and resolves app icons through Qt's
platform theme. The session inherited `QT_QPA_PLATFORMTHEME=qt5ct` from
`/etc/environment`, but qt5ct is **Qt5** (and isn't even installed), so Qt6 could
not load it and fell back to the `hicolor` default. Result: every app whose icon
comes from the *theme* rather than its own package (ARandR→`display`, the Avahi
tools→`network-wired`, nm-connection-editor, ATT, archlinux-logout) rendered
noctalia's magenta/black "missing" placeholder; apps shipping their own hicolor
icon were fine. Pointing Qt at the `gtk3` platform theme (plugin `libqgtk3.so`,
already present) makes Qt6 read the GTK icon theme (Surfn, via gsettings) — same
source GTK apps use. **Verified live** on the VM: restarting noctalia with this
env resolved the launcher grid to real Surfn icons.

**Note.** This is the Qt half of the fix; the GTK/gsettings half was
`kiro-wayland-dotfiles` compiling its dconf defaults (same-day). The sibling
`kiro-niri-noctalia` already set `QT_QPA_PLATFORMTHEME=gtk3` in its `misc.kdl` —
this brings the Hyprland edition in line. The systemic `/etc/environment=qt5ct`
still mis-themes Qt6 apps on the other Hyprland/wlroots editions (kiro-hyprland
waybar, wayfire, …) — worth fixing at the ISO level separately.

**Files Modified.** `etc/skel/.config/kiro-hyprland-noctalia/hyprland.lua`.

### Silence the new "started without start-hyprland" banner

**What Changed.** Added `misc.disable_watchdog_warning = true` to
`hyprland.lua`. Current Hyprland ships a `start-hyprland` wrapper that launches
the compositor with a crash-recovery watchdog fd (`--watchdog-fd`); when
Hyprland is exec'd without one it logs a persistent on-screen banner. This is a
*different, newer* check than the older "started without UWSM" nag — launching
via `uwsm start -- Hyprland --config` (see below) does **not** pass a watchdog
fd, so the banner still fired. Since our whole edition-coexistence model relies
on `Hyprland --config <namespaced>`, the config knob is the intended escape
hatch — no launch-path change needed.

**Files Modified.** `etc/skel/.config/kiro-hyprland-noctalia/hyprland.lua`.

### Launch through uwsm (fixes the "started without UWSM" banner)

**What Changed.** The session wrapper now launches Hyprland via
`uwsm start -- Hyprland --config …` instead of a bare `Hyprland --config`.
Hyprland (0.49+) shows a persistent on-screen banner nagging that it was started
without uwsm; uwsm is also the upstream-recommended launch method (systemd user
session + environment import). Added `uwsm` to `depends=()`.

**Note.** The two `on_start` env-propagation lines in `hyprland.lua`
(`dbus-update-activation-environment` + `systemctl --user import-environment`)
are now redundant under uwsm (it owns environment import) but left in place —
harmless. Revisit if a cleaner `uwsm finalize` is wanted.

**Files Modified.** `usr/bin/kiro-hyprland-noctalia-session`;
`../KIROTUX-PKG-BUILD/kiro-hyprland-noctalia/PKGBUILD` (depends).

### Shared noctalia config extracted to `kiro-noctalia`

**What Changed.** Removed the `etc/skel/.config/noctalia/` folder from this
package and added `kiro-noctalia` to `depends=()`. noctalia reads the fixed path
`~/.config/noctalia/`, so the identical config shipped here and by
`kiro-niri-noctalia` caused a pacman file conflict on
`/etc/skel/.config/noctalia/settings.json` — the two editions could not
co-install. The shared config now has a single owner, `kiro-noctalia`.

**Technical Details.** The compositor config (`~/.config/kiro-hyprland-noctalia/`),
session and wrapper are unchanged and still shipped here. Only the shared
`noctalia/` skel folder moved out. The golden copy at
`/usr/share/kiro/kiro-hyprland-noctalia/` now contains only this edition's config;
`kiro-noctalia` ships its own noctalia golden copy.

**Files Modified.** removed `etc/skel/.config/noctalia/*`; `../KIROTUX-PKG-BUILD/kiro-hyprland-noctalia/PKGBUILD` (depends + comment).

### Initial config package

**What Changed.** Stood up `kiro-hyprland-noctalia`, the Kiro Hyprland edition
paired with **noctalia-shell**. The Hyprland compositor config is adapted from
the waybar-based `kiro-hyprland` edition; the waybar/mako/swaybg/rofi/hypridle
shell stack is removed and replaced with noctalia-shell (bar, launcher, lock,
notifications, wallpaper, control center, session menu, polkit agent), driven
over `qs -c noctalia-shell ipc call`. noctalia config is shared with the niri
noctalia edition.

**Technical Details.**
- **Namespaced for co-installation.** Config lives in
  `~/.config/kiro-hyprland-noctalia/` (not `~/.config/hypr/`); a session wrapper
  (`kiro-hyprland-noctalia-session`) launches `Hyprland --config …` pointed at
  it, and the edition ships its own `kiro-hyprland-noctalia.desktop`. No
  `conflicts=` — installs next to every other Kiro edition, picked per-login.
  (Hyprland is launched directly, so a plain `--config` flag suffices — no
  `NIRI_CONFIG`-style env dance the niri edition needs.)
- Autostart: noctalia-shell + `xdg-user-dirs-update` + gsettings import + the
  archiso-gated Calamares line. Dropped from the waybar edition: waybar, mako,
  swaybg, hypridle, polkit-gnome, nm-applet, variety (all covered by noctalia).
- Keybinds: launcher / control center / settings / lock / wallpaper routed to
  noctalia IPC; rofi-theme-selector, betterlockscreen and Variety binds removed.
  `swapwithmaster` moved from `SUPER+CTRL+Return` to `SUPER+CTRL+Space` so
  `SUPER+CTRL+Return` can open the noctalia launcher.
- Deps: `hyprland noctalia-shell` + the Wayland utility stack; `polkit` (not
  polkit-gnome) since noctalia provides the agent; `xdg-desktop-portal-hyprland`
  handles screencast natively (no GNOME portal needed).

**Files Modified.**
- New repo — full initial tree (see README.md).

**Known follow-up.** This edition does not hide the upstream `hyprland.desktop`
session entry (the private waybar `kiro-hyprland` edition still launches through
it). On a box where only namespaced Kiro Hyprland editions exist, the upstream
"Hyprland" entry reads an empty `~/.config/hypr/` and is a blank-session trap —
resolve by migrating `kiro-hyprland` to its own namespaced session, then hiding
upstream.
