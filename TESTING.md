# Testing Imoen's Opening Glance

## v1.1.0-test.2

On standalone GOG BG2:EE 2.7.3.0 under Windows 11, the author confirmed that the opening played normally and that Escape skipped the cutscene during Irenicus's speech, as Imoen came through the door and during her pause.

Installer checks with Windows WeiDU 249 covered installation, removal, reinstallation, script comparisons and failures on unexpected inputs. The [full test record](classic-bg2-restorations/TESTS.md) includes the standalone and EET cases, reference hashes and rollback checks.

## Additional reports welcome

- After each skip, check that the cell opens, dialogue starts only once, the interface returns and the player can move.
- Save, reload and leave the room. Repeat after uninstalling on a test copy.
- For EET, test both a direct Shadows of Amn start and a Siege of Dragonspear campaign transition.
- For older EE versions, multiplayer or another opening-scene mod, include your versions and install order.

Report the exact point where the result differed and share relevant log excerpts with personal paths removed. Earlier builds have their own [release history](CHANGELOG.md).
