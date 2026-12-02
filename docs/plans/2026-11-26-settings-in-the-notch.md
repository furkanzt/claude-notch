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

## Left as it was (reported, not removed)

- `ShelfExpiry.settingsHelp` (Core) is no longer used by the window; only tests call it.
- Old string keys whose texts changed (e.g. "Rich", "Beside the notch (compact)", the old
  captions) stay in the tables, unused.

## Parked: the timer alarm (next, needs a hands-on test first)

When the timer ends while its chime is muted (silent mode, quiet hours or a Focus):

1. One burst of 5 trackpad pulses (the user hears / feels it through the table).
2. Later, a finger resting on the trackpad (no click, no force) while a finished timer is not
   yet seen gives 3 quick pulses; also with the display asleep.
3. A notch look of its own for the timer ending, told apart from every other notification at
   a glance (not blue: blue is "a chat finished").

Unknowns to measure on the user's Mac before designing: whether a pulse is heard / felt with no
finger on the trackpad, whether pulses work with the display asleep, and whether a resting,
unmoving finger can be noticed (no public API; MultitouchSupport is private).
