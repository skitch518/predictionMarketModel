# predictionMarketModel

## Overview:
This project implements machine learning to identify crowd biases in prediction markets.

### Primary Goal:
To determine if retail investors accurately price known events such as a fg at the end of a close NBA game and if there is margin for profit over time.

### Key Insight:
Prediction markets like Kalshi reflect crowd beliefs, which can systematically misprice events due to emotional bias. 

## Problem Statement

### The Challenge
Can we systematically identify when crowd-estimated probabilities in prediction markets diverge from true probabilities for in-game NBA events?
Specific Focus (MVP)

Event: Field goal attempts in live NBA games
Market: Kalshi prediction markets (e.g., "Will the next FG be made?")
Decision: Trade only when model probability differs from market probability by a meaningful threshold
Success Metric: Positive expected value over statistically significant sample size

Why This is Hard

Efficient Markets: Sportsbooks are nearly efficient, but prediction markets with retail participants can have exploitable biases
Model Calibration: Raw ML outputs need careful probability calibration
Latency: Live events require fast data processing and decision-making
Risk Management: Poor position sizing can lead to ruin despite positive edge
Concept Drift: Player performance, rule changes, and injuries require continuous model updates.

## Project Status
🚧 **In Development** - Currently building MVP

## Disclaimer

This project is for educational and portfolio purposes. It is NOT financial advice. Always use paper trading before risking real capital. Past performance does not guarantee future results. Prediction markets involve risk of loss.
