# EDA Review - December 10, 2026

## Meeting Objectives

Compare developmental trajectories and interrelationships of cortical surface metrics, assess whether LGI provides information about cognition and psychopathology over and above brain volume, and establish priorities for the next stage of longitudinal analyses.

# Links

- [Presentation Report](https://zsheff1.github.io/extra_long_reports/20261210/presentation.html)
- [Archive Report](https://zsheff1.github.io/extra_long_reports/20261210/archive.html)
- [Release](https://github.com/zsheff1/extra_long_analysis/releases/tag/eda-2026-12-10)
- [Completed Milestone](https://github.com/zsheff1/extra_long_analysis/milestone/4)
- [Upcoming Milestone](https://github.com/zsheff1/extra_long_analysis/milestone/6)

## Agenda

### 1. Developmental Trajectories of Surface Metrics

Extend last week's age x sex analysis of global LGI to surface area, cortical thickness, and volume using sex-specific GAMM age trajectories with participant-level random intercepts.

- Surface area: gradual decline with age, with higher surface area in males.
- LGI: nonlinear decline with age, with higher LGI in males and differing trajectory shapes by sex.
- Cortical thickness: pronounced nonlinear decline through adolescence, with largely overlapping male and female trajectories.
- Volume: early increase followed by a gradual decline, with higher volume in males.

**Discussion**

- How do the developmental trajectories of LGI compare with those of the other surface metrics?
- To what extent might age- and sex-related differences in LGI reflect differences in surface area or volume?
- Do the apparent sex-specific trajectories warrant formal age x sex model comparisons for the other metrics, as previously conducted for LGI?

### 2. Relationships Between Surface Metrics

Review the new pairwise association matrix. Each relationship was estimated using an LME after residualizing both measures for nonlinear age and sex and z-standardizing the residuals.

| Surface metrics | $\beta$ | $p_{\mathrm{FDR}}$ |
|---|---:|---:|
| Area – LGI | 0.709 | < 0.001 |
| Area – Thickness | -0.002 | 0.939 |
| Area – Volume | 0.914 | < 0.001 |
| LGI – Thickness | -0.214 | < 0.001 |
| LGI – Volume | 0.221 | < 0.001 |
| Thickness – Volume | 0.178 | < 0.001 |

**Discussion**

- LGI is more strongly associated with surface area than with volume and is negatively associated with cortical thickness.
- What does this suggest about what LGI indexes, and should surface area be considered alongside volume in subsequent analyses?
- Reconcile the LGI–volume coefficient in the pairwise matrix with the previously reported global LGI–brain parenchymal volume model ($\beta = 0.490$), including the definition of volume and the direction of regression. These coefficients are standardized LME slopes, not necessarily symmetric Pearson correlations.

### 3. LGI, Brain Volume, and Cognition

Revisit the central question from the November 12 meeting: does LGI relate to cognitive performance independently of brain volume?

**Volume-regressed analyses**

- Accuracy: positive associations with LGI persist for overall cognition, executive functioning, memory, complex cognition, and discounting, although most effect sizes are attenuated. Social cognition is no longer significant.
- Speed: negative associations with executive and memory speed remain significant after FDR correction; the previously significant positive speed associations do not.
- Compare overall accuracy ($\beta = 0.237$ before volume adjustment versus $\beta = 0.125$ afterward) as an illustration of attenuation rather than elimination of the LGI association.
- Interpret discounting results cautiously given the small sample.

**Joint LGI and volume models**

Compare additive models (`cnb ~ lgi + volume`) and interaction models (`cnb ~ lgi * volume`) in the full sample.

- Accuracy: LGI and volume are independently positively associated with overall, executive, memory, and complex cognition accuracy. Volume is also positively associated with social cognition accuracy.
- Speed: LGI is negatively associated with executive and memory speed, while volume is positively associated with speed across all domains except discounting.
- No LGI x volume interaction survives FDR correction for either accuracy or speed.
- Review predicted cognitive performance across levels of LGI and volume from the additive models.

**Discussion**

- Do the convergent volume-regressed and joint-model results support an incremental contribution of LGI to cognition?
- How should the opposing associations of LGI and volume with executive and memory speed be interpreted alongside their positive associations with accuracy? Is a speed–accuracy tradeoff worth investigating?
- Does the full-sample analysis address the question previously posed using the extreme-tertile groups, or is a separate formal analysis of that subsample still warranted?

### 4. LGI, Volume, and Psychosis

Review the additional volume-adjusted regional analyses and the developmental trajectories of psychosis factor scores.

- Regional factor-score models (`psychosis ~ lgi + volume`): volume is significantly associated with negative psychosis symptoms in 10 of 68 regions, predominantly negatively. No regional LGI associations or positive psychosis associations survive FDR correction.
- Lobular models: neither LGI nor volume is significantly associated with positive or negative psychosis factor scores.
- TD versus PS: after mutually adjusting regional LGI and volume, no regional LGI group differences survive FDR correction, while six regions show lower volume in PS. Confirm the labeling in the report, whose narrative currently attributes the six significant differences to LGI.
- Within the PS group, fitted positive psychosis factor-score trajectories decline with age, while negative psychosis factor-score trajectories increase, in both sexes. Discuss the apparent sex differences and whether these patterns reflect within-participant change.

### 5. Next Steps and Research Direction

- Determine whether the next set of models should incorporate surface area and cortical thickness alongside LGI and volume, accounting for their interrelationships.
- Establish the preferred covariate adjustment strategy, including the role of eTIV, SES, trauma, race, and age-at-baseline, and whether to move toward single-stage covariate-adjusted mixed-effects models.
- Examine whether the developmental trajectory of LGI persists after accounting for volume and surface area.
- Follow up on the volume-independent cognitive associations, particularly the differing patterns for accuracy and speed.
- Distinguish within-participant developmental change from between-participant age effects in the imaging and clinical trajectories.
- Identify the most compelling findings for a future manuscript or SOBP submission.
