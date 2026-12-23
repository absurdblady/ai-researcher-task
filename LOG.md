# LOG

## 18–19 December 2026 (Before Day 1)

- I received the task and read through it to get a sense of what was being asked.
- Since the crystal part of the task is built on physics, I went back to my Germanium Guide and skimmed through it to see what I'd need.
  - The Germanium Guide is a beginner study guide (about 386 pages) that I had Claude put together for me on 16 December, before I got this task, to help me understand the Ge-STAR project.
  - It covers the physics of growing germanium crystals, the basics of machine learning, and how AI is being used in the project, with every new term explained in plain words.
- A lot of it went over my head, especially the actual experiment results and the lab work, like how the crystals are grown and measured.
- I didn't write any code or commit anything on these days. It was mostly reading and trying to figure out where to start.

## 20 December 2026 (Day 1)

### Around 11:30 AM – Reading the task
- I started the day by reading through the task carefully, and it took me a little while to realize it's really two separate projects in one.
- The first half (tasks 1 to 4) is about SECOM, which is sensor data from a chip factory, and the goal is to figure out which production runs are going to fail.
- The second half (tasks 5 and 6) is about growing crystals, and it uses a physics formula called the Scheil equation to describe where impurities end up inside a crystal.
- I opened the data files to see what I was working with: 1,567 production runs, each with readings from 590 sensors, and only 104 of them failed.
- A lot of the sensor readings are simply missing.

### Around 12:30 PM – Learning the physics
- I'm not a physics student, so I knew I couldn't jump straight into the crystal tasks.
- I went back to the Scheil chapter in my Germanium Guide and read it first, though some of it went over my head.
- I followed it up with two simpler explanations that had more pictures, and things started to make more sense.

### Around 9:30 PM – Playing with the formula
- Reading only gets you so far, so I opened a notebook (`00_scheil_playground.ipynb`) and ran seven small experiments to see how the formula actually behaves.
- I got quite a few things wrong at first, and I want to write them down honestly:
  - I thought the curves showed whether the material was solid or liquid, but everything on the graph is already solid. The curve just shows how much impurity got trapped at each spot along the crystal.
  - I thought k = 1 meant the impurity was "neutral", but it actually means the line is flat, so the impurity is spread evenly from one end to the other.
  - I thought adding more phosphorus "kept it liquid", when really it just makes the end of the crystal unusable sooner.
  - I read the chart of 500 crystals as if it were a timeline, when it's actually a count of how many crystals ended up with each score.
- Once I corrected these, the numbers started to make sense:
  - In my example crystal, about 93% of it was usable.
  - Phosphorus only started causing real damage once it got high enough (around 10^11).
  - Across 500 random crystals, the typical one was about 91% usable, 24 were completely unusable, and 120 were almost perfect.
- One thing I'm still unsure about: the task says measurements are "about 80%" off. I've taken that to mean a reading could be up to about 1.8 times too high or too low, but I'm not certain that's what they meant.

### 10:03 PM – Setting up GitHub
- I created a private GitHub repository and made my first commit, so all my work from here on is saved with dates.

### 10:08 PM – Task 1: Getting to know the data
- In `01_explore.ipynb`, I looked closely at the sensor data and found 41,951 missing values in total.
- 116 of the sensors show the exact same number on every single run, which means they can't tell us anything.
- Another 28 sensors are missing more than half of their readings.
- Out of all the runs, 1,463 passed and 104 failed, so only about 6.6% failed.
- The runs go from 19 July 2008 to 17 October 2008 and are already in order by date.
- The most interesting part was realizing how misleading "accuracy" can be here:
  - If I simply guess "pass" for every run, I'd be right 93% of the time, which sounds great.
  - But I'd catch none of the 104 failures, and catching failures is the whole point.
  - So a high accuracy number means almost nothing on this data.

### 10:14 PM – Task 2: My first model
- In `02_time_split.ipynb`, I built my first real model.
- I trained it on the oldest 70% of runs (78 failures) and tested it on the newest 30% (26 failures), like using the past to predict the future.
- Before training, I removed the useless sensors and filled in the missing values, using only the training data, so the test data stayed completely unseen.
- The model is called logistic regression. It's a fairly simple model that gives each run a "chance of failing".
- I measured it in three ways:
  - **Error score:** how often it gets things wrong, giving equal weight to passes and fails. A score of 0.5 means it's no better than guessing.
  - **Ranking score:** how well it puts the risky runs above the safe ones. 0.5 is a coin flip and 1 is perfect.
  - **Fails caught:** how many real failures it finds when it's only allowed to wrongly flag 5% of good runs.

| | Error score | Ranking score | Fails caught |
|---|---|---|---|
| Always say "pass" | 0.500 | 0.500 | 0 of 26 |
| My model | 0.515 | 0.589 | 1 of 26 |

- Honestly, the result was disappointing, because my model did slightly worse than just saying "pass" every time.
- I think the reason is that it had 444 sensors to learn from but only 78 failures, so instead of learning real patterns it ended up memorizing random noise.
- I also didn't tune its settings, because tuning them by looking at the test results would be a form of cheating.

### 10:28 PM to 10:41 PM – Tidying up
- I spent some time writing the README, organizing the folders and renaming a few files, so the project is easier to follow.

### 10:51 PM – Double-checking the data
- I double-checked that the runs, sensors, fails and missing values match what the task says, and they do.

### 11:30 PM to 11:50 PM – Simplifying tasks 1 and 2
- I rewrote Tasks 1 and 2 to do only what the task asks, in plain steps, and added short notes in the notebooks on what I tried and changed.
- Along the way I removed a pointless sort that was swapping a few rows, and fixed an unfair comparison with the published baseline.
- All the numbers stayed the same.

## 21 December 2026 (Day 2)

### Around 12:15 AM to 12:30 AM – Final notebook and starting task 3
- I started `final.ipynb`, the one notebook I'll submit, and put clean versions of Tasks 1 and 2 in it. The rough versions stay in `notebooks/`.
- I started Task 3 with a practice test: the newest 20% of the training runs, so I can tune settings without touching the real test.
- Only 6 failures ended up in the practice test, which feels too few to trust. I'm keeping it for now.
- First try with the Task 2 model scored 0.562 on the practice test, about the same as before.

### 6:35 PM to 7:00 PM – Task 3: trying three models
- I expected a stricter logistic regression to help, since Task 2 seemed to memorize noise. It was the opposite: looser did slightly better.
- My practice test only had 6 failures, so I made it bigger (11 failures). The scores changed a lot, which showed the small one couldn't be trusted.
- Keeping only the "best" sensors made things worse, below a coin flip. When I looked into it, the sensors that separated failures well in older runs had stopped mattering or flipped direction in newer runs.
- The random forest's practice score swung from 0.485 to 0.671 just by changing the random seed. Gradient boosting looked best on practice (0.732) but dropped to 0.584 on the real test.
- On the real test, nothing clearly beat "always pass". The random forest did best: ranking score 0.606, 3 of 26 failures caught, and a balanced error of 0.471 once I picked the cutoff on the practice test instead of using 0.5.
- My takeaway: the factory seems to change over time, and with so few failures it's hard to tell a real improvement from luck.

### 7:35 PM to 7:50 PM – Task 4: how much leaks would have fooled me
- I reran the correct setup with 5 seeds. The forest moved between 0.557 and 0.621, so the Task 3 result (0.606) was a typical one, not a lucky one.
- Splitting the runs at random instead of by time raised the score a lot: about +0.15 for the forest and +0.12 for boosting. If I had done it that way, the models would have looked like they work.
- Doing the cleaning on all the runs before splitting made almost no difference. I think that's because those steps never look at pass or fail.
- Picking the 50 "best" sensors using the test runs too gave a small boost: +0.022 on average, and higher on every seed, though for the forest the gain ranged from 0.004 to 0.042. The test labels changed 13 of the 50 sensors it picked.
- My takeaway: the split is the thing that matters most here, probably because the factory changes over time.

### 10:15 PM to 10:20 PM – Graphs for tasks 1 to 4
- The graphs showed two things the tables didn't: the fail rate falls a lot over time, and the Task 2 "drift" was really 4 glitchy runs with readings like 9998.
- I added corrections under my old notes instead of rewriting them.
- Open question: why did failures drop so much after August? Maybe the factory fixed something. If so, a model trained on July and August is learning from a different process than the one it gets tested on.

## 22 December 2026 (Day 3)

### Around 1:10 PM – Task 5: checking the simulator
- I reused the Scheil code from my first notebook, where I tried out the equation on 20 December. I checked it with a number, not just a picture: adding up the impurity along the crystal gives back what the melt started with, to within 0.004%.
- I guessed that a very dirty crystal would have yield 0. That was wrong. Lots of boron still leaves 47% usable and lots of phosphorus leaves 61%, because each one only ruins its own end of the crystal.

### Around 1:20 PM – Noise and straight lines
- The task's "±80% noise" can be read two ways, so I ran both. The answers barely changed.
- Straight lines between the 4 points were off by 0.23 on average, and almost always too low.
- Even with no noise at all they were off by 0.20, so the problem is the method, not the noise. The line from the 0.45 point to the 0.99 point cuts across the band too early.

### Around 1:45 PM – Straight lines on a log scale
- Drawing the lines on a log scale helped (0.15), but didn't fix it.

### Around 2:00 PM – Fitting the Scheil curve
- Fitting the Scheil curve was much better: off by 0.08.
- The worst misses were crystals sitting right on the limit, where noise decides if they pass.
- The fit gave negative boron for 72 crystals.

### Around 2:15 PM – Not allowing negative boron
- Forcing boron to be 0 or more didn't make it worse.

### Around 2:30 PM – Wrong slice positions
- With slice positions off by up to 0.1, the fit got slightly worse (0.092).
- The straight lines seemed to get better, but shifting only the middle two samples showed that was two mistakes cancelling, not a real improvement.

### Around 2:45 PM to 3:10 PM – Final plot and seed check
- Made the estimated vs true yield plot for both methods.
- Reran with 5 noise seeds: straight lines 0.23 to 0.24, Scheil fit 0.07 to 0.08, so the result holds.
- The seed check also showed the small gain from forcing boron ≥ 0 is within the noise, so I only say it isn't worse.

### Around 4:15 PM to 5:10 PM – Review and fixes
- I had my work reviewed as if by the person grading it. It pointed out four claims I hadn't checked properly.
- "+0.022 on every seed" in Task 4 was the average, not every seed. Fixed the wording.
- Two claims I hadn't checked turned out to be true once I checked them: the 13 sensors the leaky pick swapped in really do work better on the test runs (0.646 vs 0.543), and getting only 1 zero-yield crystal in Task 6 is chance (about 4 expected).
- Boosting gives the same result for every seed, so its "± 0.000" is one run, not five. Added that note.
- Added a "still open" list to Tasks 3 to 5, and noted that I skipped the optional bootstrap in Task 4.

### Around 4:00 PM to 5:20 PM – Task 6: predicting yield from the melt
- I thought changing boron's k to 2.5 would make the realistic crystals look very different from the simulated ones. They mostly didn't.
- Most inputs are just a default value and there are only 20 test crystals, so I did 20 different splits instead of one. Just guessing the median yield was off by 0.158.
- The normal models did a bit worse than just guessing the median. I think it's because they guess near the average yield (0.82), and the median (0.91) is closer for most crystals. When I trained the forest on absolute error, it only matched the median guess.
- Training the network on the simulated crystals first helped (0.207 to 0.175), but it was still worse than the median guess. It said 0.765 for the default input, when it should be around 0.90. Not sure why.
- Using only the physics (the average yield of simulated crystals with a similar net) beat the median guess: 0.141, and it won in 16 of 20 splits. The Scheil guess with a learned offset also beat it (0.143, 15 of 20). Putting a forest on top made it worse.
- I didn't build the optional PINN. It was optional, I was short on time, and with 80% of the inputs being defaults I didn't think it would change much.
- When I gave every crystal its real input, the physics got 0.075, about half the error. So the physics does help, but with 80% of the inputs being defaults, there isn't much for any model to work with.
