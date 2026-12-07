# Time Capsule — a feature concept for Telegram

![A sealed Time Capsule in chat, counting down to a birthday](screenshot-capsule-chat.png)

**Write it today. They see it today — but it only opens on the day you choose.**

Schedule-send hides a message until it fires. A Time Capsule does the opposite:
the receiver immediately sees a beautiful sealed capsule in the chat, with a
live countdown — *"Opens in 12 days · on her birthday"* — and the message
unlocks itself, with an animation and a notification, exactly on the chosen
day.

## How it works

1. Write a message, photo, or voice note as usual.
2. Long-press Send (or tap the hourglass) → **Send as Time Capsule**.
3. Pick the unlock date and time, add an optional hint shown on the capsule
   (*"For your birthday"*), and choose whether you may cancel before it opens.
4. The capsule lands in the chat, sealed, with a live countdown and progress bar.
5. On the day, it opens with a sparkle animation and a notification — for both sides.

![Creating a Time Capsule](screenshot-create-sheet.png)

## Why

- **Birthday and anniversary letters**, written when you feel them, delivered
  exactly on time — even if you are travelling, busy, or offline that day.
- **A note to your future self** in Saved Messages: seal today's goals, open
  them in a year.
- **Team announcements** sealed until launch day, visible as a countdown that
  builds anticipation instead of a surprise nobody expected.
- The countdown is the feature: anticipation is a gift schedule-send cannot give.

![The unlock moment](screenshot-unlock.png)

![Capsule badge in the chat list](screenshot-chatlist.png)

## Try it

- **`demo.html`** — interactive mockup. Type a message, seal it, then
  fast-forward time and watch it open. Works offline, no dependencies.
- **`demo-video.mp4`** — 26-second walkthrough of the full flow.

## Design

Mockups follow Telegram's current Liquid Glass language: frosted translucent
panels, floating glass navigation, large corner radii, pill labels, gradient
accents, and a capsule card with a gradient ring and soft glow. All artwork
was drawn programmatically for this proposal; names and messages are fictional.

## Status — honest

This is a **feature proposal package**: design mockups, an interactive demo, a
video, and implementation notes (`PATCH-NOTES.md`) sketching how it could be
built in Telegram Android. It is **not** an official Telegram feature, not a
compiled build, and not affiliated with Telegram. The suggestion text ready
for [bugs.telegram.org](https://bugs.telegram.org) is in `SUGGESTION-POST.md`.

## Files

| File | What it is |
|---|---|
| `demo.html` | Interactive demo (offline, single file) |
| `demo-video.mp4` | 26 s walkthrough video, 1080×1920 |
| `screenshot-capsule-chat.png` | Sealed capsule in chat |
| `screenshot-create-sheet.png` | Creation sheet with date picker |
| `screenshot-unlock.png` | The unlock moment |
| `screenshot-chatlist.png` | Chat list with capsule badge |
| `SUGGESTION-POST.md` | Ready-to-post suggestion text |
| `PATCH-NOTES.md` | Implementation sketch for Telegram Android |
