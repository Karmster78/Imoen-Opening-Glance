# Changelog

## v1.1.0-test.2

- Replaced duplicated compiled action records with readable source and a separate Imoen cutscene.
- Added checks for CSJon's response, the expected dialogue handoff and helper collisions.
- Added experimental recognition of the EET v15.0 entrance.
- Confirmed the normal opening and Escape skipping at three points on BG2:EE 2.7.3.0 under Windows 11.
- Synchronized the repository with the published test ZIP. The original tag still refers to v1.0.0. See the [source correction](RELEASE-NOTES.md#source-correction).

## v1.0.1

- Bundled a 32-bit WeiDU 249 installer for Windows.
- Confirmed the glance on BG2:EE 2.5.16.6 under Windows XP with that build.
- Kept the v1.0.0 gameplay behavior.

## v1.0.0
- First public-facing release as **Imoen's Opening Glance**.
- Restores the visible pause near the cage in the Shadows of Amn opening.
- Gameplay behavior and the internal WeiDU component identity are identical
  to the previously tested Classic BG2 Restorations v1.0.0.
- Glance confirmed on clean and extensively modded standalone BG2:EE
  2.6.6.0 on Windows 11.
- Windows XP / older EE and EET support are not yet confirmed.
- Updated installation instructions, compatibility notes and testing guidance.

## Development history
- v0.1.x: experimented with the earlier script's existing timing.
- v0.2.0-test: delegated the entrance sequence to an Imoen-driven
  cutscene; the pause was then visible.
