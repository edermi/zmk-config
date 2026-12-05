# zmk-config

Michael's ZMK config for the Keebart **Corne Choc Pro BT, 6-column** (board `corne_choc_pro`, left half = central with ZMK Studio, Sharp memory display shield `sharp_mip`). Fork of `Keebart/zmk-config`; the other keyboards in it are Keebart's and stay untouched so upstream merges stay clean.

## What to edit

- Keymap: `config/corne_choc_pro.keymap`. The only one that is built (`build.yaml`).
- Settings (sleep, RGB, name …): `config/corne_choc_pro.conf`.
- Never `boards/`: Keebart's hardware definitions. The `.keymap` copies there are board defaults that `config/` overrides.
- ZMK is pinned to `v0.3` (`config/west.yml`). Check behaviors and syntax against zmk.dev for that version, not against newer ZMK or QMK.
- Key positions (combos, `hold-trigger-key-positions`): index into a layer's `bindings`, 46 keys. Row 0 is 0–13 (6, 7 are the inner keys MUTE/PP), row 1 is 14–27 (20, 21 inner), row 2 is 28–39, thumbs 40–45. `keymap-drawer/corne_choc_pro.yaml` shows them in order.
- Keep the ASCII comment above each layer's `bindings` in step with the bindings.

## Check before committing

keymap-drawer parses the keymap as devicetree and catches syntax slips; render and look at the result:

```sh
uvx --python 3.13 --from keymap-drawer keymap -c keymap_drawer.config.yaml parse -z config/corne_choc_pro.keymap > /tmp/kd.yaml
uvx --python 3.13 --from keymap-drawer keymap -c keymap_drawer.config.yaml draw -j config/corne_choc_pro.json /tmp/kd.yaml > /tmp/kd.svg
```

(Python 3.13 matters: under 3.11 uv resolves an old keymap-drawer that crashes on current tree-sitter.) It does not compile: a bad behavior or a missing include only fails in the CI build.

## Git flow

1. Claude commits on `main`; Michael pushes (Claude has no push access).
2. **Build ZMK firmware** (~4 min) builds both halves; on `main` it publishes a release `fw-<date>-<sha>` with the `.uf2` files. Older releases are the rollback.
3. **Draw keymap** commits `keymap-drawer/corne_choc_pro.svg` + `.yaml` back to `main` when the keymap changes, so `git pull --rebase` before the next commit.
4. Follow up with `gh run list -L 3` and `gh run view <id> --log-failed`.

Flash: right half first, then left (double-tap reset, copy the `.uf2`). Bootloader key: NUMBER layer (hold left `&mo 1` thumb), bottom row `BOOT`.

ZMK Studio edits are stored on the keyboard and override the flashed keymap. After flashing a changed keymap, use **Restore Stock Settings** in Studio, else the old layout stays. Something tried in Studio goes into the `.keymap` here, it is never exported.

Upstream: `git pull https://github.com/Keebart/zmk-config main` (conflicts only if Keebart changed `build.yaml` or the files above).
