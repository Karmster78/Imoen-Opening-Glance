# Imoen's Opening Glance

**Version 1.0.0 · Baldur's Gate II: Enhanced Edition · WeiDU**

## About

In the original Shadows of Amn opening, Imoen briefly stops and looks
toward the cage on the way to rescue the protagonist. This small moment
helps establish both Imoen's character and the unsettling atmosphere
of Irenicus's dungeon. In the Enhanced Edition, the glance can pass
without a visible pause.

Imoen's Opening Glance restores that brief beat. The goal is to preserve
the original presentation, not to add new dialogue, cinematics or
character modifications.

## Compatibility

| Game | Status |
| --- | --- |
| Standalone BG2:EE 2.6.6.0 on Windows 11, unmodified | Glance confirmed in-game |
| Standalone BG2:EE 2.6.6.0 on Windows 11, extensively modded | Glance confirmed in-game |
| BG2:EE 2.5.16.6 / Windows XP | Not yet tested |
| Enhanced Edition Trilogy (EET) | Not supported by v1.0.0 |
| Original BG2 / other games | Not intended for use |

The full cutscene-skip and uninstall regression checks have not yet
been independently confirmed. No claim is made for other game versions,
operating systems or combinations of mods.

There is no EEex dependency. The installer is designed to reject
unrecognized entrance-script variants and an existing helper resource
rather than unconditionally overwrite them.

Install after mods that change the Shadows of Amn opening sequence.
Other opening-cutscene changes or dungeon-skipping mods may conflict.
If the expected entrance sequence is not present, the component
will refuse installation. Do not bypass the guard.

## Installation (Windows)

1. Close the game and back up your installation.
2. If a prior Classic BG2 Restorations test version is installed, uninstall
   it using its existing WeiDU installer **before replacing the mod files**.
3. Extract this archive into the BG2:EE game directory containing
   `chitin.key`. Keep the `classic-bg2-restorations` folder intact.
4. This source-only release does not redistribute WeiDU. Download a
   trusted Windows WeiDU executable from the
   [official WeiDU releases](https://github.com/WeiDUorg/weidu/releases).
   Alternatively, copy a working WeiDU setup executable from an existing
   mod in the same installation. Name the copy
   `setup-classic-bg2-restorations.exe`, beside `chitin.key`.
5. Run `setup-classic-bg2-restorations.exe` and install component 0:
   **Classic BG2 Restorations: Imoen's opening cage glance**.
6. Start a fresh Shadows of Amn game, and watch the opening cutscene
   without skipping it.

The installer's internal component name and folder are deliberately
unchanged from the tested version. The public project name is
Imoen's Opening Glance.

The relevant file layout should be:

    Baldur's Gate II Enhanced Edition/
      chitin.key
      setup-classic-bg2-restorations.exe   (supplied by the player)
      classic-bg2-restorations/
        setup-classic-bg2-restorations.tp2

## Uninstallation

Run the same setup executable and uninstall component 0 through WeiDU.
Keep the component's backup folder until uninstallation is complete.
Do not manually remove script resources or overwrite the game directory.
A new game is recommended for testing the restored or unmodified opening.

## Technical notes

The patch modifies the installed `NEWGAME.BCS` and generates
`CBRIMGLN.BCS` locally. It delegates a guarded part of the introduction to
a cutscene run directly by Imoen and uses a ten-update wait. It preserves
the surrounding parent script and the recognized dialogue handoff
variant. It does not patch `CUTSKIP2.BCS`.

The exact underlying engine-level cause of the lost pause is not
established. The restored behavior, rather than that hypothesis,
is the focus of this project.

The source-only archive contains no complete game resources, game
executables, videos, portraits, music or save files. It uses the player's
installed resources and does not include WeiDU's executable.

## Reporting problems

Open an issue in the [GitHub repository](https://github.com/Karmster78/Imoen-Opening-Glance/issues). Include:
- BG2:EE and WeiDU version, operating system, and whether EET is installed;
- the observed behavior and whether the opening was skipped;
- a relevant excerpt from `WeiDU.log` and the setup debug file.

Please remove personal paths or other identifying information from logs
before posting. If installation fails, retain the backup and do not
manually force the patch.

## Credits

Concept, research, original-game comparison and gameplay testing: Matt (Karmster78).

Script development, technical implementation and documentation: ChatGPT (OpenAI).

Developed collaboratively by Matt and ChatGPT.

Project maintainer: [Karmster78](https://github.com/Karmster78).

Imoen's Opening Glance is an unofficial fan-made modification, not a
product of or endorsed by the original developers or rights holders.
Baldur's Gate and its game assets belong to their respective owners.
