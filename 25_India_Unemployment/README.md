# Unemployment in India: The Effect of the COVID-19 Lockdown on the States

This project visualises monthly unemployment rate, employment and labour participation for 27 Indian states from January to October 2020 (267 rows). The data is `unemployment.csv` from Aman Kharwal's data repository.

Reference: "Unemployment Analysis with Python" by Aman Kharwal, from the assignment's project list. The page shows no code; the parts available in the author's gists and in a reader's rebuild of the project show this workflow:
- Rename the columns.
- Draw a correlation heatmap.
- Draw histograms of employment and unemployment rate, coloured by region.
- Draw a sunburst of state unemployment rates by region, with `values` set to the rate column.

## Method

- Recover the labour force and the number unemployed from the rates.
- Compute the national rate weighted by the labour force, instead of a simple mean of state rates.
- Draw a monthly state heatmap and compare three periods: before the lockdown (Jan–Mar), during it (Apr–May) and after it (Jun–Oct).
- Track employment and labour participation over time, to show people who left the labour force.
- Compare regions with labour-force-weighted rates.

## Key findings

- **The lockdown tripled unemployment.** The weighted national rate was 7.9% in Jan–Mar, 22.8% in Apr–May (23.95% in April) and 7.9% in Jun–Oct.
- **Recovery was partial at state level.** 16 of 27 states stayed above their pre-lockdown rate in Jun–Oct. The largest lockdown rises were in Puducherry (+65.8 points), Jharkhand (+42.9), Tamil Nadu (+38.1) and Bihar (+34.2).
- **The unemployment rate understates the loss.** In the 25 states with complete data, employment fell from 403 million in January to 275 million in April. Over the same months, labour participation dropped from 42.8% to 35.5%.
- **The East and South were hit hardest.** Unemployment rose from 8.6% to 31.8% in the East and from 4.8% to 24.6% in the South. The North had the highest rate before the lockdown, at 12.0%.

## Reference vs this study

| Question | Reference | This study |
|---|---|---|
| Is the lockdown visible? | No; time is not used | Yes; monthly and by period |
| National rate | Not computed | Weighted by the labour force |
| Regions | Sunburst **sums rates**, so the North (8 states) is the largest slice at 38% | Weighted rates; the East and South were hit hardest |
| Employment histogram | Mixes large and small states, so it shows state size rather than employment | Employment over time |
| Leaving the labour force | Not shown | 128 million jobs lost; participation fell from 42.8% to 35.5% |

## Files

| File | Content |
|---|---|
| `India_Unemployment.ipynb` | Notebook (English) |
| `India_Unemployment_TR.ipynb` | Notebook (Turkish) |
| `india_unemployment_summary.csv` | National rate by period |
| `india_unemployment_by_state_period.csv` | State rates by period, with rise and lasting difference |
| `unemployment.csv` | Data |

This is a visualisation project, so no model is trained; the summary tables are saved instead.

## Tools

Python, NumPy, pandas, Matplotlib, seaborn
