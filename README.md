# Developer AI Adoption and Trust: What Drives Usage?

A Power BI project using the Stack Overflow Annual Developer Survey, 2023–2025 (203,812 responses).

**Author:** Amogha Aithal GV

## The problem

Companies are rolling out AI tools to their developers, and leaders have to decide where to put effort: persuading people to start, building confidence in the output, or leaving things alone. In the survey, adoption has risen quickly while trust in AI output has fallen every year, so a leader who treats adoption as the main task may spend effort where it is no longer needed and miss the groups where trust is weakest.

Developers are adopting AI tools quickly but trusting them less each year. This project uses three years of Stack Overflow survey data to show which groups of developers still lag in adoption, which trust AI output least, and whether pay is a factor, so that an engineering or IT leader can decide where a rollout needs attention.

**What it can and cannot answer:** the survey records who uses AI, how much they trust it and what benefits they report. It has no data on training, how tools are rolled out, or whether AI changes productivity or code quality. So the project says where to focus and what to measure, not how to run a rollout.

## Questions and the decisions they inform

| Question | Decision it informs |
|---|---|
| How have AI usage and sentiment changed from 2023 to 2025? | Whether getting people to start is still the main task |
| Which groups adopt most and least, by role, experience, country and company size? | Where a push to adopt is still needed |
| Is there a gap between usage and trust, and where is it widest? | Where to build confidence in AI output |
| Does AI usage relate to pay or experience? | Whether pay is a reason to hold back or to push |

## Key findings

- **AI use became the norm.** Adoption rose from 44.4% (2023) to 61.8% (2024) to 78.5% (2025).
- **Trust fell as use grew.** Among AI users, trust in AI output fell from 48.2% to 39.3%, and the share with a favorable view fell from 84.8% to 72.6%.
- **Almost every group adopts AI; trust is where groups differ.** In 2025, adoption ranges from 72% to 86% across experience levels, while trust ranges from 61% (0–2 years of coding) to 35% (21+ years). Trust is lowest in Germany (28%) and highest in India (60%).
- **No sign that AI users are paid less.** Once experience and country are compared, users earn about the same as non-users or more. The survey cannot show whether AI affects pay.

## Recommendations

Each recommendation addresses a pattern found in the data.

| Group (2025) | Adoption | Trust (among users) | Situation |
|---|---|---|---|
| Desktop/enterprise developers | 68.5% | 36.5% | Adoption lags |
| United Kingdom | 67.2% | 32.3% | Adoption lags |
| 21+ years of coding | 72.2% | 35.4% | Adoption lags |
| Germany | 76.1% | 27.7% | Trust is low |
| Poland | 81.1% | 32.1% | Trust is low |
| Back-end developers | 81.2% | 35.8% | Trust is low |
| India | 86.8% | 60.4% | Trust is high |
| 0–2 years of coding | 81.1% | 60.6% | Trust is high |

1. **Do not spend rollout effort on getting people to start.** Adoption rose from 44.4% to 78.5%, and every role, experience band, company size and country shown is at 67% or higher in 2025.
2. **Where adoption lags, run a small, targeted effort.** The lowest groups are desktop/enterprise developers (68.5%), the UK (67.2%) and 21+ years of coding (72.2%), against roughly 87–90% for the highest. Ask these groups what holds them back before running anything.
3. **Where trust is lowest, treat trust as the main issue.** The gap between adoption and trust is widest in Poland and Germany (about 48–49 points), among back-end developers (about 45) and at 6–20 years of coding (about 42–43). Developers name productivity far more often than accuracy (over 80% against about a third), so they see the speed but doubt the quality. Trust is more likely to grow if output is easy to check: set the expectation that AI-written work is reviewed like any other, share examples of where AI output was right and wrong, involve the most experienced developers (lowest trust) in judging the tools, and track trust each year with the same survey questions.
4. **Pair the high trust of junior developers with review.** Trust is 60.6% at 0–2 years of coding and 35.4% at 21+ years. Developers with less experience are less likely to spot a wrong answer, so review matters most for the group that trusts AI output most.
5. **Check the claimed benefits with your own measures before scaling up.** 84.2% (2023) and 81.0% (2024) name higher productivity, but only 34.2% and 30.3% name better accuracy.
6. **Do not make pay a reason to hold back or to push.** In 2025, users' median pay is about the same as non-users' at 11–20 years of coding and higher at 21+ years, and at or above non-users' in 8 of 9 countries. The 6–10 year band is the exception.

To act on these, a leader needs data the survey lacks: adoption and trust in their own teams, the reasons behind low trust or low adoption, and a measure of delivery or quality before and after tools are introduced. The full evidence for each recommendation is in the project report.

## Dashboard pages

| Page | What it shows |
|---|---|
| Overview | Adoption, trust and favorable view by year |
| Key Findings | The main conclusions in plain text |
| Who Adopts | AI adoption by experience, company size, role and country |
| Usage vs Trust | Adoption and trust side by side for the same groups |
| Pay by Experience & AI Usage | Median pay for AI users and non-users, by experience and by country |
| Benefits | Benefits developers name (2023 and 2024 only) |
| About the Data | Source, definitions and limitations |

## Files in this repo

- `AI Adoption_Dashboard.pbix`: the Power BI dashboard. The data is stored inside the file.
- `Project Report.pdf`: a write-up of the problem, data, method, findings, recommendations and limitations.

## How to open the dashboard

Download `AI Adoption_Dashboard.pbix` and open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/), which is free and runs on Windows. Use the year buttons on each page to switch between 2023, 2024 and 2025.

## How it was built

- **Power Query:** combined the three yearly survey files into one table, matched questions whose names and answers changed between years, put AI usage on one scale, grouped years of coding into experience bands, and split the multiple-choice benefits question into its own table.
- **Data model and DAX:** one row per respondent, a benefits table, and a small set of measures for AI adoption, trust, favorable view, median pay and benefit share.
- **Checking:** every chart value was checked against the source files for all three years.

## Limitations

- The survey is self-selected, so respondents do not represent all developers.
- Question wording and routing changed between years, so some answers had to be combined.
- Percentages cover only people who answered. About 10% of 2025 respondents left most questions blank.
- Trust and favorable view are measured among AI users only.
- Benefits were asked in 2023 and 2024 only.
- Some groups are small, so their medians are less reliable.
- Role and country charts show only the 8 groups with the most respondents.
- The survey shows differences between groups, not causes.

## Source

Stack Overflow Annual Developer Survey, 2023, 2024 and 2025: <https://survey.stackoverflow.co/>
