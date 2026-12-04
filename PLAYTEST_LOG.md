# Playtest & Fix Log: Backyard Toss

## Testers
* **Tester 1 (Self / Designer):** Tested desktop keyboard controls (`A/D`, `W/S`, `Space`), trajectory physics over the central bush, and match pacing across 3 turns.
* **Tester 2 (Roommate / Peer):** Tested mouse/touch drag aiming on laptop trackpad, readability of the hidden planning phase, and overall game feel without prior instructions.

---

## Iteration Cycle 1: Trajectory Prediction Arc
* **Tester & Observation:** Tester 2 struggled during Turn 1 and Turn 2 to clear the central backyard bush because the short straight aim line did not reflect gravity drop or wind drift.
* **Single Problem Targeted:** Lack of visual trajectory feedback while aiming.
* **Fix Implemented:** Replaced the straight dashed line with a physics-based dotted trajectory preview arc (plotting the first 18 physics frames accounting for `GRAVITY` and `wind`).
* **Visible Before → After:**
  * *Before (v1):* A rigid straight pointer extending from the cat, leading to frequent accidental bush collisions.
  * *After (v2):* A curved dotted arc that bends dynamically with angle, power, and wind, making shots intuitive while still requiring skill.

---

## Iteration Cycle 2: 2-Player Pass-and-Play Mode & Reveal Callouts
* **Tester & Observation:** Tester 1 noted that the hidden planning phase is even more exciting against a human opponent, and both testers wanted clearer feedback on which direction the dog stepped when the curtain lifted.
* **Single Problem Targeted:** Single-mode limitation (AI only) and subtle lateral reveal feedback.
* **Fix Implemented:** Added a mode toggle on the Title Screen (`1P vs AI` and `2P Pass & Play`) allowing Player 2 to secretly pick Left/Center/Right and aim for the dog, plus a clear callout banner (`"Dog Stepped LEFT/RIGHT!"`) upon reveal.
* **Visible Before → After:**
  * *Before (v1):* Only AI opponent supported; dog's position shift had to be noticed visually without text confirmation.
  * *After (v2):* Supports both solo vs. AI and local 2-player tactical duels, with explicit reveal callouts confirming each side's secret step.

---

## Iteration Cycle 3: Impact "Juice" (Screen Shake & Particle Bursts)
* **Tester & Observation:** Tester 2 remarked that landing a direct hit on the dog felt slightly flat visually despite the sound effect and floating damage text.
* **Single Problem Targeted:** Weak visual impact feedback ("juice") on successful projectile hits.
* **Fix Implemented:** Added a decaying camera screen-shake effect (`shakeTimer`) and an 18-particle burst animation whenever a fish or bone lands a hit, alongside higher-contrast HUD badges.
* **Visible Before → After:**
  * *Before (v1):* Projectiles simply disappeared on contact with floating text.
  * *After (v2):* Hits trigger a punchy screen shake, colorful impact sparks, and `CRIT +40 DMG!` popups for critical center hits.

---

## Iteration Cycle 4: Mobile Portrait & Landscape Layout Fix
* **Tester & Observation:** Tester 1 tested the deployed GitHub Pages link on an iPhone and found that the floating bottom control bar overlapped and got clipped in landscape mode, forcing constant screen rotation between aiming and tapping the throw button.
* **Single Problem Targeted:** Mobile viewport clipping and awkward portrait-to-landscape orientation switching.
* **Fix Implemented:** Moved `#tacticalBar` out of the canvas overlay into a docked flex container (`#appWrapper`) below the canvas with `100dvh` responsive sizing and enabled full-canvas touch drag aiming, keeping all controls visible in both portrait and landscape orientations.
* **Visible Before → After:**
  * *Before:* Control buttons were pinned inside the canvas frame and clipped on mobile screens, requiring device rotation mid-turn.
  * *After:* Game canvas and step/throw buttons stack cleanly on one screen with zero rotation needed on phones.
