# Car Theft in Toronto: Where Is It Really a Problem?

**The story (draft):** Reported car thefts in Toronto tripled from 2014 to a peak in 2023, then fell, and in 2026 they are rising again. This project asks where car theft is really a problem once we count how many people live in each neighbourhood, and whether the 2023 wave hit the whole city or only a few places.

> Work in progress for COMP-2040 Assignment 3. This README will be finished in Week 14.

## Starting point

My Assignment 2 report on Toronto auto theft is in [`earlier-work/`](earlier-work/), unchanged. Its main facts:

- Car thefts went from 3,603 in 2014 to a peak of 11,260 in 2023, then down to 6,424 in 2025.
- January to September 2026 is about 7% higher than the same months of 2025.
- West Humber-Clairville has about three times more thefts than any other neighbourhood.
- Limitation: the report used counts, not rates, so big neighbourhoods may look worse than they are.

## Story question and chapters (for approval)

**Question:** Where is car theft really a problem in Toronto once we account for how many people live there, and did the 2023 wave hit everywhere or only a few places?

1. **The wave:** how thefts rose, peaked in 2023, fell, and are rising again.
2. **Counts vs rates:** does the list of top neighbourhoods change with thefts per 1,000 residents? (uses both datasets)
3. **Why West Humber-Clairville?** Which location types are behind its thefts?
4. **Did the wave hit everywhere?** Percent change 2019 → 2023 → 2025 in the top neighbourhoods vs the rest of the city.

## Data sources

| Dataset | Source | Downloaded | One row is |
|---|---|---|---|
| Auto theft (earlier data) | Toronto Police Service, [Auto Theft Open Data](https://data.tps.ca/datasets/TorontoPS::auto-theft-open-data/about), as given in the course (A2 Report C) | TO ADD | one reported car theft |
| Neighbourhood Profiles, 2021 Census (related data) | City of Toronto, [Open Data: Neighbourhood Profiles](https://open.toronto.ca/dataset/neighbourhood-profiles/) | TO ADD | to be checked in `01-explore.ipynb` |

**Shared key:** the neighbourhood number (`hood_158`), for Toronto's 158 neighbourhoods.

**Fresh data:** to be confirmed with my instructor at the approval (a course release in Week 14, or a newer download from the Toronto Police Service).

## Repository layout

```
earlier-work/     my A2, as it was
data/raw/         files as downloaded, never changed
data/clean/       written by 02-clean.ipynb
figures/          charts saved for this README
notebooks/        my module and the three notebooks
```

## How to run it

To be written in Week 14.
