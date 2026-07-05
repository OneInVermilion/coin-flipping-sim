# Coin Flipping Simulator

A simple terminal-based simulation of a coin-flipping betting game. The program repeatedly plays a game where winnings double with each consecutive heads until a tails is flipped, at which point the current winnings are claimed.

## How It Works

Each game follows these rules:

1. Start with **$1**.
2. Flip a fair coin.
3. If the result is **Heads**, double the current winnings and flip again.
4. If the result is **Tails**, stop the game and claim the current winnings.

The simulator repeats this process for the specified number of games and displays the results along with summary statistics.

## Usage

Run the program from the terminal:

```bash
coin.py <number>
```

Replace `<number>` with the number of games to simulate.

### Example

```bash
python coin.py 10000
```

This runs 10,000 independent simulations.

## Output

The program presents the results in a clean, terminal-friendly format, including:

* Number of games played
* Distribution of winnings
* Average winnings
* Highest winnings achieved
* Additional summary statistics
* Visualized output for easy interpretation
