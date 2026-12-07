# zmk-config

Michael's ZMK config for the Keebart **Corne Choc Pro BT, 6-column** (board `corne_choc_pro`, **right half = central**, Sharp memory display only fitted on the right, driven by the own shield `mip_status`). Fork of `Keebart/zmk-config`; the other keyboards in it are Keebart's and stay untouched so upstream merges stay clean. `CLAUDE.md` is a symlink to this file; edit this one.

## First: is everything current?

Before changing the keymap, check and update first (own commit, before the keymap change):

```sh
git pull --rebase
git fetch -q https://github.com/Keebart/zmk-config main && git log --oneline HEAD..FETCH_HEAD
gh release view -R zmkfirmware/zmk --json tagName -q .tagName
gh release view -R actions/download-artifact --json tagName -q .tagName
```

- Keebart commits listed: `git merge FETCH_HEAD`. On a conflict in `config/corne_choc_pro.keymap` keep Michael's side and port Keebart's change by hand only if it is a fix.
- ZMK: compare with `revision:` in `config/west.yml` and the `@v…` of the reusable workflow in `.github/workflows/build.yml`; both always name the same version. A new ZMK release usually needs Keebart's board definitions ported (ZMK `main` is on Zephyr 4.1); if Keebart hasn't done that upstream yet, tell Michael instead of porting `boards/` yourself. Unreleased ZMK `main` is never used.
- `actions/download-artifact` major in `build.yml`: bump to the latest. keymap-drawer is unpinned (always latest).

## What to edit

- Keymap: `config/corne_choc_pro.keymap`. The only one that is built (`build.yaml`).
- Settings (sleep, RGB, name …): `config/corne_choc_pro.conf`.
- Never Keebart's files in `boards/` (hardware definitions, `boards/shields/sharp_mip`). Exception: `boards/shields/mip_status` is ours, a copy of `sharp_mip` for the right half's display (what it shows: its README); change the status screen there. It only builds for the central. Profile count is `CONFIG_BT_MAX_PAIRED`/`CONFIG_BT_MAX_CONN` (= profiles + 1) in `build.yaml`'s right entry, and the display follows it; more profiles also need `&bt BT_SEL` keys. The `.keymap` copies there are board defaults that `config/` overrides.
- Check behaviors and syntax against zmk.dev for the pinned ZMK version, not newer ZMK or QMK.
- The host is macOS with the input layout "German" (QWERTZ). Every character is a `DE_*` code from `config/keys_de_mac.h` (`&kp DE_Z`, `&kp DE_AT`, `&kp DE_U_UMLAUT`), never a plain US code like `&kp Z` or `&kp AT`: those come out as different characters on a German Mac. Non-character keys (`TAB`, `BSPC`, `RET`, arrows, modifiers, media) stay plain. The header is generated from macOS's own layout data: `swift scripts/gen-keys-de-mac.swift > config/keys_de_mac.h`; a missing character goes into that script's list, never by hand into the header. `^`, `` ` `` and `~` are dead keys on macOS: as characters they are the macros `&de_caret`, `&de_grave`, `&de_tilde` (key + space).
- The header include sits in `#ifndef KEYMAP_DRAWER`, so keymap-drawer sees the `DE_*` names and draws the character instead of the expanded US code. A new `DE_*` name without a legend shows as its bare name: add it to `zmk_keycode_map` in `keymap_drawer.config.yaml` (that map replaces keymap-drawer's default, which is why the defaults are repeated there).
- Key positions (combos, `hold-trigger-key-positions`): index into a layer's `bindings`, 46 keys. Row 0 is 0–13 (6, 7 are the inner keys MUTE/PP), row 1 is 14–27 (20, 21 inner), row 2 is 28–39, thumbs 40–45. `keymap-drawer/corne_choc_pro.yaml` lists them in order.
- Keep the ASCII comment above each layer's `bindings` in step with the bindings.
- Knobs: two on the left half, sensors 1 and 2 in `sensor-bindings` (3 and 4 are defined by Keebart but not fitted). Their pushes are the left inner keys: 6 (knob 1, `MUTE`) and 20 (knob 2, `&app_switch`). Knob 1 = volume, with SYMBOL held previous/next song (`C_PREV`/`C_NEXT`); knob 2 = browser tab back/forward (Ctrl+Shift+Tab / Ctrl+Tab); knob 2 held = Command + layer APPS, where knob 2 sends Shift+Tab / Tab, so the Command-Tab switcher (Vorssaint replaces macOS's) pages while the knob is down and picks on release. By decision no timeout-based swapper (no tri-state module). Pair order follows Keebart's defaults, first = down/back; a knob turning the wrong way gets its pair swapped.
- NUMBER, right half: arrows on the home row, then line start/end (Cmd+←/→, what Home/End do in Mac text fields); the row below is word back/forward (Option+←/→) with PgDn/PgUp under Down/Up, and previous/next song (`C_PREV`/`C_NEXT`) on the two outer keys of that row. NUMBER F and G are F13/F14, bound in Vorssaint: F13 = Screenshot (area, copied to the clipboard automatically), F14 = Edit latest screenshot (opens the last capture in its editor; Vorssaint has no direct area → editor shortcut); F13/F14 have no default meaning on macOS, so they reach only what binds them. That left BT profiles 1–3 (BT_SEL 0–2) by decision; the firmware has exactly 3 (see the display note).
- LAUNCH (layer 4) is a conditional layer: NUMBER and SYMBOL held together. Each app key sits on the app's initial letter and sends `HYPER(DE_<letter>)` (Ctrl+Option+Shift+Cmd), which Michael binds in Vorssaint's Command Bar → App shortcuts (a second press hides the app). Everything else on LAUNCH is `&none`, so a missed key types nothing. A new app: pick a free letter, add the key and its legend in `raw_binding_map` (keyed by the expanded `LC(LS(LA(LG(DE_x))))`).
- The drawing shows Shift's character as a small top legend where it is not just the capital (`, . -`, the digits): `s:` entries in `raw_binding_map`. A new such key gets one too.
- SYMBOL's Backspace position is forward delete (`DEL`). Base Esc is `&esc_lock`: tap = Esc, held 1 s = lock screen (Ctrl+Cmd+Q).
- LEDs (23 per half, one per key, driven as one underglow strip: ZMK v0.3 has no per-key or per-layer color of its own): the layer thumbs are the macros `&num_layer` / `&sym_layer`, which set the layer's color while held and restore the base color plus the solid effect on release. Colors and brightness are the `LED_*` defines at the top of the keymap; no hue or brightness keys, the macros would overwrite them. LAUNCH (both thumbs) has its own color: the second thumb pressed is `&launch_from_num` (NUMBER layer, SYMBOL thumb) or `&launch_from_sym` (SYMBOL layer, NUMBER thumb), which hold the same layer as the plain thumb but set `LED_LAUNCH`; releasing any thumb restores the base color, so after leaving LAUNCH with one thumb still down the color is base until it is released (accepted). A new layer that should have a color gets the same kind of macro. The LEDs go off after `CONFIG_ZMK_IDLE_TIMEOUT` (15 s, per half) and come back on the next key press; there is no dim stage by decision (it would need an own C module). ZMK v0.3 saves the idle auto-off as "off" (after 60 s), so a reboot (deep sleep after 1 h, flashing) starts dark; the layer macros therefore also send `RGB_ON`, which makes `RGB_TOG` only last until the next layer press. A half that is idle when `RGB_ON`/`RGB_TOG` arrives lights up but restores its pre-idle state on its next key press.

The drawing leaves out APPS (no keys of its own) so it fits an A4 page: `draw_args` in `.github/workflows/draw.yml`; a new layer goes into that `-s` list too.

## Check before committing

keymap-drawer parses the keymap as devicetree and catches syntax slips; render it and look at the result:

```sh
uvx --python 3.13 --from keymap-drawer keymap -c keymap_drawer.config.yaml parse -z config/corne_choc_pro.keymap > /tmp/kd.yaml
uvx --python 3.13 --from keymap-drawer keymap -c keymap_drawer.config.yaml draw -j config/corne_choc_pro.json /tmp/kd.yaml -s QWERTZ NUMBER SYMBOL LAUNCH > /tmp/kd.svg
```

Python 3.13 matters: under 3.11 uv resolves an old keymap-drawer that crashes on current tree-sitter. This does not compile: a bad behavior or a missing include only fails in the CI build. Workflow edits: `uvx --from actionlint-py actionlint .github/workflows/*.yml`.

## Git flow

1. The agent commits on `main`; Michael pushes (agents have no push access).
2. **Build ZMK firmware** (~4 min) builds both halves; on `main` it publishes a release `fw-<date>-<sha>` with the `.uf2` files. Older releases are the rollback.
3. **Draw keymap** commits `keymap-drawer/corne_choc_pro.svg` + `.yaml` back to `main` when the keymap changes, so local `main` is behind after every push: the agent runs `git pull --rebase` itself before its next commit (step one above).
4. Follow up with `gh run list -L 3` and `gh run view <id> --log-failed`.

Release files are `left.uf2`, `right.uf2`, `RESET-left.uf2`, `RESET-right.uf2` (`artifact-name` in `build.yaml`): short, because Finder truncates long names in the middle, and the long ones once got the settings-reset file flashed by mistake (2026-12-06: keyboard dead until both halves were reset). Download commands go to Michael's fixed folder `~/zmk-fw` (`gh release download <tag> -R edermi/zmk-config -p left.uf2 -p right.uf2 -D ~/zmk-fw --clobber`) and name the exact file (`-p right.uf2`), never a glob like `*right.uf2`. Flash: left half first, then right (double-tap reset, copy the `.uf2`). Keymap changes only need the right half (the central runs the keymap); `.conf` changes need both. Bootloader keys, each reachable with its own half alone and only by a 1 s hold (`&boot_hold` / `&boot_tilde`, hold-tap keeps the half the key sits on): left half = NUMBER (left thumb) + B, right half = SYMBOL (right thumb) + the Esc corner (tap there is `~`). By decision (2026-12-07): the NUMBER thumb sits next to GUI, so a slipped Cmd+C/V used to hit RESET/BOOT; NUMBER's C and V are Cmd+C/V themselves, and there is no `&sys_reset` key (the power switch does the same).

Split roles are swapped against Keebart's default by decision: the display is only fitted on the right, and only the central knows layer, host connection, profile and WPM. `build.yaml` sets `CONFIG_ZMK_SPLIT_ROLE_CENTRAL` per half via `cmake-args` (left `n`, right `y`), so `boards/` stays Keebart's. Consequences: the right half pairs with the Mac and talks USB, its battery drains faster; the left knobs are peripheral sensors (relayed in v0.3). Changing roles again needs `RESET-left.uf2` / `RESET-right.uf2` on both halves (release files), then the normal firmware, then removing and re-pairing the keyboard on the Mac.

ZMK Studio is off by decision (`CONFIG_ZMK_STUDIO=n` in the `.conf`, no Studio snippet in `build.yaml`, no `&studio_unlock` key): Michael describes changes, the agent edits the `.keymap`. With Studio on, runtime edits would be saved on the keyboard and override every flashed keymap. Keebart merges that re-add Studio to `build.yaml` or the keymap get it taken out again.
