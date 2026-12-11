# Agile Sprint Tracker

Every product team has more ideas than time. This tool takes a messy backlog of user stories, scores each one by how much value it delivers for the effort, and packs them into sprints that respect the team's real capacity, so the most important work ships first.

**Live case study:** https://jayd409.github.io/projects/agile-sprint-tracker/

## Business question
How should a team order its backlog and fill sprints so the most valuable work ships first, without exceeding sprint capacity?

## Approach
- Scores each user story with WSJF (Weighted Shortest Job First): cost of delay divided by story points.
- Tags stories with MoSCoW priority (Must / Should / Could) and groups them by epic.
- Fills sprints in priority order up to a 30-point capacity; anything that does not fit stays in a future backlog.
- Stores the backlog in SQLite and uses SQL for sprint, MoSCoW and top-WSJF summaries.

## Key results
- 59 user stories planned into 6 sprints; 15 stories (155 points) remain in the future backlog.
- Sprints 1, 2 and 5 are filled to 29 of 30 points; Sprint 1 holds 17 small, high-WSJF stories.
- 24 Must-Have stories account for 109 points; Should-Have stories total 127 points.
- Highest WSJF score: US-037 Mobile App Push Notifications (27.0).

## Data
Backlog of user stories with business value, time criticality, risk reduction and story points. Simulated with a fixed random seed, so every run produces identical results.

## How to run
Requires Python 3.9 or newer.

```bash
git clone https://github.com/jayd409/agile-sprint-tracker.git
cd agile-sprint-tracker
pip install -r requirements.txt
python main.py
```

Then open `outputs/sprint_dashboard.html` in a browser.

## Outputs
- `outputs/sprint_dashboard.html`
- `outputs/sprint_plan.csv`
- `outputs/data.db` (SQLite database)

## Project structure
```
.gitignore
config.json
main.py
requirements.txt
src/backlog.py
src/charts.py
src/config.py
src/database.py
src/planner.py
src/scorer.py
src/utils.py
```

## Tech stack
Python, pandas, NumPy, SQLite, Matplotlib, Seaborn

## Author
Jay Desai · [desai.p.jay@gmail.com](mailto:desai.p.jay@gmail.com) · [Portfolio](https://jayd409.github.io) · [GitHub](https://github.com/jayd409)
