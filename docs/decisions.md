# Decision log

The design choices behind the model and simulator, what each one bought, and what it
cost. Constants referenced here live in `src/elo.py`, `src/train_model.py`, and
`src/simulator.py`.

### 1. Elo ratings as the core signal

**Decision.** Build a custom Elo system and feed its ratings to the model, rather than
raw win rates or rankings.
**Why.** Elo adjusts for opponent strength and updates over time, so a win over a strong
side counts for more than a win over a weak one, and old results fade naturally.
**Tradeoff.** The constants (starting rating 1500, K-factors of 60/40/30 by tournament
tier, 100-point home advantage, goal-margin multiplier) follow the standard World
Football Elo method and were not tuned on this data.

### 2. Record ratings *before* each match

**Decision.** Store each team's pre-match rating as the training feature, then update.
**Why.** Using post-match ratings would leak the result into the feature that predicts
it, inflating every metric.
**Tradeoff.** None meaningful. This is a correctness requirement, not a preference.

### 3. Chronological holdout instead of a random split

**Decision.** Train on the first 90% of matches by date and evaluate on the most recent
10% (4,950 games from October 2021).
**Why.** A random split would let the model train on matches played after the ones it's
tested on, which can't happen when predicting a real tournament.
**Tradeoff.** One holdout window, so the reported metrics reflect a single period rather
than an average across several.

### 4. A small Random Forest over three features

**Decision.** Random Forest (300 trees, max depth 8, min leaf 20) on home Elo, away Elo,
and a neutral-venue flag.
**Why.** A nonlinear model that outputs three-way probabilities directly, with depth and
leaf limits to keep it from memorizing 49k matches.
**Tradeoff.** With only three features, most of the predictive power comes from the Elo
engine and the classifier choice matters relatively little. No comparison against
logistic regression has been run, so this is a reasonable choice rather than a measured
best one.

### 5. Report log loss next to accuracy

**Decision.** Lead the metrics with log loss against a class-prior baseline, not just
accuracy.
**Why.** Outcomes are imbalanced (49.7% home wins). A model that always picks the home
side scores 48.8% accuracy while being useless for probabilities. Log loss scores the
probabilities themselves.
**Tradeoff.** Log loss is harder to explain to a non-technical reader, so both are shown.

### 6. Shootout winners count as match winners in training labels

**Decision.** Knockout matches level after extra time are labeled with the shootout
winner, using the dataset's shootout records.
**Why.** A knockout match has to produce a winner, and the simulator needs to model who
advances.
**Tradeoff.** The model can't distinguish a shootout win from a regulation win, which
slightly overstates decisive results among closely matched teams.

### 7. Lock real results up to an as-of date

**Decision.** The simulator uses actual results for every match on or before a chosen
date, and simulates only what comes after.
**Why.** Makes the simulator replayable from any point in the tournament and keeps the
played portion of the bracket exactly true to reality.
**Tradeoff.** Requires the real fixtures to be present in the dataset, so the simulator
is specific to tournaments the data feed has already scheduled.

### 8. Reconstruct groups from fixtures rather than hardcoding them

**Decision.** Derive the 12 groups by finding connected components in the first 72
World Cup fixtures.
**Why.** Teams in the same group play each other, so the groups fall out of the fixture
graph without manual data entry.
**Tradeoff.** Depends on the first 72 fixtures of the tournament being exactly the
group stage. A schedule change in the source data would break this silently.

### 9. Simulated group tiebreaks use Elo, not goal difference

**Decision.** Inside a simulation, teams level on points are ranked by Elo, including
when the tied results were real, locked matches. Goal difference and goals scored are
used only when rebuilding the real bracket from the completed group standings.
**Why.** The simulator samples outcomes (win/draw/loss), not scorelines, so goal
difference doesn't exist for simulated games. Using one rule for the whole simulated
table keeps rankings consistent.
**Tradeoff.** Diverges from FIFA's real tiebreak rules, even for groups that have
already been played.

### 10. Rating-weighted penalty shootouts

**Decision.** Simulated shootouts favor the higher-rated team, with ratings raised to the
power 1.15 before comparison.
**Why.** Shootouts are close to a coin flip, but not entirely.
**Tradeoff.** The exponent was chosen by judgment, not fitted to historical shootout
results.

### 11. Cache match predictions

**Decision.** Memoize `predict_match` for each team pairing.
**Why.** A 10,000-run simulation calls the model for the same pairings thousands of
times, and the model is deterministic.
**Tradeoff.** The caches live for as long as the server process does. The dashboard's
refresh button clears Streamlit's cache, but these are Python `lru_cache` caches, which
it doesn't touch. A retrain from the dashboard writes the new model to disk while the app
keeps serving the old one until the server restarts. Tracked as [#7](https://github.com/pragyan-varma/mydatascience_project/issues/7).
