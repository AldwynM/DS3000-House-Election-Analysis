# DS3000 House Election Analysis

DS 3000 group project analyzing campaign finance in the 2026 U.S. House elections using Federal Election Commission (FEC) data.

**Group:** Aldwyn Moynihan, Daniel Huang, Jack Haythorn
**TA:** Tejaswini Sarikonda

## Research Questions
1. How do fundraising and total campaign spending differ between incumbents, challengers, and candidates running for open seats in the 2026 House elections?
2. How are total campaign spending and spending by category related to election performance in the 2026 House elections?

## Data Sources
All data comes from the [OpenFEC API](https://api.open.fec.gov/developers/):
- Candidate financial totals: `/v1/candidates/totals/`
- Committee data: `/v1/committees/`
- Itemized expenditures (Schedule B): `/v1/schedules/schedule_b/`

Data was retrieved on November 13, 2026. Counts may change slightly if the notebook is rerun, because the FEC updates its records continuously.

## Files
| File | Description |
|---|---|
| `DS3000.Phase2.ipynb` | Main notebook: motivation, data collection and cleaning, visualizations, model evaluation functions, and ethics discussion |
| `clean_candidates_2026.csv` | Cleaned financial totals for 3,853 House candidates |
| `clean_expenditures_2026.csv` | Itemized expenditures from 2025 onward, linked to candidates where possible |
| `candidate_spending_summary_2026.csv` | Spending by FEC purpose category for each candidate |

## How to Run
Requires `pandas`, `numpy`, `requests`, `python-dotenv`, `matplotlib`, `seaborn`, and `scikit-learn` (for the machine learning section). Add a free FEC API key (from https://api.data.gov/signup/) to a `.env` file as `FEC_API_KEY=your_key_here`, then run all cells in `DS3000.Phase2.ipynb`. The visualizations only need the cleaned CSV files included in this repo.

## Election Results (Part 6)

- `house_results_2026_raw.csv`: 2026 U.S. House general-election results from [Call the Map](https://www.callthemap.com/results) (CC BY 4.0), compiled from state and county election offices. Downloaded December 1, 2026.
- `model_data_2026.csv`: one row per candidate, combining election results with FEC spending. Use for modeling:
  - Filter to `use_for_vote_share == True` (vote-share models) or `use_for_won == True` (win/loss models)
  - Targets: `vote_share`, `won`
  - Predictors: `spend_share`, `log_disbursements`, `incumbent`, `party`

To get the latest certified counts, delete `house_results_2026_raw.csv` and rerun Part 6.