# DS3000 House Election Analysis

DS 3000 final project analyzing campaign spending and election results in the 2026 U.S. House elections, using Federal Election Commission (FEC) data and 2026 election results.

**Group:** Aldwyn Moynihan, Daniel Huang, Jack Haythorn
**TA:** Tejaswini Sarikonda

## Research Questions
1. How do fundraising and total campaign spending differ between incumbents, challengers, and candidates running for open seats in the 2026 House elections?
2. How are total campaign spending and spending by category related to election performance in the 2026 House elections?

## Files
| File | Description |
|---|---|
| `DS3000_Final_Project_Report.pdf` | Final report |
| `DS3000.Final.Project.Code.ipynb` | All project code: data collection, cleaning, visualizations, election results, both models, and results |
| `clean_candidates_2026.csv` | Cleaned financial totals for 3,853 House candidates |
| `clean_expenditures_2026.csv` | Itemized expenditures from 2025 onward, linked to candidates where possible |
| `candidate_spending_summary_2026.csv` | Spending by FEC purpose category for each candidate |
| `house_results_2026_raw.csv` | 2026 House election results from Call the Map, downloaded December 1, 2026 |
| `model_data_2026.csv` | One row per candidate, combining election results with FEC spending; used by both models |

## Data Sources
- [OpenFEC API](https://api.open.fec.gov/developers/): candidate totals (`/v1/candidates/totals/`), committees (`/v1/committees/`), and itemized expenditures (`/v1/schedules/schedule_b/`). Retrieved November 13, 2026.
- [Call the Map](https://www.callthemap.com/results) (CC BY 4.0): 2026 U.S. House general-election results, compiled from state and county election offices. Downloaded December 1, 2026.

## Models
Both models predict a candidate's vote share from their share of the race's total spending, total spending (log scale), incumbency, and party:
- **Model 1:** linear regression coded by hand in NumPy (normal equation)
- **Model 2:** linear regression from scikit-learn

Races are split 80/20 into training and test sets (`np.random.default_rng(42)`), with all candidates in a race kept in the same set.

## How to Run
Requires `pandas`, `numpy`, `requests`, `python-dotenv`, `matplotlib`, `seaborn`, and `scikit-learn`.

**To reproduce our results (no API key needed):** run the first code cell (imports), then run every cell from Part 3 onward. These cells use the CSV files in this repo, so the results match the report.

**To collect the data from scratch:** add a free FEC API key (from https://api.data.gov/signup/) to a `.env` file as `FEC_API_KEY=your_key_here`, then run Parts 1–2. Downloading the itemized expenditures takes a long time, and because the FEC updates its records continuously, the counts may differ slightly from the report. Deleting `house_results_2026_raw.csv` and rerunning Part 6 downloads newer election results.