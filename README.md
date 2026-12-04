# Project 4 - JSONPlaceholder Text Analysis

**Author** Abdellah Boudlal  
**Course** Web Mining and Applied NLP  
**Project period** November 2026

[Read my full project report](https://aboudlal.github.io/nlp-04-api-text-data/)

## Project overview

I used a Python EVTL pipeline to acquire JSON text, validate its structure, transform it with Polars, and save a CSV dataset. This project includes my initial word-count experiment on posts and my custom pipeline for comments.

## Phase 4 - Technical modification

I added `body_word_count` to the original post transformation. The expression `pl.col("body").str.count_matches(r"\S+")` counts non-whitespace groups in each body.

The processed file contains 100 posts, with a mean of 23.85 words per body and a range of 16 to 32. The first two posts contain 23 and 31 words.

- [Modified transformation](src/nlp/stage03_transform.py)
- [Raw post records](data/raw/case_raw.json)
- [Processed posts](data/processed/case_processed.csv)

## Phase 5 - Custom comments project

I adapted the pipeline to the JSONPlaceholder comments endpoint. My validation checks integer `postId` and `id` fields and string `name` and `body` fields. Transformation produces `post_id`, `comment_id`, `name`, `body`, and `body_word_count`.

The saved dataset contains 500 comments across 100 posts. Comment bodies average 24.028 words and range from 14 to 34 words. A total of 78.2% contain between 20 and 29 words.

![Percentage of posts and comments in each word-count range.](docs/assets/word-count-distribution.png)

These are demonstration records from JSONPlaceholder. The word-count feature supports length comparisons, and the report explains its limitations.

- [Custom configuration](src/nlp/config_boudlal.py)
- [Custom validation](src/nlp/stage02_validate_boudlal.py)
- [Custom transformation](src/nlp/stage03_transform_boudlal.py)
- [Raw comments](data/raw/comments_raw.json)
- [Processed comments](data/processed/comments_processed.csv)

## Run the pipeline

From the repository root, run these commands.

```powershell
uv sync
uv run python -m nlp.pipeline_api_json
```

The pipeline writes `data/raw/comments_raw.json` and `data/processed/comments_processed.csv`. The saved post files document the initial experiment.

## Verify and build the documentation

```powershell
uvx prek run --all-files
uv run python -m zensical build
```

## Documentation and sources

- [Published project report](https://aboudlal.github.io/nlp-04-api-text-data/)
- [Report source](docs/index.md)
- [Original example by Denise Case](https://github.com/denisecase/nlp-04-api-text-data)
- [JSONPlaceholder](https://jsonplaceholder.typicode.com/)
- [Professional Python Workflow Guide](https://denisecase.github.io/pro-analytics-02/)
- [License](LICENSE)
