# Number Guessing Game

## About

A Python number guessing game where the computer picks a secret number between 1 and 100 and the player keeps guessing until they find it. After each wrong guess, the game tells the player whether to go lower or higher, and at the end it shows how many guesses were taken.

## How to Play

1. The game starts with `=== The Perfect Guess Game ===` and asks you to `Guess a number between 1 and 100`.
2. Type your guess at the `Enter your guess:` prompt.
3. If your guess is too high, the game prints `Lower number please!`
4. If your guess is too low, the game prints `Higher number please!`
5. Keep guessing until you get it right. The game then prints `Congratulations! You guessed it right!` and the `Number of guesses taken:`.

## How to Run

```bash
python main.py
```

## Concepts Used

- `random` module (`random.randint`) to generate the secret number
- `while` loop to keep asking until the guess is correct
- Conditionals (`if` / `elif`) for the higher/lower hints
- User input with `input()` and `int()` conversion
- A counter variable to track the number of guesses

## Author

[Utkarsh Srivastav](https://github.com/srivastav-utkarsh26)
