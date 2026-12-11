# ✊✋✌️ Rock Paper Scissors Game

A player-versus-computer, console-based Rock Paper Scissors game written in Python 3. The player and the computer play three rounds, and the program keeps score and announces the match result.

## 📖 About the Project

In each round the player types `rock`, `paper` or `scissors` and the computer replies. Rock beats scissors, scissors beats paper and paper beats rock; the same choice is a draw. After three rounds the scores are compared and the match is won, lost or drawn. The project practises functions, lists, loops, conditions and string handling.

## 📋 Project Details

| Field | Details |
|---|---|
| Project Title | Rock Paper Scissors Game |
| Student Name | Shivam Kumar Modi |
| ERP ID | RU-26-02762 |
| Email | Shivam.modi@rungta.org |
| PS No. | 31 |

## 🎯 Features

- Player vs computer, three rounds per match
- Three choices: rock, paper, scissors
- Input is not case-sensitive and extra spaces are ignored
- Rejects invalid choices and asks again
- Shows the computer's choice and the result of every round
- Final score with wins, losses and draws, followed by the match result
- Option to play again

## 🧠 Concepts Used

- Functions: `get_winner()`, `play_game()`
- Lists (the computer's choices and the valid player choices)
- `for` and `while` loops, conditions (`if` / `elif` / `else`)
- String handling: `strip()` and `lower()` to clean the input
- Counters for the player, computer and draw scores

## ⚙️ Requirements

Python 3.x (no external libraries needed). Check your version with `python --version`.

## ▶️ How to Run

Save the program as `rock_paper_scissors.py`, open a terminal in the same folder and run:

```bash
python rock_paper_scissors.py
```

## 🎮 Controls

Type `rock`, `paper` or `scissors` and press Enter. After the three rounds, type `y` to play again or `n` to exit.

| Choice | Beats |
|---|---|
| rock | scissors |
| scissors | paper |
| paper | rock |

## 🧪 Test Cases

The computer's moves are fixed for testing: round 1 = scissors, round 2 = rock, round 3 = paper. Player inputs are listed in round order.

| No. | Test | Input | Expected Output |
|---|---|---|---|
| 1 | Player wins the match | rock, paper, scissors | You win all three rounds; Result: You win the match! |
| 2 | Computer wins the match | paper, scissors, rock | Computer wins all three rounds; Result: Computer wins the match. |
| 3 | All rounds drawn | scissors, rock, paper | Draw in every round; Result: Match drawn. |
| 4 | Mixed result | rock, rock, rock | You win, Draw, Computer wins; Final Score 1 / 1 / 1; Result: Match drawn. |
| 5 | Invalid choice | stone | Invalid choice. Enter rock, paper or scissors. |
| 6 | Capital letters and spaces | ` ROCK ` | Accepted as `rock` |
| 7 | Play again | y after a match | A new match starts at Round 1 with scores reset |
| 8 | Exit game | n after a match | Thanks for playing! |
| 9 | Invalid replay answer | x | Please enter y or n: |

## 🔍 How It Works

1. The scores for the player, computer and draws are set to 0.
2. For each of the three rounds, the program asks for a choice and repeats until it is rock, paper or scissors.
3. The computer's choice for that round is shown.
4. `get_winner()` compares both choices and returns `Draw`, `You win` or `Computer wins`.
5. The matching score is increased.
6. After three rounds, the final score is printed and the scores are compared to decide the match result.
7. The player is asked whether to play again (`y`) or exit (`n`).

## 📁 Project Structure

```
rock-paper-scissors/
├── rock_paper_scissors.py
└── README.md
```

## 🚀 Possible Improvements

- Use `random.choice()` so the computer plays differently every match (`random` is imported but the moves are currently fixed for testing)
- Let the player choose the number of rounds
- Overall scoreboard across several matches
- Graphical version using Tkinter or Pygame

## ✅ Conclusion

This project demonstrates basic Python programming concepts through a complete player-versus-computer game with input validation, round-by-round scoring, a match result and replay.

## 👨‍🏫 Project Mentor

Mentored by: Mr. Satyaprakash Sethy  
GitHub: @SARYAPRAKASHSETHY  
Role: Python Mentor / Technical Guide
