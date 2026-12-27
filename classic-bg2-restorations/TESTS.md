# Test record · v1.1.0-test.2

December 26, 2026 • Windows • WeiDU 249.00

## Author playtest

The author tested the normal Shadows of Amn opening on GOG BG2:EE 2.7.3.0, Windows 11, with only component 0 of this build installed. The opening played successfully. Escape skipped the cutscene at all three tested points.

- During Irenicus's opening monologue.
- As Imoen entered through the door.
- During the pause and glance.

Further checks of post-skip dialogue, player control and save/reload are welcome. In-game testing on EET, older EE versions and multiplayer remains open for this build.

## Installer tests

The following checks used isolated copies of game resources. They do not establish gameplay compatibility. No game files are included.

## Successful default installs and removals

| Input | Cases | Result |
| --- | ---: | --- |
| Stock standalone script from BG2:EE 2.7.3.0 | 2 | LF and CRLF input. Kept EndCutSceneMode. |
| Modded standalone BG2:EE 2.6.6.0 | 2 | LF and CRLF input. Kept the handoff without EndCutSceneMode. |
| EET v15.0 on BG2:EE 2.7.3.0 | 2 | LF and CRLF input. Used Imoen2 and kept the handoff without EndCutSceneMode. |
| Stock 2.6.6.0 script with the modded 2.6 IDS tables | 1 | Same scene output as stock 2.7.3.0. |
| Changed order of the Dialog and Dialogue aliases | 1 | Same compiled actions. |
| Installer sources saved with Windows line endings | 1 | Same compiled actions. |
| Unrelated resource name edited earlier in CSJon's scene | 1 | Preserved the unrelated bytes. |
| Stock 2.7.3.0 NEWGAME read directly from Scripts.bif | 1 | Both loose scripts disappeared on uninstall. |

For loose inputs, the checks compared the entire patched parent with the original plus the expected replacement, compared the helper against the appropriate reference, checked CUTSKIP2 and verified the original resources after uninstall. The parent keeps its line endings. The helper uses WeiDU's native output, so the comparison normalizes helper line endings. Both unmodified LF standalone cases matched the corresponding v1.0.0 outputs byte for byte. The EET comparison used the no-EndCutSceneMode helper with the expected actor name changed to Imoen2.

Additional controls reproduced the old draft's dialogue-alias mismatch, ran the published installer on both standalone variants and checked a five-update diagnostic edit. The diagnostic edit has no gameplay result.

One environment detail matters for a modded game. In a separate check, Windows WeiDU 249 removed a copied `override/ADD_SPELL.IDS` even when asked only to list components. It also did this with the original installer. That file was excluded from the comparison fixtures. Keep backups of modded games and test on copies.

## Twelve refusal and rollback checks

The test build declined or rolled back all twelve inputs without leaving the tested game resources changed.

- A different wait, a different cell, a different response owner and the wrong actor for EET.
- Two identical entrances, one of each known entrance, an existing helper and a pre-existing helper reference.
- Malformed helper source, unavailable NEWGAME, the classic script supplied as EE input and an action after DestroySelf.

## Reproduce the important checks

Use a separate copy for each version. Record the source script and skip script before installation using Near Infinity or another resource browser. On a stock game either can come from a BIFF archive. Compare the installed scripts, then uninstall before testing another version.

| Reference input with LF endings | First 12 hexadecimal digits of SHA-256, NEWGAME before | NEWGAME after | CBRIMGLN after |
| --- | --- | --- | --- |
| Stock EE | `885af5721c04` | `2b6632a60333` | `08df82e44ba1` |
| Modded EE | `530f8a49a218` | `2b6632a60333` | `95f4efe0405c` |
| EET | `8516e2875b60` | `2b6632a60333` | `481526d8bee4` |

These are reference fingerprints for the exact inputs tested. A different mod order can legitimately produce different hashes. The parent matches across these three because the differences between those inputs were inside the replaced entrance.

## Playtest checklist for other installations

1. Watch a fresh SoA opening without skipping. Look for one pause, a smooth approach, one cage opening and one conversation. Verify that controls return. Save, reload and leave the room.
2. In separate starts press Escape before the door, while Imoen pauses and just after she moves again. Confirm that the GUI returns and dialogue begins only once. Check the cage and player movement. Repeat with the component removed.
3. On EET, test a direct SoA start and a genuine SoD-to-SoA transition. Confirm that the intended Imoen is present and no duplicate appears.
4. Check multiplayer and older XP-era EE separately before claiming support. Test alongside any other mod that changes the opening.

### Is the longer pause necessary?

On a separate uninstalled test copy, change only `SmallWait(10)` in the helper BAF to `SmallWait(5)` before installing. Leave the TP2's match at five. Compare with the normal build and an unmodified game at the same game speed. This separates the effect of the longer wait from the effect of running the scene on Imoen. The helper also handles the skip cleanup, so this comparison alone cannot prove an engine bug.
