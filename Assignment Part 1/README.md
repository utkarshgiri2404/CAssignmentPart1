Terminal Dodge Game – README
 Improved Version • C Language • Console-Based Game
 This project is a feature-rich terminal game written in C. The player must dodge obstacles while
 collecting points.
 Improvements Included So Far:
 1. Score System- Integer score counter that increases over time.
 2. Player Lives System- Player gets 3 lives instead of instant game over.
 3. Difficulty Levels- Speed increases as score increases.
 4. Start Menu System- Includes Start, Instructions, Exit options.
 5. Game Restart Option- Play Again without restarting the program.
 6. High Score System (File Handling)- Stores highest score in highscore.txt.
 7. Multiple Obstacles- Random spacing and multiple enemy objects.
 8. Player Actions- Optional vertical movement included.
9. Improved ASCII Graphics- Better icons and lane layout.
 10. Sound System (High Level)- Hooks added for future sound effects.
 Project Structure:
 /GameProject
 main.c
 highscore.txt
 README.md
 assets/
 Compile:
 Windows: gcc main.c -o game
 Linux/Mac: gcc main.c -o game
 Controls:
 A/D - Left/Right
 W/S - Up/Down
 Q - Quit