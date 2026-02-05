# joke-funniness-simple-3: Scoring the Funniness of Jokes

## Purpose

The `joke-funniness-simple-3` function is a scalar ObjectiveAI Function designed to evaluate and score how funny a joke is. Given a joke as input, it returns a single score between 0 and 1, where 0 represents "not funny at all" and 1 represents "extremely funny."

This function addresses the inherently subjective nature of humor by leveraging an ensemble of LLMs with different "personalities" and perspectives. Rather than relying on a single model's opinion, the function aggregates multiple viewpoints to produce a more balanced, robust assessment of comedic value.

## The Challenge of Quantifying Humor

Humor is one of the most subjective human experiences. What makes one person laugh might leave another completely unmoved. Factors influencing perceived funniness include:

- **Cultural background**: Jokes often rely on shared cultural references
- **Personal experiences**: Individual history shapes what resonates
- **Mood and context**: The same joke can land differently depending on circumstances
- **Linguistic preferences**: Wordplay, timing, and delivery style preferences vary
- **Age and generation**: Different generations find different things funny

Despite this subjectivity, there are identifiable patterns in what tends to be funny. The `joke-funniness-simple-3` function attempts to capture these patterns through ensemble voting.

## Inputs

The function accepts a single input:

| Field | Type | Description |
|-------|------|-------------|
| `joke` | string | The joke text to evaluate |

The joke can be in any format:
- One-liners ("I told my wife she was drawing her eyebrows too high. She looked surprised.")
- Question-and-answer format ("Why don't scientists trust atoms? Because they make up everything!")
- Short narratives or anecdotes
- Puns and wordplay
- Observational humor
- Self-deprecating jokes

## Outputs

The function returns a **scalar score** in the range [0, 1]:

| Score Range | Interpretation |
|-------------|----------------|
| 0.0 - 0.2 | Not funny; may be confusing, offensive, or simply miss the mark |
| 0.2 - 0.4 | Slightly amusing; might elicit a mild smile |
| 0.4 - 0.6 | Moderately funny; likely to get a chuckle |
| 0.6 - 0.8 | Quite funny; likely to produce genuine laughter |
| 0.8 - 1.0 | Hilarious; exceptionally clever, surprising, or well-crafted |

## Use Cases

### 1. Content Curation and Recommendation
Platforms hosting user-generated content (social media, forums, entertainment apps) can use this function to surface the funniest jokes, improving user engagement and satisfaction.

### 2. Comedy Writing Assistance
Writers, comedians, and content creators can use this function to evaluate draft material, helping them refine jokes before performance or publication.

### 3. Chatbot and AI Assistant Enhancement
Conversational AI systems can use this function to select the best jokes from a pool of options, improving their ability to entertain users appropriately.

### 4. A/B Testing for Marketing
Marketing teams can evaluate the humor level of ad copy or social media content to predict engagement.

### 5. Educational Tools
Language learning applications can use humor scoring to help students understand what makes jokes work in a foreign language.

### 6. Content Moderation
Combined with other signals, humor scoring can help distinguish between benign jokes and potentially problematic content masquerading as humor.

## Qualities and Values to Evaluate

The function must consider multiple dimensions of humor quality:

### 1. Surprise and Subversion of Expectations

The foundation of most humor is the unexpected. A good joke sets up an expectation and then subverts it in a satisfying way.

- **Setup clarity**: Does the joke establish a clear premise?
- **Misdirection effectiveness**: Does the setup lead the audience in one direction?
- **Punchline surprise**: Does the resolution genuinely subvert expectations?
- **Logical consistency**: Despite the surprise, does the punchline make sense in retrospect?

A joke scoring high on surprise might be: "I'm reading a book about anti-gravity. It's impossible to put down." The pun on "put down" works because it's unexpected yet perfectly logical.

### 2. Cleverness and Wit

Intellectual humor appeals through its ingenuity and wordcraft.

- **Linguistic creativity**: Puns, double meanings, and wordplay
- **Structural elegance**: Economy of words; nothing wasted
- **Layered meaning**: Jokes that work on multiple levels
- **Originality**: Fresh perspectives rather than tired formulas

Example: "Time flies like an arrow; fruit flies like a banana." This joke works through grammatical ambiguity, requiring the listener to parse the sentence two different ways.

### 3. Relatability and Universality

Humor often derives from shared human experiences.

- **Common experiences**: Situations most people recognize
- **Emotional truth**: Observations that ring true
- **Social commentary**: Insights about human behavior
- **Generational accessibility**: Avoiding overly niche references

Example: "Why do we press harder on the remote control when we know the batteries are dead?" This works because almost everyone has done this irrational thing.

### 4. Timing and Structure

Even in written form, jokes have rhythm and pacing.

- **Setup length**: Not too long, not too short
- **Punchline positioning**: Typically at the very end
- **Word choice**: The funniest word often has hard consonants (k, p, t sounds)
- **Information sequencing**: Revealing just enough, in the right order

### 5. Emotional Tone

The emotional quality of humor matters.

- **Playfulness**: Light-hearted, inviting the audience to enjoy
- **Self-awareness**: Jokes that acknowledge their own joke-ness can be funnier
- **Warmth vs. edge**: Some humor is gentle, some has bite
- **Absurdity level**: From mild exaggeration to complete nonsense

### 6. Avoiding Negative Qualities

Certain qualities diminish funniness:

- **Confusion**: If the audience doesn't understand, they can't laugh
- **Predictability**: Seeing the punchline coming ruins it
- **Cruelty**: Humor at others' expense often falls flat
- **Try-hard energy**: Jokes that strain too hard for laughs
- **Datedness**: References that no longer land
- **Offensive content**: Material that alienates rather than entertains

## The "Simple" Approach

The "simple-3" designation indicates this is the third iteration of a simplified joke funniness scorer. The simplicity manifests in:

1. **Single input**: Just the joke text, no additional context
2. **Single output**: One scalar score, not broken down by humor dimensions
3. **Direct evaluation**: Using vector completion to directly rate funniness levels

This simplicity makes the function easy to use while still providing meaningful scores. More complex versions might accept additional context (audience demographics, delivery context) or return multi-dimensional scores.

## Evaluation Strategy

The function will use a **vector completion** approach where LLMs vote on discrete funniness levels:

- **Not funny**: The joke doesn't work at all
- **Slightly funny**: Minimal comedic value
- **Moderately funny**: Decent humor, works reasonably well
- **Very funny**: Strong comedic effect
- **Hilarious**: Exceptional humor, top-tier comedy

Each level maps to a numeric value, and the weighted votes produce the final scalar score. This approach:

1. Gives LLMs clear categories to choose from
2. Captures uncertainty (votes spread across categories indicate ambiguity)
3. Produces nuanced scores through probability-weighted averaging
4. Leverages ensemble diversity for robustness

## Philosophy

Humor is deeply human. It requires understanding context, social norms, language nuances, and emotional states. By asking multiple LLMs with different configurations to evaluate jokes, we're not claiming to definitively measure funniness—we're approximating a consensus view of comedic value.

The function embraces several philosophical positions:

1. **Humor has learnable patterns**: While subjective, funniness isn't arbitrary
2. **Diversity improves judgment**: Multiple perspectives yield better estimates than single opinions
3. **Simplicity has value**: A usable, simple scorer beats an unusable complex one
4. **Scores are guides, not verdicts**: The output informs human judgment rather than replacing it

The `joke-funniness-simple-3` function is a tool for understanding humor at scale—not the final word on what's funny, but a useful signal for anyone working with comedic content.
