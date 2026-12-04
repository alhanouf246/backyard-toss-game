# One-Shot Build Evidence (`index_v1.html`)

## Exact Build Prompt Used
> Build a complete, single-file 2D HTML5 Canvas browser game named "Backyard Toss: Cat vs. Dog" inside `index_v1.html` with zero external assets (use procedural Canvas 2D vector drawings and Web Audio API sound effects). Implement the exact rules from our GDD:
> 1. **Screens & Flow:** Title screen, Active Gameplay, Game Over/Victory screen with an instant Restart button (no page reload), and a Credits screen stating "Made with AI: Gemini" and detailing human design vs. AI code.
> 2. **Characters & Setting:** Sunny backyard with wooden fence and central bush obstacle. On the left, a black-and-white tuxedo cat with a notched left ear; on the right, a brown floppy-eared dog.
> 3. **3-Turn Hidden Tactical Loop:** Each match lasts 3 turns (3 throws per side). Before each throw:
>    - **Cat Planning Phase (`PLAN_CAT`):** Player chooses a secret lateral step (Left, Center, or Right on the fence) and sets throw angle & power via keyboard (`A/D`, `W/S`, `Space`/`Enter`) or touch/mouse buttons + drag, then clicks "Lock Move".
>    - **Dog Hidden Planning Phase (`PLAN_DOG`):** Opponent secretly chooses a lateral step (Left, Center, or Right) and aim trajectory while concealed behind a "Secret Planning" curtain so the player cannot see where the dog stepped or aimed.
>    - **Reveal & Throw (`REVEAL_THROW`):** Both positions are revealed simultaneously, then the cat throws a fish and the dog throws a rubber bone sequentially using gravity (`0.35`) and wind physics.
> 4. **Scoring:** Track total damage dealt (`Cat Damage` vs. `Dog Damage`). After 3 turns, the side that dealt more total damage wins (ties trigger Sudden Death).

---

## Honest Note on What v1 Got Right and Wrong
* **What v1 Got Right:** The single-prompt build successfully created a working 3-turn tactical game with hidden lateral positioning (`Left / Center / Right`), secret planning curtains so neither side sees the opponent's step before the reveal, sequential fish/bone throws, damage tracking, full restart without page reload, and the required Credits screen.
* **What v1 Got Wrong / Needs Improvement:**
  1. **Aiming Prediction:** Players only see a short straight line, making it hard to judge how gravity and wind will curve the fish over the central bush during the 3 precious turns.
  2. **2-Player Pass-and-Play Option:** Currently the Dog is AI-only; adding a toggle for "1P vs AI" or "2P Pass & Play" makes the hidden Dog planning phase even more exciting for human testers.
  3. **Impact "Juice" & Visual Clarity:** When positions are revealed and a hit lands, adding screen shake, hit particles, and showing a brief "Dog Stepped Left/Right" indicator makes the outcome much clearer and more rewarding.