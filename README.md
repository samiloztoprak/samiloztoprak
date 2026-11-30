# Şamil Öztoprak

**Gameplay Programmer** · Unreal Engine 5 & C++ · Unity & C#
Istanbul, Turkey · [samiloztoprak@gmail.com](mailto:samiloztoprak@gmail.com) · [LinkedIn](https://www.linkedin.com/in/samiloztoprak)

I have 5 years of professional experience building gameplay systems in Unreal Engine 5 with C++ and Blueprints. My main areas are combat and melee systems, AI navigation and movement, physics-based hit reactions and game feel. Now I am also building mobile puzzle games with Unity and C#.

---

## Featured Work

### SmoothPath — AI Path Smoothing Plugin (UE5 / C++)
**[View on Fab](https://fab.com/sellers/SamilOztoprak)**
<img width="1280" height="720" alt="smoothpath_banner" src="https://github.com/user-attachments/assets/9766a3ec-85cc-45a4-b4cb-991fb74ade33" />

My own plugin, published on Fab. I designed and wrote everything myself.

- Overrides Unreal's navmesh pathfinding (`FNavMeshPath`, `ARecastNavMesh`)
- Custom funnel algorithm with offset parameters
- Catmull-Rom spline processing, so AI characters follow smooth paths instead of sharp corners

### Black State — Motion Blur Game Studio (UE5 / C++)
**[Watch the trailer](https://www.youtube.com/watch?v=FJP2comhcN8)**
<img width="1280" height="720" alt="blackstate_takedown" src="https://github.com/user-attachments/assets/b2d34eb9-4f45-41ae-9fce-d9686cf94a5d" />

Team project. I worked on it for 5 years, first as Gameplay Programmer, then as Mid Game Developer. My main systems:

- Asynchronous melee and takedown system
- Physics-based hit reactions with the Physical Animation Component
- Flying AI movement and AI steering behaviors
- Sequencer-driven camera work for takedowns
- Many gameplay features: weapons, movement abilities (vault), doors and interactions

### Circus Royale — Match-3 Puzzle Game (Unity / C#)

**[See Repository](https://github.com/samiloztoprak/match3)**

<img width="400" alt="Circus Royale gameplay" src="https://github.com/samiloztoprak/match3/raw/main/ProjectExternal/readme/bomb.gif" />

A 100-level, circus-themed match-3 for Android, built around a pure C# core to keep the architecture clean and testable.

- **Pure C# core, zero Unity references** — every match, cascade and special-piece interaction is covered by NUnit tests that run without opening the Editor
- Swap-based match-3 with Rockets, TNT, Propellers and Light Balls, plus all ten special-piece combinations and chain reactions
- **Command pattern with timed turn data**: each turn and every cascade it triggers is fully resolved in Core first, then replayed step by step by the Presentation layer with DOTween animations
- Layered boards with holes, boxes, locks, 2×2 cages, grass and collectible toys; goals and move budgets vary per level
- Hammer, Row, Column and Shuffle boosters, a star-powered reward wheel and a card-collection meta-game
- A custom in-editor Level Editor plus a seeded Level Generator, both backed by a bot that plays thousands of simulated turns per level to report win rate and star thresholds
- Levels 1–50 ship with the build; levels 51–100 and the card collection are delivered remotely through Firebase Hosting and Addressables
- Object pooling for pieces, effects and reward icons, plus a rewritten move-availability check that cut 7,904 per-turn allocations down to a local, collection-free check; a profiling pass (measured with the Unity Profiler) took gameplay from 30 FPS to a steady **60 FPS** on a mid-range Android device, with median GC.Collect time down from 4.7 ms to 1.5 ms

---

## Skills

**Languages:** C++, C#, Python
**Unreal Engine 5:** Gameplay Framework, Gameplay Ability System (GAS), Blueprints, AI / Navmesh, Sequencer, Physical Animation
**Unity:** C#, architecture separated from MonoBehaviour, NUnit / Unity Test Runner, Profiler, object pooling, DOTween
**Tools:** Visual Studio, Git, Perforce
