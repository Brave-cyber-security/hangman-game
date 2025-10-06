# Hangman Game

A classic implementation of the Hangman word guessing game in Python.

## Description

This is a text-based implementation of the traditional Hangman game where a player tries to guess a hidden word letter by letter. The game includes visual representation of the hangman figure that builds with each incorrect guess.

## Features

- Random word selection from a word list
- Visual display of the hangman figure that progresses with wrong guesses
- User-friendly interface showing available letters and current progress
- Input validation to ensure only valid single letters are accepted
- Tracking of guessed letters and remaining guesses

## How to Play

1. Run the script using Python:
   ```
   python hangman.py
   ```
2. The computer will randomly select a word from the word list
3. You start with 6 guesses
4. Guess one letter at a time
5. If your guess is correct, the letter will appear in its correct position(s)
6. If your guess is wrong, part of the hangman figure will be drawn
7. Keep guessing until you either:
   - Correctly guess the entire word (win)
   - Use up all your guesses and complete the hangman figure (lose)

## Requirements

- Python 3.x
- words.txt file with a list of words

## Project Structure

- `hangman.py` - Main game file containing all game logic
- `words.txt` - Text file containing possible words to guess

## Future Improvements

- Implementation of the `hangman_with_hints` function to provide word hints
- Adding difficulty levels with different word lengths
- Adding a scoring system
- Including a larger word dictionary

## License

This project is open source and available for educational purposes.