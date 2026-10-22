# Links

[Presentation Report](https://zsheff1.github.io/extra_long_reports/20261022/presentation.html)<br/>
[Scratch Report](https://zsheff1.github.io/extra_long_reports/20261022/scratch.html)<br/>
[Release](https://github.com/zsheff1/extra_long_analysis/releases/tag/eda-2026-10-22)<br/>
[Milestone](https://github.com/zsheff1/extra_long_analysis/milestone/1)

# Questions

  - In a clean subsample, what is the relationship between Global LGI and Cognition?
  - How does Global LGI differ across binary clinical categories (binned GOASSESS)?
  - What is the relationship between Global LGI and Clinical Factor Scores?
  - What is the regional aspect of the LGI - Psychosis Relationship?

# Findings

## Global LGI - Cognition

In the Clean Subsample, LGI is significantly negatively associated with Executive Efficiency, even when controlling for eTIV.

## Global LGI - Binary Clinical

Participants with anxiety disorders, behavioral disorders, eating disorders, mood disorders, and psychotic disorders all had significantly lower global LGI than participants without such disorders. Significantly lower global LGI was also observed in three of the seven individual psychotic symptoms: delusions, hallucinations, and tactile hallucinations. Auditory hallucinations (voices), autidory hallucinations (other), olfactory hallucinations, and visual hallucinations did not exhibit significant differences.

## Global LGI - Clinical Factor Score

General psychopathology, depression, psychosis positive, and psychosis negative all showed a significant negative correlation with Global LGI. No such relationship was observed for ADHD or mania.

## Regional LGI - Psychosis

LGI is lower in those with psychosis, relative to controls, in almost all regions, even after correcting for multiple comparisons (62 of 68 regions).

Many regions have regional LGI significantly associated with psychosis positive and psychosis negative factors. Some regions for psychosis negative even survive controlling for global lgi. No results survive multiple comparisons correction. It may be helpful to use the literature to determine a priori regions and reduce multiple comparisons.

# Action Items

  - [ ] Try relating Factor Scores to age<br/>
    - [ ] Add age to model if Factor Scores aren't already age regressed.
  - [ ] Soften language when describing findings, e.g., "Impact of..." to "Association Between..."
  - [ ] Change Report Correlation to Report T Test in GOA Results
  - [ ] If printing a table, make it a kable
  - [ ] Follow up interesting results with sex differences of that effect
  - [ ] When making the clean subsample, pick eTIV thresholds within sex to have the median 25 males and females
  - [ ] Look at CNB Results in the whole sample
  - [ ] Visualize CNB Results
  - [ ] LGI PSY TD Control for Mean False
  - [ ] For regional analysis<br/>
    - [ ] Do lobes and average bilaterally
    - [ ] Do factor analyses to make new ROIs<br/>
      - [ ] You will need to combine bilaterally
      - [ ] Visualize the factor loading using ggseg
