# LOG

## 2026-12-20 (day 1)

**goal:** understand the task and the physics before writing any real code

**what i did**
- read the task doc
- looked at the secom data: 1567 runs, 590 sensors, 104 fails, lots of missing values
- figured out the task is 2 halves: 1-4 is secom (sensor data), 5-6 is the scheil crystal stuff. they're not connected
- read the scheil chapter from my own germanium guide, then 2 simpler pdfs (learning/)
- ran a playground notebook (notebooks/00_scheil_playground.ipynb) with 7 small experiments to build intuition

**what i got wrong**
- thought the curves meant solid vs liquid. everything is already solid, y is just how much impurity is stuck at that spot
- thought k = 1 was "neutral". it's flat, the solid takes exactly what the liquid has
- thought more phosphorus "keeps it liquid". no, it pushes the net negative so it leaves the band sooner
- read the 500 crystal histogram like a timeline lol

**results**
- example crystal (B 5e10, Al 2e10, Ga 2e10, P 1.5e11): yield 0.929
- yield starts dropping around P = 1e11
- 500 random crystals (seed 0): median 0.911, 24 at yield 0, 120 at >= 0.99
- freezing loop matches scheil at 1000 steps, so the formula is just freezing tiny bits forever

**decisions**
- noise: reading "about 80%" as multiply/divide by 1.8 (sigma = ln 1.8). not sure, might try 0.8 too

**next**
- check plots 6-7 myself
- task 1: explore secom

## 2026-12-20 (day 1, later): task 1 explore

**goal:** load secom, look at what's in it, work out the "always pass" baseline

**what i did**
- cleaned up the repo into folders (data/, notebooks/, learning/, notes/, task/) and pushed to github (private)
- made notebooks/01_secom_explore.ipynb

**results**
- 1567 runs x 590 sensors, joined with the labels file side by side (same order)
- 41,951 missing values. only 52 columns have none, 28 are more than half empty (worst: 1429 of 1567 missing)
- 116 constant columns (same value every run)
- 1463 pass / 104 fail (6.6% fail)
- dates 19 jul 2008 to 17 oct 2008, already in time order
- "always pass" = 93.4% accuracy but catches 0 of 104 fails

**what went wrong**
- nothing broke. 2 of the pdfs were open in a viewer so they couldn't be moved, copies are in learning/

**next**
- task 2: 70/30 time split, balanced error, roc auc, fails caught at 5% false alarm, regularised logistic regression
- figure out what to do with the empty and constant columns (do it after the split)

## 2026-12-20 (day 1, later): task 2 time split

**goal:** train on the oldest 70% of runs, test on the newest 30%, fit a regularised logistic regression and compare with "always pass"

**what i did**
- made notebooks/02_time_split.ipynb
- split at row 1096. train = 19 jul to 26 sep (78 fails of 1096), test = 26 sep to 17 oct (26 fails of 471)
- cleaning using train only: dropped 122 constant + 24 mostly empty columns (146 total, 444 left), filled missing with train medians, scaled with train mean/std
- logistic regression with alpha = 10 (= C 0.1), class_weight balanced. picked alpha without tuning

**results**

| model | balanced error | roc auc | fails caught at 5% false alarm |
|---|---|---|---|
| always pass | 0.500 | 0.500 | 0 of 26 |
| logistic regression | 0.515 | 0.589 | 1 of 26 |

- at the 0.5 cutoff: 0 fails caught, 13 false alarms

**what went wrong**
- the model is worse than the baseline on balanced error. probably too many sensors (444) for too few fails (78), so it overfits the older runs
- sklearn gave a warning that C is going away, switched to alpha = 10 (same thing)

**next**
- task 3: fewer sensors, tune alpha with a time-ordered split inside train only, try a tree model and one more
