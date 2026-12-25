This page lists some features MuseScore 3 Evolution has, which MuseScore Studio 4 does not (yet) have (and 3.6.2 doesn't either).

## Option to disable new score wizard
  To be found in the Advanced preferences under 'ui/application/useNewWizard'.
  Contributed by [@coding-moding](/coding-moding).<br>
  (see also issue [#690](../issues/690) and pull request [#700](../pull/700))

## Option to disable mouse-based note entry
  To be found in the Advanced preferences under 'ui/score/noteEntry/disableMouseEntry' .
  Also a keyboard shortcut to toggle this is possible to be set up.

## Reading/importing MuseScore (Studio) 4.x scores
  __NEW:__ As of today (30 May 2024) the Mu4 import includes all style settings (which have a counterpart in Mu3), special kudos to [@worldwideweary](/worldwideweary)!<br>
  Note: This is work in progress, for every new Mu4 version...

  Known restrictions:
  - Anything new or fundamentally changed in Mu4 (and not yet backported to Mu3) basically just gets ignored and so gets lost, but also may cause other issues ([report](../issues/new) them!). Examples are:
      * Quite many (new) style settings, they are simply getting ignored, if there isn't a Mu3 counterpart.
      * 2- and 4-measure repeats (new in 4.0+) (see also issue [#438](../issues/438) and pull request [#519](../pull/519))
      * `NOBREAK`, "Don't break" AKA "Keep measures on the same system", this is a prerequisite for 2- and 4-measure repeats, but a useful feature of its own too (new in 4.0+, but some work had been done pre-3.0 alrady, just never got finished and had bugs, so it got disabled for 3.0 and only re-enabled for 4.0 as part of GSoC 2020) (it does get 'imported' in the sense that the symbol shows above staff, at the barline of the measures that should get kept on one system, but it doesn't have any effect) (see also issue [#438](../issues/438) and pull requests [#519](../pull/519) and [#1112](../pull/1112))
      * System locks (new in 4.5+) (see also issue [#903](../issues/903))
      * ~Chord symbols (changed in 4.6+) (see also issue [#1078](../issues/1078) and pull request [#1079](../pull/1079))~ (fixed)
      * Nashville numbers (changed in 4.6+) (see also issue [#1087](../issues/1087))
      * ~Two-chord tremolos (changed in 4.4+) (see also issue [#1104](../issues/1104) and pull request [#1105](../pull/1105))~ (fixed)
  - Linked parts are ignored, you'd need to generate and format them again.
  - You'll see an "error" message like this:<br>
    ![Screenshot 2024-04-30 165213](../assets/1786669/0fb034a7-8882-4ca3-a793-fe928f6ad1dd)<br>
    This isn't really an error, so just hit "Ignore" (see also issue [#173](../issues/173)).
<!--  - Saving a score online should work (it does for me), but apparently it doesn't for everyone, see issue [#261](../issues/261), as a workaround use MuseScore 3.6.2 to do the upload.-->

## Using external SMuFL fonts

Note: Mu4 is able to do this too now, as of version 4.6, albeit in a slighly different way as far as configuration goes.

### How to use custom Scorefonts<a href="#note1" id="note1ref"><sup>*)</sup></a>
   Install the fonts the usual way (as per your OS) and their metadata as per https://w3c.github.io/smufl/latest/specification/font-metadata-locations.html, system-wide or for the user only. Actually, for now, copy the fonts into the same directory as the metadata files.<br>
   Or, the somewhat harder way, only 'private' to MuseScore:
  - Create new directory 'ScoreFonts', on the same level as Scores, Plugins, SoundFont, etc.
  - Check Edit > Preferences > Folders if path to ScoreFonts is correct (a space in the name causes problems in Linux)
  - Get a SMuFL compatible font (e.g. Leipzig, Sebastian, Legato, etc.)
  - Create a directory for each font with its name, e.g.:<br>
    ├── Legato<br>
    │   ├── Legato.otf<br>
    │   └── metadata.json<br>
    ├── Sebastian<br>
    │   ├── Sebastian Text.otf<br>
    │   ├── Sebastian.otf<br>
    │   └── metadata.json<br>
  - You need the font(s) (.otf or .ttf) and its .json file, the latter needs to be named metadata.json, `fontname`_metadata.json or `Font Name`.json.
  - Restart MuseScore. 
  - You should be able to select the newly installed font(s) via Format > Style > Score > Musical Symbols Font (and ... Musical Text Font).
  - If there is no text font available, you can (and should!) always choose the text font from another package.
  - Spaces in the font name (e.g; Golden Age) don't seem to work well under Linux (but do work on Windows), so remove them (or create a symbolic link), as this does .
    e.g.:<br>
    ├── GoldenAge<br>
    │   ├── GoldenAge.otf<br>
    │   └── metadata.json<br>

### Standard Music Font Layout (SMuFL) compatible Fonts.

* SIL Font Licence
  * Bettenhoven (John Green's SMuFL compliant re-mapping of Abraham Lee's LilyPond font "Beethoven"):<br>
    https://github.com/JohnG0070/Bettenhoven<br>
    See also https://musescore.org/en/node/393410.
  * Bravura (to override the builtin one):<br>
    https://github.com/steinbergmedia/bravura
  * Chardonnay (Diego Denolf's SMuFL remapping of Abraham Lee's Paganini / Kristof Bastiaensen's Parnassus):<br>
    https://github.com/diedeno/OS-SMuFL-Fonts/tree/main/Chardonnay
  * Ekmelos:<br>
    http://www.ekmelic-music.org/en/extra/ekmelos.html<br>
    But see also issue [#928](../issues/928) and pull request [#929](../pull/929).
  * Emmentaler (a.k.a. MScore), in a Pre-MuseScore 3.5 version (like for historical reasons):<br>
    https://github.com/musescore/MuseScore/tree/3.4.2/fonts/mscore<br>
    (Workaround for issue [#405](../issues/405))
  * Eugene by Mikko Patama:<br>
    https://github.com/mikkopatama/eugenefont<br>
    See also https://musescore.org/en/node/391622.
  * Finale SMuFL Fonts:<br>
    https://makemusic.zendesk.com/hc/en-us/articles/1500013053461-MakeMusic-Fonts-and-Licensing-Information
    - Finale Ash
    - Finale Ash Text
    - Finale Broadway (meanwhile built in)
    - Finale Broadway Legacy Text
    - Finale Broadway Text (meanwhile built in)
    - Finale Engraver
    - Finale Jazz
    - Finale Jazz Text
    - Finale Jazz Text Lowercase
    - Finale Legacy
    - Finale Lyrics (a plain text font, so doesn't really belong here)
    - Finale Maestro (meanwhile built in)
    - Finale Maestro Text (meanwhile built in)
  * GoldenAge:<br>
    https://github.com/benwiggy/GoldenAge<br>
    Make sure to use 1.65 or later, which fixes an issue with dynamics (in MuseScore, which does use single glyphs rather then the combined ones).
  * Legato (eNote):<br>
    https://github.com/eNote-GmbH/Legato
  * Leipzig (verovio):<br>
    https://github.com/rism-digital/verovio/tree/develop/fonts<br>
    It seems some older versions of it suffer from issue [#928](../issues/928), so make sure to use the latest version.
  * Petaluma (to override the builtin one):<br>
    https://github.com/steinbergmedia/petaluma
  * Punzón by Mikko Patama:<br>
    https://github.com/mikkopatama/punzonfont<br>
    See also https://musescore.org/en/node/394932.
  * Sebastian by Florian Kretlow:<br>
    https://github.com/fkretlow/sebastian/releases<br>
    Make sure to use 1.35 or later, which fixes an issue with dynamics (in MuseScore, which does use single glyphs rather than the combined ones).
  * Skye by John Green:<br>
    https://github.com/JohnG0070/Skye<br>
    See also https://musescore.org/en/node/392450.
  * Valerio by Ben Byram-Wigfield (aka benwiggy):<br>
    See Dorico forum, https://forums.steinberg.net/t/valerio-a-16th-century-music-font/941064.<br>
    Make sure to use version 1.001 or later.
    - See https://forums.steinberg.net/t/valerio-a-16th-century-music-font/941064/14 for Valerio 1.001.
    - See https://forums.steinberg.net/t/valerio-a-16th-century-music-font/941064/26 for Valerio 1.1.
    - See https://forums.steinberg.net/t/valerio-a-16th-century-music-font/941064/34 for Valerio 1.2.

* Free (unknown licence)
  * Cap1800, remapped by Nor Eddine Bahha (Norfonts):<br>
    Download cap1800.zip from ~https://forums.steinberg.net/t/1800-style-font/763178/8~ (got removed there meanwhile).

* Commercial Fonts
  * Chaconne Ex (the font from the Japanese version of Finale):<br>
    https://stonemusic.stores.jp/items/67176151ce1b810155a57f25
  * Music Type Foundry:<br>
    https://www.notationcentral.com/product-tag/mtf/
    - MTF-Arnold-SMuFL
    - MTF-Beethoven-SMuFL
    - MTF-Cadence-SMuFL
    - MTF-GutenBerg-1939-SMuFL
    - MTF-Haydn-SMuFL
    - MTF-Improvisio-SMuFL
    - MTF-Ross-SMuFL
    - MTF-Scorlatti-SMuFL
  * Also sold LS Iris by Luis Salgueiro. But the business closed down. It seems the fonts cannot be obtained anymore.
  * Norfonts:<br>
    https://norfonts.ma/en/product-tag/dorico/
  * November 2:<br>
    https://www.klemm-music.de/notation/november2/en/index.php

* Copyrighted
  * AloisenU and AloisenGrooveU:<br>
    Fonts used in Overture. No official support for other apps. You’ll have to download the app to get the font, and no .json file is provided.
    A .json file can be downloaded here: https://notat.io/viewtopic.php?t=259&start=10 => but it may not work. Instead you can try the attached ones:
      - [aloisenu_json.zip](../files/10918441/aloisenu_json.zip)
      - [AloisenGrooveU_json.zip](../files/10932162/AloisenGrooveU_json.zip)<br>
   Note: AloisenGrooveU needs the .json file(s) from https://github.com/diedeno/SMuFL-extra to work in Mu4.6+, these may work for 3.7 too.

For a preview of the fonts, see https://elbsound.studio/music-font-comparison.php.<br>
Most of the non-commercial fonts have been tested and verified to work.

## Tab Layout improvements 
  - Allow fingering string text to affect which tablature string is attempted to apply on a linked staff/tab staff
  - Make use of Capo Text in tab/linked tab scores.
    Still pending though, see pull request [#430](../pull/403) and its build artifacts.

## Albums
  Still pending though, see pull request [#79](../pull/79) and its build artifacts.

## Ability to import TablEdit files

***
<a id="note1" href="#note1ref"><sup>*)</sup></a> Instructions taken from [here](../pull/82#issuecomment-1457911746)
