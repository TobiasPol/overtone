# Overtone

Menu-bar-only macOS system-wide equalizer: an eqMac clone with all Pro features (Expert parametric EQ,
AutoEQ headphone correction, spectrum analyzer, spatial audio, per-app volume mixer, Audio Unit hosting).
It captures system audio with Core Audio process taps (no driver), processes it in a real-time C engine
and plays it on the real output device through a private aggregate device.

## Commands
- `scripts/check.sh` — All quality gates (warnings-as-errors build, tests, size limits, secret scan)
- `swiftformat --lint src tests` — Check code style
- `scripts/build-app.sh [release|debug]` — Build `build/Overtone.app`
- `scripts/run.sh` — Build a debug bundle and launch it
- `build/Overtone.app/Contents/MacOS/Overtone --check-plugins` — Host every installed AU effect and render a test tone
- `.build/debug/Overtone --detect [--speed N] <audio files…>` — Play files as a playlist through the music type detector and print each auto preset switch
- `.build/debug/Overtone --snapshot <dir>` — Render every screen to PNG without audio
- `scripts/make-artwork.sh` — Regenerate the app icon and README images from `LogoMark`

Releases run through the Release workflow, which calls `scripts/package-release.sh`, `scripts/notarize.sh` and
`scripts/update-cask.sh`. A permission rule keeps Claude from running those three. `scripts/setup-release-signing.sh`
creates the CI secrets; a human runs it, and it never prints values.

## Architecture
`docs/ARCHITECTURE.md` describes the parts. What to know before changing them:

- `src/OvertoneDSP` (C): everything reachable from the HAL IO proc (`io.c`). Rules: no allocation, no
  locks, no Objective-C/Swift calls, no blocking. Parameters arrive via the triple buffer in `params.c`;
  the Audio Unit chain via the hazard-pointer swap in `plugins.c`. Chain order: taps mix → detector tap → preamp →
  biquad cascade → width → crossfeed → reverb → AU plugins → analyzer tap → volume/balance → limiter.
- `src/Overtone/Detection`: auto preset mode. `SoundClassifier` streams the pre-EQ detector ring into
  Apple's SoundAnalysis classifier; `MusicTypeDetector` votes over time (in audio seconds) and prefers
  Music.app's genre when Music is the only app playing; `AutoPresetController` applies built-in presets
  while the user's own EQ stays in `AppState.manualEqualizer` (what gets saved).

## Conventions
- Functions stay under 50 lines. `scripts/check.sh` only checks the 300-line file limit.
- Keep the IO path in C. Anything the audio thread reads must be published as a full snapshot.
- `ot_dsp_prepare()` only while IO is stopped (`AudioEngine.launch`).
