# Imoen's Opening Glance

**v1.1.0-test.2 · Windows pre-release for community testing · Component 0**

In the opening of Shadows of Amn, Imoen comes through the door, turns toward the cage and pauses before she reaches the protagonist. This revision keeps the ten-update pause from v1.0.0. It changes how WeiDU installs the scene.

**Tested in game on standalone GOG BG2:EE 2.7.3.0 under Windows 11.** The author confirmed the normal opening and successful Escape skips during Irenicus's speech, as Imoen entered, and during her pause. EET v15.0 support is experimental. Only installer and resource checks have run on that build.

This package contains WeiDU source and documentation. It requires a separate WeiDU executable. No EEex or original game files are included.

## What changed from v1.0.0

The installer now compiles short action sequences with the game's own IDS tables. It checks that the matched sequence belongs to CSJon and keeps his cleanup in place. Imoen's actions are in a readable BAF. The two tested standalone scripts produced the same installed game resources as v1.0.0. Existing players can keep their working installation.

Feedback on the installer, compatibility with other opening mods and the timing of Imoen's glance is welcome. Please include the game version, mod order and the point at which you pressed Escape if reporting a skip issue.

## Install on a test copy

1. Use a separate copy containing `chitin.key`. Back up your game. If a previous version is installed on that copy, uninstall it there using its existing setup files and backup folder first. Keep those files until the uninstall finishes.
2. Extract this ZIP beside `chitin.key`. Leave the `classic-bg2-restorations` folder intact. Use a trusted [Windows WeiDU executable](https://github.com/WeiDUorg/weidu/releases) in the game directory named `setup-classic-bg2-restorations.exe`. Windows WeiDU 249.00 was used for the resource tests.
3. Run the setup in the copy. Select the game's language if prompted, then **I** to install the opening cage glance, component **0**. For EET testing use a copy with EET core already present. If another mod has replaced this scene, check the result of its installation first.
4. If the installer reports an unknown entrance, duplicate, wrong actor or existing helper, stop and keep the debug log. Do not delete a conflicting resource to force installation.
5. Start a fresh Shadows of Amn game. Check the glance, movement, cage opening, one conversation with Imoen and return of player control. See [TESTS.md](TESTS.md) for the test record and additional checks.

To uninstall, rerun the same setup and choose **U** for component 0. Keep the backup folder in place. If you already have a working v1.0.x game, there is no reason to upgrade it for this preview.

## Read the code

- [cbrimgln.baf](cbrimgln.baf) is the scene. Start here to see what Imoen does.
- [setup-classic-bg2-restorations.tp2](setup-classic-bg2-restorations.tp2) identifies the installed scene, patches one response and compiles the helper.
- [TESTS.md](TESTS.md) lists tested inputs, limits and the remaining playtests.

## Credits

Matt (Karmster78) identified the original cutscene detail, developed the concept and conducted the in-game playtests.

ChatGPT (OpenAI) assisted with WeiDU development and resource testing. For the v1.1.0-test.2 revision, Matt used **GPT-6.3 Astra with Pro reasoning**.

[Original pre-release](https://github.com/Karmster78/Imoen-Opening-Glance/releases/tag/v1.0.0) · [Gibberlings Three discussion](https://www.gibberlings3.net/forums/topic/41782-mod-imoens-opening-glance-v100-%E2%80%93-classic-bg2-cutscene-restoration/)
