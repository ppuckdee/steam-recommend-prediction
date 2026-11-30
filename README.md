# Steam Review Recommendation Prediction

We predict whether a Steam reviewer recommends a game, using the review text plus the user and the game.

CSE 158 / 258 · MGTA 461 · DSC 256, Assignment 2, Fall 2026.

## Team

Juan Mo, Nick Puckdee, Snigdha Tiwari, Noopur

## Data

Australian Steam user reviews from Julian McAuley's dataset page: https://cseweb.ucsd.edu/~jmcauley/datasets.html

About 58,000 reviews, 88.5% of them positive.

## Results

We compared ten models using balanced error rate (BER, lower is better).

| Model | Test BER |
|---|---|
| Unigram bag-of-words + logistic regression (baseline) | 0.335 |
| Class-weighted logistic regression | 0.199 |
| Personalized logistic regression | 0.186 |
| Personalized Transformer logistic regression (best) | 0.175 |

## Files

- `workbook.ipynb`: notebook with code and results
- `workbook.html`: the notebook as HTML
- `Steam_Reviews_Assignment2.pptx`: slides
