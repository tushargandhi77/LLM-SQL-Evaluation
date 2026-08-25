# LLM-SQL-Evaluation

Benchmark LLMs on text-to-SQL tasks using a real SQLite database built from IPL cricket data.

This project turns raw IPL match and ball-by-ball CSV files into a focused `2021-2024`
SQLite database, asks several OpenRouter-hosted LLMs to write SQL for a curated
question set, executes the generated SQL, and scores each model by comparing the
returned data with known-good query results.

## What You Learn From This Project

- How to build a small, reproducible SQLite benchmark database from CSV data.
- How to expose only the database schema to an LLM, not the answer data.
- How to create a golden dataset with natural-language questions, reference SQL,
  expected results, and metadata.
- How execution accuracy differs from string matching. A query is correct when it
  returns the right data, even if the SQL text is different.
- How to evaluate practical text-to-SQL behavior across multiple LLMs.

## Repository Layout

| File | Purpose |
| --- | --- |
| `data/matches.csv` | Raw IPL match-level data. |
| `data/deliveries.csv` | Raw IPL ball-by-ball delivery data. |
| `db.py` | Builds `ipl_2021_2024.db` from the two raw CSV files. |
| `ipl_2021_2024.db` | SQLite database used by the benchmark. |
| `schema_extractor.py` | Prints database schema, samples rows, and writes `schema.sql`. |
| `schema.sql` | Schema text included in the model prompt. |
| `golden_dataset_generator.py` | Defines 20 hard/brutal benchmark questions and reference SQL. |
| `make_golden_dataset.py` | Builds `golden_hard.csv` from `golden_dataset_generator.py`. |
| `golden_dataset.csv` | Checked-in golden dataset used by `main.py`. |
| `model_openrouter_slug.py` | List of model display names and OpenRouter model slugs. |
| `evaluator.py` | Compares gold query results with generated query results. |
| `main.py` | Runs the full multi-model benchmark and writes `eval_results.csv`. |
| `first_test.py` | Minimal one-question, one-model smoke test. |
| `eval_results.csv` | Detailed saved results from a benchmark run. |

## End-To-End Flow

The project is easiest to understand as a pipeline.

### 1. Start With Raw IPL CSV Data

The source files live in `data/`:

- `matches.csv`: one row per match, including season, teams, toss, winner, venue,
  and match metadata.
- `deliveries.csv`: one row per delivery, including batter, bowler, runs, extras,
  wickets, innings, over, and ball number.

The current raw files contain 1,095 matches and 260,920 deliveries before the
project filters them down.

### 2. Build The SQLite Database

Run:

```bash
python db.py
```

`db.py` performs these steps:

1. Loads `data/matches.csv`.
2. Parses the `date` column and filters matches to years `2021`, `2022`, `2023`,
   and `2024`.
3. Collects the filtered match IDs.
4. Loads `data/deliveries.csv`.
5. Keeps only deliveries whose `match_id` belongs to the filtered matches.
6. Writes two SQLite tables, `matches` and `deliveries`, into `ipl_2021_2024.db`.
7. Adds indexes on `matches(id)` and `deliveries(match_id)` for faster joins.
8. Prints sanity checks, including row counts, orphan delivery count, and date range.

The key relationship is:

```text
matches.id  ->  deliveries.match_id
```

### 3. Extract The Prompt Schema

Run:

```bash
python schema_extractor.py
```

This script inspects `ipl_2021_2024.db` and writes the database DDL to
`schema.sql`. The schema is what the LLM receives in its prompt.

It also prints:

- `CREATE TABLE` statements.
- Column names and SQLite types.
- Three sample rows per table.

There is an optional `RENAME` switch in `schema_extractor.py`. If set to `True`,
the script creates a renamed copy of the database and schema. This can help test
whether a model is actually reasoning from the schema instead of relying on
memorized public dataset column names.

### 4. Understand The Golden Dataset

`golden_dataset.csv` is the benchmark input consumed by `main.py`.

Each row contains:

| Column | Meaning |
| --- | --- |
| `id` | Question identifier. |
| `difficulty` | Difficulty label, such as `hard` or `brutal`. |
| `question` | Natural-language question sent to the LLM. |
| `gold_sql` | Reference SQL query. |
| `gold_result_json` | Expected result rows and columns, stored as JSON. |
| `n_rows` | Number of rows expected from the reference SQL. |
| `order_sensitive` | Whether row order must match exactly. |

The gold SQL is not used as a string answer. It is used to precompute the expected
result. This is important: many different SQL queries can be correct if they
return the same data.

### 5. Generate Or Modify A Golden Dataset

`golden_dataset_generator.py` contains a 20-question hard-tier dataset. The
questions are designed to stress common text-to-SQL failure modes:

- `NULL` handling.
- Ratio calculations.
- `HAVING` thresholds.
- Legal-ball counting in cricket.
- Correct wicket attribution.
- Multi-level subqueries and CTEs.
- Self-referential team logic.
- Innings and phase filters, such as powerplay and death overs.

Run:

```bash
python make_golden_dataset.py
```

This writes `golden_hard.csv`.

Note: `main.py` currently reads `golden_dataset.csv`, not `golden_hard.csv`.
To benchmark a newly generated hard dataset, either rename/copy the output to
`golden_dataset.csv` or change `GOLDEN_PATH` in `main.py`.

### 6. Configure The Models

The model list is defined in `model_openrouter_slug.py`:

```python
MODELS = [
    ("GPT-5.6 Terra",   "openai/gpt-5.6-terra-pro"),
    ("Kimi K3",         "moonshotai/kimi-k3"),
    ("Grok 4.5",        "x-ai/grok-4.5"),
    ("Claude Sonnet 5", "anthropic/claude-sonnet-5"),
    ("MiniMax M3",      "minimax/minimax-m3"),
]
```

Each tuple is:

```text
(friendly display name, OpenRouter model slug)
```

Edit this list to add, remove, or rename models.

### 7. Run A Smoke Test

Before running the full benchmark, you can send one question to one model:

```bash
python first_test.py
```

This script:

1. Loads `schema.sql`.
2. Sends one fixed question to the configured model.
3. Prints the raw model output.

It does not clean, execute, or score the SQL. It is useful for confirming that
OpenRouter and the prompt path are working.

### 8. Run The Full Evaluation

Run:

```bash
python main.py
```

`main.py` does the complete benchmark:

1. Loads environment variables from `.env`.
2. Reads `schema.sql`.
3. Reads `golden_dataset.csv`.
4. Opens `ipl_2021_2024.db`.
5. Loops through every model in `MODELS`.
6. Sends each natural-language question to the current model.
7. Cleans the model response into executable SQL.
8. Runs the generated SQL against SQLite.
9. Compares the generated result to the gold result.
10. Prints per-question verdicts.
11. Prints a final scoreboard.
12. Saves detailed rows to `eval_results.csv`.

## Evaluation Logic

The evaluator checks execution accuracy, not SQL text similarity.

For each generated query:

- If the SQL fails to run, the verdict is `sql_error`.
- If the SQL runs and the result data matches, the verdict is `match`.
- If the SQL runs but returns different data, the verdict is `mismatch`.
- If comparison itself fails, the verdict is `compare_error`.

Column names are ignored. Values are canonicalized before comparison so that
minor type differences, such as `10` versus `10.0`, do not automatically fail.

By default, row order is ignored. For questions where ordering matters,
`order_sensitive` should be set to `TRUE`.

The evaluator also allows a one-column difference in some cases. For example,
if the gold answer is `player + count`, but the model returns only `player`, the
answer may still be accepted when the smaller row's values are a subset of the
larger row's values. This is useful for "who/which is highest" questions where
the natural answer may or may not include the metric.

## Setup

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it:

```bash
# Windows PowerShell
.\.venv\Scripts\Activate.ps1

# macOS/Linux
source .venv/bin/activate
```

Install dependencies:

```bash
pip install pandas python-dotenv langchain-openrouter langchain-core
```

Create a `.env` file:

```env
OPENROUTER_API_KEY=your_openrouter_api_key_here
```

## Common Commands

Build the SQLite database:

```bash
python db.py
```

Refresh the schema prompt file:

```bash
python schema_extractor.py
```

Validate the hard-tier reference SQL:

```bash
python golden_dataset_generator.py
```

Build `golden_hard.csv`:

```bash
python make_golden_dataset.py
```

Run one model/question smoke test:

```bash
python first_test.py
```

Run the full benchmark:

```bash
python main.py
```

## Current Result Snapshot

The checked-in `eval_results.csv` contains this scoreboard:

| Model | Correct | Accuracy |
| --- | ---: | ---: |
| GPT-5.6 Terra | 16/20 | 80% |
| Kimi K3 | 11/20 | 55% |
| Grok 4.5 | 18/20 | 90% |
| Claude Sonnet 5 | 17/20 | 85% |
| MiniMax M3 | 13/20 | 65% |

These numbers reflect the saved run only. They can change when model versions,
OpenRouter routing, prompts, or the golden dataset change.

## How To Extend The Benchmark

To add a new question:

1. Add a new dictionary to `GOLDEN` in `golden_dataset_generator.py`.
2. Include a stable `id`, difficulty label, natural-language question, and
   reference SQL.
3. Run `python golden_dataset_generator.py` to validate the SQL.
4. Run `python make_golden_dataset.py` to create `golden_hard.csv`.
5. Point `main.py` at the desired CSV file or replace `golden_dataset.csv`.
6. Run `python main.py`.

To add a new model:

1. Open `model_openrouter_slug.py`.
2. Add a `(display_name, slug)` tuple to `MODELS`.
3. Run `python main.py`.

To change the database slice:

1. Edit `YEARS` in `db.py`.
2. Run `python db.py`.
3. Run `python schema_extractor.py`.
4. Regenerate or verify the golden dataset because gold answers may change.

## Troubleshooting

`Missing OPENROUTER_API_KEY`

Create a `.env` file in the project root and add `OPENROUTER_API_KEY`.

`sql_error` in `eval_results.csv`

The model generated SQL that SQLite could not execute. Check the saved `sql`
column for syntax errors, wrong table names, unsupported functions, or invalid
columns.

`mismatch` for a query that looks reasonable

Run the model SQL and `gold_sql` manually against `ipl_2021_2024.db`. Cricket
queries often fail because of subtle details like legal deliveries, wides,
no-balls, wicket attribution, innings, or `NULL` values.

Unexpected schema results

Rebuild the database with `python db.py`, then regenerate `schema.sql` with
`python schema_extractor.py`.

## Important Design Choices

- SQLite is used because it is portable and easy to execute locally.
- Models receive schema text, not database samples during the main benchmark.
- Scoring is based on returned values rather than SQL similarity.
- The evaluator is intentionally somewhat lenient for answer shape, because real
  model answers often include or omit supporting metric columns.
- The database is filtered by parsed match date instead of the raw `season`
  string because the source dataset can contain mixed season formats.
