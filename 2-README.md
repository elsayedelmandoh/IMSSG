# IMSSG

Classroom material from the AI program at International Modern School Sayed Galal (IMSSG), Cairo.

I ran the program as Head of Artificial Intelligence from December 2024 to June 2025: planning the AI curriculum and how it joined the school's technology program, teaching it across primary, middle and high school, and running the competition teams.

What is in here is the material as it was used in class: the competition entries students built, the Python games they programmed, and the scoring notebook that ran the quiz sessions.

## The program

- **Students:** about 200 across 8 classes, roughly 25 per class, from Year 5 to Grade 10.
- **Curricula:** American and British, taught with the same material.
- **Teaching:** Python and AI foundations first, then project work. The older classes built their own Python games; the younger ones worked in Scratch.
- **Competitions:** the British Council Code Club competition, and the school's Code Challenge Championship across Scratch, Python and AI tracks.

## Repository map

| Path | What it holds |
| --- | --- |
| `Competitions/Code Club Competition` | The Code Club teams' entries: Scratch project files (`.sb3`), the presentation deck each team made, the school's project guide, and a research PDF on water pollution and scarcity |
| `Competitions/code challenge championship` | The 2025 rulebooks for the internal championship: general rules plus the AI, Python and KidCoder track rules |
| `Projects/game0` | Falling-stars game, first version: one file, every section commented for teaching |
| `Projects/game1` | Falling-stars game, second version: bombs, particles, shield and slow-time power-ups, high score saved to a file |
| `Projects/game2` | Falling-stars game, third version: rebuilt with classes, full-screen |
| `Projects/teams_uno_game.ipynb` | The class notebook: team rosters for each class and the Uno card rules used to run quiz sessions |

## Code Club: Water Conservation Heroes

The British Council leads Code Club in Egypt. The competition theme that year was "Water Conservation Heroes": projects built in Scratch, in teams of three to five students, three to five minutes long.

I trained 25 students in 5 teams for it. Each team chose one idea, split the work between leader, storyboard, art and Scratch code, and presented it at the end. The team folders hold their Scratch files and their decks, including a water-saver game, an ocean-cleanup story, and a research write-up on water pollution and scarcity.

`Scratch Projects.pptx` is the deck the project patterns were taught from, five of them:

| Project | What the students build |
| --- | --- |
| Water saver game | Clicker game: click the leaking tap or the running shower to stop the waste before the timer ends |
| Water hero story | Animation: a character wastes water, a water drop teaches them better, and they earn the hero badge |
| Water usage quiz | Multiple-choice quiz with score and a hero rank at the end |
| Rainwater collector | Simulation: drag buckets and tanks to catch falling rain before it is wasted |
| Water cycle adventure | Interactive water cycle: evaporation, condensation, precipitation, collection |

`Project_name_class_name.pptx` is the blank deck teams filled in for their own entry: team name, who does what, the problem they picked, and their solution.

## Python game projects

The three `Projects/game*` folders are the same game in three stages, the way it was built up in class.

| Version | What it adds |
| --- | --- |
| `game0` | The base game: a paddle catches falling stars, score and missed count on screen, 60 fps loop, closing the window ends it. Every block is commented as teaching notes |
| `game1` | Bombs to avoid, explosion particles, shield and slow-time power-ups, and a high score kept in `highscore.txt` |
| `game2` | The same game written with classes, full-screen, with the high score loaded and saved |

Run one with:

```bash
python -m pip install pygame
python Projects/game0/game.py
```

`game1` and `game2` read and write `highscore.txt` in the working directory.

## Class notebook

`Projects/teams_uno_game.ipynb` is the notebook used to run quiz sessions: the team rosters for each class, from Year 5 to Grade 10, and the Uno card rules that turn a quiz into a game. Each team holds one Skip, one Reverse and one Draw Two card per session, points move between teams depending on how a question goes, and the team with the most points by the end of the week takes the Wild Card.

## Opening the material

- `.sb3` files open in Scratch (scratch.mit.edu or the offline editor).
- `.pptx` files are the team and program decks.
- `.pdf` files are the championship rulebooks and the students' research write-up.
- `.ipynb` opens in Jupyter or Colab.

## Author

Elsayed Elmandoh, AI engineer
[elsayedelmandoh.github.io](https://elsayedelmandoh.github.io/)
