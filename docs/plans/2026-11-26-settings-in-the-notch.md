# Settings: decluttered, and Quick settings inside the notch

Date: 2026-11-26. Status: built and committed (groundwork, then the window and quick page,
then the hidden-card fix); 498 tests pass; the quick page was checked in a test copy
(en and tr). Not yet seen on screen by the user: the Settings window, the (i) popovers from the
notch panel, the pop-up fallback and the inline shelf confirmation.

The user found the Settings window too cluttered (long captions under most settings, two
controls repeated on two tabs) and wanted to change settings without leaving the notch: today
⚙ opens a separate window and the panel closes as soon as you click into it.

## Decisions

| # | Decision | Choice |
|---|---|---|
| 1 | Where settings live | **B**: a one-page **Quick settings** view inside the open panel (⚙ in the band turns the panel into it, ‹ Back returns), live; **All settings…** opens the window for setup (Claude Code connection, calendar source and Google sign-in, weather city, shortcuts, permissions, language, startup). Options A (everything in the notch) and C (window + panel kept open) were shown in a mock and not chosen |
| 2 | The words | Exactly the approved wording in `2026-11-26-settings-wording.json` (`final`): window tabs → sections → items (`new_en` / `new_tr` visible, `info_en` / `info_tr` behind an (i)), the quick page, the glossary. Drafted by 4 agents, checked by 4 adversarial checkers (3 critical fixes: a permission path, two safety facts), unified by 1; approved by the user in a before/after mock (en and tr) |
| 3 | Settings in two places | Keep both: the window stays the complete list; the quick page is the fast way |
| 4 | (i) | `InfoButton`: a popover on hover (after 0.3 s) and on click; VoiceOver "More information" |
| 5 | Duplicates | Status colors and "Show only a small mark beside the notch" live on General only (removed from Notifications) |
| 6 | Silent mode | Mutes the timer and calendar chimes too (`FocusIslands.playsModuleSound(focusActive:silentMode:)`); the old caption said so but the code let them play |
| 7 | Shelf off | Asks first when it would delete pinned items (`ModuleCenter.shelfOffDeletesPins`): "Delete pinned items?" / "Turning the shelf off also deletes pinned items." / Turn off and delete / Cancel. Window: a confirmation dialog; quick page: an inline row |
| 8 | Timer on the quick page | A real Timer on/off switch (instead of "Timer is off. Turn it on in All settings.") |
| 9 | Turkish | Descriptions use the polite *siz* form everywhere (4 existing tr values changed) |
| 10 | Menu bar | "Claude Code hooks…" → "Claude Code connection…" |
| 11 | Picker titles | Rows: Compact / **Detailed** (was Rich; the stored value stays `rich`); timer place: **Beside the notch** / **Under the notch** |

Visible English text in Settings: 10,831 → 4,256 characters; grey caption lines 41 → 5.

## Covered panel (added after review)

Quick settings cover the panel's cards like the Pomodoro chooser does. `NotchController.panelCovered`
(chooser or Quick settings) is checked by `shownRequest`, `shownQuestion` (⌃⌥1…4 unregister),
`decide()` and the panel keys: nothing hidden can be decided. Over Quick settings ⌃⌥Y / ⌃⌥N bring
the list back (deciding nothing), a request or question that arrives brings it back too, and the
cards then wait the new-card delay. Before this fix a request behind Quick settings was allowed
by ⌃⌥Y (shown in a test copy).

## Claude's sounds on the quick page (added 2026-12-02)

The user heard no sound with no Focus on and silent mode and quiet hours off. All four
Claude sounds (`sound.permission`, `.question`, `.done`, `.error`) were off. Only the
Settings window's Notifications tab showed them, so the quick page's Sound card looked as if
sound was on. The user asked for this not to need All settings. The Sound card now has:

- **Claude sounds**: one switch, on while any of the four is on. Turning it off turns all four
  off. Turning it back on turns all four on, so an earlier mix is not kept
  (`NotchSettings.claudeSounds`). Turning it on plays the permission sound once as a sample.
- **Four ticks** under it (Permission, Question, Done, Error): one line at the 600 pt panel in
  en and tr, falling back to two per line and then one per line (`SoundTicks`). Ticking one
  plays its sound once. A sample plays even in quiet hours or silent mode, as the Settings
  window's sound picker does. Picking a different sound per event stays in the window.
- **A grey line** when something mutes the sounds right now (`SoundMute`): "Quiet hours now: no
  sound until 08:00." or "A Focus is on: only permission requests and questions make a
  sound." Quiet hours win because they mute everything. Silent mode needs no line, since its
  switch is on the same card. *Replaced the same day*: silent mode became the Mode picker
  (Normal, Quiet, Meeting) and this line became the one under it (`ModeLine`), see
  [2026-12-02-alert-modes.md](2026-12-02-alert-modes.md).
- **Fit or scroll** (`View.scrollsPast`): the card adds about 45 pt, so the right column is now
  as tall as the left one. Measured in a test copy (en and tr), the page with every module on,
  the weather note and the quiet-hours line is 485 pt of the 560 pt cap. Two more warnings at
  once (calendar access and Spotify permission, about 45 pt each) would pass the cap, and the
  panel would cut off the footer's All settings…. The page therefore stays one page at its own
  height and scrolls only when it would not fit under the band.

## Left as it was (reported, not removed)

- `ShelfExpiry.settingsHelp` (Core) is no longer used by the window; only tests call it.
- Old string keys whose texts changed (e.g. "Rich", "Beside the notch (compact)", the old
  captions) stay in the tables, unused.

## The timer alarm (built)

Decided with the user after the measurements below: look **A · Violet beacon** (the ears turn
violet with dark digits, a glow breathes until seen; shown on every phase end, also with sound
on); **every touch** answers with pulses while a muted alarm waits, for 10 minutes; the
private framework is used with a safe fallback (visual only). Seen = opening the notch any way,
clicking the timer, or acting on the timer; an alarm raised while the panel is open counts as
seen. Violet is the timer's alone in the closed notch (the shelf note's dot moved to grey; the
shelf's accent inside the open panel stays light violet). Mock: three looks (beacon, strobe,
banner) with the notch's other signals beside them.

### The original request and the measurements

When the timer ends while its chime is muted (silent mode, quiet hours or a Focus):

1. One burst of 5 trackpad pulses (the user hears / feels it through the table).
2. Later, a finger resting on the trackpad (no click, no force) while a finished timer is not
   yet seen gives 3 quick pulses; also with the display asleep.
3. A notch look of its own for the timer ending, told apart from every other notification at
   a glance (not blue: blue is "a chat finished").

Measured on the user's Mac (2026-11-26, a throwaway probe app: NSHapticFeedbackManager +
the private MultitouchSupport contact callback, run as an accessory app):

| Question | Result |
|---|---|
| A burst (5 pulses x 3 patterns: generic, levelChange, alignment) with NO finger on the trackpad | Not heard, not felt, twice: the trackpad only pulses under a touching finger |
| A finger resting on the trackpad (no click, no force) noticed? | Yes, every touch-down and lift, within milliseconds, no permission prompt (1 multitouch device) |
| 3 pulses answering a touch, felt? | Yes, but only 2 of 3: the first pulse, sent at the touch-down itself, is lost (start ~0.1 s later, or send 4) |
| Display asleep (`pmset displaysleepnow`) | Touches still noticed, pulses felt as with the screen on; a resting finger wakes the display at the first touch |

So part 1 (a burst heard through the table) is not possible with the public haptics; a burst
only helps when a finger is on the trackpad at that moment. Part 2 (touch to check) works,
also with the screen off, and the touch wakes the screen, so the notch's alarm look is seen
at the same moment. MultitouchSupport is private: it may change with a macOS update, so the
feature must fail safe (no touch watch -> only the visual alarm) and watch only while an
alarm is waiting.
