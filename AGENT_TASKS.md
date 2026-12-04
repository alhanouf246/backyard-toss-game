# Agent Implementation Tasks: Backyard Toss

1. **Setup Single-File Boilerplate & Responsive Canvas**
   * *Task:* Create `index.html` with embedded CSS and JS, scaling a 16:9 `<canvas>` cleanly across desktop and mobile screens without overflow.
   * *Acceptance Check:* Open `index.html` on desktop and mobile; canvas fits cleanly with zero scrollbars.

2. **Implement State Machine & 3-Turn Match Loop (No Reload)**
   * *Task:* Build states (`TITLE`, `PLAN_CAT`, `PLAN_DOG`, `REVEAL_THROW`, `GAMEOVER`, `CREDITS`) and `resetGame()` resetting damage scores and turn counters (`1/3`) without `location.reload()`.
   * *Acceptance Check:* Complete 3 turns, reach Game Over, click Restart; match resets instantaneously to Turn 1 without reloading.

3. **Render Original Backyard Scene & Characters**
   * *Task:* Draw the sky, grass, wooden fence, central bush obstacle, ear-notched black-and-white tuxedo cat (left), and brown floppy-eared dog (right) using Canvas 2D shapes.
   * *Acceptance Check:* Cat's left-ear notch, dog, and central bush are clearly rendered and distinct.

4. **Build Secret Lateral Step & Aiming System (Cat Phase)**
   * *Task:* During `PLAN_CAT`, allow moving the cat slightly left, center, or right on the fence and adjusting throw angle/power via keyboard (`A/D`, `W/S`, `Space`) or touch/mouse buttons + drag.
   * *Acceptance Check:* Cat shifts between 3 fence positions and adjusts aim arc before clicking/pressing Lock Move.

5. **Implement Hidden Opponent Planning (`PLAN_DOG` Phase)**
   * *Task:* Conceal the dog's chosen step position and aim vector behind a "Secret Planning" indicator while AI (or Player 2) locks in its move.
   * *Acceptance Check:* Player 1 cannot see which direction the dog stepped or aimed until both moves are locked.

6. **Execute Reveal & Alternating Throw Sequence**
   * *Task:* In `REVEAL_THROW`, reveal both characters' chosen positions, launch the cat's fish projectile first, then launch the dog's rubber bone projectile using gravity and wind physics.
   * *Acceptance Check:* Both projectiles arc across the screen sequentially and collide accurately with the bush or characters.

7. **Track Total Damage Dealt & 3-Turn Win Logic**
   * *Task:* Display `Cat Damage Dealt` vs. `Dog Damage Dealt` and current Turn (`1/3` to `3/3`). After Turn 3 finishes, compare total damage to declare Winner, Loser, or Sudden Death.
   * *Acceptance Check:* Landing hits increases total damage dealt; after 3 throws each, the higher damage scorer wins.

8. **Add Wind Variation Across Turns**
   * *Task:* Update wind speed/direction at the start of each turn and display a clear wind arrow indicator on the HUD.
   * *Acceptance Check:* Wind indicator updates each turn and visibly curves projectiles mid-air.

9. **Add Audio & Visual Feedback ("Juice")**
   * *Task:* Implement Web Audio API sound effects (lock-in click, throw whoosh, hit bonk, victory fanfare) plus floating damage numbers and hit flashes.
   * *Acceptance Check:* Locking moves and landing hits trigger distinct sounds and visual damage popups.

10. **Build Credits Screen & Accessibility Controls**
    * *Task:* Add a Credits screen stating `"Made with AI: Gemini"` detailing human design vs. AI code, plus on-screen touch buttons for Left/Right step and Lock Move.
    * *Acceptance Check:* Credits screen opens from Title and displays attribution; full match is playable via mouse/touch alone.