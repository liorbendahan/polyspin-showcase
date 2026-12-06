# PolySpin – 3D Mobile Puzzle Game

**Coming soon to Google Play and the App Store**

Spin colorful shards in 3D until their shadow turns into an animal.

PolySpin is a 3D shadow puzzle game for mobile. I designed and built it as a solo developer in Unity and C#, from the original idea to a release-ready product.

> The source code is kept private because this is a commercial game. This page is a sneak peek at what the game looks like and how it is built. There are more worlds, animals and surprises to discover in the game itself.

<img src="images/01-gameplay-meadow-day.jpg" width="100%" alt="Gameplay in the Meadow">

## Watch it in action

https://github.com/user-attachments/assets/cd65a292-2fc1-4412-b4b2-c182bfcb958a

## How to play

Above a stone pedestal floats a cloud of broken shards, and a light casts their shadow onto a frame. The shards are split into color groups. Drag a group with your finger to rotate it a full 360°, and line up every group so the scattered shadow comes together into the silhouette of an animal.

The game starts gently, with one color group spinning on a single axis. It gradually adds more groups (up to five) and rotation on two axes (X and Y). When you get stuck, three different kinds of hints are there to help.

<img src="images/04-gameplay-meadow-night.jpg" width="100%" alt="A silhouette taking shape at night">

## Three worlds, from day to night

Every world has its own look, scenery, music and animals, and the sky moves between day, sunset and night.

<p>
  <img src="images/02-gameplay-desert-sunset.jpg" width="49%" alt="The Desert at sunset">
  <img src="images/03-gameplay-ocean-night.jpg" width="49%" alt="The Ocean at night">
</p>

Your journey through the worlds unfolds on a hand-crafted level map, where every level earns up to three stars.

<img src="images/05-level-map.jpg" width="100%" alt="Level map">

## The Field Guide

Every solved puzzle unlocks an animal in the Explorer's Field Guide: 126 animals across the Meadow, the Desert and the Ocean, each with a short description and a "Did you know?" fact.

<img src="images/06-field-guide.jpg" width="100%" alt="The Explorer's Field Guide">

<p align="center">
  <img src="images/07-animal-card.jpg" width="80%" alt="An animal card from the Field Guide">
</p>

## Features

- Shadow puzzles with color groups, one- and two-axis rotation, and difficulty that grows level by level
- Three worlds (Meadow, Desert, Ocean) with a level map, stars and campaign progression
- A collectible Field Guide of 126 low-poly animals
- Three types of hints
- Day, sunset and night atmosphere with dynamic lighting and effects
- Automatic save and restore of progress
- Tutorial, settings, sound, music and haptic feedback
- In-game store with ads and in-app purchases

## How it's built

| | |
|---|---|
| **Engine** | Unity |
| **Language** | C# |
| **Size** | ~85K lines of C# across 340+ source files |
| **Version control** | Git and GitHub |
| **Development** | AI-assisted development with Claude Code |

The code is split into separate systems (game flow, core gameplay, puzzle and mesh generation, progression and saving, UI, scenery and atmosphere, audio, store), so each part can change without breaking the others. It also includes custom Unity editor tools that I built to speed up level design and tuning.

## Status

The game is in final release preparation. Store links will be added here once it is live.

---

**Lior Bendahan** · Computer Science student, The Hebrew University of Jerusalem · liorbendahan19@gmail.com
