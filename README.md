# Disclosure in Real-World Differential Privacy Deployments: Dataset and Registry Entries

This is the dataset behind my paper, *Disclosure in Real-World Differential Privacy Deployments: A Checked Dataset and Comparison with the Public Registry*. I wrote it as a graduate student at Northeastern University, for the course CY7790: Special Topics in Security and Privacy.

Many organizations say they protect people's data with differential privacy (DP), but they don't always explain how. In this project, I checked how much 78 real DP deployments actually share about themselves, using the three tiers of the public [DP Deployments Registry](https://registry.opendp.org/deployments-registry/).

## Where to start

- **Want to see the data?** Open [`data/deployments.csv`](data/deployments.csv). GitHub shows it as a table, with one deployment per row.
- **Not sure what a column means?** Open [`data/column-guide.md`](data/column-guide.md).
- **Interested in the registry?** Open [`registry-entries.md`](registry-entries.md) to see my draft entries.

## What's in here

| File | What it is |
|---|---|
| [`data/deployments.csv`](data/deployments.csv) | **The main dataset:** 78 DP deployments, one per row |
| [`data/dp-deployments-dataset.xlsx`](data/dp-deployments-dataset.xlsx) | The same dataset as an Excel file (download it to open). It also has a summary, the column guide, my sources, 10 government agencies where I couldn't find a public DP deployment, and the registry entries I checked but left out, with my reasons |
| [`data/column-guide.md`](data/column-guide.md) | What each column means |
| [`registry-entries.md`](registry-entries.md) | **My draft entries for 15 deployments** that aren't in the registry yet but already share enough for Tier 2 or Tier 3 |

## The dataset in a nutshell

- **78 deployments:** 49 from tech companies, 20 from government agencies and 9 from non-profits.
- **One rule I followed the whole way:** I only recorded a value if the organization says it in its own documents. If a number only showed up somewhere else, I put it in the Notes column and said where it came from.
- **Tiers:** 38 deployments reach Tier 3, 7 reach Tier 2 and 33 stay at Tier 1. To reach Tier 2, an organization has to share four details: the privacy parameters, the privacy unit, the type of DP and the deployment model. To reach Tier 3, it also has to explain exactly what is protected, how the privacy loss adds up, how DP was built, and why it chose its settings.
- **The registry:** 38 of my deployments are in the registry or its test version, and 40 are not. 15 of those 40 already share enough to be added at Tier 2 or Tier 3.
- **Gaps:** for every deployment, the Gaps column says what important information is still missing.
- **Sources:** every row has its own Source and Link, so you can check it yourself.

The Appendix of my paper explains every step I took to build the dataset.

## About the draft registry entries

Each entry in `registry-entries.md` follows the sections of the registry's form and lists its sources. Some fields aren't in my dataset, like intended use and region, so I marked them as still to be filled.

These are my own drafts. I haven't sent them to the registry yet, so the registry's editors haven't checked them.
