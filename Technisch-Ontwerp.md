# Technical Design - ACCESS DENIED
## Project Overview

ACCESS DENIED is a cybersecurity awareness game developed in Unity using C#. The game aims to raise awareness about cybersecurity by simulating real-life scenarios and presenting interactive challenges to players. Players will engage in a series of tasks, including answering true or false questions, managing emails, and facing consequences for incorrect answers. The game also incorporates a point system, a timer, and the potential for multiplayer functionality.

## Architecture

The game will follow a component-based architecture within the Unity game engine. Key components and technologies used in the development of the game include:

### Game Objects and Components

- **Player:** Represents the player character in the game.
- **Question Manager:** Handles the generation and presentation of true or false questions.
- **Email Manager:** Manages the virtual inbox, email content, and actions (forwarding or deleting emails).
- **Score Manager:** Tracks and updates the player's score based on correct answers and successful email management.
- **Timer:** Manages the countdown timer for the game.
- **UI Manager:** Controls the user interface elements and provides feedback on player actions and game progress.

### Scripting and Code Organization

- **C# Scripts:** Utilized for game logic, input handling, and communication between components.
- **Scriptable Objects:** Used to store and manage game data, such as question banks, email contents, and consequences.
- **Scene Management:** Utilized to manage different game screens, such as the main menu, gameplay, and game over screens.
- **Unity Events:** Used for inter-component communication and triggering specific actions based on player inputs or game events.

### Multiplayer Mode (Potential Future Enhancement)

- **Photon Unity Networking:** Incorporates the Photon Unity Networking (PUN) framework for implementing multiplayer functionality.
- **Network Manager:** Manages the network connections, player synchronization, and game state in a multiplayer environment.
- **Player Roles:** Defines the roles of players (e.g., hacker and defender) and their respective actions and objectives.
- **Networking Events:** Implements networked events for communication between players and synchronization of game elements.

## Development Environment and Tools

- **Unity Game Engine:** Version [2022.2.6f1]
- **C# IDE:** Visual Studio Code
- **JSON IDE:** Visual Studio Code
- **Version Control:** Git (GitHub, GitLab, or Bitbucket)

## Next Steps

- Design the game mechanics and user interface.
- Create the game objects, components, and scripts.
- Implement the true or false question system using the Question Manager component.
- Develop the email management functionality using the Email Manager component.
- Integrate the Score Manager component to track and update the player's score.
- Implement the Timer component to manage the countdown timer.
- Create the UI elements and wire them up with the UI Manager component.
- Design and implement consequences for incorrect answers and email mismanagement.
- Test and debug the game functionality to ensure smooth gameplay.
- Prepare for potential future enhancements, such as implementing multiplayer mode using Photon Unity Networking.