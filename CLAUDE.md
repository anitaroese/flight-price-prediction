# Project: Buy Now or Wait? Predicting Flight Prices and Price Drops
DTSC 3070 Intro to Machine Learning (Dr. Nawa Raj Pokhrel), final project.

## How I want to work
- Guide me step by step and explain the why. I write the code myself.
- Only write code when I explicitly ask. If I'm stuck, give hints first.
- Review my code when I share it and flag bugs or data leakage.
- Use passive voice in notebook text (e.g., "The data is split...", as in 02 and 03).
- Use passive voice in the report too (the professor requires it).
- For the report, give outlines and feedback on my drafts; don't write full sections unless I ask.

## Rules
- Only linear regression and classification models (LinearRegression, Ridge, LogisticRegression, Dummy baselines).
- Follow the professor's pipeline style in reference/ (ColumnTransformer -> Pipeline -> CV -> GridSearchCV).
- Temporal train/test split and TimeSeriesSplit; never random splits.
- Never modify files in reference/.

## Data (IMPORTANT)
- itineraries.csv is 31 GB: NEVER open or load it.
- sample_1pct.csv is a 1% random sample (used in notebook 01).
- Modeling data: data/selected_routes_labeled.csv (about 340 MB). Read only the header or a few rows (nrows=) to inspect it.
- All CSVs and data/ are gitignored; never commit them.

## Files
- 01_dataset_overview, 02_route_extraction, 03_EDA notebooks are done; 04_models.ipynb is next.
- figures/: saved plots for the report.
- reports/final_report.tex: final report (professor's LaTeX template).
- docs/: PDFs (proposal, EDA, final report).

## Git
- Commit messages use conventional prefixes: feat: (new code/features), docs: (reports, README, CLAUDE.md), fix:, refactor:, chore:.

## Delegation buckets
- I own (explain only, never write): target, split, feature choice, model choice, interpreting results, report argument.
- I draft, you review: pipeline, grid search, evaluation, savings metric.
- You may draft when I ask, I check: plot styling, LaTeX formatting/tables, BibTeX, git commands, debugging errors, repetitive code. Explain what you wrote.
- After each notebook section, ask me 2 questions about it before we move on.
