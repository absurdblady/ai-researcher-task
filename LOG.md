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
