# Joker's Luck

A card game in Python where the first player to pull a Joker loses. You can play against a friend or against an AI that works out its exact chance of winning for every possible move.

![Charts of win chances in Joker's Luck](chart.png)

## Rules

- The deck has 54 cards, including 2 Jokers.
- Players take turns. On your turn you can:
  1. Pull 1 to 3 cards
  2. Skip your turn (once per game)
  3. Shuffle the deck, then pull 1 to 3 cards
- Whoever pulls a Joker loses.
- Skipping a second time also makes you lose.

## How the AI decides

On every turn, the AI calculates its chance of winning for each move it could make: pulling 1, 2 or 3 cards, or using its skip.

- **Surviving a pull:** the chance of not hitting a Joker is multiplied for each card drawn. For example, with 50 cards left, one pull is safe 48 out of 50 times.
- **Looking ahead:** if the AI survives, the other player moves next, and the other player's chance of winning is the AI's chance of losing. So the code calls itself to solve the next turn, and the one after that, all the way to the end of the deck.
- **Remembering results:** `lru_cache` saves every situation it has already solved (cards left and who still has a skip), so each one is only worked out once.

The AI then plays whichever move gives it the best chance of winning.

## What the charts show

- **Left:** the chance that the player about to move wins as the deck shrinks. Holding the only skip is a real advantage late in the game. With 10 cards left, it raises your chance of winning from 44.4% to 55.6%.
- **Right:** the chance of winning after pulling 1, 2 or 3 cards. Pulling 1 card is always the best pull, which is why the AI never pulls more than 1.

With a full deck and perfect play from both sides, the first player wins about 49.1% of the time, so the game is close to fair.

## How to run it

1. Open `Jokers_Luck.ipynb` in [Google Colab](https://colab.research.google.com/).
2. Run the first code cell to load the game.
3. Run the second cell to play.
4. Run the last cell to draw the charts.

## Built with

Python, NumPy, Matplotlib and Google Colab.
