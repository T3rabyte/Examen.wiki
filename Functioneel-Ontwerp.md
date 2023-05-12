# Functional Design - ACCESS DENIED
## Overview

ACCESS DENIED is designed to educate players about cybersecurity practices through interactive gameplay. The game aims to raise awareness within the Municipality of Amsterdam by simulating real-life cybersecurity scenarios. Players will face challenges, such as answering true or false questions and managing emails, while earning points for correct actions. Incorrect answers will result in consequences, such as screen freezing or popups. The game will also include a countdown timer, and there is a possibility of adding multiplayer functionality in the future.

## User Interface
The user interface (UI) will consist of the following components:

- **Main Menu:** Allows players to start a new game, access settings, view high scores, or exit the game.
- **Game Screen:** Displays the game elements, including the question, email inbox, score, timer, and consequences area.
- **Question Panel:** Presents true or false questions to the player, along with options to select the answer.
- **Email Inbox:** Shows incoming emails with indications of whether they are malicious or safe. Players can choose to forward or delete the emails.
- **Score Counter:** Tracks the player's score based on correct answers.
- **Timer:** Displays the remaining time for the player to complete the game.
- **Consequences Area:** Provides visual feedback and consequences for incorrect answers, such as screen freezing or popups.

## Game Mechanics

- **Start Game:** Players can start a new game from the main menu.
- **True or False Questions:** Players will be presented with true or false questions related to cybersecurity. They must select the correct answer within a specified time limit.
- **Email Management:** Players will receive emails in their inbox, and they must determine if each email is malicious or safe. They can choose to forward or - delete the emails based on their judgment.
- **Scoring:** Players will earn points for correctly answering questions and taking appropriate actions with emails.
- **Timer:** A countdown timer will be displayed to track the remaining time for the player to complete the game.
- **Consequences:** Incorrect answers or actions will result in consequences, such as freezing the screen or displaying popups, to simulate the impact of cybersecurity breaches.
- **Game Over:** If the player fails to accumulate enough points within the time limit, the game will end, and the player will have the option to start a new game or return to the main menu.

## Multiplayer Mode (Possible Future Addition)

- **Hacker vs. Player:** In multiplayer mode, one player will assume the role of the hacker, trying to breach the player's cybersecurity defenses.
- **Hacker Actions:** The hacker can send malicious emails, attempt to trick the player with false information, or employ other strategies to disrupt the player's progress.
- **Player Defense:** The player must correctly answer questions, manage emails, and take necessary actions to defend against the hacker's attempts.
- **Competition:** The player's objective is to accumulate more points than the hacker within the given time limit.
- **Scoring:** Points will be awarded for correct answers and successful defense against the hacker's attacks.

## Technical Considerations

The game will be developed as a desktop application using the following technologies:

- **Front-end:** C#, unity
- **Back-end:** C# 
- **Database:** JSON for storing the questions and emails
- Additional libraries or frameworks for UI design, animations, and sound effects
- The project will be hosted on a web server and made accessible via a download page.