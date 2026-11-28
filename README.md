# CGPA Calculator

An Arabic web page that calculates a semester GPA and a new cumulative GPA, followed by the text of a university credit-hour regulation.

**Live:** https://the-list-rho.vercel.app

![The calculator in Arabic: previous CGPA 3.2 over 60 hours, three courses, semester GPA 3.43 and new cumulative GPA 3.22](docs/images/calculator.jpg)

## What it does

The user enters course credit hours and grades. The page shows the semester GPA and, if a previous CGPA and earned hours are given, the new cumulative GPA. Below the calculator are 25 regulation articles with seven images. The page is in Arabic with a right-to-left layout.

## Features

- Credit-weighted semester GPA, updated while typing
- A grade can be a percentage or grade points: a value of 4 or less is read as points, anything higher as a percentage
- Optional previous CGPA and earned hours for the new cumulative GPA
- Add a course, delete a course, or clear all courses
- GPA results cut to 2 decimals (not rounded), with the 3-decimal value shown next to the totals
- A rating label (from "ضعيف جداً" to "ممتاز") and a short message for each result
- A per-course points column on screens at least 768 px wide

## How it works

```mermaid
flowchart LR
  A[Credit hours and grade] --> B{Grade is 4 or less?}
  B -- yes --> C[Use as points]
  B -- no --> D[Percentage to points table]
  C --> E[Semester GPA]
  D --> E
  E --> F[Cumulative GPA, if previous CGPA and hours are given]
```

- Semester GPA = sum of (points × hours) ÷ sum of hours
- Cumulative GPA = (previous CGPA × previous hours + new points) ÷ (previous hours + new hours)

| Percentage | Points |
|---|---|
| 96 and above | 4.0 |
| 92 to below 96 | 3.7 |
| 88 to below 92 | 3.4 |
| 84 to below 88 | 3.2 |
| 80 to below 84 | 3.0 |
| 76 to below 80 | 2.8 |
| 72 to below 76 | 2.6 |
| 68 to below 72 | 2.4 |
| 64 to below 68 | 2.2 |
| 60 to below 64 | 2.0 |
| 55 to below 60 | 1.5 |
| 50 to below 55 | 1.0 |
| below 50 | 0.0 |

## Setup and run

There are no dependencies and no build step.

```bash
git clone https://github.com/ali-ezz/cgpa-calculator.git
cd cgpa-calculator
python3 -m http.server 8000
```

Open `http://localhost:8000`. Opening `index.html` directly in a browser should also work.

## Results

Entered on the live page in Chrome, 28 November 2026:

| Input (hours, grade) | Previous CGPA, hours | Semester GPA | Cumulative GPA |
|---|---|---|---|
| (3, 92), (3, 85), (2, 3.4) | 3.2, 60 | 3.43 | 3.22 |
| (3, 76) | none | 2.79 (see Limitations) | not shown |

## What was checked, and what is not verified

- Checked: the two cases above. The first matches the formulas worked by hand (27.5 ÷ 8 = 3.4375 and 219.5 ÷ 68 = 3.2279).
- Checked: the percentage table and the rating bands in `ali.js` match the table images `imgs/img-1.png` and `imgs/img-3.png`.
- Not verified: other browsers, mobile devices, and the regulation text against an official copy. There are no automated tests.

## Limitations

- A result can show 0.01 too low because of floating-point truncation. One 3-hour course at 76% shows 2.79, while the detail line shows 2.800.
- The regulation text on the page says GPA is calculated to the nearest two decimals; the calculator cuts the extra decimals instead.
- A percentage of 4 or less is read as grade points. Percentages above 100 are accepted.
- Only Western digits (0-9) can be typed; Arabic-Indic digits are removed.
- Letter grades are not accepted, and repeated courses are not handled.
- Nothing is saved; reloading the page resets it.
- This is not an official university tool. Confirm results and rules with the university.

## Regulation text

Article 1 on the page names Helwan National University (جامعة حلوان الأهلية) and a bachelor's degree in computer science and information technology. The page does not state which document or edition the text and table images come from.

## Project structure

```text
index.html       page: calculator and regulation articles
ali.js           calculator logic
ali-style.css    styles
imgs/            regulation images
docs/images/     README screenshot
```

## License

The code is under the MIT License; see [LICENSE](LICENSE). The MIT License does not cover the regulation text or the images taken from the regulation.

See also [CONTRIBUTING.md](CONTRIBUTING.md), [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) and [SECURITY.md](SECURITY.md).
