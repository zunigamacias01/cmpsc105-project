# Illegal Parking Complaints in NYC: Final Findings

## Overview

We analyzed New York City's 311 service-request data for January 2026. The original dataset contained **348,510 complaints**, of which **48,717 (14.0%)** were classified as Illegal Parking. After removing two records with an unspecified borough, our final dataset contained **48,715 complaints**.

Our analysis focused on complaint resolution times, differences across boroughs and ZIP codes, and two additional questions: whether winter conditions may relate to complaint patterns and whether complaints are more common during weekend nightlife hours.

## General Findings

Illegal Parking complaints were generally closed relatively quickly. The mean time to close was **2.41 hours**, while the median was **1.42 hours**. The mean being higher than the median suggests that some complaints took considerably longer to resolve.

Manhattan had the shortest median resolution time (**0.98 hours**), while the Bronx had the longest (**1.57 hours**). A permutation test comparing average resolution times in the Bronx and Manhattan found a statistically significant difference (2.47 versus 1.73 hours, p = 0.0001). However, this does not explain what caused the difference.

Across ZIP codes, complaint volume and average resolution time had a positive correlation (**r = 0.38**). When we limited the comparison to ZIP codes with at least 200 complaints, the correlation was weaker (**r = 0.16**). This suggests that complaint volume alone does not explain resolution times particularly well.

## Investigation 1: Winter Patterns and Illegal Parking Complaints

We compared complaint counts throughout January by grouping the month into weekly periods. The highest number of complaints occurred during January 8–14, with **11,892 complaints**, followed by January 15–21, with **10,766 complaints**. January 29–31 had the fewest complaints (**4,961**), although this period includes only three days.

Brooklyn had the highest number of Illegal Parking complaints (**20,386**), followed by Queens (**15,290**) and the Bronx (**6,924**).

Winter conditions may influence parking availability and street access. For general context, snowfall can be described using approximate ranges:

- Little to no snowfall: 0–1 inch
- Light snowfall: 1–3 inches
- Moderate snowfall: 3–6 inches
- Heavy snowfall: More than 6 inches

These ranges help describe possible winter conditions, but they are not daily measurements from our dataset. Since we did not include actual weather observations, we cannot determine whether a particular increase or decrease in complaints was related to snowfall.

The weekly patterns show that complaint volume changed throughout January, but they do not establish that winter weather caused those changes. A longer study with actual weather records across multiple winters would be needed to investigate that relationship more closely.

## Investigation 2: Nightlife Hours and Illegal Parking Complaints

We defined nighttime as **10 PM to 4 AM** and assigned early-morning complaints to the night that began the previous calendar day. We then compared Friday and Saturday nights with Sunday through Thursday nights.

| Measure | Weekday nights | Weekend nights |
|---|---:|---:|
| Number of nights | 21 | 10 |
| Total complaints | 5,230 | 2,842 |
| Average complaints per night | 249.0 | 284.2 |
| Median resolution time | 1.76 hours | 1.60 hours |

Weekend nights averaged approximately **14% more complaints per night** than weekday nights. A one-sided permutation test produced a p-value of **0.0446**. This is just below the conventional 0.05 threshold, so the result is suggestive but should be interpreted cautiously, especially because the analysis covers only one month.

We also compared the percentage of each ZIP code's complaints that were submitted at night, keeping ZIP codes with at least 200 total complaints. ZIP code **10040** had the highest nighttime share (**55.2%**), followed by 10472 (**31.4%**) and 10463 (**30.8%**).

These patterns suggest that nighttime complaints are not distributed evenly across the city. However, our dataset does not identify bars, clubs, or other nightlife locations, so we cannot conclude that nightlife directly causes the higher complaint counts.

## Interpretation and Implications

The two investigations showed that complaint patterns can vary depending on timing and location. The weekly analysis showed changes in complaint volume throughout January, while the nightlife analysis found a modest increase in average complaints during weekend nights.

For city planning, the weekend-night pattern could justify looking more closely at enforcement coverage during those hours and in ZIP codes with higher nighttime complaint shares. However, the winter analysis is not enough to support conclusions about snowfall or seasonal enforcement needs.

The city would need multiple years of complaint data, actual weather observations, and information about enforcement staffing before making stronger recommendations.

## Reflection

One of the main challenges was working with a large 311 dataset containing many complaint types and columns that were not relevant to our questions. We narrowed the dataset to Illegal Parking complaints, converted the date fields into datetime values, and calculated the time between when each complaint was created and closed. We also checked for missing values and negative resolution times. Two records with an unspecified borough were removed.

One important decision was how to define nighttime. We used 10 PM to 4 AM and assigned complaints submitted between midnight and 4 AM to the previous night's date. This made the comparison between Friday and Saturday nights more meaningful. We also used a minimum of 200 complaints when comparing ZIP codes to avoid relying too heavily on very small groups.

Our initial expectation was that winter weather and snowfall might affect illegal parking complaints. However, we realized that our dataset did not contain weather measurements. Instead of assuming that complaint counts represented snowfall, we used approximate snowfall ranges only as context. This limited what we could conclude from the winter analysis.

Another limitation is that the dataset records when people submitted complaints, not necessarily when the parking violation began. It also does not identify nightlife venues or explain why some ZIP codes have more nighttime reports. Therefore, our findings describe reporting patterns rather than the actual number of illegal parking events or their causes.

Overall, this project helped us move beyond simply counting complaints and investigate more specific patterns. We learned that defining variables, cleaning data, choosing appropriate comparisons, and recognizing limitations are just as important as producing graphs and statistical results.

## Data Source

- NYC 311 service-request dataset, January 2026 (`data.csv`).

*The analysis covers January 2026 only. Snowfall ranges are approximate context, not measured daily weather data. The findings describe associations and reporting patterns, not causal relationships.*