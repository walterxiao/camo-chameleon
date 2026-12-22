# 🦎 Camo Chameleon

A paint hide-and-seek party game that runs in the browser — made for
family game night (ages 8+). Original game inspired by the
camouflage hide-and-seek genre; all code and art are original.

**Everyone plays on their own phone/tablet/computer.** One person
makes a game and shares the join link (or the 5-letter code);
everyone else joins from their own browser. No app, no account.

## How to play

1. **🎨 Paint!** (40s) — Hiders paint their paper-thin white cutout body
   (front and back!) to match
   the room. Tap **✨ Match where I stand!** and the game picks the
   colors for you, or tap big color swatches + a pattern
   (⬛ solid, 🌓 two-tone, 🦓 stripes, 🐆 spots).
2. **🙈 Hide!** (20s) — Run to a good spot and press right up
   against the wall or furniture (no gap — paper-thin!), pick a pose
   (🧍 stand / 🧎 crouch / 🛌 lie down flat like a sheet
   of paper), and freeze.
   The emoji meter tells you how hidden you are:
   🦎 invisible! 😎 sneaky 🙂 OK 😬 easy to see 😱 SO visible!
3. **🔍 Seek!** (90s) — The seeker (orange cap 🧢) runs around and
   taps the big **👉 TAG!** button when close to a hider
   (or taps right on the hider). Missed? Just a little dizzy 😵 —
   no big penalty.
4. **🦠 Caught = seeker!** (default Infection mode) — nobody sits
   out bored. Classic mode (caught players watch as ghosts 👻) is a
   host option in the lobby.

🏆 Scoring: +1 point for every second you stay hidden, +50 for
surviving the whole round, +50 for each person you find.
The seeker job rotates every round so everyone gets a turn.
3 or 5 rounds, then a winner screen 👑.

## Controls

- **Phone:** big joystick (bottom-left) to move, drag the screen to
  look around, big buttons on the right. Camera follows behind you
  automatically.
- **Computer:** WASD / arrow keys to move, drag mouse to look,
  `Space` = TAG, `P` = change pose.

## Maps

- 🏠 **Cozy House** — sofa, bookshelves, TV, bed, colorful walls
- 🌻 **Sunny Garden** — trees, hedges, flower beds, a pond
- 🎨 **Art Studio** — easels, paint-splash canvases, crates

## Bots 🤖

Short on players? The host can add bot friends (Congee, Noodle,
Ayako…) in the lobby. Bot hiders sneak to a hiding spot and paint
themselves to match it (not perfectly — kids can spot them!).
Bot seekers wander and look around: **good camouflage really works
on them** — a well-matched, frozen hider is very hard for a bot to
notice, while a white paper man running around gets spotted fast.
Bots are gentle and a bit slow, on purpose.

## Multiplayer notes

- Real multiplayer across devices: positions, poses, paint, tags
  and scores sync through Firebase Firestore (same project as the
  family's Taboo/UNO games; rooms live under `CAMO-<code>`).
- Joining mid-round? You watch as a ghost 👻 and play next round.
- Closed your tab? Reopen the link and tap **↩️ Back to game** —
  your paint, pose and score are still there.
- If the host's phone dies, the next player automatically becomes
  host and the game (and bots) keep going.
- Works on hotel Wi-Fi: position updates are small and throttled,
  remote players are smoothed/interpolated.

## Hosting

Static site — `index.html` only (Three.js loads from CDN).
Deploy by uploading `index.html` + this README to a GitHub repo
root and enabling GitHub Pages (main branch / root), same as the
Taboo and UNO games.
