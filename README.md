# Project 1: CLI Task & Streak Logger

A lightweight command-line tool built with Python to log completed tasks during a session and print a numbered summary when finished. Built as part of **CS50P (Lecture 2: Loops)** practice toward **Forward Deployed Engineer (FDE)** readiness.

## Why This Project Matters
- **Interactive CLI loops (`while True` + `break`):** Real CLI tools and onboarding scripts keep prompting until a user enters an explicit exit command.
- **Dynamic collection (`list` + `.append()`):** Captures an unknown number of entries cleanly without pre-allocating slots.
- **Readable reporting (`len()` + `for`):** Turns raw session entries into a numbered summary with item count.

## How It Works
1. Initializes an empty list (`tasks = []`).
2. Loops continuously (`while True`), stripping surrounding whitespace from each input.
3. Exits the loop (`break`) when the lowercased input equals `"done"`.
4. Appends non-empty entries to `tasks` while ignoring accidental blank lines.
5. Prints the total count using `len(tasks)` and loops from `0` to `len(tasks) - 1` to display items numbered from `1`.

## Usage

Run the script from your terminal:

```bash
cd /Users/deepakpandey/fde-90-days/loop_projects/project_1
python cli_task_streak_logger.py
