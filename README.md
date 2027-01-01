# Game development portfolio — Nika Cherkezishvili

**AI-assisted game development · Gameplay systems · Rapid prototyping**

[Portfolio, gameplay videos & CV](https://nika-cherkezishvili-portfolio.cuteaphid128.chatgpt.site) | [LinkedIn](https://www.linkedin.com/in/nika-cherkezishvili-b75922405/)

**[Watch my 72-second game development showreel](https://nika-cherkezishvili-portfolio.cuteaphid128.chatgpt.site/showreel.html)** — five playable games, original mechanics and AI-assisted production.

I am a fourth-year Information Technology student at BTU in Tbilisi, Georgia. I independently built five playable Roblox experiences during seven months of learning and development in 2026. Four of the projects were built during December 17–31, 2026. My contribution is concept creation, requirements, design decisions, AI-directed implementation, asset integration, playtesting and iteration; code and many assets are generated with AI rather than authored manually.

## Playable projects

| Experience | Approx. development time | Core focus |
|---|---:|---|
| [Double Cross](https://www.roblox.com/games/93859285929029/Double-Cross) | 4.5 months | Multiplayer arena combat, progression, collection and lobby |
| [Anime Pixel City](https://www.roblox.com/games/107027029734070/Anime-Pixel-City) | 3 days | Pixel-style city development and strategy combat |
| [Raft Raiders](https://www.roblox.com/games/96132126290560/Raft-Raiders) | 2 days | Raft-based strategy, opponent selection and rewards |
| [Living Shadow](https://www.roblox.com/games/85665977231601/LIVING-SHADOW) | 4 days | Form-based combat and original Echo mechanic |
| [Stretch: Grip & Climb](https://www.roblox.com/games/77748628869622/STRETCH-GRIP-CLIMB) | 4 days | Original physics-based limb locomotion |

Times are my own development estimates, not independent benchmarks. See the portfolio for recorded gameplay and additional project documentation.

## Selected case studies

### Living Shadow — recording and replaying player actions

**Design question:** How can a player plan actions during a short pause and use a separate replaying character to create combat opportunities?

My Echo concept pauses time for a five-second planning window, then returns to normal play and replays the recorded inputs through an Echo of the player. Combat progression includes six unlockable forms. The design separates the planning phase, recorded player inputs, and the execution phase. During development I use AI to explore implementation choices, then test the player-facing behavior and refine the mechanic.

**What this demonstrates:** original mechanics, reasoning about state transitions, timing, interaction design, rapid iteration, and communicating behavior requirements for AI-assisted implementation.

### Stretch: Grip & Climb — movement without a walking joystick

**Design question:** Can individually controlled, extendable limbs create locomotion, traversal and object interaction without conventional character movement?

Each limb can extend and attach to surfaces; the player moves their body by using the limbs. Large forces may break an attachment, greater extension reduces strength, and the limbs share a total stretch budget. Checkpoints structure progression. I tested mechanic concepts before committing to full implementation, including browser-based exploration and Roblox Studio validation.

**What this demonstrates:** constraint-driven interaction design, early feasibility testing, physics-based mechanics, and trade-offs between controllability, visual clarity and performance.

### Double Cross — learning end-to-end production

My first and largest project brought together multiplayer combat, progression, a polished lobby and asset production: 14 units, 66 skins, 100+ pins and six towers. I designed around a client/server split in which the server owns authoritative gameplay values and validation while clients handle visuals and input. Data persistence was included across my projects. The first project emphasized learning, iteration and redesign; later projects used more extensive planning before implementation to reduce rework.

**What this demonstrates:** coordinating multiple game systems, production scope, UI and content integration, and applying lessons from an earlier project to a faster workflow. Architecture descriptions are based on my implementation and testing, not an independent security or performance audit.

## My AI-assisted development workflow

1. **Scope and design:** define the game concept, work through mechanics and visual approaches with AI, evaluate alternatives, and make explicit design decisions.
2. **Project context:** maintain shared architecture and decision documents and separate focused conversations for implementation, testing and specialized tasks.
3. **Prototype early:** build lightweight browser/HTML experiments for uncertain mechanics, then test in Roblox Studio before scaling production.
4. **Compare alternatives:** assess feel, frame rate, frame time and visual clarity; compare asset and rendering approaches before choosing them.
5. **Implement and integrate:** use AI-generated Luau, generated UI/2D assets, and 3D asset tools; integrate systems incrementally in Studio.
6. **Validate and iterate:** playtest, inspect observable behavior and error logs, provide precise feedback, and retest AI-assisted fixes.

## Tools and learning focus

- Roblox Studio, AI-generated Luau, HTML/browser prototypes
- ChatGPT, Claude, Meshy, Tripo and AI image/sound tools
- Python and SQL coursework; currently building experience with Git and collaborative development workflows

I am open to junior game development, gameplay prototyping and AI-assisted interactive product prototyping opportunities, including remote work. I am interested in collaborating with experienced teams and expanding beyond Roblox.

## Repository scope

This repository is a documentation and playable-project showcase, not the complete game source. The games remain accessible through their Roblox links. Source assets, credentials, and full project exports are intentionally not included here.
