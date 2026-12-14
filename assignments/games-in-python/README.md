# 📘 Assignment: Hangman Game

## 🎯 Objective

Build a word-guessing game in Python to practice strings, loops, conditionals, random selection, and user input.

## 📝 Tasks

### 🛠️ Set Up the Game

#### Description
Create the starting state for a Hangman game. The program should choose a secret word and let the player make letter guesses.

#### Requirements
Completed program should:

- Choose a secret word at random from a predefined list.
- Show the word as underscores, with correctly guessed letters revealed (for example, `_ _ a _`).
- Ask the player to enter a letter and track the letters they have guessed.
- Update and display the word after each guess.

### 🛠️ Add Game Rules and Results

#### Description
Use a loop and conditional statements to continue the game until the player wins or runs out of incorrect guesses.

#### Requirements
Completed program should:

- Track and display how many incorrect guesses the player has remaining.
- Reduce the remaining guesses when the player guesses an incorrect letter.
- End the game when the player reveals the whole word or has no guesses remaining.
- Display a clear win or loss message; when the player loses, reveal the secret word.
