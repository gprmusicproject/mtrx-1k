# MTRX-1K release notes

## 1.0.1 — December 2026

A bug-fix release for the Audio Unit on macOS. If you play MTRX-1K in Logic Pro, GarageBand or MainStage, please update.

### Fixed

- **No sound from the Audio Unit in Logic Pro and GarageBand with some audio interfaces.** With an RME Babyface Pro FS or a UAD Apollo, for example, the Audio Unit loaded but played nothing. It worked only with the Mac's built-in audio. Logic and GarageBand run Audio Units in a separate process, and with these interfaces they left the unused audio input of MTRX-1K unconnected. That stopped the Audio Unit from rendering. MTRX-1K now has no audio input, just like the Matrix-1000, so the problem cannot arise.
- **Notes late, stuck or not heard at all in Logic Pro and GarageBand.** These hosts send an Audio Unit instrument hundreds of system messages a second: master volume and MIDI Tuning Standard data. MTRX-1K passed them on to the emulated Matrix-1000, which reads MIDI at the speed of the real hardware. They queued up ahead of the notes. Notes then sounded seconds late or not at all, and note-offs arrived so late that notes stayed held. These messages are now left out, since the Matrix-1000 has no use for them.
- **Only Oberheim SysEx reaches the emulated firmware.** Other SysEx is ignored, including SysEx arriving at the MIDI input chosen in MTRX-1K itself. The real Matrix-1000 ignores it as well, so it now no longer slows down the MIDI that follows.

### Changed

- **The bank and patch menus show "Starting…" while the emulation starts up.** The lists fill as soon as the instrument is ready. Until now the menus stayed blank for those moments.
- **MTRX-1K no longer has an audio input** in any format: VST3, Audio Unit or standalone. Hosts no longer show an input that the instrument never used.

### Known issue

- **In GarageBand, the first clicks on the MTRX-1K window can go unanswered for a few seconds** right after the instrument is inserted. After that the window responds normally. The instrument itself is ready within a fraction of a second, and the same window responds at once in MainStage. The delay comes from the way GarageBand passes clicks to the separate process that draws the window.

### Downloads

- **macOS (Apple Silicon, macOS 11 or later):** `MTRX-1K_1.0.1_macOS.pkg`. It installs over 1.0.0 and contains the VST3, the Audio Unit, the standalone app, the user manual (version 1.0.1) and the GPR Music Project Signature bank. As before, you need your own Matrix-1000 firmware.
- **Windows:** `MTRX-1K_1.0.1_Setup.exe`. It installs over 1.0.0 and contains the VST3, the standalone app, the user manual (version 1.0.1) and the GPR Music Project Signature bank. Both problems were found with the Audio Unit in macOS hosts and were not seen on Windows. The changes come to Windows all the same: the VST3 and the standalone app have no audio input any more, and only Oberheim SysEx reaches the emulated firmware.

## 1.0.0 — November 2026

First release: Windows (VST3 and standalone) and macOS on Apple Silicon (VST3, Audio Unit and standalone).
