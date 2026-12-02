# ⌃⌥P chooser: start a different Pomodoro technique from the keyboard

Date: 2026-11-26. Status: built (this commit). Two follow-ups are parked (end of this note).

The user starts Pomodoros with ⌃⌥P and wanted to start a different technique (Classic, Deep,
Ultradian) from the keyboard without opening Settings. Decided in a grilling session the same day,
with an offline HTML mock of three looks (look A was chosen).

Build/test: `swift build && swift test` (one heavy job at a time, per memguard). Core logic lives
in `Sources/ClaudeNotchCore` (pure, tested); UI in `Sources/ClaudeNotch`.

## Decisions

| # | Decision | Choice |
|---|---|---|
| 1 | What the numbers mean | The three built-in layouts, fixed: 1 = Classic 25 / 5 (long 15 after 4), 2 = Deep 50 / 10 (long 30 after 3), 3 = Ultradian 90 / 20 (long 30 after 3). The same values as the Settings presets (`PomodoroLayout`), so the two cannot drift |
| 2 | The gesture | ⌃⌥P opens a chooser under the notch; plain 1 / 2 / 3 / ⏎ (no modifiers needed, but ⌃⌥ held still works), esc, or a click. Nothing starts on its own |
| 3 | ⏎ | The Settings layout (the "default"). A number is a one-time pick and never changes Settings |
| 4 | Look | A narrow card (340 pt) under the notch: three rows, the Settings layout drawn white with "⏎ default". A Settings layout that is none of the three adds a 4th white row "Your layout" (⏎ only). No duplicate row |
| 5 | ⌃⌥P while a timer is going | Unchanged: running / paused → pause / resume; a Pomodoro waiting between phases → its next phase. The chooser opens only when no timer is going (idle, or a plain timer that ended). To switch technique mid-way: close the timer with ✕ first |
| 6 | ⏲ menu in the panel | Lists the same rows ("Ultradian · 90 / 20 · default") in place of the single "Pomodoro (…)" line |
| 7 | Closing | esc, ⌃⌥P again, ⌃⌥Space, or a click elsewhere (the chooser loses the keyboard) close it without starting anything. The app in front gets the keyboard back |
| 8 | Question keys | ⌃⌥1…4 stay the question-option keys. While the chooser is open no question or permission is on screen, so ⌃⌥1…4 are not registered and ⌃⌥Y / ⌃⌥N find nothing to act on. An open panel turns into the chooser in place (one opened with ⌃⌥Space keeps the keyboard and the app to give it back to) |
| 9 | Shortcut title | "Start / pause Pomodoro" → "Choose / pause Pomodoro" (tr: "Pomodoro seç / duraklat"); the Settings clean-up the same day renamed it "Start or pause the timer" (approved wording, `2026-11-26-settings-in-the-notch.md`) |

## How it is built

- `PomodoroLayout` and `PomodoroChooser` (Core, `Modules.swift`): the layouts, the rows (default
  marking, the custom row), key codes → keys (physical keys, so any keyboard layout works), and
  the shortcut's action per timer state. Unit tests: `PomodoroChooserTests`.
- The chooser is the open panel in a narrow form: `NotchUIState.pomoChooser` and
  `SurfaceState.chooser` make `NotchMetrics.island` return a 340 pt card and the root view draw
  `PomodoroChooserView` without the band toolbar. It holds the keyboard like the panel ⌃⌥Space
  opens (`keyMode`); `perform(keyCode:)` sends every key to `chooserKey` while it is open. Its
  measured height is its own (`SurfaceState.chooserHeight`), so neither the chooser nor the next
  panel opens at the other's height first.
- Guards while it is open: `decide()` decides nothing (a mouse hold started on the panel
  cannot finish behind it), ⌃⌥Y / ⌃⌥N do nothing at all, ⌘ chords never pick (⌘⏎ is the
  panel's allow chord), a hover on another screen does not move it, and a removed screen takes
  it along. A held key's auto-repeat after a pick reaches the app in front (as after ⏎ in the
  panel): the app cannot stop that.
- Debug: `POST /debug/key {"pomodoro_chooser": true}` opens it without taking the keyboard;
  `{"key": "1"}` … `{"key": "4"}`, `"return"`, `"esc"` press keys; `{"global": "timer"}` presses
  ⌃⌥P through the real path, and never makes the window key either; `/debug/state` → `ui`
  carries `pomodoro_chooser`, `pomodoro` ("25/5/15x4") and `timer` (idle / running / paused /
  finished); `POST /debug/ui {"timer_reset": true}`
  closes the timer (the tile's ✕).

## Parked

1. **Learn the default.** The user's idea: when someone picks the same layout several times
   (3? 5?), offer to make it the Settings layout. Open points: ask or switch silently (the user
   leans to asking: overwriting a setting unasked may frustrate people), how many picks, where
   the question shows (a note under the notch with Yes / No?), and whether "No" stops it asking.
   To be discussed after this version is in use.
2. **Settings declutter** (asked the same day, next job): shorter labels, long descriptions
   behind ⓘ info icons, less text overall on the Settings screen.
