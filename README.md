# Should I Trust Sleeper's Projections?
**Using usage, matchup, and Vegas data to make better WR start/sit decisions**

Peter Chapin | Data Analysis with Python & SQL, Final Project (Fall 2026)

## Audience
A manager in a 10-team, full-PPR Sleeper league choosing between wide receivers with similar projections.

## Key findings
- **Accurate on average, noisy individually:** Sleeper's WR projections are essentially unbiased (average error −0.08 points), but a typical miss is 5.4 points, about half the projection.
- **Small gaps are coin flips:** when two WRs are projected within 1 point of each other, the higher projection wins only 51% of the time. A gap of 5+ points wins 72–81% of the time.
- **Hard to beat:** adding recent usage, matchup, and Vegas data did not improve on Sleeper's projection when tested on the 2026 season (test R² 0.21 vs. 0.23; boom-week ROC AUC 0.54).
- **Why:** much of each miss is decided on game day. WRs boomed 32% of the time when the opposing defense played worse than its average, vs. 8% when it played better.

## Files
| File | Contents |
|---|---|
| `Fantasy_projections_Analysis.ipynb` | Main analysis: data collection, data quality checks, feature engineering, EDA, models, and conclusion |
| `Fantasy_projections_SQL_Queries.ipynb` | All 12 SQL queries (SQLite), each with what / how / why and an output summary |
| `Fantasy_Projections_Deck.pdf` | In-class presentation |
| `requirements.txt` | Python packages needed to run the notebooks |
| `data/` | Cached Sleeper data and the SQLite database used by the SQL notebook |

## Data sources
- [Sleeper API](https://docs.sleeper.com/): weekly WR projections and actual PPR points (2025 season through 2026 week 12)
- [nflverse](https://github.com/nflverse) via `nflreadpy`: schedules and Vegas lines, weekly player usage, snap counts
- DynastyProcess ID crosswalk (via nflverse): links Sleeper and nflverse player IDs

## How to run
1. `pip install -r requirements.txt`
2. Run `Fantasy_projections_Analysis.ipynb` top to bottom (it also creates `data/fantasy_football.db`)
3. Run `Fantasy_projections_SQL_Queries.ipynb`
