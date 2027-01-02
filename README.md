<p><img src="Visuals/Header.svg" width="100%" alt="Enzo Dufour, Gameplay Programmer, available from June 2027"></p>

**Looking for a gameplay programming internship or junior position from June 2027.**

[enzo.dufour05@gmail.com](mailto:enzo.dufour05@gmail.com) | [LinkedIn](https://www.linkedin.com/in/enzo-dufour-0a8212262/) | [itch.io](https://ickise.itch.io/)

## ABOUT ME

Some games shook me to the core. So much that I want to make my own, for those who come after. For me, video games can combine theater, cinema, music, architecture and many other arts in a story that the player gets to live. They're one of the best ways to pass on emotions, lessons and values.

I dream of making epic games with choices you still think about weeks later. I also love games that bring people together, the kind where two friends end up crying with laughter on the same couch.

As a gameplay programmer, I work on what you feel with the controller in your hands. I like starting from a game designer's idea, building something solid, then debugging and polishing until it feels right. I mainly use Unity (C#) and Unreal Engine 5 (C++ / Blueprints).

## PROJECTS

### GoKaboom!

<p align="center"><a href="https://store.steampowered.com/app/4916100/GoKaboom/"><img src="Visuals/GoKaboom!.png" width="480" alt="GoKaboom!"></a></p>

*Lead Programmer / Generalist Programmer*<br>
Unity (C#) | team of 10 to 17 | 2025-2026 | [available on Steam](https://store.steampowered.com/app/4916100/GoKaboom/) | [source code](https://github.com/Asemerald/Go-Kaboom)

Chaotic couch party game for up to four players: upgrade your mortar, combine your upgrades and blow up your friends.

- **Race modes:** players race for upgrades between two fights. Built a modular system where each of the four modes is a [data asset](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/GameLoop/Race/SO_RaceModeDefinition.cs) paired with its own [runtime class](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/GameLoop/Race/RaceModeRuntimeBase.cs), so designers choose and tune the mode of each map. In [Pinhata](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/GameLoop/Race/PinhataRaceModeRuntime.cs), the previous winner has swallowed the upgrades and has to be pushed to drop them.
- **Ghost system:** eliminated players [come back](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/GameSystems/Ghost/GhostSystem.cs) as ghosts that keep their face, hat and colour. They [place props](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/Player/GhostPawn/Components/GhostPropPlacementComponent.cs) in the arena, with a live preview that shows whether the spot is free. A [gizmo](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/DebugUtils/GhostPlaceablePropGizmo.cs) shows the checked area in the editor.
- **Mortar shell:** programmed the [flight of the shell](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/Player/Components/Mortar/Bombshell.cs), on a base written by Antoine Vollet. The trajectory comes from the wanted height, the shell moves in small steps to catch every collision and the next impact is predicted to draw its mark on the ground.
- **Upgrades:** programmed the [race for the upgrades](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/GameSystems/AugmentSelection/AugmentSelectionSystem.cs), the [animated reveal](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/GameSystems/AugmentSelection/AugmentShowcaser.cs) of their cards, ten of the upgrades and three base classes for new ones, such as [upgrades that start below a health threshold](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/Augments/Implementations/AugmentHealthThresholdBase.cs).
- **Tools for designers:**
  - A [balancing tab](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Editor/DebugTools/BalancingStatsTab.cs) shows 30 live stats for each player with their active modifiers and compares the players side by side.
  - An [upgrade tab](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Editor/DebugTools/AugmentDebugTab.cs) gives any upgrade to one player or to all of them during play.
  - A [launcher](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/DebugUtils/PortableBootstrapTool.cs) starts any map directly, without going through the menus.
  - [Match timings](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/GameLoop/Config/SO_GameFlowSettings.cs), [rewards](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/GameLoop/GameMode/SO_GameModeData.cs), [rulesets](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/GameLoop/Config/SO_MatchRuleset.cs) and ghost settings are data assets that designers edit in the Inspector.
- **Game loop:** refactored the [main game mode](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/GameLoop/GameMode/GameModeBase.cs) into dedicated controllers for spawning, rounds, races and scoring. Each new map loads asynchronously behind the screen transitions.
- **Playable lobby:** up to four players join, follow a [short tutorial](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/UI/InGame/Player/PlayerLobbyTutorial.cs), [customize their character](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/Lobby/Sandbox/Customization/LobbyCustomizationController.cs) at the same time and [shoot a target](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/Lobby/Sandbox/LobbyStartReadyController.cs) to be ready. A [settings station](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/Lobby/Sandbox/Settings/LobbySettingsPanel.cs) changes the target score, race time, health, dash strength, drop rates and ghosts.
- **Character:** programmed the [states](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/Player/StateMachine/StateMachine.cs), the [health](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/Player/Components/HealthCharacterComponent.cs) with the exact cause of each death, the return to the [last safe ground](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/Player/Components/SafeGroundCharacterComponent.cs) after a fall in water, the emotes and the hit feedback. The dash is by Antoine Vollet.
- **Menus and interface:** programmed menus that [belong to the player who opened them](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/Player/Input/UI/PlayerUIInputService.cs), [gamepad navigation](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/UI/Navigation/UINavigationPanel.cs) shared by every screen, the [animated scoreboard](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/UI/InGame/OnRound/RoundEndUI.cs), the [pause menu](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/UI/InGame/PauseUI.cs), the countdown and the end screen.
- **Also worked on:** the [camera](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/Camera/CameraController.cs) that frames every player, 18 [Steam achievements](https://github.com/Asemerald/Go-Kaboom/blob/develop/Mortier%20FU/Assets/00_Scripts/Runtime/GameSystems/AchievementSystem.cs), [car traffic](https://github.com/Asemerald/Go-Kaboom/blob/main/Mortier%20FU/Assets/00_Scripts/Runtime/TEMP/LD_Elements/VehicleSpawn.cs), moving platforms, local multiplayer, game feel and optimisation.
- **Announcement trailer (coming soon):** captured scripted gameplay scenes, created short clips and edited the whole video.

**Team:** game design by Archi Honorez, Stoian Jeames, Simon Sindt, Martin Thullier and Eliot Transon. Art by Nolwenn Barthelemy, Jeanne Constant, Lana Delattre, Suzie Guilabert-Dahan, Clem Lai, Hecate Leconte-Frias and Lou'ann Miniou. Music by Soul Sounds. Programming by Victor Baz, Alissa Delattre, Thomas Druesne, Antoine Vollet (lead until March 2026) and Enzo Dufour (lead from March 2026). 

### Partners in QUACK!

<p align="center"><img src="Visuals/PartnersInQUACK.png" width="480" alt="Partners in QUACK!"></p>

*Co-Vision Owner / Generalist Programmer / Co-Producer*<br>
Unreal Engine 5 (C++ / Blueprints) | team of 8 | 2026-2027 | in development

- **Local co-op:** programming device pairing, character selection and the player controller.
- **Gameplay:** programming the interaction system, the egg mechanics and the narrator.
- **Also working on:** UI, audio and tools for the team.
- **Vision and production:** co-owner of the game's vision and pillars, co-managing planning, priorities and documentation.

### CowBoo

<p align="center"><a href="https://dirtscientist.itch.io/cowboo"><img src="Visuals/CowBoo.png" width="480" alt="CowBoo"></a></p>

*Generalist Programmer*<br>
Unity (C#) | team of 6 | 2025 | [play on itch.io](https://dirtscientist.itch.io/cowboo) | [source code](https://github.com/Ickise/CowBoo)

**1st prize, Best Game, at the Franco-Belgian Game Jam 2025**, with an international team. I wrote most of the game's code.

- **AI:** programmed two state machines with NavMesh navigation, one for the cows (peaceful, afraid, farting) and one for the gas clouds they leave behind (following, fleeing, evil, caught).
- **Tools and resources:** programmed the vacuum and the air horn, both powered by a shared battery that can be overcharged.
- **Editor tools:** added an Inspector button that puts the cows back on the NavMesh and a gizmo that shows the path and the state of each cow.
- **Also worked on:** input for keyboard and gamepad, player controller, game loop, upgrades, menus and audio.

### Raven Song

<p align="center"><a href="https://minakorii.itch.io/raven-song"><img src="Visuals/RavenSong.png" width="480" alt="Raven Song"></a></p>

*Creative Director / Lead Programmer / Generalist Programmer*<br>
Unity (C#) | team of 10 | 2023-2024 | [play on itch.io](https://minakorii.itch.io/raven-song) | [source code](https://github.com/Ickise/RavenSong)

- **One-bullet weapon:** programmed the shooting and the collisions of a single bullet and most of the recall that brings it back to the player.
- **Camera and input:** programmed a camera target that adapts to different states (walking, stopping, aiming) and worked on the input system.
- **Interactive world:** programmed levers, doors, falling chandeliers, breakable walls and one-way platforms. Designers wire the reactions to the bullet with events in the Inspector.
- **Also worked on:** player controller, checkpoints, bestiary, level lighting and pause menu.
- **Creative direction:** coordinated the team, the technical architecture and the project direction.

## OTHER PROJECTS

- **[Online hide and seek](https://github.com/Ickise/HideAndSeekOnline):** Unity, Netcode for GameObjects and Relay. The server runs the timer, the roles and the spawns. Hiders copy the look of the props around them.
- **[Obstacle race](https://github.com/Ickise/ObstacleRaceUE5):** Unreal Engine 5, C++ components exposed to Blueprints. Dash charges, progressive sprint, interactable obstacles and a race timer with medal times.
- **[Geometry Clash](https://github.com/Ickise/GeometryClash):** Unity, team project. I programmed the opponent AI which scores the three lanes before choosing where to send its units. I also made the assets that let designers create new opponents without touching the code.
- **[Billiards](https://github.com/Ickise/Billiards2DCustomPhysics):** Unity. Collisions, restitution and friction computed without Unity's physics.
- **[Slingshot game](https://github.com/Ickise/SlingshotPhysicsCpp):** C++ and SDL2. Slingshot with trajectory preview, destructible targets and score, built on a physics engine provided in class.
- **[Chill Fishing](https://github.com/Ickise/FishingGame):** Unity, solo, made in three days. Steer the hook, bring the fish up, then slice them in the air.
- **[Accessibility options](https://github.com/Ickise/UnityAccessibilityOptions):** Unity. Subtitles, key rebinding, separate volumes and outlines, all in one settings menu.

## SKILLS

<p>
  <a href="https://learn.microsoft.com/dotnet/csharp/"><img src="https://skillicons.dev/icons?i=cs" height="48" alt="C#"></a>
  <a href="https://isocpp.org/"><img src="https://skillicons.dev/icons?i=cpp" height="48" alt="C++"></a>
  <a href="https://unity.com/"><img src="https://skillicons.dev/icons?i=unity" height="48" alt="Unity"></a>
  <a href="https://www.unrealengine.com/"><img src="https://skillicons.dev/icons?i=unreal" height="48" alt="Unreal Engine"></a>
  <a href="https://www.jetbrains.com/rider/"><img src="https://skillicons.dev/icons?i=rider" height="48" alt="Rider"></a>
  <a href="https://www.perforce.com/"><img src="PerforceIcon.png" height="48" alt="Perforce"></a>
  <a href="https://visualstudio.microsoft.com/"><img src="https://skillicons.dev/icons?i=visualstudio" height="48" alt="Visual Studio"></a>
  <a href="https://git-scm.com/"><img src="https://skillicons.dev/icons?i=git" height="48" alt="Git"></a>
</p>

- **Gameplay:** systems, mechanics, game loops, player controllers, local and online multiplayer, AI and UI.
- **Tools:** Unity editor tools, debug and balancing tools.
- **Engineering:** game architecture, refactoring, debugging and optimisation.

## EDUCATION

- **Rubika** | 5th and final year in Game Programming & Management (master's level) | since 2024
- **E-Artsup** | Bachelor in Game Design & Creative Coding | 2021-2024
- **Université de Lille** | two years of Psychology (DEUG) | 2019-2021
