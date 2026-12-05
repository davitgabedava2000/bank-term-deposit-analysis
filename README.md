# Making Every Call Count: Term Deposit Campaign Analysis

An Excel analysis of 45,211 phone calls from a Portuguese bank's term deposit campaign, built to answer one question: **which customers are most likely to subscribe, and how could the bank make fewer wasted calls?**

![Dashboard](dashboard.png)

## Data dictionary

Descriptions of the original fields follow the [UCI dataset documentation](https://archive.ics.uci.edu/dataset/222/bank+marketing). Columns marked "added" were created in this project.

### Customer demographics

| Variable | Description | Values |
| --- | --- | --- |
| `age` | Customer age in years | Number (18–95) |
| `job` | Type of job | admin., blue-collar, entrepreneur, housemaid, management, retired, self-employed, services, student, technician, unemployed, unknown |
| `marital` | Marital status | married, single, divorced |
| `education` | Education level | primary, secondary, tertiary, unknown |

### Financial profile

| Variable | Description | Values |
| --- | --- | --- |
| `balance` | Average yearly account balance, in euros | Number (can be negative) |
| `default` | Has credit in default | yes, no |
| `housing` | Has a housing loan | yes, no |
| `loan` | Has a personal loan | yes, no |
| `Balance_group` (added) | Balance split into two groups | Negative (below 0), Positive (0 or above) |

### Call timing and channel

| Variable | Description | Values |
| --- | --- | --- |
| `contact` | How the customer was contacted | cellular, telephone, unknown |
| `day` | Day of the month of the last contact | Number (1–31) |
| `month` | Month of the last contact | jan–dec |
| `Season` (added) | Season of the last contact (Northern Hemisphere) | Winter (Dec–Feb), Spring (Mar–May), Summer (Jun–Aug), Autumn (Sep–Nov) |

### Campaign history

| Variable | Description | Values |
| --- | --- | --- |
| `duration` | Length of the last call, in seconds. Only known after the call, so not usable for targeting | Number of seconds |
| `Duration mins` (added) | `duration` converted to whole minutes | Number of minutes |
| `campaign` | Number of contacts with this customer during this campaign, including the last | Number |
| `pdays` | Days since the customer was last contacted in a previous campaign | Number of days; -1 means never contacted before |
| `previous` | Number of contacts with this customer before this campaign | Number (0 = none) |
| `poutcome` | Outcome of the previous campaign | success, failure, other, unknown |

## Tools and methods

- Microsoft Excel: pivot tables, pivot charts and slicers
- Variables grouped into customer demographics, financial profile, call timing and channel, and campaign history
- Subscription rate = customers who subscribed ÷ customers called, with the number of customers shown beside every rate so small groups are easy to spot
- A quick baseline model was used only to test how much call duration matters (see Limitations)

## Files

| File | Description |
| --- | --- |
| `Bank Marketing Dashboard.xlsx` | Workbook with the raw data, pivot tables and the dashboard |
| `Term Deposit Campaign Analysis Report.pdf` | Full written report |
| `dashboard.png` | Screenshot of the Excel dashboard |

## Limitations

- **Call duration cannot guide targeting.** Longer calls convert far more, but the length is only known after the call. Ranking accuracy (AUC) in a baseline model fell from 0.92 with duration to 0.80 without it.
- **Correlation, not causation.** The bank chose whom to call and when, so month and call volume are tangled up with that choice.
- **"Unknown" values** appear in job, education, contact type and previous outcome, and were kept as their own categories.
- **Old, local data.** The data covers 2008–2010 from one Portuguese bank, so the patterns may not hold elsewhere.

## Data source

[UCI Machine Learning Repository: Bank Marketing dataset](https://archive.ics.uci.edu/dataset/222/bank+marketing) (`bank-full` file).
Moro, S., Rita, P. and Cortez, P. (2014). *A data-driven approach to predict the success of bank telemarketing.* Decision Support Systems. Licensed under CC BY 4.0.
