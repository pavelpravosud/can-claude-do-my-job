# Can Claude Do My Job?

The code, prompts and sample files from my video series. Each week I give Claude a real-world job and show the whole process: the prompts, its questions, its mistakes and the result.

| Episode | Job | Folder |
|---|---|---|
| 1 | The Spreadsheet Monster: a messy 6-sheet Excel file from an IT support company becomes a working app | [ep01-spreadsheet-monster](ep01-spreadsheet-monster) |

## Run episode 1 yourself
```bash
pip install openpyxl
cd ep01-spreadsheet-monster
python3 scripts/make_monster.py      # builds the messy sample workbook in data/
python3 scripts/audit.py             # step 1: lists every problem
python3 scripts/clean_v1.py          # step 2: first pass + the check that caught the mistake
python3 scripts/clean_v2.py          # step 3: the fix, the SQLite database and app/data.json
```
Then paste `app/data.json` into `app/template.html` where it says `__DATA__` and open it in a browser.

All data is fictional sample data.

© 2026 Pavel Pravosud. MIT licence.
