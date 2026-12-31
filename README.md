# Lotto 6/49 by the numbers

An interactive dashboard that looks at every main Lotto 6/49 draw from June 1982 to December 2026 (4,480 draws) and asks a simple question: can any way of picking numbers do better than luck?

**Live page:** https://blessinghellen.github.io/lotto-649-dashboard/

## What it shows

- **The data:** how the draw history was put together and cleaned.
- **12 picking strategies tested:** hot numbers, cold numbers, overdue numbers, common pairs and more. Each one was tested walk-forward on 3,480 draws, which means every pick was made using only the draws that came before it.
- **The result:** none of the 12 strategies beat random picks. Their results all sit inside the range that pure chance produces.
- **Randomness checks:** draw dates, number gaps, pairs and repeats all behave the way random draws should.
- **The odds:** what 1 in 13,983,816 looks like in real life.

## Where the data came from

- BCLC's public export of past Lotto 6/49 results, for 1982 to mid-2018.
- My own results file for mid-2018 to December 2026.
- A few draws checked against public results pages.

Some rows in the source files had numbers shifted into the wrong columns or missing bonus numbers. Those rows were found and fixed before any analysis, and a sample of rows was checked against public results.

## About the page

The whole dashboard is one self-contained `index.html` file, with charts drawn in the browser. Open it locally or view it on GitHub Pages.

This is an independent analysis for learning and fun. It is not affiliated with or endorsed by any lottery, and it is not advice to buy tickets.
