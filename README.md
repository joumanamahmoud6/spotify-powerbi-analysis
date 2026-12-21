# What Makes a Song Popular on Spotify?

An interactive end-to-end **Power BI data visualization project** exploring the characteristics associated with song popularity and streaming performance.

Developed as a five-member Data Visualization course project at the Faculty of Computers and Data Science, Alexandria University (December 2026).

![Spotify analysis overview](screenshots/home.jpg)

## Project objectives

The project investigates seven research questions using two distinct measures of success:

- **Popularity:** Spotify's 0–100 popularity score.
- **Streams:** cumulative play counts recorded in the Most Streamed dataset.

| Research question | Key finding |
| --- | --- |
| Which genres perform best? | Pop leads in both average popularity (62.3) and the number of popular songs (298). |
| Which audio features are associated with popularity? | Danceability has the strongest linear association, but it is weak (r = 0.10). |
| Who are the leading artists, and how concentrated are streams? | Bad Bunny leads with about 25 billion streams and 41 hits; the top 10 artists account for 19.37% of artist-attributed streams. |
| Do explicit tracks perform better than clean tracks? | Explicit tracks have a 4.12-point popularity advantage, but average streams are approximately equal among matched songs (0.85B each). |
| Do collaborations outperform solo tracks? | Featured tracks have slightly higher popularity (37.2 vs. 35.1), while solo tracks have higher average streams (0.57B vs. 0.43B). |
| What distinguishes the top 100 tracks? | Top-100 songs are shorter (3.43 vs. 3.84 minutes), more danceable and less acoustic on average. |
| Does song duration relate to popularity? | Songs lasting 3–4 minutes have the highest average popularity (38.0). |

## Tools and techniques

- Microsoft Power BI Desktop
- Power Query: cleansing, deduplication, feature engineering and text-based matching
- DAX: aggregation, filter context, ranking, cumulative percentages and dynamic titles
- Dimensional modeling: fact tables, shared dimensions and bridge tables
- Interactive reports: synchronized slicers, field parameters, drill-through, custom tooltips, bookmarks and page navigation

## Data sources

| Source | Original size | Use |
| --- | ---: | --- |
| Kaggle – Spotify Tracks Dataset | 114,000 rows | Popularity, genre, audio features, duration and explicit status |
| Kaggle – Most Streamed Spotify Songs 2023 (version with cover links) | 953 rows | Streams, artists, release year and cover links |
| Spotify Top 50 World file | 827 songs | Supplemental album cover URLs |

After cleaning, the model contains **74,532 unique tracks** and **952 streamed-song records**. A normalized song-title and artist matching process identifies **364 matched songs (38.2%)**. Unmatched streamed songs have unknown explicit status.

The original datasets are not included in this starter repository. Obtain them from their original sources and follow the applicable licenses. The PBIX, if added, contains imported data and must be covered by the same permissions.

## Data preparation and modeling

1. Standardized column types, cleaned text and removed invalid records.
2. Deduplicated track IDs and repeated song versions, retaining the most popular version.
3. Created duration ranges, explicit labels, collaboration labels, song ranks and feature ranges.
4. Normalized song and artist names for matching; an additional consonant-based matching method handles certain spelling and artist-order differences.
5. Used bridge tables for multi-genre and multi-artist songs.

The model uses two fact tables (`Fact_Tracks` and `Fact_Streams`), three shared/analytical dimensions, three bridges and helper tables, with 12 tables and 8 relationships in total. The fact tables are not directly joined, avoiding ambiguous filter paths.

![Final Power BI data model](screenshots/data-model.png)

## Dashboard pages

### Genres

Identifies the genres with the most popular songs (popularity ≥ 70) and highest average popularity using ranked bars, columns, cards and a treemap.

![Genre analysis](screenshots/genres.jpg)

### Audio features

Compares danceability, energy, valence, tempo and acousticness using a scatter plot, correlation chart and feature-range analysis. Field parameters allow interactive feature selection.

![Audio feature analysis](screenshots/audio-features.jpg)

### Artists

Ranks artists by total streams and number of hits, with a treemap and cumulative share chart to assess concentration.

![Artist performance](screenshots/artists.jpg)

### Explicit & collaborations

Compares explicit and clean songs, solo and featured tracks, and genre-level differences. The explicit-stream comparison is restricted to matched songs.

![Explicit and collaboration dashboard](screenshots/explicit-collabs.jpg)

### Hits

Compares the top 100 tracks with other songs, explores the relationship between song length and popularity, and uses bookmarks to switch between popularity and song count.

![Hits analysis](screenshots/hits.jpg)

### Artist details

A drill-through page displays the selected artist's songs, average popularity, total streams, song count, top genres and explicit share.

![Artist details drill-through example](screenshots/artist-details.png)

A hidden song tooltip page also provides additional audio features, popularity and genre information on hover.

## My contribution — Joumana Mahmoud

As Person 4 in the team, I:

- Developed the Explicit & Collaborations analysis page (Q4 and Q5).
- Created DAX measures for average streams, matched-stream averages, popularity gaps, explicit share and featured share.
- Built and configured the Artist Details drill-through dashboard using the shared artist dimension.
- Interpreted results and documented the findings and limitations for the team report.

The remaining dashboards, data preparation, model, template, integration and shared interactivity were completed collaboratively by the other team members. This repository presents the team project, not an individual end-to-end implementation.

## Example DAX measures

```DAX
Song Count = DISTINCTCOUNT(Fact_Tracks[track_id])

Avg Popularity = AVERAGE(Fact_Tracks[popularity])

Avg Streams = AVERAGE(Fact_Streams[streams])

Avg Streams Matched =
CALCULATE(
    [Avg Streams],
    Fact_Streams[matched] = TRUE()
)

Popularity Gap =
[Explicit Avg Popularity] - [Clean Avg Popularity]
```

The final PBIX is the authoritative source for all measure definitions.

## Limitations

- Popularity and streams describe different datasets and collection periods; they are not directly interchangeable.
- Explicit-stream comparisons apply only to the 364 matched songs.
- Songs can appear in multiple genres, and each credited artist receives the full stream count for a collaboration. Artist totals can therefore overlap.
- The Most Streamed dataset is a selected set of successful songs, not a representative sample of every release.
- Results show associations, not causation.

## How to explore the project

Browse the dashboard screenshots above. To explore the interactive report, obtain the team-approved final PBIX file, open it in Power BI Desktop and use the report's navigation and slicers. Right-click an artist and select **Drill through → Artist details**. The Hits page includes buttons to toggle its duration-analysis chart.

## Acknowledgements

A collaborative academic project completed by a five-member team. Data credits belong to the original dataset providers; Spotify branding and cover artwork belong to their respective rights holders. This is an independent educational analysis, not an official Spotify product.
