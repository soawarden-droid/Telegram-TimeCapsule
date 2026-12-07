# Time Capsule — implementation notes (Telegram Android sketch)

Design-level sketch only. No code here was compiled or apply-verified against
the Telegram source; this maps the feature onto the client's known seams so a
real implementation can start from the right places.

## User flow

1. Long-press Send (same menu that already offers "Schedule message") →
   new entry **Send as Time Capsule**.
2. Frosted bottom sheet: message preview, quick chips (Tomorrow / In a week /
   custom), date + time rows, hint text field, "Let me cancel before it
   opens" toggle, **Seal the capsule** button.
3. Capsule message appears in the chat for both sides: sealed card with hint,
   live countdown, progress bar, opening date. Chat list shows a capsule
   badge (hourglass + days left) on that dialog.
4. At unlock time: card flips to the revealed message with a sparkle
   animation; both sides get a notification ("Time Capsule opened").

## Data model

A capsule is a message plus metadata:

```
capsule {
  unlock_at        : int64   // unix seconds, UTC
  hint             : string? // shown on the sealed card, max ~64 chars
  cancellable      : bool    // sender may delete before unlock
  sealed_at        : int64
  state            : sealed | opened | cancelled
}
```

The payload (text / photo / voice) is stored like a scheduled message until
unlock; only `hint`, `unlock_at`, and `sealed_at` need to reach the receiver
early so the countdown can render. Two server shapes are possible:

- **Server-held payload** (like scheduled messages today): simplest, reuses
  existing infrastructure; the server releases the payload at `unlock_at`
  and pushes the "opened" update. The receiver's client renders the sealed
  card from metadata alone.
- **Client-held encrypted payload**: payload ships immediately, encrypted
  with a key the server releases at unlock time. Stronger privacy story,
  more moving parts (key escrow, multi-device). Not required for v1.

## Client seams (Android)

- **Send menu**: the long-press-send popup that hosts "Schedule message"
  gains a "Send as Time Capsule" row; opens the creation sheet (new
  `TimeCapsuleSheet` bottom sheet, Liquid Glass styling).
- **Message rendering**: a new cell type beside the existing message cells
  (`ChatMessageCell` family) — `TimeCapsuleCell` draws the gradient-ring
  card, countdown (updated by a 1 s ticker only while visible), progress
  bar, and the opened state. Countdown text must use tabular numerals to
  avoid layout jitter.
- **Chat list**: dialog cell gains an optional capsule badge when the last
  message (or any unopened capsule) exists in that dialog; tapping the
  badge scrolls to the capsule.
- **Notifications**: at unlock, a local notification if the app is running,
  plus the server push that already accompanies message delivery. The
  "opened" state must sync across devices like a message edit.
- **Storage**: capsule metadata cached with the message in the local
  messages database; no separate table needed if stored as message params.

## Edge cases

- **Timezone**: `unlock_at` is absolute (UTC). The sheet shows the sender's
  local time; the receiver's card shows the date in *their* timezone
  ("Opens 19 Dec · 09:00" may read "Opens 19 Dec · 11:30" abroad). The
  countdown itself is timezone-free.
- **Sender cancels**: only if `cancellable` was set; cancellation deletes
  the capsule for both sides (like deleting a message) and the card is
  replaced by nothing — no "cancelled" tombstone, to keep the surprise
  clean. If not cancellable, the sender cannot delete it either; that is
  the point of sealing.
- **Receiver offline at unlock**: payload release is server-side, so the
  opened message simply arrives on next sync; the animation plays on first
  view if the capsule was sealed when last seen.
- **Groups**: allowed; everyone sees the same countdown. Only the sender
  can cancel (if enabled). Admins can delete like any message.
- **Editing**: sealed capsules cannot be edited — by design. The sheet
  warns once: "Once sealed, the message cannot be changed."
- **Clock skew**: countdown uses server time offset already maintained by
  the client; unlock is decided server-side, never by the device clock.
- **Limits**: unlock at most, say, 5 years out; one hint line; capsule
  counts toward media storage only after opening (payload held like a
  scheduled message before that).

## Honest limits of this package

Mockups, demo, and video are original design work drawn for this proposal.
No Telegram source was modified, built, or tested for this package; the
seams above are named from the client's public architecture, and a real
implementation would need server support for holding and releasing the
payload, which only Telegram can ship.
