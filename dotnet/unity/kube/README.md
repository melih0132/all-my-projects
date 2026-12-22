# KUBE

3D platformer built with Unity and C#.

## Overview

Level navigation, collisions, death animation, and a main menu (23 levels in the Windows build). Used to practice Unity editor workflows, physics, and simple game UX.

## Features

- 3D platforming and physics
- Level progression
- Death animation and menu
- Particle and sound cues

## Stack

- Unity (`2022.3.32f1`), C#
- Visual Studio
- Git

## Layout

```
kube/
├── unity-project/          → Unity project (prototype / sandbox)
├── build/                  → Local Windows build (Kube.exe, gitignored)
├── presentation-unity.pdf  → Unity course slides
└── README.md
```

## Run

- **Play local Windows build**: run `build/Kube.exe` (not tracked in Git to keep the repository lightweight and avoid skewing language stats).
- **Open in Unity**: install Unity Hub + Unity `2022.3.32f1`, add `unity-project/`, then press Play in the editor.
