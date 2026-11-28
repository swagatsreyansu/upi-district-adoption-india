# Does literacy or urbanisation explain where UPI (PhonePe) is used more? A district-level look at India

I wanted to see whether districts with higher literacy or a larger urban population use
UPI (only PhonePe) more. This project puts PhonePe's district transaction data next to the 2011 Census
and tests that with a regression.

## Data
- **PhonePe Pulse**: district-wise transaction counts for Q1 2026 (github.com/PhonePe/pulse). Check the licence in that repo.
- **Census of India 2011**: district population and urban/rural split (Table A-1).
- **District literacy rates, Census 2011**: Kaggle dataset by satyampd (https://www.kaggle.com/datasets/satyampd/india-literacy-data-district-wise)

## What I did
1. Pulled the transaction count for every district from the PhonePe Pulse JSON files (783 districts).
2. Built a 2011 district table with population, urban share and literacy.
3. Matched the two sources. This was the messy part: many districts were renamed or spelled
   differently, some names repeat across states (Aurangabad, Bijapur and a few more), and
   many districts have been created since 2011. I matched on state code plus a cleaned
   district name, fixed the leftovers with a rename list I checked by hand, and left out
   districts that did not exist in 2011. 636 of the 783 districts matched.
4. Used transactions per 1000 people as the outcome, with 2011 population as the
   denominator, and took the log because the raw numbers are very skewed.
5. Ran a regression on literacy and urban share, with standard errors clustered by state.
6. Tested whether the result holds up: adding state effects, dropping Delhi, dropping the
   Northeast, and using only states whose district count has not changed since 2011.

## What I found
- **Urban share matters, consistently.** Each extra percentage point of urban population goes
  with roughly 1.3% to 2.0% more PhonePe transactions per person. This holds in every
  version I tried, including when I only compare districts within the same state.
- **Literacy does not show a reliable effect.** On its own it looks negative, but that
  comes from differences between states (the Northeast has very high literacy and very low
  PhonePe use). Once I compare districts within a state, the effect is close to zero and
  not significant.
- **Most of the differences are between states, not inside them.** State effects take the
  model from explaining about 16% of the variation to about 71%.

## Limits
- This shows association, not cause and effect.
- PhonePe is a large share of UPI but not all of it, and its share may differ by region.
- The predictors are from 2011 and the outcome is from 2026. Districts have grown and
  changed a lot in 15 years, and I used 2011 population for the per-person figures.
- Some districts have changed boundaries since 2011 and may not match perfectly.
  147 PhonePe districts were left out (mostly created after 2011, plus a few splits I
  could not map cleanly).
- Only one quarter of data.

## Files
- `upi_district_adoption_india.ipynb`: the full code, start to finish
- `analysis_table.csv`: the final dataset I ran the regression on
- `regression_results_robustness.csv`: results for all the model versions
- `eda_plots.png`: histograms and scatter plots
- `district_wise_transactions.xlsx`: the PhonePe data I extracted
- `district_population_urban.xlsx`: the Census population table

To run it, open the notebook in Google Colab and change the folder path near the top to
wherever you keep the input files.

##
I wrote the data extraction myself. I used an AI assistant (Claude) to help debug errors
and to review my matching logic and regression setup. I ran every step and checked the
results myself.
