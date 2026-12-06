# Changelog

## [1.1.0] - 2026-12-06

### Added

- Share to VidLedger: once installed on the phone, YouTube's Share menu lists VidLedger. The link lands in the Add videos box and waits for you to press Add.
- Works with the Hub: Ctrl+K opens a command box here and in every connected app; a YouTube link typed there opens Add videos with the link filled in. `?add=<link>` does the same.
- A one-line status for the Hub (`suite:v1:status:vidledger`), such as "12 cards due".
- Install shortcuts: Revise and Add videos. An open window is reused instead of opening a second one.

### Changed

- The token is now kept for this window only unless you tick "Remember on this device". All apps on sathyanarayanan-2001.github.io share the browser storage, so a remembered token is readable by them too. A token remembered before this change stays until you disconnect.

## 1.0.0 (26/11/2026)

First release.

- Agent: triage, transcript with English translation in resumable parts, learning pack, review card, topic study guide, combined flashcards file, vidledger/1 Markdown export.
- Daily video budget for Gemini's free tier, with stop and resume across runs; clear error kinds (key, model, quota, access, safety).
- Dashboard: Home, Add videos (links, playlists, Takeout CSV and JSON), Decide, Library, video page with player and timestamped pack, Topics and study guides, Revise (spaced repetition and quiz), Dashboard charts, Activity, Settings, Guide, demo.
- Records sync to the private repository with per-record merge across devices; offline-capable PWA; light and dark themes.
