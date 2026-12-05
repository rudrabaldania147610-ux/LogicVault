# 🔐 LogicVault: A Text-Based Challenge System Using Python

## 📌 About the Project

🔍 OverviewCipherEscape is an interactive, text-driven puzzle game that tests algorithmic thinking and speed. Trapped inside a four-stage virtual vault, players must solve dynamically generated math, geometry, and text-analysis riddles to advance through each chamber.A live stopwatch tracks the entire run, penalizing incorrect or malformed guesses by adding 10 seconds to the final escape time. Players who clear all four chambers earn a spot on a persistent top-5 speedrun leaderboard.

🎯 Core ObjectivesModular Architecture: Separate game loop orchestration (main.py) from puzzle generation and validation logic (rooms.py).Dynamic Puzzle Generation: Use randomization so each playthrough presents fresh numerical sequences and geometry sets.Algorithmic Problem Solving: Implement prime-number checks, sequence progression, Pythagorean verification, and word-frequency counting.Stopwatch & Penalty Mechanics: Measure real-time elapsed duration and enforce time penalties for incorrect inputs.Persistent State Management: Read clue data from plain-text files and serialize high scores to JSON.Defensive Error Handling: Gracefully handle non-numeric inputs, missing clue files, and uninitialized leaderboard logs.

⚡ Gameplay Mechanics & FeaturesPlayer Registration: Prompts for a player alias before starting the escape timer.Four Sequential Chambers: Players must unlock each door in order to reach the exit.Real-Time Clock + Penalties: Tracks actual elapsed seconds and adds a +10s penalty for every wrong or invalid entry.Mid-Game Abort: Typing quit exits the session cleanly without recording an incomplete run.Top-5 Hall of Fame: Ranks and displays the five fastest escape times alongside completion dates.

🚪The Four Vault ChambersStageChamber NameChallenge ObjectiveCore Python ConceptsStage 1Prime DoorCompute the next prime number immediately following a random integer.while/for loops, conditionals, modular arithmeticStage 2Fibonacci LockIdentify the missing next term in a randomized Fibonacci-style sequence.Sequence iteration, modular functions, randomStage 3Triangle GateSelect which set of three side lengths forms a valid right-angled triangle.Tuples, lists, Pythagorean logic ($a^2 + b^2 = c^2$)Stage 4Secret FileParse an external text file to find the exact word occurring three times.File I/O, string normalization, collections.Counter / dicts

🧰 Tech StackLanguage: Python 3.xStandard Library Modules:random — Procedural puzzle generationtime — High-precision stopwatch trackingdatetime — Timestamping leaderboard entriesjson — Persistent high-score serializationcollections — Word frequency tabulationParadigms: Object-Oriented Programming (OOP), Modular Design, Exception Handling

📁 Directory LayoutPlaintextCipherEscape-Puzzle-Engine/
│
├── main.py              # CLI menu, timer orchestration, and leaderboard I/O
├── rooms.py             # Chamber classes and puzzle validation algorithms
├── clues.txt            # External text corpus used in Stage 4
├── leaderboard.json     # Persistent JSON log of top 5 fastest escape runs
├── README.md            # Project documentation
│
└── Screenshots/         # Terminal captures of menus, chambers, and scores
    ├── main_menu.png
    ├── room1.png
    ├── room2.png
    ├── room3.png
    ├── room4.png
    └── leaderboard.png

    
🚀 Quick Start

1. Clone the RepositoryBashgit clone YOUR_GITHUB_REPOSITORY_LINK
cd CipherEscape-Puzzle-Engine
2. Verify Project FilesEnsure main.py, rooms.py, and clues.txt reside in the same working directory.3. Launch the GameOpen your terminal or VS Code integrated terminal and run:Bashpython main.py

⏱️ Scoring & Penalty FormulaFinal escape scores are calculated upon clearing Stage 4:$$\text{Final Escape Time} = \text{Elapsed Wall Time} + (\text{Incorrect/Invalid Attempts} \times 10\text{s})$$Correct Answer: Unlocks the current chamber and advances to the next stage.Wrong or Non-Numeric Input: Triggers a 10-second penalty and keeps the door locked.Aborting (quit): Terminates the run immediately; no score is saved.Leaderboard Cutoff: Only the 5 lowest final times are retained in leaderboard.json.

🧪 Verification & Edge-Case MatrixTest ScenarioExpected System ResponseValid puzzle solutionDoor unlocks; player advances to the next chamber.Incorrect puzzle answerDisplays failure notice and adds +10s to penalty counter.Non-numeric / malformed inputCaught safely; adds +10s penalty without crashing.Entering quit mid-runExits active game immediately without updating leaderboard.json.Clearing all 4 chambersStops timer, computes final score, and updates top-5 rankings.Viewing leaderboardPrints the 5 fastest recorded runs with player names and dates.Missing clues.txtRaises a clean error notice rather than an unhandled traceback.Missing leaderboard.jsonInitializes an empty leaderboard view gracefully.

⚠️ Current Scope & LimitationsTerminal-Only Interface: Runs strictly in a command-line environment without a GUI.Local Storage: High scores are stored locally in leaderboard.json rather than a remote database.

📌 Project MetadataTitle: CipherEscape: A Python CLI Escape-Room EngineLanguage: Python 3 (Standard Library)Category: Algorithmic Game & File-Handling Mini-ProjectAuthor: Python Mini Project – CipherEscape
