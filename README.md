# Crowdfunding: what predicts Kickstarter success

An early (2021) analysis of 150,011 Kickstarter campaigns that asks which campaign features predict reaching the funding goal: launch month and weekday, campaign length, and the tone of the project blurb.

**Working title:** *Emotional Crowdfunding Blurbs Lead to Success (of the campaign, at least)*, Dr Preet Deep Singh, September 2021.

**Early finding.** Campaigns launched in March, launched on a Sunday, and written with positive words were the most likely to be funded.

This repository is the 2021 starting point. The crowdfunding work was later rebuilt into separate papers on pitch language, campaign length and platform screening (2026), which are tracked outside this repository.

## Files
| File | What it is |
|---|---|
| `20210909CrowdFunding3.Rmd` / `.pdf` | Latest draft (R Markdown source and knitted PDF) |
| `20210909CrowdFundingRestart1.Rmd` / `.pdf` | Earlier restart of the same draft |
| `apa.csl` | APA citation style used when knitting |
| `CrowdFunding.Rproj` | RStudio project file |

## Reproduce
1. Download the Kickstarter project data (the Rmd reads it from a local path; update that path first).
2. Open `CrowdFunding.Rproj` in RStudio and install `tidyverse`, `bookdown` and `ARTofR`.
3. Knit `20210909CrowdFunding3.Rmd`. It expects a `references.bib` next to it, which is not in the repository.
