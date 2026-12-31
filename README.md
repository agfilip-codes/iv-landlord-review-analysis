# Isla Vista Landlord Review Analysis

Independent research project at UCSB's LOREL Lab, analyzing reviews of Isla Vista landlords and property managers.

## Goal
Reviews of Isla Vista landlords are scattered across sites, which makes them slow to research and compare. This project aims to:

- Put reviews in one place to save students time
- Compare landlords to see which stand out for common or unusual themes
- Look for review posting patterns that could suggest suspicious or fake reviews
- Eventually build a website where students can explore landlord trends and get a general guide to renting in IV

## Status
In progress. Data collection is done: about 3,000 reviews across 35+ landlords, collected from Google, Yelp, RateMyLandlord and other sources.

The notebook currently covers preliminary work on the first 1,000+ reviews. It shows computations and outputs only, with no conclusions yet (although the outputs are cool).

## What's here
- `analysis.ipynb`: data loading, cleaning, sentiment classification (Naive Bayes and TF-IDF logistic regression) and word-association analysis

## Next steps
- Run the analysis on the full dataset
- Tag complaint categories (mold, deposits, maintenance, communication)
- Analyze review timing
- Build the public website

## Notes on data
Reviewer usernames have been removed from published outputs to protect privacy.
