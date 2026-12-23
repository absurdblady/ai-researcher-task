# AI Researcher Task

## About
Yield prediction with physics-informed models.

- **SECOM (tasks 1-4):** predicting which semiconductor production runs fail, using sensor data from a real production line.
- **Scheil crystals (tasks 5-6):** simulating how impurities spread through a growing crystal, and using that physics to help predict crystal yield.

## Structure
| Folder / file | What's in it |
|---|---|
| `report.pdf` | 2-page write-up: what worked, what did not, final numbers, next steps |
| `final.ipynb` | all finished tasks in one notebook |
| `LOG.md` | dated log of everything I did, including mistakes |
| `notebooks/` | one notebook per task, run them in order |
| `data/secom/` | the SECOM dataset (UCI, CC BY 4.0) |
| `requirements.txt` | python packages needed |

## How to run
1. `pip install -r requirements.txt`
2. Run the notebooks in `notebooks/` in order. Each one runs start to end on its own.

## Progress
- [x] Scheil playground (getting to know the equation)
- [x] Task 1: explore SECOM
- [x] Task 2: time split + logistic regression
- [x] Task 3: models
- [x] Task 4: leakage
- [x] Task 5: physics fit
- [x] Task 6: physics-informed ML
- [x] Task 7: write-up

## AI use
I used AI to help with setup, code drafts and wording. I ran and checked everything myself.
