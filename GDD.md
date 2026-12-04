# Game Design Document: Backyard Toss (Cat vs. Dog)

## 1. Concept & Originality
A 2D turn-based tactical trajectory duel set in a sunny suburban backyard. The player controls an ear-notched tuxedo cat on a wooden fence on the left, facing off against a neighborhood dog on the right. Before each throw, both characters secretly choose a lateral dodge step (left/right) and aim their shot without the opponent seeing their choice. All visuals, synthesized Web Audio effects, and characters are 100% original.

## 2. Core Gameplay Loop (3 Turns per Match)
1. **Secret Planning (Cat):** Player shifts slightly left/right on the fence and sets throw angle & power while the dog's move remains hidden.
2. **Secret Planning (Dog / AI or P2):** Opponent secretly shifts left/right and locks in their throw trajectory unseen by the cat.
3. **Simultaneous Reveal & Throw:** Both positions are revealed, and the cat and dog take turns launching their projectiles (fish vs. rubber bone) over the central backyard bush.
4. **Score & Win Check:** After 3 throws each, whoever dealt more total damage wins the match.

## 3. Controls (Cross-Platform)
* **Desktop (Keyboard):** `Left/Right` (`A/D`) to pick secret step position; `Up/Down` (`W/S`) to adjust aim angle; `Q/E` for power; `Enter` or `Space` to lock in choice.
* **Mobile / Mouse (Touch & Click):** Tap Left/Right step buttons, drag on the left side to aim angle & power, and tap **"Lock Move"** to confirm.

## 4. Win & Lose Conditions
* **Win Match:** Deal more total damage to the dog across 3 throws than the dog deals to the cat.
* **Lose Match:** Receive more total damage from the dog across 3 throws (ties trigger a Sudden Death 4th throw).
* **Game Flow:** Title Screen → Turn 1–3 (Secret Plan → Reveal & Throw) → Match Result Screen → Instant Restart (no page reload).

## 5. Core Tuning Numbers
1. **Match Length (`3 Throws per Side`):** Keeps every match brisk (~45–60 seconds) while making each secret dodge step high-stakes.
2. **Gravity (`0.35 px/frame²`) & Base Power (`8–22`):** Balanced so a 45° arc clears the central bush cleanly while lateral steps (`±45 px`) meaningfully dodge predicted shots.
3. **Hit Damage (`25 DMG` body hit, `40 DMG` direct center hit):** Rewards accurate prediction of where the opponent stepped during the hidden planning phase.

## 6. Scope: MVP vs. Stretch Goals
* **MVP (v1):** Procedural 2D backyard art (notched-ear tuxedo cat, floppy-eared dog, fence, center bush), 3-turn counter, hidden position + aim selection phase, reveal & alternating throw execution, damage tracker, keyboard + touch support, and Credits screen.
* **Stretch (Post-Playtest Polish):** Dotted trajectory preview arc during planning, "Fog/Curtain" visual hiding effect during secret selection, screen shake on impact, and optional 2-Player pass-and-play mode alongside VS AI.