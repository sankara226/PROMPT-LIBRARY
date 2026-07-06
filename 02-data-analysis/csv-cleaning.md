# CSV Cleaning Script Generator

> Produces a runnable, defensive cleaning script for a messy CSV, instead of vague cleaning advice.

## CONTEXT
I have a CSV file called `[filename.csv]` with these known issues: [list issues, e.g. "inconsistent date formats in the 'signup_date' column, missing values in 'email' and 'age', duplicate rows on 'user_id', extra whitespace in text fields"]. I'm using Python with pandas.

## TASK
Write a data-cleaning script that fixes each of the listed issues. For every fix, add a one-line comment explaining what it does and why that approach was chosen (e.g., drop vs. impute).

## FORMAT
A single Python script I can run directly, structured as:
1. Imports and file load
2. One function per cleaning step
3. A `main()` that runs the pipeline in order and prints a before/after row-count summary

## EXPECTED RESULT
```python
import pandas as pd

def load_data(path):
    return pd.read_csv(path)

def fix_date_format(df, column):
    # Coerce mixed date formats to ISO 8601; unparsable values become NaT
    # rather than silently keeping a bad string.
    df[column] = pd.to_datetime(df[column], errors="coerce")
    return df

def drop_duplicates(df, subset):
    # Keep the first occurrence — assumes earliest record is the source of truth.
    return df.drop_duplicates(subset=subset, keep="first")

def main():
    df = load_data("data.csv")
    before = len(df)
    df = fix_date_format(df, "signup_date")
    df = drop_duplicates(df, "user_id")
    print(f"Rows: {before} -> {len(df)}")

if __name__ == "__main__":
    main()
```

## NOTES
- **Variations:** Add "and output a data-quality report as JSON" to get a machine-readable summary alongside the cleaned file.
- **When to use:** Early in any EDA/ETL workflow, once you've done a first `.info()`/`.describe()` pass and know what's actually wrong.
- **When not to use:** For one-off, tiny fixes on a single column — just ask directly rather than requesting a full script.
