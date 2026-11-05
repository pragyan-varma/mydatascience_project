# Roadmap

Ordered by dependency rather than appeal: work that makes later changes safe or
measurable comes first. Each item links to its backlog issue.

## Now

- **Retrain button doesn't reload the model** ([#7](https://github.com/pragyan-varma/mydatascience_project/issues/7)) — retraining from
  the dashboard saves a new model, but the app keeps serving the old one until the server
  restarts. A correctness bug, so it goes first.
- **Test coverage for the Elo engine** ([#1](https://github.com/pragyan-varma/mydatascience_project/issues/1)) — every model improvement
  below changes how ratings feed predictions. Tests come first so those changes can't
  silently break the core signal.
- **Run from a fresh clone without Kaggle credentials** ([#2](https://github.com/pragyan-varma/mydatascience_project/issues/2)) — right
  now a reviewer can't launch the app without setting up API access. Also unblocks the
  live demo.

## Next

- **Calibration check** ([#3](https://github.com/pragyan-varma/mydatascience_project/issues/3)) — accuracy and log loss don't show whether
  a "30% draw" actually happens 30% of the time. Needed before the draw work, so there's
  a way to tell whether it helped.
- **Model draws explicitly** ([#4](https://github.com/pragyan-varma/mydatascience_project/issues/4)) — draws are 21.4% of outcomes and the
  model under-predicts them. Depends on #3.
- **Live demo** ([#5](https://github.com/pragyan-varma/mydatascience_project/issues/5)) — a public link removes setup entirely. Depends on #2.

## Later

- **Squad-level features** ([#6](https://github.com/pragyan-varma/mydatascience_project/issues/6)) — injuries and lineups are the largest
  missing signal, but no historical data source has been identified yet. Highest
  potential gain, highest uncertainty.

## Assumptions

These shape the ordering above and none have been validated.

- **The users are assumed, not researched.** The personas in the README and in backlog
  stories describe who the project was designed for. Nobody has been interviewed.
- **Draw accuracy matters to users.** If users mostly care about the headline pick, #4
  drops in priority.
- **Setup friction is the main barrier to trying the project.** If it isn't, #2 and #5
  matter less than model quality.

The next step for testing these is putting the dashboard in front of a handful of target
users and re-ranking this list based on what they actually do with it.
