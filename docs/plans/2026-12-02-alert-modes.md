# Normal, Quiet, Meeting, with automatic switching (2026-12-02)

## The request

The user found silent mode, a Focus and the sound switches too many overlapping ideas:
"I just want simple thing." Their rules, in their words:

- Do Not Disturb on: "there should be no sounds, but the related questions should still pop
  up". Off: "I need to hear the sounds just like I do right now".
- A meeting mode "that doesn't show me anything, even with the questions", and a soft one that
  "just stops the things about the done and errors"; then: "soft meeting questions pop up
  WITHOUT SOUND".
- "a switch … if my DND is on, maybe I want to switch to the meeting mode instead of the quiet
  mode", and meetings detected by themselves: "if my microphone is on, then the system should
  be definitely in quiet mode or meeting mode … if my camera is on … with my microphone is on,
  I'm probably in a meeting".

An offline mock (Sound card, Automatic card, three pretend switches for Do Not Disturb,
microphone and camera, and a table of outcomes) was approved ("loved it"), and then "yes,
proceed". The mock's table is the spec; `AlertModeTests` ports it.

## The rules

| When this happens | Normal | Quiet | Meeting |
|---|---|---|---|
| Claude asks a question / for permission | shows, ticked sound | small mark, no sound | nothing beside the notch, no sound |
| Plan approval, wait for input | shows, ticked sound | small mark, no sound | nothing, no sound |
| Claude finishes (Done), hits an error | shows, ticked sound | nothing, no sound | nothing, no sound |
| Timer ends | violet alarm, chime | violet alarm, no chime | violet alarm, no chime |
| Calendar reminder | note and chime | nothing, no chime | nothing, no chime |
| Module notes (battery, weather, plan usage, shelf, "quiet for 10 min") | show | none | none |

Everything stays in the panel. Quiet hours still mute every sound in Normal. The strongest of
the user's own choice and the automatic levels wins (`AlertModes.resolve`):

- A Focus (any, Do Not Disturb included): *Do Not Disturb means* Quiet (default) or Meeting.
- *Detect calls* (default on): microphone in use: Quiet; camera in use: Meeting. Turning on
  counts at once; turning off waits 30 s (`CallHold`) so a gap in a call does not flicker.
- Weaker choices are greyed while an automatic level is on; the line under the picker says
  why (`ModeLine`). The user's own choice is kept and comes back when the automatic one ends.
  Picking a stronger mode by hand during a call keeps it after the call.

Where: Quick settings (*Sound → Mode* and the line; an *Automatic* card in the left column
under Timer), the band's 🔔 (a menu with the three modes, ticked and greyed the same way, and
the line; the symbol is a bell, a crossed-out bell or two people, amber while not Normal), and
Settings → Notifications (Mode picker and line under Notification sounds; *Do Not Disturb
means* and *Detect calls* under *Act as if Focus is on*).

## Decisions made while building (tell the user)

1. **Quiet keeps the Focus rule**: plan approvals and waits for input keep their mark, as
   permission requests and questions do (`FocusIslands.blockingKinds`), because that is what a
   Do Not Disturb already did and the user was happy with it. The old silent mode was
   narrower (questions and permission requests only); an install with silent mode on now
   gets Quiet, so it may see those two marks too, without a sound.
2. **The terminal bell** rings in Quiet and Meeting only for a notification that needs an
   answer (the old silent-mode rule): it marks which tab waits. Whether a bell is heard is the
   terminal's own setting; the user's Ghostty has `bell-features = no-system,no-audio,…`, so
   it is silent there.
3. **Meeting hides, it does not drop**: the wings return nothing while Meeting is on
   (`NotchController.refresh`), and the open marks show again when it ends. Arrivals during
   a meeting do not replay their 4 s text afterwards.
4. **Detect calls is on for a fresh install**: the user asked for it to work without them.
5. **A Focus raises the mode instead of being its own rule**: `WingPlanner.setFocusActive`
   now receives "the mode is not Normal" (`AlertMode.marksOnly`), so Quiet by hand behaves
   exactly like Do Not Disturb.

## Detecting calls (`CallWatcher`)

- Microphone: per app, `kAudioHardwarePropertyProcessObjectList` and
  `kAudioProcessPropertyIsRunningInput` (macOS 14), this app left out. Per app rather than
  per device so that playback through a headset that also has a microphone never counts.
- Camera: `kCMIODevicePropertyDeviceIsRunningSomewhere` (wildcard scope and element) on each
  CoreMediaIO device.
- Listeners on the device lists, each input device, the audio process list, each process's
  input flag and each camera; every event reads again now and once 1 s later; a 30 s re-read
  is the backstop. No permission prompt: it opens no device.

Measured on the user's Mac with a read-only probe (2026-12-02):

| Step | What macOS reported |
|---|---|
| Music playing for 10 s | nothing (not a call) |
| Photo Booth opened, then quit | camera on at 83.3 s, off at 111.0 s, both by change notification |
| QuickTime → New Audio Recording | "QuickTime Player" using the microphone at 8.1 s, by change notification |
| QuickTime quit | microphone off at once, by change notification |

The aggregate device "Get locked to Macbook mic" shows as running together with the built-in
microphone; the per-app rule is not affected by it.

## After the first live run (same day)

The user ran the installed build: Photo Booth gave Meeting and the 30 s hold brought Normal
back, but three things needed work.

1. **Dictation counted as a call.** One Superwhisper sentence (2.8 s of microphone) gave about
   33 s of Quiet, so the sounds after each dictated prompt were lost: the original complaint.
   Asked, the user chose: ignore dictation apps, "plus the Claude Code CLI and agy
   dictations". Measured with a probe that logs each app's bundle ID and the programs that
   started it:

   | Dictation | macOS reports |
   |---|---|
   | Superwhisper | bundle `com.superduper.superwhisper` |
   | Claude Code's voice input | bundle `com.anthropic.claude-code`; the program file is named after the version (`~/.local/share/claude/versions/2.1.334`) |
   | agy's voice input | no bundle ID; program `~/.local/bin/agy` |

   `DictationApps` matches the bundle ID (or a helper's ID under it) first, then the
   process's own program file name. The programs that started it never count (a review
   finding): a browser started from agy that joins a Meet call is still a call. Wispr Flow,
   MacWhisper and VoiceInk are listed by their well-known IDs and names, not measured. macOS Dictation is
   not listed: the user does not use it and it was not measured.
2. **The 🔔 menu let Normal look clickable during a call** (a click did nothing). A Picker's
   items inside a menu ignore `.disabled`; the menu now has one toggle per mode, greyed below
   the floor. The Settings window's pop-up had the same flaw; it now lists only the modes
   that can apply.
3. **"Stuck in Meeting" for 30 s.** The line said "The camera is in use" while it was already
   off. During the hold it now says "The camera is off now: Meeting ends within 30 s."
   (`ModeLine.ending`, from `CallHold.cameraEnding` / `microphoneEnding`).

Also: a mode chosen by hand that equals the automatic one now counts as the user's choice
(no reason), so Quiet chosen by hand during a call is not described as ending with the call.

## Tests

- `AlertModeTests` (Core): the table, the levels, the stored values, the line (also while a
  call ends), the 30 s hold.
- `DictationAppsTests` (Core): the three measured dictation inputs, helpers, call apps not
  matched.
- `AlertModeSettingsTests` (app): a fresh install, silent mode on becoming Quiet, a saved mode
  winning over the old switch, the automatic choices saved, a Focus or a call raising the mode
  and leaving the choice, the line.
- `TerminalBellTests` and `TimerAlarmTests` now take the mode.
- The demo copy takes `/debug/ui` `{"alert_mode"}`, `{"dnd_means"}`, `{"detect_calls"}`,
  `{"focus_active"}` and `{"calls": {"microphone", "camera"}}`; `/debug/state` shows `ui.mode`.
  Screenshots in en and tr, every module on, quiet-hours line showing: the page fits under the
  band without scrolling.

## Left as it was (reported, not removed)

- `FocusIslands.playsSound` and `FocusIslands.playsModuleSound` (Core) are no longer used by
  the app; only their tests call them.
- `WingPlanner.openMark(silent:)`: the app now always passes `false`.
- The stored `silentMode` key is read once, when no mode is saved, and never written.
- Old string keys whose texts are no longer shown ("Silent mode" and its ⓘ, "Silent mode is
  on: only permission requests and questions", "Turn on silent mode", the old Focus and
  terminal bell ⓘ, "A Focus is on: only permission requests and questions make a sound.")
  stay in the tables, unused.

Removed: `SoundMute`, added earlier the same day for the line under the Sound card; `ModeLine`
does its job.

## README.tr.md

Updated in Turkish, as the original repo keeps that file (the user's call): the wings line, the
🔔 line, the terminal bell line, and the Focus section rewritten as "Normal, Sessiz, Toplantı:
Rahatsız Etme ve aramalar".
