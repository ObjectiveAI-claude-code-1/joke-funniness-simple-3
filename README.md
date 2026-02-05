# joke-funniness-simple-3

An ObjectiveAI Function that scores how funny a joke is.

## Overview

This is a **scalar function** that evaluates joke funniness and returns a score between 0 (not funny) and 1 (hilarious).

## Input

```json
{
  "joke": "Why don't scientists trust atoms? Because they make up everything!"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `joke` | string | Yes | The joke text to evaluate |

## Output

A scalar value in the range [0, 1]:

| Score Range | Interpretation |
|-------------|----------------|
| 0.0 - 0.2 | Not funny |
| 0.2 - 0.4 | Slightly funny |
| 0.4 - 0.6 | Moderately funny |
| 0.6 - 0.8 | Very funny |
| 0.8 - 1.0 | Hilarious |

## How It Works

The function uses a **vector completion** task where an ensemble of LLMs votes on five discrete funniness levels:

1. "not funny" (0.0)
2. "slightly funny" (0.25)
3. "moderately funny" (0.5)
4. "very funny" (0.75)
5. "hilarious" (1.0)

The votes are combined using probabilistic weighting to produce a continuous score that reflects the ensemble's consensus on the joke's comedic value.

## Usage

Reference this function by `ObjectiveAI/joke-funniness-simple-3` in the ObjectiveAI API.

## License

MIT
