<h1 align="center">The Rise and Fall of NYC Subway Ridership Through COVID-19</h1>

<p align="center"><strong>Team:</strong> Wafa Berri & Radi Talukder</p>

---

## 1. Question and Data

We were drawn to this specific dataset because it intersected with our own lived experiences. Our goal was to illustrate how the COVID-19 pandemic reshaped the composition of New York City’s subway ridership across its neighborhoods. Looking beyond the magnitude of the exodus, we identified which communities still persisted with ridership amid this unprecedented crisis. We predicted that these shifts would be contingent on each neighborhood’s median household income. Specifically, we conjectured that lower-income neighborhoods would constitute a disproportionately larger share of citywide ridership in 2020 compared to 2019, as lower-income residents relied on subway transportation as a primary way of travel. Additionally, we theorized these residents held occupations that were not amenable to remote work. We further anticipated that a portion of that share would gravitate back towards these higher-income neighborhoods by mid-2021, as residents reverted to normalcy in their pre-pandemic routines.

This dataset holds personal significance for us. As students who commute from opposite ends of the city, Brooklyn and Queens, we witnessed this transformation firsthand as it unfolded, including our own eventual return to the subway amid the events that followed the pandemic. We sought to understand how our individual experiences fit within a broader citywide trend, one that encompassed neighborhoods beyond our own and subway lines we had never ridden.

Our data comes from Kaggle's [NYC Subway Traffic Data 2017–2021](https://www.kaggle.com/datasets/eddeng/nyc-subway-traffic-data-20172021) by Kaggle user eddeng, released into the public domain (CC0). It has two tables we used:

- **Subway traffic** (4,589,380 rows): turnstile counts for every station, every 4 hours, from February 2017 to August 2021. A turnstile *entry* is counted each time someone swipes or taps through a turnstile to get into a station. Each row also records the station's neighborhood.
- **Neighborhood census data** (59 rows): about 90 statistics for each NYC community district. We used one of them, the median household income in 2018 dollars.

In order to prepare our data, we used Python and pandas to extract the columns relevant to our research question, namely Date, Time, Neighborhood, Number of Subway entries, and Median Household Income. We also restricted our analysis to the period from January 2019 to July 2021 to capture only what was relevant to our research question: ridership before, during and after the initial outbreak of COVID-19. Next, we aggregated subway entries by neighborhood and week. We decided to aggregate our data into weeks to minimize small changes associated with differences between weekday and weekend subway usage. A smaller time interval could have introduced noise, making it more difficult to see broader pandemic-related trends. Finally, we merged our weekly ridership data with the corresponding median household income for each neighborhood. Our processed dataset then consisted of around 6,800 observations across 51 neighborhoods and 134 weeks.

Our next step was establishing a baseline for each neighborhood by calculating its average weekly share of subway entries throughout 2019. Initially, we did not implement this, but we found trends much harder to see without it. This can be attributed to the fact that some wealthier neighborhoods have great access to public transportation, while some neighborhoods further from the city are considered transit deserts. So, using a baseline allowed us to measure how significantly each neighborhood deviated from its own pre-pandemic ridership patterns.

---

## 2. The Insight

During the week of April 12th, 2020, the 17 lowest-income neighborhoods spiked up, experiencing an average increase of around 75% in their share of citywide subway ridership relative to their 2019 baselines, while the 17 highest-income neighborhoods experienced an average decrease of 10%. However, by July 2021, the trend began leveling out, with the lowest-income and highest-income neighborhoods averaging around 2 to 15 percentage points away from their respective baselines, suggesting a gradual return to pre-pandemic ridership patterns.

---

## 3. Design Decisions

For our animated visualization, we encoded our data as follows:

- Y: The percentage change in each neighborhood’s share of citywide subway entries relative to its 2019 average.
- X: The median household income.
- Color: We used blue dots to represent the individual neighborhoods, while we used an orange line of best fit to show the overall relationship between income and changes in ridership share.
- Size: We maintained a consistent size across all dots, as no neighborhood has a higher value or weight than another.
- Zero Line: We included a dashed horizontal line at zero percent to provide viewers with a reference for determining whether a neighborhood’s share had increased or decreased relative to its baseline.

We used the neighborhood name as our unique key. This felt like an intuitive decision because each neighborhood appears exactly once within each weekly period, which allows D3 to maintain the identity of each individual dot throughout the animation. As the animation progresses and we enter a new week, each dot transitions to its new position while continuing to represent the same neighborhood, even if the order of the weeks in our dataset is not the same.

Furthermore, another design decision we had to make concerned our animation speed and easing. Determining the speed took some trial and error, as we had to find a speed that would allow viewers to comfortably understand all the features of our animation at all times. We decided on 320 milliseconds per week because we found that this provided enough time for us to observe the weekly changes while maintaining the viewer’s attention throughout the animation. We also chose linear easing because each frame represents an equal interval of time. Introducing any type of acceleration between weekly observations would make our visualization misleading in terms of how rapidly changes occurred.

Finally, we wanted to make our animation as interactive as possible, implementing many features to do so. First, our Scrubber is controlled by the viewer, allowing them to play, pause, and slide at their own pace. This allows them to revisit significant trends and examine individual weeks if they would like to. Next, our hover tooltips provide the neighborhood’s name, median household income, average 2019 ridership share, current weekly share, and percentage change from the baseline without overcrowding the visualization. Finally, we included a neighborhood dropdown that allows viewers to select a specific neighborhood and follow its movement throughout the animation while reducing the opacity of the remaining dots.

On the other side, our static visualization consists of three choropleth maps, one showing a pre-pandemic week, another showing the height of the lockdown, and a final one from a week after the lockdown. We encoded our maps by using a continuous blue gradient legend to represent average household income. Additionally, we added bubbles on each neighborhood, sized by its change in ridership share against the baseline.

---

## 4. Static vs. Animated

![NYC neighborhood maps of median household income and change in subway ridership share](report-assets/static-map.png)

[![Animated scatterplot of NYC subway ridership share by median household income](report-assets/ridership.gif)](https://observablehq.com/@wberri/nyc-subway-ridership-by-median-household-income)

When comparing our static and animated visualizations, it is important to recognize that our research primarily focuses on the relationship between median household income and changes in each neighborhood’s share of citywide subway entries. The geographic location of each neighborhood is not a priority in answering our research question. Nevertheless, one of the advantages of our static visualization is its ability to provide geographical context. It’s easier to see clusters of neighborhoods with similar socioeconomic backgrounds experiencing similar changes in ridership share.

Additionally, our static visualization allows viewers to compare three distinct time periods simultaneously without having to recall previous frames. However, identifying the relationship between income and changes in ridership share requires viewers to simultaneously interpret the size of each circle and the shade of blue beneath it. This becomes especially difficult in geographically dense areas where circles overlap or hide the underlying choropleth.

Another significant limitation of our static visualization is that it captures only three of the 134 weeks in our dataset, leaving everything that occurred in between up to the viewer’s interpretation. Our animated visualization, on the other hand, captures all 82 weeks from January 2020 through July 2021, allowing viewers to observe fluctuations in ridership share on a weekly basis.

Ultimately, we found that our animated visualization was considerably more effective at answering our research question. The moving line of best fit allows viewers to clearly see the overall relationship between median household income and changes in ridership share, as well as how that relationship evolves over time. It’s very clear how abruptly the pandemic affected subway ridership patterns in March 2020, and it’s equally as clear that the subsequent return toward pre-pandemic patterns was much more gradual. This difference in the rate of change would have been particularly difficult to identify through our static visualization alone.

---

## 5. Limitations

There are several aspects of the data we incorporated and our graphs that could mislead a viewer. Turnstile entries record where a rider boards, which doesn’t necessarily mean that’s where they may reside. This distortion is more pronounced in Manhattan, where Clinton/Chelsea contains the Times Square and Port Authority stations, which serve people in and out of New York City. Entries also cannot capture riders who evade the fare, so ridership can be underestimated in some neighborhoods.

Geographic coverage is also uneven. Several neighborhoods like Mott Haven and Bayside have no stations of their own in this dataset because their stations are assigned to neighboring districts. The census data also assigns identical values to some pairs of districts, so certain neighborhood incomes are effectively averages over a larger area. It’s also noted that the income reflects 2018 only, which could’ve changed following the economic disruption of the pandemic.

Another limitation we see is that, while we incorporated linear easing, the transitions between weekly observations can generate intermediate values that might not accurately reflect actual fluctuations in ridership. This may misguide our users. Additionally, the speed of our animation may lead to users overlooking (or even focusing too much on) some outliers or sudden changes. One example of this is Flatlands/Canarsie. It experienced a sudden increase from 58,282 weekly entries in mid-December 2019 to 153,610 in early January 2020. With more time, we could have addressed these concerns in our animation design and our data cleaning.

Finally, one of our most significant limitations was that our dataset only extended through 2021. Toward the end of our animation, we begin to observe a gradual return toward pre-pandemic ridership patterns. Unfortunately, our animation ends right before we see the trend flatten out completely. With mid-2021 to 2022 data, we would have liked to investigate whether ridership patterns eventually returned to their pre-pandemic distribution or whether COVID-19 created a more permanent relationship between subway reliance and household income in New York City.

---

## 6. References

- Edden. [*Normal and New Normal: NYC Subway Traffic 2017–21*](https://www.kaggle.com/datasets/eddeng/nyc-subway-traffic-data-20172021). Kaggle.
- NYU Furman Center. [*NYC Neighborhood Data Profiles*](https://furmancenter.org/neighborhoods).
- NYC Environmental Health. [*NYC Geography*](https://github.com/nycehs/NYC_geography). GitHub.
- Data Visualization. [*Lecture 17*](https://observablehq.com/@data-viz70/lecture-17). Observable.
- Data Visualization. [*Lecture 19*](https://observablehq.com/@data-viz70/lecture-19). Observable.
- Data Visualization. [*Lecture 21*](https://observablehq.com/@data-viz70/lecture-21). Observable.
- Bostock, Mike. [*Scrubber*](https://observablehq.com/@mbostock/scrubber). Observable.
