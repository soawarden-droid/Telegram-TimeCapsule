# For bugs.telegram.org — Suggestions

**Title:** Time Capsule: send a message that stays sealed until a date you choose

**Body:**

Schedule-send hides a message until it fires. I would love the opposite:
a **Time Capsule** that the receiver sees immediately — sealed, with a live
countdown — and that unlocks itself on the day the sender chose.

**How it would work:**

- Write a message, photo, or voice note, then long-press Send →
  **Send as Time Capsule**.
- Pick the unlock date and time, add an optional hint shown on the capsule
  ("For your birthday"), and choose whether the sender may cancel before
  it opens.
- The receiver sees a sealed capsule card in the chat: hint, countdown
  ("12 days · 04:12:33"), progress bar, and the opening date. The chat list
  shows a small capsule badge with the days left.
- On the day, the capsule opens with an animation and a notification for
  both sides. The message then behaves like a normal message.

**Why:** birthday and anniversary letters written early but delivered exactly
on time; a note to your future self in Saved Messages; a team announcement
sealed until launch day. The countdown itself is the gift — anticipation
that schedule-send cannot create, because nobody knows it is coming.

The content can stay end-to-end protected the same way scheduled messages
are handled today; the capsule metadata (hint, unlock time) is all the
receiver's client needs to render the countdown.

I made a small proof package with design mockups in the current Liquid Glass
style, an interactive demo, a short video, and implementation notes:
https://github.com/soawarden-droid/Telegram-TimeCapsule

Some words deserve to arrive exactly on time. I would love to see Time
Capsule in the official app one day.
