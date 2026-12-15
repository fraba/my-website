---
id: youtube-api
title: "Real-time violence monitoring with YouTube data"
permalink: /projects/youtube-api/
status: ongoing
start-date: "2023-10-01"
excerpt: "Measuring perceptions of violence from geolocated YouTube comments — the Violence Perception Index — to monitor violence where news-based data fall short."
---

## About this project

This project asks whether what people say on YouTube can be used to monitor
violence where conventional sources fall short. Conflict event datasets, built
from news reports, and official crime statistics record documented violence,
but they miss the fear, rumours and uncertainty that shape how communities
behave. They are also geographically uneven: violence in cities is widely
reported, while remote and marginalised areas go under-reported.

The project's first study built the **Violence Perception Index (VPI)** for
Mexico, 2020–2024 ([*EPJ Data Science*, 2026](/YNWTX3UA/)). Using the YouTube
API, made available through the YouTube Researcher Program, we collected 14.8
million comments from more than 500,000 geolocated videos, out of 1.2 million
videos located in Mexico. We scored the comments with a weighted
Spanish-language violence dictionary, built by expanding a set of seed terms
through a semantic network, and aggregated the scores into monthly measures on
a 50 km grid. On a stratified sample of 700 comments, the dictionary agreed
with large language model classifications in 75–81% of cases.

The VPI measures violence-related discourse, which we treat as a proxy for
perceptions of violence: it picks up direct experience, perceived threats, news
circulation and rumour alike. We benchmarked it against ACLED and UCDP
fatalities and official municipal homicide statistics, using panel regressions
with spatial and temporal fixed effects. The VPI tracks ACLED in densely
populated areas, but in sparsely populated ones it tracks official homicide
records, where ACLED shows no relationship. The index is therefore most
informative in the remote and marginalised places where news-based monitoring
has blind spots.

The method is designed to travel across languages and countries, as a
complement to existing conflict data for early warning and policy. The article
points to next steps: combining platforms, covering local languages, and using
language models to separate eyewitness accounts of local violence from
discussion of distant events, rumour, or coordinated campaigns.

The VPI dataset is available on [OSF](https://doi.org/10.17605/OSF.IO/FA493),
and the replication package, including the data-collection code, on
[Harvard Dataverse](https://doi.org/10.7910/DVN/C6TJ9K).
