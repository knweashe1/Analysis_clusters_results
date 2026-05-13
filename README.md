# Spark arXiv Clusters topic Results

This repo contains the final CSV KMeans clustering results from my Big Data Analysis of CS Research Trends Using Apache Spark project.

The actual arXiv dataset is not included in this repo because it is large. It can be found here:

https://www.kaggle.com/datasets/Cornell-University/arxiv/versions/279?resource=download

## Results File

```text
results/arxiv_topic_results.csv
```

## CSV Format

Each row shows one top term from one topic cluster for one specific year.

| Field | Description |
|---|---|
| rank | The order of the term inside that topic. Rank 1 means it is the most important term for that topic. |
| term | The word or phrase that helps describe what the topic is about. |
| topic | The cluster/topic number created by the model. Terms with the same topic number and year belong to the same topic group. |
| weight | The importance score of the term in that topic. A higher weight means the term is more strongly connected to that topic. |
| year | The year of the arXiv papers used for that topic result. |

## Notes

Different years have different numbers of clusters/topics based on the number of papers available for that year.
This CSV is the final processed output only. It is meant to make the topic results easy to review without including the full dataset or intermediate processing files.
