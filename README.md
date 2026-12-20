# Xface for MediaPortal 1.39

Unofficial port of the **Xface** skin (by Harley) to MediaPortal 1.39, x86 and
x64. Xface is a 1366x768 skin with its Basic Home design and plugin window
skins.

## Status

| Item | Value |
|---|---|
| Package | `Xface-1.0.1.999-MP139.mpe1`, 22,213,545 bytes, 1,163 files |
| SHA-256 | `b4a3d18a8a395c1375a1e218aa445f234deef4315f01e0cec5be372c5b2acb6c` |
| Version | 1.0.1.999 |
| Source | Original Xface 1.9 NSIS installer (link_id=58) |
| Static audit | 227 XML, 0 parse errors, 0 blocking issues, 0 unknown fonts |
| Client test | x64 and x86: `Main: Skin is Xface using theme Skin default`; Basic Home renders full Xface dashboard (top control bar, clock/date, TV category, 3D icons, detail submenu) |

## Port changes

- Skin `references.xml` version raised from 1.0.1.0 to 1.4.0.0 so MediaPortal
  1.39 accepts Xface instead of falling back to Titan.
- Added minimal include stubs for legacy plugin XMLs (`MesFilms_Visible.xml`,
  `MesFilms.common.window.xml`, `common.window4.xml`, `common.window5.xml`).
- Mapped unknown font `mediastream11` to `font11`.
- Replaced legacy `<type>togglebutton</type>` controls with `<type>button</type>`
  (unknown control type in 1.39); copied `osd_dialog.png` from the 1.39
  reference skins to remove x86 missing-texture errors.
- Copied available missing textures from the 1.39 reference skins and mirrored
  skin-root textures into `Media\`; remaining unresolved names are
  plugin-provided or legacy plugin window assets.

## Install

MediaPortal Configuration -> Extensions -> **File -> Install package** ->
`Xface-1.0.1.999-MP139.mpe1`, then select **Xface** in the skin settings.

Origin and licence: see `NOTICE.md`.
