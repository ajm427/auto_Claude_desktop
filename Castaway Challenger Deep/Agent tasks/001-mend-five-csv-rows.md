# Task 001: mend five broken table rows

**Level 1. Change only these four files, and only the lines named.** They are in `Castaway Challenger Deep/Research/Inbox/`.

Some cells hold a comma but are not in quotation marks, so the row has too many cells and everything after the comma lands in the wrong column.

| File | Line (the heading is line 1) | Cells now | Cells it should have |
|---|---|---|---|
| `species-trench.csv` | 2 | 27 | 26 |
| `wildlife-endemics.csv` | 5 | 25 | 24 |
| `wildlife-hawaii.csv` | 2 | 25 | 24 |
| `wildlife-png.csv` | 11 | 26 | 24 |
| `wildlife-png.csv` | 16 | 25 | 24 |

**Do:** put quotation marks round the one cell in each row that holds the comma, so the sentence is whole again. For example `Largest living lizard; Endangered with ~1,400 mature individuals.` is one cell.

**Do not:** change any word, number, column, other row or line ending.

**Done when:**
1. Python's `csv.reader` gives the same number of cells in every row of all four files.
2. The change shows five lines altered and no others.
3. Joining each mended row's cells with commas gives exactly the text that was there before.
4. The pull request lists the five cells as they now read.
