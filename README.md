# Car Theft in Toronto: Where Is It Really a Problem?

**The story (draft):** Reported car thefts in Toronto tripled from 2014 to a peak in 2023, then fell, and in 2026 they are rising again. This project asks where car theft is really a problem once we count how many people live in each neighbourhood, and whether the 2023 wave hit the whole city or only a few places.

> Work in progress for COMP-2040 Assignment 3. This README will be finished in Week 14.

## Where the story starts

My Assignment 2 report (in [`earlier-work/`](earlier-work/), unchanged) found that reported car thefts in Toronto tripled from 3,603 in 2014 to a peak of 11,260 in 2023, fell to 6,424 in 2025, and are about 7% higher again in January to September 2026. It also found that West Humber-Clairville has about three times more thefts than any other neighbourhood. But it only used counts, so a neighbourhood with many people can look worse than it really is.

## The bigger question

**Where is car theft really a problem in Toronto once we account for how many people live there, and did the 2023 wave hit the whole city or only a few places?**

## Chapters

1. **How big was the car theft wave, and is it over?**
   The rise from 2014, the 2023 peak, the fall, and the return in 2026, using fair same-month comparisons. *(earlier data)*
2. **Which neighbourhoods have the most thefts per 1,000 residents, and is it the same list as by counts?**
   After seeing how big the wave was, the next question is where it happens, measured fairly. *(earlier data + related data)*
3. **Why does West Humber-Clairville stand out?**
   Chapter 2 shows whether it is still at the top as a rate; this chapter checks where its thefts happen (parking lots, streets, houses). *(earlier data + related data)*
4. **Did the 2023 wave hit every neighbourhood the same way?**
   Now that we know where theft is highest, we check if the wave grew everywhere or mostly in a few places (percent change 2019 → 2023 → 2025). *(earlier data + related data)*

## Data sources

| | Earlier data | Related data |
|---|---|---|
| Dataset | Auto Theft Open Data | Neighbourhood Profiles, 2021 Census (158 neighbourhoods) |
| Source | Toronto Police Service, [link](https://data.tps.ca/datasets/TorontoPS::auto-theft-open-data/about), as given in the course (A2 Report C) | City of Toronto Open Data, [link](https://open.toronto.ca/dataset/neighbourhood-profiles/) |
| Downloaded | November 24, 2026 (course file) | December 2, 2026 |
| One row is | one reported car theft | one census measure (for example total population); each neighbourhood is a column |
| File in `data/raw/` | `auto_theft_clean.csv.gz` | `nbhd_2021_census_profile_full_158model.xlsx` |
| Chapters that need it | 1, 2, 3, 4 | 2, 3, 4 (population for thefts per 1,000 residents) |

**Shared key:** the neighbourhood number, `hood_158` in the theft data and the neighbourhood number row in the Neighbourhood Profiles, for Toronto's 158 neighbourhoods. I join on the number, not the name, because 7 names are written differently in the two files (for example "Yonge-St.Clair" and "Yonge-St. Clair"). A first check found all 158 numbers in both files.

## Fresh data

**Source:** a newer download of the Toronto Police Service Auto Theft Open Data in Week 14, which adds the months after September 2026. If my instructor gives a course release of this dataset, I will use that instead. The new file goes into `data/raw/` as a new file, and only the settings cells change.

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
