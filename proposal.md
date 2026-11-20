# Project Proposal: Illegal Parking Complaints in NYC

## Novel Problem Formulation

For the remainder of our project, we want to investigate how seasonal conditions and patterns of city activity may relate to illegal parking complaints in New York City. We are particularly interested in whether complaint patterns change throughout January and whether they are associated with nightlife hours and specific locations.

### Investigation 1: Winter Patterns and Illegal Parking Complaints

**Research question:** Do illegal parking complaints change in frequency throughout January, a month when winter weather and snowfall are common in New York City?

**Why it matters:** Snow and winter conditions can affect available parking spaces, street access, and parking behavior. We want to investigate whether complaint patterns change throughout the month and whether certain boroughs experience larger differences. This question can be important when planning their budget. If there are more complaints about the illegal parking during winter, we should spend more money in winter season so that there are no difference in time for the issue to be solved. By using data of case of illegal parking for each month and conducting a/b test between winter season and whole year, we can distinguish if we have big difference that we should not ignore.

**Analytical strategy:** We will use `Created Date` to group Illegal Parking complaints by week and compare the number of complaints across the four weeks of January. We will also group the data by borough to identify geographic differences and compare resolution times across weeks. Since the dataset does not include weather information, we will treat these findings as possible patterns associated with winter conditions rather than evidence that snowfall directly causes changes in complaints.

### Investigation 2: Nightlife and Illegal Parking Complaints

**Research question:** Are illegal parking complaints more frequent during weekend nights, and are nighttime complaints concentrated in specific areas of New York City?

**Why it matters:** New York City has significant nightlife activity, especially on Friday and Saturday nights. We want to investigate whether illegal parking complaints follow different patterns depending on the time of day and location. Nightlife brings concentrated activity to specific places and hours, and illegal parking there can block traffic, hydrants, and bike lanes. If complaints cluster on weekend nights, enforcement could target those hours and neighborhoods instead of spreading evenly across the day.

**Analytical strategy:** We will use `Created Date` to extract the day of the week and hour of each complaint. We will compare complaint frequencies during weekend nights (Friday and Saturday, 10 PM–4 AM) with weekday nights. We will also use `Incident Zip`, `Latitude`, and `Longitude` to identify areas with higher proportions of nighttime complaints and visualize their geographic distribution. These patterns may be associated with nightlife or other local activity, although the dataset does not directly identify bars or clubs.

## Reproducibility Check

We tested our code on both macOS and Windows computers to check that the analysis runs consistently across operating systems. Our project uses Python libraries including Pandas, NumPy, Matplotlib, and Seaborn. The dataset (`data.csv`) must be located in the same directory as the notebook. We also organized the code so that data loading and cleaning happen before the investigations, allowing another person to run the notebook from beginning to end and reproduce our results.