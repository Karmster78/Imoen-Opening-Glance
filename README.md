# Imoen's Opening Glance

A small WeiDU mod for **Baldur's Gate II: Enhanced Edition**. In the opening of *Shadows of Amn*, Imoen turns toward the cage and pauses before she comes to the protagonist's rescue. This mod makes that brief glance visible again.

**[Download v1.1.0-test.2 for testing](https://github.com/Karmster78/Imoen-Opening-Glance/releases/download/v1.1.0-test.2/Imoen-Opening-Glance-v1.1.0-test.2.zip)** · [Release notes](RELEASE-NOTES.md) · [Test results](TESTING.md) · [Gibberlings Three discussion](https://www.gibberlings3.net/forums/topic/41782-mod-imoens-opening-glance-v100-%E2%80%93-classic-bg2-cutscene-restoration/)

Use the named ZIP above. The original `v1.1.0-test.2` tag points to the v1.0.0 commit, so GitHub's two automatic **Source code** downloads on that release contain the older installer. The [mod folder here](classic-bg2-restorations/) contains the four files from the published test ZIP.

## Install on Windows

1. Close the game. Use a backup or a separate test copy. If you have an older version installed, uninstall it with its existing setup and backup files before replacing the mod folder.
2. Extract the named ZIP into the game directory containing `chitin.key`. If you downloaded the repository instead, copy the entire `classic-bg2-restorations` folder into that directory.
3. Place a trusted [Windows WeiDU executable](https://github.com/WeiDUorg/weidu/releases) beside `chitin.key` and name it `setup-classic-bg2-restorations.exe`. This pre-release does not bundle WeiDU or require EEex.
4. Run the setup, choose your game language if prompted and install component **0**, *Imoen's opening cage glance*.
5. Start a fresh *Shadows of Amn* game and watch Imoen's entrance.

To uninstall, run the same setup and choose **U** for component 0. Keep the backup folder intact until WeiDU finishes. If the installer cannot recognize the scene, keep the debug log and check for other mods that change or skip the opening.

## Compatibility

| Installation | Evidence for v1.1.0-test.2 |
| --- | --- |
| GOG BG2:EE 2.7.3.0, Windows 11 | The author confirmed the normal opening and Escape skips at three points. |
| BG2:EE 2.6.6.0 | Installer checks passed with stock and modded resources. |
| EET v15.0 | Experimental. Resource checks passed. A campaign transition still needs a playtest. |
| Older EE builds and multiplayer | Further testing needed for this version. |
| Classic BG2 | Outside the scope of this component. |

## For reviewers

The original and Enhanced Edition scripts both contain a turn and a short wait. The [BAF scene](classic-bg2-restorations/cbrimgln.baf) lets Imoen perform the entrance directly and uses a ten-update pause. The [WeiDU installer](classic-bg2-restorations/setup-classic-bg2-restorations.tp2) checks for a single supported ending of CSJon's response in `NEWGAME.BCS`. It leaves his cleanup in place and compiles the helper locally. It does not modify `CUTSKIP2.BCS`.

The intended gameplay is unchanged from v1.0.0 on the two standalone scripts compared. If the existing mod works for you, there is no need to upgrade for this test.

[Report an issue](https://github.com/Karmster78/Imoen-Opening-Glance/issues) with the game and WeiDU versions, operating system, mod order, observed behavior and skip timing if relevant. Remove personal paths from log excerpts before posting.

## Credits

[Matt (Karmster78)](https://github.com/Karmster78) identified the original scene detail, compared the games, developed the concept and playtested the mod. ChatGPT (OpenAI) assisted with WeiDU development, documentation and resource testing. Matt used **GPT-6.3 Astra with Pro reasoning** for the v1.1.0-test.2 revision.

This is an unofficial fan modification. Baldur's Gate and its game assets belong to their respective owners.
