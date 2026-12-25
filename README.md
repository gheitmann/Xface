# Xface for MediaPortal 1.39

Unofficial port of the **Xface** skin (by Harley) to MediaPortal 1.39, x86 and
x64. Xface is a 1366x768 skin with its Basic Home design and plugin window
skins.

## Status

| Item | Value |
|---|---|
| Package | `Xface-1.0.2.2-MP139.mpe1`, 37,771,015 bytes, 1,769 files |
| SHA-256 | `0e06cd036298d9ea4c11daf445ce0c0f9cc365c24b5b638007f92bd533b5a1f7` |
| Version | 1.0.2.2 |
| Source | Original Xface 1.9 NSIS installer (link_id=58) |
| Static audit | 212 ingested XML parse, 0 parse errors; one unresolved import `common.overlay.xml` (not shipped by Xface, no runtime skin error) |
| Client test | x64 and x86: `Main: Skin is Xface using theme Skin default`; Basic Home renders full Xface dashboard (top control bar, clock/date, TV category, 3D icons, detail submenu); P4 plugin sweep 56/56 windows open on both architectures, 0 skin errors |

## Plugin layout ownership (1.0.2.0)

The plugin layouts and media that plugin packages used to install under
`%Skin%\Xface` are now part of the skin package: 606 missing payload files were
taken from the plugin packages (no files invented), and `TVSeries.xml` received
the plugins' invisible compatibility stub controls. Four plugin packages still
log missing control ids against Xface's own older layouts (MovingPictures,
MP-TVSeries, MyPrograms, ShowTimes) and keep their own layouts until the Xface
layouts define those controls.

1.0.2.2: `myprograms.xml` adapted to the 1.39 MyPrograms layout contract: View-As is a menubutton (control 2), Switch View moves to the views menubutton (control 5), Refresh becomes control 4, and the window carries the invisible sort button stub (control 3). MyPrograms no longer logs missing control ids or button type conversion errors for Xface. P4 sweep after standalone install into both portable clients: MyPrograms window 3 opens on x64 and x86, 0 missing controls, 0 log errors, 0 skin errors.

1.0.2.1 installs the adopted compatibility stub layout for `TVSeries.xml`
(1.0.2.0 still carried the pre-stub member); MP-TVSeries no longer logs missing
control ids. P4 x64: 53/56 plugin windows open (same three pre-existing sweep
failures MultiShortcut, MyMenu, Xtreme), 0 skin errors. Open conflicts now 3:
MovingPictures, MyPrograms, ShowTimes.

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
`Xface-1.0.2.2-MP139.mpe1`, then select **Xface** in the skin settings.

Origin and licence: see `NOTICE.md`.
