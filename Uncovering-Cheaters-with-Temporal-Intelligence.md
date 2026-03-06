# Uncovering Cheaters with Temporal Intelligence: A New Approach to Detecting Hidden Duplicates in Gaming Data

Cheating in video games is almost as old as gaming itself—but as games have grown increasingly connected and data-driven, so have the ways people bend the rules. On platforms like Sony’s PlayStation Network (PSN), achievement data (trophies) reveal a user’s progress through a game. And sometimes, duplicated or manipulated trophy records can expose when a player has cheated.
But catching these cheats is tough. Trophy data is temporal, variable-length, and full of attributes that don’t always help identify suspicious behavior. Traditional duplicate detection tools mostly rely on similarity scores, which struggle to interpret subtle ordering patterns in timestamps.

Our study proposes a powerful new method to spot semantic duplicates—records that describe the same event even when they’re not identical—by combining a well-known deduplication technique with the Longest Common Subsequence (LCS). The result is a lightweight, unsupervised, and surprisingly accurate way to catch cheaters hiding in temporal datasets.

Let’s break it down.

## Why Duplicate Detection Matters for Cheating

On PSN, every game has a list of trophies players can earn. Each trophy has a timestamp marking the exact moment the player unlocked it. If two users have suspiciously similar progress patterns—or if one player's timestamps were modified—they may be using:

•	Decrypted save files
•	Custom firmware (CFW)
•	Copied achievement templates

These activities violate Sony’s terms and can artificially inflate ranking systems.

But detecting this behavior is difficult because:

•	Not all trophies need to be earned in a strict order.
•	Trophy records vary widely across games.
•	Low-information fields (names, descriptions, rarity) can mislead similarity-based tools.

This is where temporal inference comes in.

## ASNM + LCS: A Smarter Way to Find Hidden Duplicates

Our research introduces an enhanced method called ASNM + LCS, which builds on the Adaptive Sorted Neighborhood Method (ASNM)—a common baseline for deduplication. ASNM flags duplicates based on a similarity threshold, but it cannot understand whether timestamps follow a logical order.

The new addition, LCS, fills that gap.

## What LCS Adds

LCS inspects the sequences of timestamps across records with the same game ID (the blocking key) and infers:

1.	**Constrained Order:** Events that always occur in a specific relative order.

2.	**Unconstrained Order:** Events that can occur in any order.

This lets the system identify two key cheat indicators:

•	Partial Order Violations: The record violates the inferred required trophy order.
•	Unconstrained Order Matches: A long segment of shuffle able trophies appears in exactly the same order as another record—highly unlikely unless duplicated.

With this approach, the system can detect semantic duplicates that look legitimate on the surface but are suspicious when analyzed temporally.

## The Dataset: 22,794 PSN Trophy Records

The study analyzed nearly 23,000 PSN records from 50 popular games. Manual and automated labeling identified about 1.3% as true duplicates—consistent with community statistics estimating 1–2% cheating rates.

Each record includes:
•	User ID
•	Game ID
•	Trophy details
•	Trophy timestamps (converted to Unix time)

This kind of structured, timestamp-rich data is ideal for seeing temporal inconsistencies that similarity-based systems overlook.

## What the Experiments Showed

We compared ASNM and ASNM + LCS using metrics like precision, recall, F1, and MCC across similarity thresholds from 0.9 to 1.0. The results were striking: 

**ASNM + LCS improved performance at every threshold**

•	Up to 32% higher F1 scores
•	Far fewer false positives and false negatives
•	Detected 106 duplicates that ASNM completely missed

**Even better:** the LCS logic added only 3.79% additional runtime overhead, making it practical even for large datasets.
Z-tests confirmed the improvement was statistically significant
Across all thresholds, the enhanced method showed significantly fewer classification errors.

## Real Cheating Examples

One compelling case involved the game Uncharted: Drake’s Fortune, where a cheater copied another user’s legitimate timestamps but shifted all times by exactly 60 seconds—except one. The altered order hinted at tampering, and the LCS-based system caught it without needing any prior domain knowledge about the game’s trophy structure.
Patterns like these are invisible to conventional similarity tools, but temporal inference illuminates them clearly.

## Why This Matters Beyond Gaming
While our research uses PSN trophies as a case study, the method applies to any structured temporal dataset where duplication is suspicious:

•	Cybersecurity logs
•	Financial transaction systems
•	Healthcare event streams
•	Supply-chain timelines
•	Educational systems tracking progress or submissions

Anywhere timestamps imply behavior, temporal deduplication can reveal anomalies.

## Future Directions

We outline several ways to enhance the approach:
•	Using elapsed time to strengthen duplication rules
•	Improving sampling for better LCS accuracy
•	Exploring alternative sequence inference algorithms
•	Adopting a different baseline method for even better runtime performance
•	Applying the technique to new domains beyond cheat detection

## Final Thoughts

Our research demonstrates a powerful principle: understanding temporal relationships can expose hidden patterns that similarity scores miss.
By combining ASNM with LCS-based inference, the authors deliver a practical, efficient, and domain-agnostic method to detect subtle duplications in temporal data—revealing hidden behaviors like cheating with remarkable accuracy.
As time-stamped data continues to grow across industries, methods like this may become essential tools for maintaining data integrity, detecting anomalies, and uncovering adversarial behavior that is otherwise invisible.

