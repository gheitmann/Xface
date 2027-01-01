# Xface for MediaPortal 1.39

## Original project

- Original repository: https://www.team-mediaportal.com/extensions/skins/widescreen/xface-skin
- Original author(s): Harley
- Licence: No licence information was published in the original extension listing; all rights remain with the author.
- This repository is an unofficial MediaPortal 1.39 port maintained by the
  Mediaportal-Plugin-Team. All credit for the original work remains with its authors.

Unofficial port of the **Xface** skin (by Harley) to MediaPortal 1.39, x86 and
x64. Xface is a 1366x768 skin with its Basic Home design and plugin window
skins.

## Status

| Item | Value |
|---|---|
| Package | `Xface-1.0.3.2-MP139.mpe1`, 37,778,252 bytes, 1,772 files |
| SHA-256 | `c5072e063da1ae5dc51dfe9b4e8964c3b0d79016af8177ce679ee6d96c0ff10c` |
| Version | 1.0.3.2 |
| Source | Original Xface 1.9 NSIS installer (link_id=58) |
| Static audit | 212 ingested XML parse, 0 parse errors; one unresolved import `common.overlay.xml` (not shipped by Xface, no runtime skin error) |
| Client test | x64 and x86: `Main: Skin is Xface using theme Skin default`; Basic Home renders full Xface dashboard (top control bar, clock/date, TV category, 3D icons, detail submenu); P4 plugin sweep 56/56 windows open on both architectures, 0 skin errors |

## Plugin layout ownership (1.0.2.0)

The plugin layouts and media that plugin packages used to install under
`%Skin%\Xface` are now part of the skin package: 606 missing payload files were
taken from the plugin packages (no files invented), and `TVSeries.xml` received
the plugins' invisible compatibility stub controls. Only one plugin package still logs missing control ids against Xface's own
older layout (ShowTimes) and keeps its own layout until the Xface layout defines
those controls.

1.0.2.3 installs the MovingPictures compatibility stub controls that the
plugin layout defines into `movingpictures.xml` (ids 5 settingsButton, 7
textToggleButton, 11 movieBackdropControl2, 12 loadingImage, 13 workingAnimation,
14 sortMenuButton, 15 toggleParentalControlsButton, 16 parentalControlsIndicator,
17 filteringIndicator, 18 movieStartIndicator, 19 searchButton, 20
scanNewMoviesButton, 51 categoriesFacade); MovingPictures no longer logs missing
control ids for Xface. P4 sweep after standalone install into both portable
clients: MovingPictures window 96742 opens on x64 and x86, 0 missing controls,
0 skin errors.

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
`Xface-1.0.2.3-MP139.mpe1`, then select **Xface** in the skin settings.

Origin and licence: see `NOTICE.md`.

## ShowTimes layout (1.0.2.4)

The skin now owns the ShowTimes layout: `tree/skin/Xface/ShowTimesGUI.xml` carries the per-skin layout ShowTimes 1.5.19 shipped, moved into the skin package. The older skin layout lacked the controls the plugin binds (listcontrol 50, headerLabel 51, detailsText 52, statusLabel 53, posterImage 55, fanartImage 56). ShowTimes 1.5.20 no longer ships skin files.

Package 1.0.2.4 rebuilt with the new layout (same payload file set). P4 sweep after standalone install into both portable clients: ShowTimes window 7111992 opens on x64 and x86, 0 missing controls, 0 log errors, 0 skin errors (logs/sweep-showtimes-fix-x64.log, logs/sweep-showtimes-fix-x86.log).

## MyFilms layout (1.0.2.5)

The skin carries the controls the MyFilms plugin binds (MyFilmsGUI.MyFilms [SkinControl] ids): `tree/skin/Xface/MyFilms.xml` now has compat stub 2080 typed animation (GUIAnimation) instead of image, which MediaPortal logged as a type conversion error on window load. The stubs are 1x1 at -10,-10, visible no; no design changes. MyFilms 6.1.5.1 no longer ships skin files.

Package 1.0.2.5 rebuilt with the replaced layout member(s) (tree/skin/Xface/MyFilms.xml); bytes otherwise identical to the previous package. P4 sweep after standalone install into both portable clients: MyFilms window 7986 opens on x64 and x86, 0 missing controls, 0 skin errors; no MyFilms layout or control type errors in MediaPortal.log (logs/sweep-myfilms-final-x64.log, logs/sweep-myfilms-final-x86.log).

## WorldPlaces layout (1.0.2.6)

WorldPlaces 2.1.22 no longer installs skin files; the skin owns its WorldPlaces layouts. `tree/skin/Xface/WorldPlaces.xml` now carry WorldPlaces 2.1.22 layouts from the plugin repository Skins/Xface: status label id 8, list facade view, map image id 51 (#WorldPlaces.LocationItemMapImage), zoom button id 5 (#WorldPlaces.TranslationZoomMap), overlay #WorldPlaces.OverlayImage/#WorldPlaces.OverlayFooter.

Package 1.0.2.6 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep in both portable clients: WorldPlaces window 7981 opens on all 21 selectable skins x64 and x86, 0 missing controls, 0 skin errors (logs/sweep-wp-fix-x64.log, logs/sweep-wp-fix-x86.log).

## MyFilms detail layout compatibility (1.0.2.7)

MyFilms 6.1.5.1 no longer installs skin files; the skin owns its MyFilms layouts. `MyFilmsDetail.xml`, `MyFilmsDialogRating.xml` now carry the invisible MyFilms compatibility stubs the plugin binds ([SkinControl] fields of MyFilmsDetail / MyFilmsDialogSetRating: facadePersons 50, facadeMovieThumbs 51, ImgMovieThumbsDir 1002, dummyFacadeMovieThumbsAvailable 45, BtnMaj/BtnFirst/BtnLast 107/106/105, BtnTraktMenu 110, ImgDetFilm/ImgDetFilm2 2024/2023, ImgID2001/2002/2003/2012, ImgDD 2072, m_SearchAnimation 2080, ImgFanart/ImgFanartDir 1000/1001; rating dialog LblRating 5) and the rating heading (id 2) is a fadelabel like the plugin's own layout. Stubs are 1x1 at -10,-10 with `visible no`; no design changes. 

Package 1.0.2.7 rebuilt with the replaced layout member(s); bytes otherwise identical to the previous package. P4 sweep in both portable clients: MyFilmsDetail window 7987 and MyFilmsDialogRating window 7988 open on all 21 selectable skins x64 and x86, 0 missing controls, 0 type errors, 0 skin errors (logs/sweep-myfilms-detail-x64.log, logs/sweep-myfilms-detail-x86.log).

## MediaPortal 1.39 plugin layout fixes (1.0.2.8)

Round-2 plugin layout fixes for MediaPortal 1.39: `hiddenmenu_tab_up.png`, `WebBrowser.xml`, `movingpictures.xml`. Control types in the plugin-owned [SkinControl] layouts match the classes the plugins cast to, missing textures are shipped by the skin, SleepControl (window 3360) and HTPCInfoSummary carry the controls the plugins bind.

Package 1.0.2.8 rebuilt with the replaced/added payload members; bytes otherwise identical to the previous package. Retested in both portable clients after the round-2 fixes; see mp-tools/final-verification for the per-case evidence.

## MailTip footer buttons (1.0.3.0)

`MailTip.xml`: the five footer buttons (control ids 2, 3, 4, 5, 9) are wider so "Loeschen/Papierkorb", "Alle loeschen", "Anhaenge speichern" and "Synchronisieren" are no longer clipped.

Package 1.0.3.0 rebuilt with the replaced layout member; bytes otherwise identical to the previous package.

## MediaPortal 1.39 REVIEW baseline fixes (1.0.3.1)

MediaPortal 1.39 skin layout fix.

* Add `SkinInfo.xml` (window 7982, MediaPortal.Plugins.mySkinInfo.GUISkinInfo) with the contract controls 0, 1, 2 and 3 (skin info page with Back control). The skin previously had no layout for window 7982, so the plugin window fell back to the missing-skin-file screen.
* Package 1.0.3.1 rebuilt with the added payload member; all other bytes unchanged.
* Retested in both portable MediaPortal 1.39 clients (x64/x86); the SkinInfo window opens with the skin info page and Escape returns to Basic Home.

## MediaPortal 1.39 REVIEW baseline fixes (1.0.3.2)

MediaPortal 1.39 skin fixes.

* Add complete WorldWeather.xml layout (window 7977) with the view panels bound to #WorldWeather.View / #WorldWeather.ConditionView.
* Add stdKeyboard.xml (window 1002) with the standard keyboard control; the skin had no virtual keyboard layout, so the Wikipedia OSD keyboard threw a NullReferenceException.
* myalarm.xml / myalarmdetails.xml: use window ids 50900 / 50901 instead of the obsolete 5000 / 5001.
* Package 1.0.3.2 rebuilt with the replaced/added payload members; all other bytes unchanged.
* Retested in both portable MediaPortal 1.39 clients (x64/x86).
