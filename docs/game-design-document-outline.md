# Game Design Document
## Retro KICK – 3D Soccer Game
**Course:** IT265  
**Game Engine:** Unity  
**Programming Language:** C#  
**Genre:** Sports / Soccer  
**Document Status:** Updated - Digital Prototype Completed
**Original Design:** Initial Development Plan
**Last Updated:** December 2026
Recorded showcase link - https://youtu.be/XdT0vU3S2i0
---

# 1. Overview

## Game Concept
RetroKICK is a retro-inspired 3D soccer game developed using Unity and C#. The game allows two players to compete against each other in a local 1v1 soccer match using the same keyboard.

The main objective is to score more goals than the opponent before the match timer reaches zero. Players can move around the soccer field, compete for possession of the ball, defend against their opponent, and kick the ball toward the opposing goal.

The current digital prototype focuses on the core soccer experience, including player movement, sprinting, ball physics, kicking, shooting, goal detection, scoring, and match timing.

Future versions may include additional teams, stadiums, tournaments, player customization, and online multiplayer.

## Genre
- Sports
- Soccer
- Arcade

## Target Audience
The game is intended for casual players and soccer fans who enjoy simple sports games. It will be designed to be easy to learn and accessible to players with different levels of gaming experience.

## Game Flow Summary
The current prototype starts directly in the soccer match. Both players control their characters using separate keyboard controls. Players compete for the ball and attempt to score against their opponent.

When a goal is scored, the scoreboard updates and the players and ball reset so the match can continue. The match timer tracks the remaining time. When the timer reaches zero, the match ends and displays the final score.

---

# 2. Look and Feel

The game will use a 3D environment created in Unity.

The visual style will be inspired by retro soccer games while using modern 3D objects and environments. The soccer field will include grass, goals, boundary lines, and soccer players.

The game will aim for a colorful and simple visual design rather than realistic graphics.

---

# 3. Gameplay and Mechanics

## Gameplay
RetroKICK is a local 1v1 soccer game where two players compete to score goals against each other.

Players can:

Move around the soccer field.

Sprint to move faster.

Approach and interact with the soccer ball.

Kick and shoot the ball toward the opponent's goal.

Defend against the opposing player.

Compete for possession of the ball.

Score goals and try to win before the timer ends.

A separate passing action is planned but has not been implemented in the current prototype.
## Game Progression
The current version focuses on a single playable soccer match. Players continue competing until the match timer reaches zero.

Future versions may include multiple matches, tournaments, additional teams, and different difficulty levels.

## Mission and Challenge Structure
The main challenge is to score more goals than the opposing player before the match timer reaches zero.

Players must compete for possession, position themselves strategically, defend their goal, and attempt to score.

## Puzzle Structure
The game does not contain traditional puzzles. The main challenges involve soccer strategy, positioning, timing, and controlling the ball.

## Objectives
The primary objective is to score more goals than the opponent.

Secondary objectives include:

Maintaining possession of the ball.

Preventing the opponent from scoring.

Using movement and sprinting effectively.

Successfully kicking and shooting.

Winning the match.

---

# 4. Play Flow

The current digital prototype follows this gameplay sequence:

Launch the game.

Enter the soccer match.

Both players move around the field.

Players compete for possession of the ball.

Players defend and attempt to regain possession.

Players kick and shoot toward the opponent's goal.

When a goal is scored, the scoreboard updates.

The players and ball reset so gameplay can continue.

The match ends when the timer reaches zero.

The final score is displayed.

Future versions may include a main menu, game-mode selection, additional match options, and a dedicated results screen.

---

# 5. Mechanics

## Rules
- The player must score goals by getting the ball into the opponent's goal.
- The ball moves according to Unity's physics system.
- Players cannot move through solid objects.
- The match ends when the timer reaches zero.
- The team with the highest score wins.
- If the score is tied, the match may end in a draw or use a future overtime system.

## Physics
Unity's physics system will be used to simulate the soccer ball.

The ball will have:
- Rigidbody physics.
- Collision detection.
- Friction and bouncing.
- Movement caused by passing and shooting.

The soccer field and goals will use colliders to prevent objects from passing through them.

## Movement
Players control their soccer characters using keyboard input. The game supports two players sharing the same keyboard.

Both characters can move forward, backward, left, and right across the soccer field. Sprinting allows players to move faster and reach the ball more quickly.
## Objects
The main objects in the game will include:
- Soccer ball.
- Soccer players.
- Soccer field.
- Goals.
- Goalposts.
- Scoreboard.
- Match timer.

The soccer ball will be controlled through movement and physics rather than being picked up.

## Actions
Players can perform the following actions:

Move around the field.

Sprint.

Kick the soccer ball.

Shoot toward the opponent's goal.

Defend against the opposing player.

Compete for possession of the ball.

Passing is a planned feature but is not available as a separate action in the current prototype.

## Combat
There is no traditional combat in the game.

The main conflict is between the two soccer teams competing to score goals. Players may attempt to intercept the ball or block shots.

## Economy
The initial game will not include an economy or currency system.

The ultimate version may include unlockable teams, stadiums, or cosmetic items.

---

# 6. Screen Flow

The current browser build opens directly into the soccer match scene.

The match screen includes:

The 3D soccer field.

Two player characters.

Soccer goals.

The scoreboard.

The match timer.

When the match timer reaches zero, the game enters its game-over state and displays the final score.

The original design includes additional screens that may be developed in future versions:

Main Menu

Game Mode Selection

Match Results

These screens are part of the planned game design but are not all included in the current playable prototype.

## Main Menu
The future version of main menu will include:
- Play
- customizations
- stats
- controls
- Settings
- Exit

## Game Mode Selection
The player will choose a game mode before entering the match.

## Soccer Match
The main gameplay screen will display the soccer field, players, scoreboard, and timer.

## Match Results
The results screen will display the final score and whether the player won, lost, or drew.

---

# 7. Game Options

The initial game may include basic options such as:
- Sound volume.
- Music volume.
- Keyboard controls.
- Restart match.

Future options may include difficulty settings, camera settings, and controller configuration.

---

# 8. Replay and Saving

The initial version will allow the player to restart a match.

The game will not require a save system because matches will be short and self-contained.

The ultimate version may include saving tournament progress and unlocked content.

## Cheats and Easter Eggs
No cheats or Easter eggs are planned for the initial version.



---

# 9. Story, Setting, and Characters

## Story and Narrative
The game does not have a major story.

The player participates in soccer matches against an opposing team. The main focus is gameplay rather than narrative.

## Game World
The game takes place on a 3D soccer field.

The environment will include:
- Grass field.
- Soccer goals.
- Field markings.
- Stadium surroundings.

Future versions may include different stadiums and environments.

## Characters
The main characters are the soccer players.

The player-controlled character will be able to move around the field and interact with the ball.

The opposing team will attempt to defend its goal and score against the player.

Characters may include basic running, kicking, shooting, and idle animations.

---

# 10. Levels

## Playing Levels
The initial game will contain one soccer field.

The field will include two goals and enough space for players to move and compete.

The main objective is to score goals against the opposing team.

Future versions may include additional stadiums and different field designs.

## Training Level
A training mode may be added in the future.

The training level would allow the player to practice movement, passing, shooting, and ball control without an opponent.

---

# 11. Interface

## Visual System
The game will use a simple and readable interface.

The HUD will display:
- Player score.
- Opponent score.
- Match timer.

The results screen will use simple buttons and text.

## Camera
The game will use a third-person or elevated camera that allows the player to see the soccer field and follow the action.

The camera may follow the player or focus on the active gameplay area.

## Control System
RetroKICK uses keyboard controls to support two players on the same device.

Player 1 Controls

W – Move forward.

A – Move left.

S – Move backward.

D – Move right.

Space – Kick the ball.

Shift – Sprint.

Player 2 Controls

Up Arrow – Move forward.

Down Arrow – Move backward.

Left Arrow – Move left.

Right Arrow – Move right.

Enter – Kick the ball.

The controls allow both players to move around the field, compete for possession, defend, and attempt to score goals.

---

# 12. Audio, Music, and Sound Effects

The future versions may include background music inspired by retro sports games.

Sound effects may include:
- Ball kicking.
- Ball bouncing.
- Goal scoring.
- Crowd cheering.
- Match start and end sounds.

The future version may use basic sound effects before adding more detailed audio.

---

# 13. Help System

The initial game will include basic instructions explaining how to move, pass, shoot, and score.

A simple control guide may be displayed on the main menu or during the first match.

---

# 14. Artificial Intelligence

## Opponent and Enemy AI
The current RetroKICK prototype focuses on local multiplayer rather than AI-controlled opponents. Both players are controlled by humans using the same keyboard.

Future versions may introduce AI opponents that can move toward the ball, defend their goals, intercept passes, and attempt to score in practice mode.


## Non-Combat and Friendly Characters
Friendly teammates may assist the player by moving into position and receiving passes.

In the initial version, teammates may be stationary or use basic movement.

## Support AI
Future AI systems may control teammates and opposing players during practice mode.

## Player and Collision Detection
Unity's physics and collision systems will be used to detect interactions between players, the ball, and the environment.

## Pathfinding
The ultimate version may use pathfinding or simple AI steering to help players navigate the soccer field.

---

# 15. Technical

## Target Hardware
The game will initially target Windows PC or mobile device.

## Development Hardware and Software
- Unity Game Engine.
- C# programming language.
- Visual Studio.
- Windows computer.
- GitHub for project version control.

## Network Requirements
The current prototype supports local multiplayer on one device. Two players share the same keyboard to compete in a 1v1 soccer match.

Online multiplayer has not been implemented and may be considered as a future feature.

The game was developed in Unity and built for WebGL, allowing players to access the playable prototype through a web browser.

## Game Art
The game will use 3D models for the soccer field, players, ball, and goals.

The visual style will be retro-inspired and relatively simple to keep the project manageable.

Game art may include:
- Soccer player models.
- Soccer ball model.
- Grass and field textures.
- Goal models.
- Basic player animations.

---

# 16. Development Scope

The current RetroKICK prototype includes the core features needed for a playable 1v1 soccer experience.

Completed features include:

A 3D soccer field with goals, nets, and field markings.

Two controllable player characters.

Local multiplayer using one keyboard.

Player movement and sprinting.

Soccer ball physics and collision detection.

Kicking and shooting mechanics.

Defensive interactions.

Goal detection and scoring.

A scoreboard.

A match timer.

Automatic player and ball resets after goals.

A game-over state when the timer reaches zero.

## Ultimate Game Vision
The ultimate version of Retro KICK may include:
- Multiple soccer teams.
- Players customizations
- Multiple stadiums.
- Tournament mode.
- Player animations.
- Sound effects and music.
- Main menu listing the additional options

## Initial Development Plan
The initial version will focus on creating a playable 3D soccer game in Unity.

The main development goals are:
- Create a soccer field.
- Add a controllable player.
- Add a soccer ball with physics.
- Implement movement.
- Implement passing and shooting.
- Add goals and scoring.
- Create a basic match timer and scoreboard.

Future improvements may include online multiplayer, additional teams and stadiums, player customization, tournament modes, practice mode with AI opponents, improved ball control, additional animations, and more detailed visual and audio effects.


The goal is to develop a simple but playable soccer game while learning Unity's 3D development tools and C# programming.


