# Project 4 - JSONPlaceholder Text Analysis

**Author** Abdellah Boudlal  
**Course** Web Mining and Applied NLP  
**Documentation updated** December 4, 2026

I used an Extract, Validate, Transform, and Load (EVTL) pipeline to prepare API text for analysis. My first experiment added a word-count feature to 100 posts. I then adapted the pipeline to 500 comments and found that comment bodies averaged 24.03 words, with lengths from 14 to 34 words.

[View my GitHub repository](https://github.com/Aboudlal/nlp-04-api-text-data)

## Analytical questions

- How can I add a word-count feature to the original post dataset?
- What needs to change when the pipeline receives comments with a different JSON structure?
- How much does comment length vary in the processed dataset?

## Phase 4 - My technical modification

The original example retrieves records from the [JSONPlaceholder posts endpoint](https://jsonplaceholder.typicode.com/posts). Each post contains `userId`, `id`, `title`, and `body`. The original Transform stage selected these fields and calculated title and body lengths in characters.

I modified `stage03_transform.py` to add `body_word_count` while keeping the character-length columns. I used this Polars expression inside `with_columns`.

```python
pl.col("body").str.count_matches(r"\S+").alias("body_word_count")
```

The expression counts groups of non-whitespace characters. Spaces, tabs, and line breaks separate groups. This gives me a consistent word-count measure for comparing records before further NLP processing.

The saved CSV contains 100 posts and the new column. The first two results demonstrate how the feature differs from character count.

| Post ID | Body characters | Body words |
| --- | --- | --- |
| 1 | 158 | 23 |
| 2 | 206 | 31 |

Across the 100 posts, word counts range from 16 to 32, with a mean of 23.85. The second post in the table has a longer body by both measures.

- [Modified post transformation](https://github.com/Aboudlal/nlp-04-api-text-data/blob/main/src/nlp/stage03_transform.py)
- [Raw posts](https://github.com/Aboudlal/nlp-04-api-text-data/blob/main/data/raw/case_raw.json)
- [Processed posts with word counts](https://github.com/Aboudlal/nlp-04-api-text-data/blob/main/data/processed/case_processed.csv)

## Phase 5 - My custom comments pipeline

I changed the data source to the [JSONPlaceholder comments endpoint](https://jsonplaceholder.typicode.com/comments). Inspection showed a top-level list of 500 dictionaries. Compared with posts, comments introduce `postId`, `name`, and `email`. The meaning of `id` also changes from a post identifier to a comment identifier.

I created three custom modules and updated the imports in `pipeline_api_json.py` so the pipeline executes them.

| Custom module | My changes |
| --- | --- |
| `config_boudlal.py` | Uses the comments endpoint and saves `comments_raw.json` and `comments_processed.csv`. |
| `stage02_validate_boudlal.py` | Checks for a nonempty list of dictionaries and validates the required comment fields and their types. |
| `stage03_transform_boudlal.py` | Selects four source fields, renames the identifiers, and calculates `body_word_count`. |

### Validation and selected fields

Validation requires `postId` and `id` to be integers, and `name` and `body` to be strings. A missing required field or an incorrect type raises an error before transformation.

| API field | Expected type | CSV column | Role |
| --- | --- | --- | --- |
| `postId` | Integer | `post_id` | Links the comment to its post. |
| `id` | Integer | `comment_id` | Identifies the comment. |
| `name` | String | `name` | Keeps the comment heading. |
| `body` | String | `body` | Provides the text used for word counting. |
| Derived from `body` | Integer | `body_word_count` | Measures the length of the comment body. |

The API also supplies `email`. I retained it in the raw response and omitted it from the processed dataset because my analysis focuses on comment text and its relationship to posts.

### Data flow

1. **Extract** retrieves the comments and preserves the original JSON response.
2. **Validate** checks the response structure, required keys, and field types.
3. **Transform** builds a Polars DataFrame with the five output columns above.
4. **Load** writes the DataFrame to `data/processed/comments_processed.csv`.

I chose Polars because the starter pipeline already used it. I could reuse its DataFrame operations and the word-count expression from my first experiment.

## Results

The raw and processed comment files both contain 500 records. The processed records cover 100 post IDs, with five comments for each post. The first comment has `post_id` 1, `comment_id` 1, and a `body_word_count` of 21.

| Measure | Phase 4 posts | Phase 5 comments |
| --- | --- | --- |
| Records | 100 | 500 |
| Minimum body word count | 16 | 14 |
| Mean body word count | 23.85 | 24.028 |
| Maximum body word count | 32 | 34 |

![Percentage of posts and comments in each body word-count range.](assets/word-count-distribution.png)

The chart uses percentages because the datasets contain different numbers of records. A total of 391 of the 500 comments, or 78.2%, contain between 20 and 29 words. That range contains 79% of the posts. The distributions look similar in these demonstration datasets, and the mean comment length is about 24 words.

I checked the word-count values in all 100 post rows and all 500 comment rows against whitespace-based counts from their saved raw JSON. All matched. This confirms that the saved feature reflects the corresponding source text.

## Interpretation and limitations

This project showed me how a small derived feature can make API text easier to compare. Preserving both `post_id` and `comment_id` also prepares the comment dataset for grouping by post in a later analysis.

JSONPlaceholder provides demonstration data. These results describe the saved sample and cannot establish patterns about real users or discussions. The word-count feature treats each non-whitespace group as a word, including punctuation attached to that group. More detailed language analysis would require a suitable tokenizer and additional preprocessing.

The custom validation checks field presence and types. Empty strings and duplicate identifiers would require additional checks.

## Reproduce the custom pipeline

From the repository root in a VS Code terminal, run the following commands.

```powershell
uv sync
uv run python -m nlp.pipeline_api_json
```

A successful run logs `Validation passed for 500 comments.`, `Transformed 500 comments.`, and `Pipeline executed successfully!` for the saved example response.

To inspect the exported results in PowerShell, run these commands.

```powershell
$rows = Import-Csv .\data\processed\comments_processed.csv
$rows.Count
$rows[0] | Select-Object post_id, comment_id, body_word_count
$rows | Measure-Object -Property body_word_count -Minimum -Maximum -Average
```

These commands should reproduce 500 records, a first-comment word count of 21, and a mean of 24.028 for the saved dataset. The comparison chart uses the two CSV snapshots committed to this repository.

### Troubleshooting and lessons learned

My first attempt at running the custom pipeline still produced `case_processed.csv`. Inspecting the imports showed that the orchestrator was using the original modules. After I changed the imports to the three `_boudlal` modules, the run produced the expected comments file.

Git hooks also corrected JSON line endings. I staged the corrected file again and reran the checks before committing. Checking the source URL, output path, and first CSV rows helped me verify which workflow had actually run.

## Code and output files

- [Pipeline orchestrator](https://github.com/Aboudlal/nlp-04-api-text-data/blob/main/src/nlp/pipeline_api_json.py)
- [Custom configuration](https://github.com/Aboudlal/nlp-04-api-text-data/blob/main/src/nlp/config_boudlal.py)
- [Custom validation](https://github.com/Aboudlal/nlp-04-api-text-data/blob/main/src/nlp/stage02_validate_boudlal.py)
- [Custom transformation](https://github.com/Aboudlal/nlp-04-api-text-data/blob/main/src/nlp/stage03_transform_boudlal.py)
- [Raw comments JSON](https://github.com/Aboudlal/nlp-04-api-text-data/blob/main/data/raw/comments_raw.json)
- [Processed comments CSV](https://github.com/Aboudlal/nlp-04-api-text-data/blob/main/data/processed/comments_processed.csv)

## Acknowledgments and resources

I adapted the course example by Denise Case and used JSONPlaceholder as the demonstration data source.

- [Original course repository](https://github.com/denisecase/nlp-04-api-text-data)
- [Project instructions](project-instructions.md)
- [Professional Python Workflow Guide](https://denisecase.github.io/pro-analytics-02/)
