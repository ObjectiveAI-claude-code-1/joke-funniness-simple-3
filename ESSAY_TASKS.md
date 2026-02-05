# joke-funniness-simple-3: Task Definitions

This document defines the tasks required for the `joke-funniness-simple-3` function to evaluate joke funniness. Each task corresponds to an entry in the function's `tasks` array.

---

## Task Design Philosophy

Since this is a "simple" function (as indicated by the name), we aim for a streamlined approach:

1. **Single task**: One vector completion that directly evaluates overall funniness
2. **Clear response options**: Discrete funniness levels that map naturally to a [0, 1] score
3. **Intuitive output mapping**: Linear interpolation from response scores to final scalar

A more complex version might have separate tasks for surprise, cleverness, relatability, etc., with weighted combination. This simple version collapses all dimensions into a single holistic evaluation.

---

## Task 1: Overall Funniness Evaluation

### Purpose

Evaluate the overall funniness of the joke by having the ensemble vote on discrete funniness levels. This single task captures the holistic comedic value, implicitly considering all the qualities discussed in ESSAY.md (surprise, cleverness, relatability, timing, tone).

### Task Type

`vector.completion` - The ensemble votes on which funniness level best describes the joke.

### Prompt Design

The prompt should:
1. Present the joke clearly
2. Ask for a funniness rating
3. Not over-constrain the evaluation criteria (let LLMs use their judgment)

**Prompt structure:**
```
Rate how funny the following joke is:

"{joke}"

Select the option that best describes the funniness of this joke.
```

### Response Options

Five discrete levels that span the full range of funniness:

| Response | Description | Mapped Score |
|----------|-------------|--------------|
| `not funny` | The joke fails to amuse; confusing, flat, or misses entirely | 0.0 |
| `slightly funny` | Minimal humor; might produce a weak smile at best | 0.25 |
| `moderately funny` | Decent humor; likely to get a small chuckle | 0.5 |
| `very funny` | Strong comedic effect; produces genuine laughter | 0.75 |
| `hilarious` | Exceptional humor; clever, surprising, and delightful | 1.0 |

### Output Expression

The task output expression converts the vector completion scores into a scalar value using weighted averaging:

```
score = (scores[0] * 0.0) + (scores[1] * 0.25) + (scores[2] * 0.5) + (scores[3] * 0.75) + (scores[4] * 1.0)
```

Where `scores[i]` is the normalized vote weight for each response option. This produces a continuous score in [0, 1] that reflects the ensemble's consensus.

### Why This Works

- **Probabilistic voting**: If the ensemble is uncertain between "moderately funny" and "very funny," the scores might be [0.0, 0.0, 0.4, 0.6, 0.0], producing a score of 0.65—appropriately between the two levels.
- **Ensemble diversity**: Different LLM personalities may favor different humor styles, producing a balanced overall assessment.
- **Simplicity**: One task, one score, easy to understand and use.

---

## Alternative Tasks (Not Implemented in Simple Version)

For reference, here are tasks that a more complex version might include:

### Task A: Surprise Evaluation
Evaluate how well the joke subverts expectations. Does the punchline genuinely surprise?

### Task B: Cleverness Evaluation
Evaluate the wit and linguistic creativity. Are there puns, wordplay, or clever constructions?

### Task C: Relatability Evaluation
Evaluate how universal and relatable the joke is. Will most people connect with it?

### Task D: Structure Evaluation
Evaluate the timing and construction. Is the joke well-paced with a clean punchline?

### Task E: Tone Evaluation
Evaluate the emotional quality. Is the joke warm, edgy, absurd, or dry?

These would each be vector completion tasks with their own response scales, combined via profile weights to produce the final score. The simple version forgoes this granularity in favor of a single holistic evaluation.

---

## Summary

| Task | Type | Purpose | Output |
|------|------|---------|--------|
| Overall Funniness | `vector.completion` | Holistic funniness rating across 5 levels | Scalar in [0, 1] via weighted average |

The `joke-funniness-simple-3` function uses exactly one task that directly produces the final scalar score. This design prioritizes simplicity and usability while still leveraging the power of ensemble voting for robust humor evaluation.
