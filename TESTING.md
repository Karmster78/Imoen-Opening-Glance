# Testing and compatibility

## Confirmed so far

- [x] Visible pause in a Windows 11 BG2:EE 2.6.6.0 installation with many mods.
- [x] Visible pause in a clean Windows 11 BG2:EE 2.6.6.0 installation.
- [x] Offline patch transformation checks against supplied clean and
  modded EE script variants (LF and CRLF).
- [x] Offline guards reject absent, duplicate and already-patched
  entrance patterns.
- [x] Public package uses the exact tested v1.0.0 TP2, byte for byte.

## Regression checks to confirm before advertising a stable release

Use a backed-up, fresh standalone BG2:EE installation.

- [ ] Normal dialogue starts, Imoen joins as intended, and player control
  resumes after the introduction.
- [ ] Escape/cutscene skipping functions where the game permits skipping,
  including immediately before/during/after the changed sequence.
- [ ] Save, reload and continue playing the beginning of the dungeon.
- [ ] WeiDU uninstallation restores the previous script and removes the
  generated helper; a fresh game exhibits the unmodified behavior again.

## Future compatibility checks

- [ ] Windows XP with standalone BG2:EE 2.5.16.6 and a compatible 32-bit WeiDU.
- [ ] EET opening script comparison and integration.
- [ ] EET standalone SoA start, if available, and normal SoD-to-SoA
  campaign transition.
- [ ] Compatibility with other mods that alter the opening cutscene.

The supported game restriction and script guards should remain enabled until
an EET-aware implementation can be verified.
