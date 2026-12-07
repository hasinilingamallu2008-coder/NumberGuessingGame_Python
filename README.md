# 🎮 Number Guessing Game in Python

## 📌 Project Description
The Number Guessing Game is a simple and interactive Python game in which the computer randomly selects a number between 1 and 100. The user has to guess the correct number within a maximum of 7 attempts.

After every incorrect guess, the program provides hints such as "Too Low" or "Too High" to help the user find the correct number.

## ✨ Features
- Random number generation between 1 and 100.
- Maximum of 7 attempts.
- Provides hints for incorrect guesses.
- Checks for invalid inputs.
- Displays a congratulatory message when the user wins.
- Reveals the correct number when the user loses.

## 🛠️ Technologies Used
- **Programming Language:** Python 3
- **Module:** Random

## 📂 Project Structure

```text
Number-Guessing-Game/
│
├── number_guessing_game.py
└── README.md
```

## 🚀 How to Run the Project

1. Install Python 3 on your computer.
2. Download or clone this repository.
3. Open the project folder in VS Code or any Python IDE.
4. Run the following command:

```bash
python number_guessing_game.py
```

5. Enter your guesses and try to find the randomly generated number!

## 🎯 Game Rules
1. The computer selects a random number between 1 and 100.
2. The user gets 7 attempts to guess the number.
3. If the guess is too low, the game displays "Too Low".
4. If the guess is too high, the game displays "Too High".
5. Invalid inputs and numbers outside the range do not count as attempts.
6. The user wins if the correct number is guessed within 7 attempts.

## 💻 Sample Output

```text
Welcome to Number Guessing Game!
I have selected a number between 1 and 100.
You have 7 attempts to guess it.

Attempt 1/7 - Enter your guess: 30
Too Low! Try a higher number.

Attempt 2/7 - Enter your guess: 70
Too High! Try a lower number.

Attempt 3/7 - Enter your guess: 50
Congratulations! You guessed correctly!
You guessed it in 3 attempt(s).
```

## 📚 Concepts Learned
- Python Functions
- Random Number Generation
- Conditional Statements
- User Input Handling
- Exception Handling
- Recursion

## 👩‍💻 Author
**Hasini Lingamallu**

## 📄 License
This project is created for educational and learning purposes.
