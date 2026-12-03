# EDA Review - December 3, 2026

## Meeting Objectives

Review the transition from the cross-sectional GO1 sample to the longitudinal ExtraLong sample, assess the robustness of previously observed findings, discuss developmental trajectories of LGI, and establish priorities for subsequent analyses.

# Links

- [Presentation Report](https://zsheff1.github.io/extra_long_reports/20261203/presentation.html)
- [Scratch Report](https://zsheff1.github.io/extra_long_reports/20261203/scratch.html)
- [Release](https://github.com/zsheff1/extra_long_analysis/releases/tag/eda-2026-12-03)
- [Completed Milestone](https://github.com/zsheff1/extra_long_analysis/milestone/4)
- [Upcoming Milestone](https://github.com/zsheff1/extra_long_analysis/milestone/5)

## Agenda

### 1. Longitudinal Sample and Statistical Framework

- Updated ExtraLong imaging sample: 1,725 participants and 3,364 imaging sessions.
- Distribution of longitudinal timepoints and demographic characteristics.
- Transition from correlations, linear regression, and ANOVA to mixed-effects models with participant-level random intercepts.
- Discuss transitioning from two-stage residualization to single-stage covariate-adjusted models.
- Distinguish between within-participant developmental change and between-participant age effects, including the incorporation of age-at-baseline.

### 2. Reassessment of Previous Findings

Review how findings from the cross-sectional analyses change when incorporating longitudinal data and accounting for repeated measurements.

- Global and regional associations between LGI and brain parenchymal volume.
- Regional and lobular associations between LGI and psychosis factor scores.
- Attenuation of regional LGI differences between PS and TD.
- Global LGI associations with psychopathology and cognitive performance.
- Updated effect sizes, confidence intervals, and multiple-comparison correction.

### 3. Race-Stratified Sensitivity Analyses

- Conduct disorder and oppositional defiant disorder associations with global LGI.
- Neither association remains statistically significant when examined separately within White and Black subsamples.
- Discuss attenuation of effect sizes versus reduced statistical power.
- Review demographic differences between LGI-volume tertile groups, particularly with respect to race, SES, trauma exposure, and diagnosis.
- Determine how these variables should be incorporated into subsequent analyses.

### 4. Developmental Trajectories of Global LGI

Review GAMM-based model selection, distinguishing linear and nonlinear main effects from linear and nonlinear interactions.

**Main effects**

- Age: nonlinear decline in global LGI.
- Diagnosis: lower global LGI in the PSY group relative to TD before accounting for age.
- Sex: lower global LGI in females.
- SES: positive linear association with global LGI.
- Trauma: negative linear association with global LGI.

**Two-way interactions**

| Interaction | Selected model |
|---|---|
| Age x Diagnosis | Additive |
| Age x SES | Additive |
| Age x Sex | Nonlinear interaction |
| Age x Trauma | Additive |
| SES x Sex | Additive |
| SES x Trauma | Additive |
| Sex x Trauma | Additive |

**Discussion**

- Diagnostic group differences are no longer statistically significant after accounting for age.
- There is insufficient evidence of diagnosis-specific developmental trajectories.
- The nonlinear age x sex interaction is supported by model comparison.
- The previously observed cross-sectional age x trauma interaction is not supported after accounting for nonlinear age effects.
- Should the next stage incorporate age, sex, SES, trauma, diagnosis, and volume into a unified model?

### 5. LGI Beyond Brain Volume

Revisit the central scientific question from the previous meeting: does LGI provide information over and above brain volume?

- Joint modeling of regional LGI and volume as predictors of psychopathology.
- Modeling LGI as a dependent variable while accounting for diagnosis, age, sex, regional volume, and eTIV.
- Volume-adjusted associations between global LGI and cognitive accuracy and speed.
- Formal LGI x volume interaction models in the extreme-tertile sample.
- Relationship between LGI, surface area, and eTIV.
- Developmental trajectories of LGI after accounting for volume.

### 6. Next Steps and Research Direction

- Finalize the longitudinal statistical framework.
- Determine the appropriate covariate adjustment strategy.
- Examine longitudinal trajectories of psychosis factor scores.
- Prioritize analyses addressing the incremental contribution of LGI beyond volume.
- Identify the most compelling findings for a future manuscript or SOBP submission.
