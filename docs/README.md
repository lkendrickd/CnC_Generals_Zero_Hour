# Command & Conquer: Generals and Zero Hour Source Code Overview

This document provides a comprehensive overview of the Command & Conquer: Generals and Zero Hour source code, including instructions on how to compile the code, an explanation of the key directories and files, and the purpose of the `Generals` and `GeneralsMD` directories.

## Summary of Findings

This repository contains the complete source code for the real-time strategy game Command & Conquer: Generals and its expansion pack, Zero Hour. The codebase is written in C++ and was originally developed by EA Los Angeles. The code was released to the public under the GPL v3 license for preservation purposes and to support the Steam Workshop for both games.

## Compilation Instructions

To compile the source code, you will need to set up a development environment with the following dependencies:

*   **Microsoft Visual Studio C++ 6.0 (SP6 recommended):** The project is designed to be built with this specific version of Visual Studio. You can also use a newer version of Visual Studio, but you will need to convert the project files and make extensive changes to the codebase to address modern C++ standards.
*   **DirectX SDK (Version 9.0 or higher):** Required for graphics and input.
*   **STLport (4.5.3):** A specific version of the Standard Template Library.
*   **Other dependencies:** A complete list of dependencies can be found in the root `README.md` file.

Once you have set up your development environment, you can compile the code by opening the `rts.dsw` workspace file in Visual Studio and building the solution.

## Key Directories and Files

*   **`Generals/`:** This directory contains the source code for the original Command & Conquer: Generals game.
*   **`GeneralsMD/`:** This directory contains the source code for the Zero Hour expansion pack. The "MD" likely stands for "Mission Disc."
*   **`Generals/Code/` and `GeneralsMD/Code/`:** These directories contain the C++ source code for the game engine, game logic, and other core components.
*   **`Generals/Run/` and `GeneralsMD/Run/`:** These directories are the output directories for the compiled binaries.
*   **`rts.dsw`:** The main Visual Studio 6 workspace file for the entire project.
*   **`README.md`:** The original `README.md` file with detailed information about the project.
*   **`LICENSE.md`:** The GPL v3 license for the source code.

## Explanation of `Generals` and `GeneralsMD`

The codebase is structured into two main directories: `Generals` and `GeneralsMD`.

*   **`Generals`:** This directory contains the source code for the original Command & Conquer: Generals game.
*   **`GeneralsMD`:** This directory contains the source code for the Zero Hour expansion pack. The "MD" in `GeneralsMD` likely stands for "Mission Disc," which was a common term for expansion packs at the time.

Both directories have a similar structure, with separate `Code` and `Run` directories for the source code and compiled binaries, respectively.

## Major Files and Functionality

This section provides a detailed breakdown of the most important files in the codebase and their roles.

### `Generals/Code/Main/WinMain.cpp`

This is the main entry point of the game application. It handles window creation, message processing, and the main game loop. It is responsible for initializing the game engine and all major subsystems.

### `Generals/Code/GameEngine/Source/GameLogic/Object/Object.cpp`

This file defines the `Object` class, which is the base class for all game objects, including units, buildings, and projectiles. It manages the object's state, including its position, orientation, health, and team. It also handles interactions with other game objects and the game world.

### `Generals/Code/GameEngine/Source/GameLogic/Object/Weapon.cpp`

This file implements the game's combat system. It defines the `Weapon` class, which is responsible for handling all aspects of weapon firing, including damage calculation, projectile creation, and special effects. It also manages weapon properties, such as range, rate of fire, and ammo.

### `Generals/Code/GameEngine/Source/GameLogic/Object/Locomotor.cpp`

This file implements the game's movement system. It defines the `Locomotor` class, which is responsible for moving game objects around the game world. It handles different types of movement, including walking, driving, and flying. It also manages object physics and collision detection.
