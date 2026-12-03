# VPN state in the notch ("Latch")

Date: 2026-12-03. Status: tests written first (red), Core declared with stub bodies, nothing
implemented yet.

ClaudeNotch shows whether a VPN is up, and animates four moments: connecting, connected,
dropped, failed. It works for any VPN app (it watches macOS's network interfaces itself), and a
small sender script lets a reconnect script report the moments the interfaces cannot show
(connecting, failed with a reason) and the VPN's name.

Visual spec: `2026-12-03-vpn-latch-spec.json` next to this file (a copy of the approved "Latch"
spec with the example VPN renamed "Work VPN"). Every size, colour, timeline and spring is there.
Where this plan and the spec disagree, **this plan wins** (section 1 lists every override).

Do not cite any `docs/plans/` path in source or test comments. Use only neutral examples in code,
tests and docs ("Work VPN", 10.8.0.6, utun4).

## 1. Decisions (from the owner; do not change)

1. Two sources of truth, merged in pure Core logic (`VPNTracker`):
   - **Interface watcher** (app): SystemConfiguration `SCDynamicStore` notifications on
     `State:/Network/Interface/.*/IPv4`, `State:/Network/Interface/.*/IPv6` and
     `State:/Network/Global/IPv4`; on each event, re-read all interfaces with `getifaddrs`. No
     polling timer, no network traffic. Rule (`VPNInterfaceRule.isTunnel`): name starts with
     utun, ipsec, ppp, tun or tap; IFF_UP and IFF_RUNNING; an IPv4 address or a non-link-local
     IPv6 address. macOS's own utun interfaces carry only fe80:: addresses; a stale utun can keep
     an IPv4 address without IFF_UP; neither counts.
   - **Sender** (`POST /vpn` on the existing Unix-socket HTTP server):
     `{"state": "connecting"|"connected"|"failed"|"disconnected", "name"?: string, "reason"?: string}`,
     validated strictly (`VPNReport.parse`). The watcher is the truth for up/down; the sender adds
     connecting, failed (+ reason) and the name. If the sender says connected and the watcher
     sees no tunnel, the sender is trusted until the watcher next reports a change (or the
     sender says otherwise). The same holds for disconnected while the tunnel lingers.
2. Sender script `hooks/claude-notch-vpn.sh <state> [name] [reason]`, installed next to the other
   hook scripts in `~/Library/Application Support/ClaudeNotch/`. Exits non-zero when the app did
   not accept the report, so the caller can show its own banner instead.
3. Four animated moments: CONNECTING (loop), CONNECTED (one-shot click), DROPPED (one-shot),
   FAILED (shake, red, then a wing note with the reason).
4. General module, **on by default**: "VPN" switch in Settings and Quick settings with an
   InfoButton; UserDefaults key `module.vpn`.
5. While the VPN is steadily up, the closed notch shows a tiny steady padlock ear right of the
   notch.
6. Modes: the moments (connecting loop, connected click, dropped, failed shake and its wing note)
   follow the module-note rule: **Normal only**. The steady ear behaves like Spotify's ears,
   which show in Normal, Quiet and Meeting alike (checked: `Views.swift` shows them with no
   alert-mode check). So the steady lock shows in **all three modes** and is always static. The
   panel always shows the VPN state.
7. The label is just "VPN". Which VPN (name, address) shows only after the user clicks the VPN
   icon (the clasp) or the footer in the open panel. Name priority: the sender's name, else the
   macOS network service's user-defined name for that interface, else the interface name.
8. Clicks are information only: the app never runs a command. No sound for VPN moments.
9. Owner-approved calls on top of the spec: the red ALERT lock lingers after FAILED until the
   panel is opened once or the next VPN event; the clasp hangs on the panel's bottom edge as in
   the spec; at launch with a VPN already up the ear just appears (no click); connected debounce
   400 ms; a down and up within 2 s is no change; dropped holds 3 s, then the ear leaves.
10. Footer while up: "VPN connected · since 09:41"; a click on the clasp or footer toggles
    " · <name> · <address>". The failed footer shows the reason.

### Overrides of the spec (this plan wins)

| Spec says | This plan |
|---|---|
| Meeting: no ear | The steady lock shows in Meeting too (rule 6, mirrors Spotify's ears). |
| Quiet: static open lock while connecting, static red lock after failing, dropped crossfade | Quiet and Meeting show **no** connecting / dropped / alert ear: moments are Normal only. Only the steady lock shows. |
| Footer always shows name and address; "Connecting to Work VPN…" | Footer says "VPN …" only; name and address only when revealed (`VPNFooter`). |
| Failed wing right text with no reason shows the VPN's name | Shows "no reason given" (the name is shown only on click). |
| Clasp is decorative, not hit-testable, hidden from accessibility | The clasp is a button that toggles the reveal (rule 7); it gets a hit rect and an accessibility label. |
| Accessibility label "VPN connected, Work VPN, since 09:41" | "VPN connected · since 09:41" (no name). |

New calls made in this plan (not in the spec or the brief; change only with the owner):
- `since` is when the tunnel came up (the watcher), or the time of the sender's `connected`.
- A drop is reported when the tunnel has been gone for 2 s (the flap window), dated to when it
  went. The dropped animation therefore starts 2 s after the tunnel goes.
- The sender's `connecting` while a drop is still inside its 2 s window replaces the drop (no
  dropped moment). The ear goes from the closed lock to the loop by running DROPPED steps 1 to 3
  first (as the spec does for FAILED from a closed lock).
- A failure stays in the panel until the next VPN event (no 10 min limit as for dropped).
- `disconnected` after a failure, or when off, is `.off` with no moment.
- The sender's name is forgotten when the phase returns to `.off`.

## 2. Core (`Sources/ClaudeNotchCore/VPN.swift`)

All declared already with stub bodies marked `TODO(vpn)`; implement each body, keep the public
API exactly. Pure: no clock reads, no I/O. Steps C1 to C9 are the order to implement in.

### C1. `VPNModule` (settings)
`defaultsKey = "module.vpn"`, `fallback = true`, `enabled(stored:)` = `stored as? Bool ?? fallback`
(same shape as `WeeklyUsageAlerts.enabled`).

### C2. `VPNText.clean(_:) -> String?`
For each Unicode scalar:
- general category Cc that is whitespace (U+0009 to U+000D, U+0085) or category Zl / Zp
  (U+2028, U+2029): append a space;
- any other Cc (C0, DEL, C1) or Cf (bidi overrides, zero-width marks): drop it;
- anything else: keep.
Then collapse every run of whitespace to one space and trim both ends. Empty: nil.

### C3. `VPNInterfaceRule`
- `hasTunnelName(_:)`: `prefixes.contains { name.hasPrefix($0) }` (so "" and "en0" are false).
- `isLinkLocalIPv6(_:)`: drop a "%scope" suffix; take the text before the first ":"; empty is
  false; parse it as a hex UInt16 (false when it does not parse); link-local when
  `value & 0xFFC0 == 0xFE80`.
- `isTunnel(_:)`: `hasTunnelName && isUp && isRunning && (!ipv4.isEmpty ||
  ipv6.contains { !isLinkLocalIPv6($0) })`.
- `tunnel(in:serviceNames:)`: keep the interfaces where `isTunnel`; sort by (has IPv4 first,
  then `name.compare(other, options: .numeric) == .orderedAscending`); take the first. Its
  `address` is `ipv4.first ?? ipv6.first { !isLinkLocalIPv6($0) }`, `serviceName` is
  `serviceNames[name]`.

### C4. `VPNServiceNames.byInterface(interfaceByService:nameByService:)`
For each service id in ascending order: skip it when it has no name or `VPNText.clean(name)` is
nil; cut the cleaned name to `VPNReport.maxName` characters; set `map[interface]` only if that
interface has no entry yet (so the smaller id wins).

### C5. `VPNReport.parse(_:)`
Reject (nil) when: `body.isEmpty`; `body.count > maxBody` (2048 bytes); `JSONSerialization`
fails or the top level is not `[String: Any]` (no `.fragmentsAllowed`); `state` is not a
`String` or not exactly one of the four raw values; `name` / `reason` present and neither
`String` nor `NSNull`; the cleaned name is longer than 40 characters or the cleaned reason
longer than 80 (count `Character`s, not bytes). Then a cleaned value of nil (empty) is simply
absent. Unknown keys are ignored. Never pass these strings to a shell or AppleScript.

### C6. `VPNTracker` (the state machine)
Private stored state:
```
baselineSeen: Bool = false
watcher: VPNTunnel? = nil           // the watcher's last verdict
phase: VPNPhase = .off
pendingUpSince: Date? = nil         // tunnel appeared, waiting connectDebounce
pendingDownSince: Date? = nil       // tunnel gone while connected, waiting flapWindow
senderName: String? = nil
failedSeen: Bool = false
```
`status`: `VPNStatus(phase: phase, name: senderName ?? watcher?.serviceName ?? watcher?.interface,
address: watcher?.address, interface: watcher?.interface, failedSeen: failedSeen)`.

Every mutating call starts with `let due = commit(t)` (the body of `advance`) and returns
`own ?? due`, where `own` is its own moment.

`advance(to t)` = `commit(t)`:
1. If `pendingUpSince = s` and `t >= s + connectDebounce`: clear it, `phase = .connected(since: s)`,
   moment `.connected`.
2. Else if `pendingDownSince = s` and `t >= s + flapWindow`: clear it, `phase = .dropped(at: s)`,
   moment `.dropped`.
3. Then if `phase == .dropped(at: a)` and `t >= a + droppedLinger`: `phase = .off`,
   `senderName = nil` (no moment).
4. Return the moment from 1 or 2, else nil.

`observe(tunnel, at t)`:
1. `due = commit(t)`.
2. First call ever (`!baselineSeen`): set `baselineSeen`, `watcher = tunnel`; if `tunnel != nil`
   and `phase == .off`, `phase = .connected(since: t)`. Return `due` (no moment of its own).
3. `wasUp = watcher != nil`, `isUp = tunnel != nil`, `watcher = tunnel` (address or name updates
   always apply).
4. `wasUp == isUp`: no change; return `due`.
5. Came up: if `pendingDownSince != nil` clear it (a flap: no change); else if the phase is
   `.connected` do nothing (the sender already said so); else `pendingUpSince = t`. Return `due`.
6. Went down: if `pendingUpSince != nil` clear it (never confirmed); else if the phase is
   `.connected`, `pendingDownSince = t`; else nothing. Return `due`.

`receive(report, at t)`:
1. `due = commit(t)`. If `report.name != nil`, `senderName = report.name`.
2. `.connecting`: `pendingDownSince = nil` (keep `pendingUpSince`). Already `.connecting`: no
   moment. Else `phase = .connecting(since: t)`, moment `.connecting`.
3. `.connected`: clear both pendings. Already `.connected`: no moment. Else
   `phase = .connected(since: t)`, moment `.connected`.
4. `.failed`: clear both pendings; `phase = .failed(at: t, reason: report.reason)`,
   `failedSeen = false`, moment `.failed(reason:)` (every failure plays, even a repeated one).
5. `.disconnected`: clear both pendings. `.connected` or `.connecting`: `phase = .dropped(at: t)`,
   moment `.dropped`. `.dropped`: nothing. `.failed` or `.off`: `phase = .off`,
   `senderName = nil`, no moment.
6. Return `own ?? due`.

`markSeen()`: if the phase is `.failed`, `failedSeen = true`.

`nextWake(after t)`: the smallest of these that is `> t`, else nil:
`pendingUpSince + connectDebounce`, `pendingDownSince + flapWindow`,
`.connecting(since)`: `since + connectingLoopLimit`,
`.dropped(at)`: `at + droppedEarHold` and `at + droppedLinger`.

### C7. `VPNMoment`
- `plays(in:)` = `mode.showsModuleNotes` (Normal only).
- `note(at:)`: only `.failed(reason)`: `ModuleNote(source: .vpn, id: "vpn:failed:\(Int(t.timeIntervalSince1970))",
  title: loc("VPN didn't connect"), subtitle: reason ?? loc("no reason given"),
  validUntil: t + 60)`. Others: nil. (`ModuleNote.Source.vpn` and its tint, the error colour,
  already exist.)

### C8. `VPNEar.look(_:mode:at:)`
- `.connected`: `.locked` in every mode.
- otherwise nil unless `mode == .normal`:
  - `.connecting(since)`: `.connecting(looping: now < since + connectingLoopLimit)`;
  - `.dropped(at)`: `.dropped` while `now < at + droppedEarHold`, else nil;
  - `.failed`: `.alert` while `!status.failedSeen`, else nil;
  - `.off`: nil.

### C9. `VPNFooter`
- `clock(_:timeZone:)`: a Gregorian calendar in `timeZone`; `String(format: "%02d:%02d", h, m)`.
- `make(status, revealed, at now, timeZone)`, with `hhmm = clock(..., timeZone)`:
  - `.connected(since)`: tone `.connected`, lead `loc("VPN connected")`,
    details `[loc("since \(hhmm)")]` + (revealed ? [name, address] without nils : []).
  - `.connecting(since)`: tone `.connecting`, lead `loc("VPN connecting…")`,
    details `[NowPlaying.clock(now - since)]` + (revealed ? [name] : []).
  - `.failed(at, reason)`: tone `.failed`, lead `loc("VPN didn't connect")`,
    details `[reason] + [hhmm]` without nils + (revealed ? [name] : []).
  - `.dropped(at)`: nil when `now >= at + droppedLinger`; else tone `.dropped`,
    lead `loc("VPN dropped at \(hhmm)")`, details revealed ? [name] : [].
  - `.off`: nil.

### Router and HTTP (already declared)
- `RequestRouter.vpnReport: (@MainActor (VPNReport) -> Bool)?` exists. Add the route:
  `case ("POST", "/vpn")`: `VPNReport.parse(req.body)` nil gives 400; otherwise
  `vpnReport?(report) == true` gives 200, else 503 (no handler, or the module is off).
- `HTTPResponse.build`: add `case 503: reason = "Service Unavailable"`.

## 3. App layer

### A1. `Sources/ClaudeNotch/VPNWatcher.swift` (new, `@MainActor final class`)
- `start(onChange: @escaping @MainActor (VPNTunnel?) -> Void)` / `stop()`.
- `SCDynamicStoreCreate(nil, "ClaudeNotch VPN" as CFString, callback, &context)`; context `info`
  is an `Unmanaged` pointer to a small box holding the watcher (release it in `stop`).
  `SCDynamicStoreSetNotificationKeys(store, nil, patterns)` with exactly the three patterns of
  rule 1. Add `SCDynamicStoreCreateRunLoopSource` to `CFRunLoopGetMain()` in `.commonModes`; the
  C callback hops with `MainActor.assumeIsolated` (it runs on the main run loop).
- On start and on every callback: `read()`, which
  1. walks `getifaddrs`, grouping entries by `ifa_name` into `VPNInterface` (flags:
     `ifa_flags & IFF_UP`, `& IFF_RUNNING`; addresses with `getnameinfo(..., NI_NUMERICHOST)` for
     `AF_INET` and `AF_INET6`), `freeifaddrs` always;
  2. reads service names from the same store: `SCDynamicStoreCopyKeyList` for
     `State:/Network/Service/[^/]+/IPv4` and `/IPv6`, each value's `InterfaceName`; the service id
     is the key's 4th path component; then `SCDynamicStoreCopyValue("Setup:/Network/Service/<id>")`
     and its `UserDefinedName`; feeds both maps to `VPNServiceNames.byInterface`;
  3. calls `onChange(VPNInterfaceRule.tunnel(in:serviceNames:))`.
- No timer, no network call. `stop()` invalidates the run loop source and drops the store.

### A2. `Sources/ClaudeNotch/VPNMonitor.swift` (new, `@MainActor @Observable final class`)
Owns `VPNWatcher` and a `VPNTracker`.
- `private(set) var status = VPNStatus()`, `private(set) var now = Date()` (bumped on every
  event and wake, so views that call `VPNEar.look` / `VPNFooter.make` re-render), and
  `private(set) var oneShot: (moment: VPNMoment, id: Int)?` (the trigger for the Padlock view).
- `@ObservationIgnored var onMoment: (@MainActor (VPNMoment) -> Void)?`.
- `setEnabled(_:)`: on starts the watcher (its first `onChange` is the tracker's baseline); off
  stops it, cancels the wake task, resets `tracker = VPNTracker()` and `status = VPNStatus()`.
- `receive(_ report:) -> Bool`: false when disabled; else `tracker.receive(report, at: Date())`,
  then `publish(moment)`; true.
- `markSeen()`: `tracker.markSeen()`, publish.
- `publish(_ moment:)`: `now = Date()`, `status = tracker.status`; if a moment, bump `oneShot`
  and call `onMoment`; reschedule one `Task` that sleeps until `tracker.nextWake(after: now)`
  and then calls `tracker.advance(to: Date())` and `publish` (cancel the previous task first).
  This single scheduled wake is not polling: it exists only while a debounce or hold waits.

### A3. Wiring
- `ModuleCenter`: `let vpn = VPNMonitor()`; in `track()` read `settings.vpnEnabled`; in `apply()`
  call `vpn.setEnabled(settings.vpnEnabled)`.
- `NotchSettings`: `var vpnEnabled: Bool { didSet { defaults.set(vpnEnabled, forKey: VPNModule.defaultsKey) } }`;
  init `vpnEnabled = VPNModule.enabled(stored: defaults.object(forKey: VPNModule.defaultsKey))`.
- `AppDelegate`: `router.vpnReport = { [weak self] report in self?.controller?.modules.vpn.receive(report) ?? false }`.
- `NotchController`:
  - `modules.vpn.onMoment = { [weak self] in self?.vpnMoment($0) }`.
  - `vpnMoment(_ m:)`: `guard m.plays(in: settings.mode) else { return }` (the ear's one-shot
    reads `modules.vpn.oneShot` but must also check the mode: pass `plays` into the view or keep a
    `ui.vpnOneShot` set only here). For `.failed`, after 0.7 s (`Task.sleep`) call
    `moduleNote(note)`; `moduleNote` already drops it while the panel is open or outside Normal,
    and the wing planner queues it behind Claude items. No sound for any VPN moment.
  - `expand(...)`: call `modules.vpn.markSeen()`; `collapse()`: reset `ui.vpnRevealed = false`.
  - `debugUIState()`: add `"vpn": {"phase": ..., "ear": ...}` for e2e checks (optional).

### A4. Settings UI
- `SettingsWindow` (Modules section, next to Spotify): `Toggle(isOn: $settings.vpnEnabled)` with
  `Text("VPN state beside the notch")` and `InfoButton(loc(<info>))`.
- `QuickSettingsView.moduleSection`: `QuickSwitch(title: loc("VPN"), info: loc(<info>), isOn: $settings.vpnEnabled)`.
- `<info>` = "A small lock beside the notch while a VPN is connected, and a short look when it
  connects, drops or fails. Works with any VPN app; nothing is sent over the network. Click the
  lock in the panel to see which VPN."

### A5. The padlock view (`Sources/ClaudeNotch/VPNViews.swift`, new)
Follow the spec's `steady_ear` (GLYPH, OTHER POSES), `connecting`, `connected`, `dropped`, `failed`,
`reduce_motion` and `swiftui_notes` exactly:
- `struct LockPose` (a plain value) with lift, swing, fill, tint, mark (.dotHole,
  .keyhole, .bang), scaleX, scaleY, shakeX, sink, opacity, ringProgress; static poses
  `.closed` (jade), `.openHollow`, `.slumped`, `.alert`.
- `struct Padlock: View` (10 x 12.5 pt box, Shapes only, 0.25 pt grid). One-shots with
  `keyframeAnimator(initialValue:trigger:)` keyed by the one-shot id; the connecting loop with
  `keyframeAnimator(..., repeating: true)` swapped for a static view when `looping` is false.
- Reduce Motion (`@Environment(\.accessibilityReduceMotion)`): crossfades only, as the spec says.
- A one-shot that arrives while another runs: keep only the newest, enter it with a 120 ms
  crossfade (spec risk 1).
- Jade `#30D5B0` lives in `NotchTheme` (e.g. `NotchTheme.vpnJade`), not inline; the alert uses
  `theme.error` (it follows the colour-blind palette).

### A6. The ear (`Views.swift`, `NotchSurface.swift`, `NotchController.swift`)
- `let vpnLook = VPNEar.look(modules.vpn.status, mode: settings.mode, at: modules.vpn.now)`.
- `lockShown = timerHere && vpnLook != nil && (mode == .collapsed || (mode == .peek && surface.wingSide <= WingMetrics.markWidth + 0.5))`
  (the timer ear's rule: it waits while the wings' long text is out).
- Anchor: `windowW / 2 + g.notchWidth / 2 + (mode == .peek ? surface.wingSide : 0) +
  (spotifyRightShown ? NotchMetrics.earWidth(full: modules.earsFull || !g.hasNotch) : 0) -
  SpotifyEars.overlap`, where `spotifyRightShown = spotifyShown && !earShown`. Visible width 22,
  plus the 10 pt overlap under its neighbour; only the outer-bottom corner rounded (r 9,
  continuous) when it is the outermost piece.
- The timer ear moves 22 pt out while the lock shows (its anchor adds 22).
- Transition: `earTransition(fromLeft: true)` with
  `.animation(Motion.reduce ? Motion.crossfade : Motion.wings, value: lockShown)`.
  Steady lock in Quiet/Meeting and at launch: it just appears this way (no click).
- Tap: `actions.expand(g.displayID)`. Accessibility label: the footer's unrevealed line
  ("VPN connected · since 09:41").
- `NotchSurface.hitRects`/`isLive`: a `vpnEar: CGFloat` parameter (22 or 0) adding a rect right of
  the notch (after Spotify's right ear / the wings' mark), before the timer ear's; update both
  callers in `NotchController` (`updatePointer` and the click path around `isLive`), and add 22 to
  the timer ear rect's `minX` when the lock shows.

### A7. The open panel (`Views.swift`, `ExpandedViews.swift`)
- `let footer = VPNFooter.make(modules.vpn.status, revealed: ui.vpnRevealed, at: modules.vpn.now)`.
- Footer (spec `hover_panel` 4): centred line, lead semibold in the tone's colour (jade,
  white 0.62, error, tertiary), details regular tertiary, `monospacedDigit`; at most panel width
  minus 40, tail ellipsis. It is a plain Button toggling `ui.vpnRevealed`. Bottom padding grows
  from 12 to 32 pt while it shows. The connecting footer ticks once a second only while the
  panel is open (a `TimelineView(.periodic(from:by: 1))` around that line alone).
- Rim and glow (spec `hover_panel` 1, 2): only for tone `.connected`, on the `IslandShape`,
  gradient stops from the band height and the current body height.
- Clasp (spec `hover_panel` 3): the same `Padlock` at 1.25x, outside the panel's clip, hanging on
  its bottom edge; a Button toggling `ui.vpnRevealed`, accessibility label "Show which VPN"; add
  its rect to the expanded `hitRects`. The clasp plays the same one-shots as the ear in Normal;
  in Quiet and Meeting it crossfades (160 ms).
- Opening the panel calls `markSeen()` (A3).

### A8. The sender script (`hooks/claude-notch-vpn.sh`, new, mode 755)
```
#!/bin/bash
# ClaudeNotch VPN sender: claude-notch-vpn.sh <connecting|connected|failed|disconnected> [name] [reason]
# Exit 0: the app showed it. 1: it did not (no app, the VPN module off, a refused report). 2: bad arguments.
set -u
SOCK="${CLAUDE_NOTCH_SOCK:-$HOME/Library/Application Support/ClaudeNotch/notch.sock}"
```
- 1 to 3 arguments, else exit 2; `$1` exactly one of the four states, else exit 2.
- `clean <value> <max>`: control bytes 0x01 to 0x1F and 0x7F become spaces
  (`LC_ALL=C tr '\001-\037\177' ' '`), then cut to `<max>` characters with `local LC_ALL=en_US.UTF-8`
  set before `${v:0:$max}` (characters, not bytes), then JSON-escape `\` and `"`
  (`${v//\\/\\\\}`, `${v//\"/\\\"}`). name max 40, reason max 80. Omit a key whose value is
  empty.
- `[ -S "$SOCK" ] || exit 1`.
- `code="$(printf '%s' "$body" | curl -s -o /dev/null -w '%{http_code}' --unix-socket "$SOCK"
  --connect-timeout 1 --max-time 3 -X POST -H 'Content-Type: application/json' --data-binary @-
  http://localhost/vpn 2>/dev/null)" || exit 1`; `case "$code" in 2??) exit 0 ;; *) exit 1 ;; esac`.
- Prints nothing. Never `eval`, never `sh -c`, never passes arguments to anything but `printf '%s'`.

### A9. Installing the sender
- `scripts/build-app.sh`: add `"$ROOT/hooks/claude-notch-vpn.sh"` to the `cp` into `Resources/`.
- `install.sh`, hooks step: copy `$RES/claude-notch-vpn.sh` to `$SUPPORT` the same atomic way as
  `claude-notch-hook.sh` (tmp file, `chmod 755`, `mv -f`). Also when `--no-hooks`? No: only with
  hooks, like its siblings.
- `HookInstaller`: `static var vpnSenderCopy` (folder + "claude-notch-vpn.sh"),
  `bundledVPNSender`; `install()` copies it with the hook; `refreshCopy()` refreshes it when it
  exists, and installs it when the hook copy exists but the sender does not (an update from a
  version without it); `uninstall()` removes it.

### A10. Strings (`Resources/Localization/{en,tr}.lproj/Localizable.strings`)
Add to both tables (en = the key):

| Key | Turkish |
|---|---|
| `VPN` | `VPN` |
| `VPN connected` | `VPN bağlı` |
| `since %@` | `%@ itibarıyla` |
| `VPN connecting…` | `VPN bağlanıyor…` |
| `VPN didn't connect` | `VPN bağlanamadı` |
| `VPN dropped at %@` | `VPN %@ saatinde koptu` |
| `no reason given` | `neden belirtilmedi` |
| `VPN state beside the notch` | `Çentiğin yanında VPN durumu` |
| `<info>` (A4) | `VPN bağlıyken çentiğin yanında küçük bir kilit; bağlanınca, koptuğunda ya da bağlanamadığında kısa bir hareket. Her VPN uygulamasıyla çalışır; ağ üzerinden hiçbir şey gönderilmez. Hangi VPN olduğunu görmek için paneldeki kilide tıklayın.` |
| `Show which VPN` | `Hangi VPN olduğunu göster` |

`LocalizationTests` keeps both tables in step; `VPNStringsTests` checks these keys.

### A11. Docs
- `docs/FEATURES.md`: a "VPN" section: what shows in each mode, the sender's usage and exit
  codes, a caller example (`claude-notch-vpn.sh failed "Work VPN" "login rejected" || osascript …`
  is the caller's own business; the app itself never runs anything), and that nothing is polled
  or sent over the network.
- `README.md` / `README.tr.md`: one line in the feature list.
- Optional ADR `docs/adr/0002-vpn-state-from-interface-events.md`: why events plus a sender, not
  polling or pinging.

## 4. Files

New: `Sources/ClaudeNotchCore/VPN.swift` (declared), `Sources/ClaudeNotch/VPNWatcher.swift`,
`Sources/ClaudeNotch/VPNMonitor.swift`, `Sources/ClaudeNotch/VPNViews.swift`,
`hooks/claude-notch-vpn.sh`, `Tests/ClaudeNotchCoreTests/VPNTests.swift` (written),
`Tests/ClaudeNotchCoreTests/VPNSenderScriptTests.swift` (written).

Changed: `RequestRouter.swift` (route; the property is declared), `HTTP.swift` (503 reason),
`NotchLogic.swift` (`ModuleNote.Source.vpn`, done), `WingViews.swift` (`.vpn` tint, done),
`ModuleCenter.swift`, `NotchSettings.swift`, `NotchController.swift`, `NotchSurface.swift`,
`NotchUIState.swift` (`vpnRevealed`, `vpnOneShot`), `NotchTheme.swift` (jade), `Views.swift`,
`ExpandedViews.swift`, `SettingsWindow.swift`, `QuickSettingsView.swift`, `HookInstaller.swift`,
`AppDelegate.swift`, `scripts/build-app.sh`, `install.sh`, both `Localizable.strings`,
`docs/FEATURES.md`, the READMEs.

Not touched: `Package.swift` (SystemConfiguration is a system framework; `import
SystemConfiguration` in the app target links it).

## 5. Tests

Run: `swift test --filter ClaudeNotchCoreTests.VPN` (89 tests; 73 fail before the
implementation, the 16 that pass are guards that the stubs satisfy by doing nothing, such as
"a bad body is rejected").

`Tests/ClaudeNotchCoreTests/VPNTests.swift`:
- `VPNModuleTests`: key, on by default, stored values.
- `VPNInterfaceRuleTests`: tunnel names (utun, ipsec, ppp, tun, tap yes; en0, lo0, bridge0, awdl0,
  llw0, gif0, stf0, anpi0 no); link-local IPv6 (fe80 to febf, scope suffix, case); link-local-only
  utun is not a VPN; IPv4 without IFF_UP (or without IFF_RUNNING) is not; utun UP+RUNNING with
  IPv4 is; a global IPv6 counts; ppp/ipsec/tun/tap count; en0 never; IPv4 first then numeric
  order; the service name attached.
- `VPNServiceNamesTests`: mapping, cleaning and cutting, smaller id wins.
- `VPNTextTests`: whitespace controls, other controls, ESC, bidi, zero-width, NEL, U+2028,
  Turkish letters kept, empty.
- `VPNReportTests`: every state, name and reason, bad state (unknown, case, padding, number,
  null, missing), missing or malformed body (empty, null, array, fragment, broken JSON, form
  text), oversized body, wrong types, 40/80 limits in characters, control characters stripped,
  shell text kept as plain text.
- `VPNRouteTests`: 200 and the handler gets the report; 503 when the module is off or there is
  no handler; 400 for invalid reports and the handler is not called; GET is 404; the 503 reason.
- `VPNTrackerTests`: timings; launch with a tunnel (connected, no moment); launch without;
  400 ms debounce; a tunnel gone within the debounce; down/up within 2 s is no change; down for
  2 s is a drop dated to when it went; dropped lingers 10 min then off (wakes at +3 s and +600 s);
  connecting then the tunnel clicks; repeated connecting / connected is one moment; the
  connecting loop wake at 60 s; sender connected trusted until the watcher changes; sender
  disconnected trusted while the tunnel lingers; sender connected cancels a pending connect;
  failed with and without a reason, until seen; a new failure is unseen again; the next event
  clears a failure; a tunnel after a failure connects; disconnected after a failure / when off /
  while connecting; failed while connected; connecting during the flap window; a late call
  commits what was due first; name priority; the sender's name forgotten when off; an address
  change is no moment.
- `VPNEarTests`: the steady lock in every mode; no ear when off; connecting in Normal only and the
  loop stops at 60 s; dropped in Normal only for 3 s; the red lock in Normal only, until seen.
- `VPNMomentTests`: Normal only; the failed wing note (source, title, subtitle, id, validity);
  "no reason given"; no note for the other moments.
- `VPNFooterTests`: clock (24 h, time zones); connected plain and revealed; unknown parts left
  out; connecting counts up; failed with and without a reason; dropped for 10 min; off.

`Tests/ClaudeNotchCoreTests/VPNSenderScriptTests.swift` (runs the real script against a real
`SocketServer` on a scratch socket, HOME set to a scratch folder):
- `VPNSenderScriptTests`: executable; accepted report exits 0, prints nothing, sends
  `POST /vpn` JSON; every state and a reason, each parseable by `VPNReport.parse`; 503 and 400
  exit 1; no socket, a plain file, a stale socket (bound, not listening) exit 1; bad arguments
  exit 2 and send nothing; arguments are never evaluated (`$(…)`, backticks, quotes, backslash
  arrive literally, no file is created); long values cut to 40/80 and control characters turned
  into spaces; `build-app.sh` and `install.sh` ship it.
- `VPNStringsTests`: the VPN keys exist in the en and tr tables.

App layer (no unit tests possible without the window server; check by hand and with the e2e
driver, `Tests/e2e/drive.py`, through `/debug/state`):
1. Connect and disconnect a real VPN: steady ear appears after the click, dropped plays 2 s
   after the tunnel goes, the ear leaves 3 s later.
2. `hooks/claude-notch-vpn.sh connecting "Work VPN"`, then `failed "Work VPN" "login rejected"`:
   loop, shake, wing "VPN didn't connect / login rejected" after 0.7 s, red ear until the panel
   is opened.
3. Quiet and Meeting (Quick settings Mode): no moments, no wing, the steady ear still shows.
4. Panel: rim, glow, clasp, "VPN connected · since HH:mm"; click toggles name and address.
5. Turn the module off: the ear goes; the sender exits 1.
6. Reduce Motion on: crossfades only.
7. Crowded right side (Spotify + timer + wings mark + lock): nothing overlaps status items
   (spec risk 3; check on a real machine).

At the end run the whole suite once (`swift test`) and report its time.
