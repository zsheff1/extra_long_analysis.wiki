# Summary

This presentation revisits the relationship of local gyrification index (LGI) to brain volume, psychosis, psychopathology, and cognition following the October 29 review. The analysis now uses brain parenchymal volume (`BrainSegVolNotVent`) rather than eTIV; incorporates age- and sex-adjusted regional analyses and DXPMR-derived TD/PS diagnostic comparisons; evaluates the reliability of regional LGI factors; separates cognitive accuracy from speed; and compares cognitive performance in discordant LGI–volume tertile groups. The main questions for discussion concern whether additional preprocessing (normalization/winsorization) is warranted and which findings should be prioritized for White-only sensitivity analyses.

# Links
- [Presentation Report](https://zsheff1.github.io/extra_long_reports/20261112/presentation.html)
- [Scratch Report](https://zsheff1.github.io/extra_long_reports/20261112/scratch.html)
- [Release](https://github.com/zsheff1/extra_long_analysis/releases/tag/eda-2026-11-12)
- [Completed Milestone](https://github.com/zsheff1/extra_long_analysis/milestone/3)
- [Upcoming Milestone](https://github.com/zsheff1/extra_long_analysis/milestone/4)

# Findings to Present and Discussion Points

## 1. Sample Definition and Brain Volume Measure

The GO1 imaging sample includes **1,587 participants**, including **700 White participants** eligible for the proposed race-restricted sensitivity analysis. The clean subsample remains 50 White, trauma-unexposed, typically developing participants (25 males and 25 females), now selected using sex-specific median **brain parenchymal volume** rather than eTIV.

The imaging analyses now use FreeSurfer's `BrainSegVolNotVent` as the volume measure. This changes the scientific interpretation from estimated intracranial capacity to a measure of brain parenchymal volume. After adjustment for age and sex, global LGI is positively correlated with brain parenchymal volume. Regional LGI–volume correlations are significant in 66 of 68 regions, with the bilateral temporal poles as exceptions.

**Points for discussion:** Does `BrainSegVolNotVent` better answer the intended longitudinal/developmental question? When is adjustment for brain parenchymal volume appropriate, and when does it risk removing biologically relevant variation?

## 2. Regional LGI, Psychosis, and Factor Structure

**Continuous psychosis factor scores:** After adjusting for age and sex, neither individual regional LGI measures nor lobe-level LGI measures show significant associations with positive or negative psychosis factors. This revises the earlier exploratory lobe-level finding involving frontal LGI and positive psychosis symptoms.

**Bifactor analysis:** A general LGI factor remains prominent. Its factor determinacy is **0.995**, but the eight specific regional factors have determinacy of only **0.579–0.764**, all below the selected **0.80** threshold. The regional factor scores have therefore not been retained for downstream analyses. This provides a concrete reason to focus subsequent inference on global LGI rather than interpreting unstable regional factor scores.

**TD versus psychosis-spectrum comparison:** Using `dxpmrv7`-derived **TD versus PS** groups and age/sex-adjusted regional LGI, the PS group has significantly lower LGI in **52 of 68 regions** after FDR correction. For context, the October 29 report described significant differences in 62 of 68 regions using a different GOASSESS-based comparison without the same adjustment. **The change in the count cannot be attributed to age/sex adjustment alone**, because the clinical grouping also changed.

**Points for discussion:** How much weight should be given to broad case–control differences in the absence of significant continuous psychosis-factor associations? Should regional modeling be deprioritized unless a clearer a priori anatomical hypothesis emerges?

## 3. Global LGI and Psychopathology

After residualizing global LGI and clinical factor scores for nonlinear age and sex effects, the only significant FDR-adjusted correlations are with **general psychopathology** (`r = -0.067`, `pFDR = 0.02641`) and **ADHD** (`r = -0.090`, `pFDR = 0.00260`). These effects are statistically significant but small. Depression, mania, positive psychosis, and negative psychosis factor scores are not significant.

For binary GOASSESS categories, **behavior disorders** are the only category significantly associated with lower global LGI after FDR correction (`d = 0.208`, `pFDR = 0.00036`). Among individual disorders, **conduct disorder** and **oppositional defiant disorder** remain significant. Anxiety, eating, mood, and positive-psychosis-symptom categories do not survive FDR correction.

**Point for discussion:** Are these adjusted findings consistent enough to prioritize for replication and sensitivity analyses, despite their modest effect sizes?

## 4. Global LGI and Cognitive Accuracy Versus Speed

Separating CNB measures into accuracy and speed reveals a more nuanced pattern than the earlier analysis of efficiency scores:

- **Full sample — accuracy:** Higher global LGI is positively associated with accuracy in **all five available domains** (overall, executive, memory, complex, and social cognition), after FDR correction.
- **Full sample — speed:** Associations are **positive for complex cognition** and **negative for executive functioning and memory**, after FDR correction. Overall, social, and motor speed are not significant.
- **Clean subsample (n = 50) — accuracy:** No domain survives FDR correction.
- **Clean subsample — speed:** Significant **negative** associations are found for overall, executive, memory, and motor speed. Interpretation warrants caution given the sample size and restrictive selection criteria.

These results suggest that the original LGI–cognition relationship should not be summarized simply as a general association with *processing speed*: accuracy shows broad positive associations, while speed associations vary by domain and sample.

**Methodological point to verify:** In the current report's CNB analysis code, LGI is residualized for `s(age) + sex`, while CNB accuracy/speed scores are residualized for `sex` alone. Confirm whether CNB scores were already age-normalized upstream and whether this is the intended covariate strategy.

## 5. Cognitive Profiles of LGI–Volume Tertile Groups

After residualizing global LGI and brain parenchymal volume for age and sex, participants are classified into tertiles on each measure. The cognitive analysis focuses on four extreme combinations: low LGI/low volume (`g1v1`), high LGI/low volume (`g3v1`), low LGI/high volume (`g1v3`), and high LGI/high volume (`g3v3`).

- **Accuracy** differs across these groups in **all five cognitive domains** after FDR correction (largest omnibus effect for complex cognition, `η² = 0.138`; overall cognition, `η² = 0.118`).
- **Speed** differs across groups for **overall, executive, complex, and social cognition**, but not memory or motor speed.
- The discordant **low-LGI/high-volume versus high-LGI/low-volume** contrast is particularly informative. For **complex cognitive accuracy**, the low-LGI/high-volume group scores higher (`g1v3 – g3v1 = 0.387`, Tukey-adjusted `p = 0.00162`); for **executive speed scores**, the difference is also positive (`0.353`, Tukey-adjusted `p = 0.02793`).

**Points for discussion:** Do the discordant groups provide evidence that LGI and brain volume carry distinguishable cognitive information? Should a continuous joint model be used alongside these exploratory tertile comparisons to avoid information loss from discretization? These group comparisons are observational and do not establish which structural measure causes the differences.

# Questions for the Group

## 1. Normalization, Winsorization, and Order of Operations

**Current practice:** Age and sex effects are removed from key measures using regression/GAM residuals. Should additional transformations be introduced before association testing?

- Do we mean standardizing to z-scores, distributional normalization (e.g., rank-based inverse-normal transformation), or both? Which measures actually require this?
- Should extreme observations be winsorized at all, and if so, using what prespecified rule?
- What should the order be among winsorization, possible distributional transformation, age/sex residualization, and final standardization? For example, winsorizing before fitting age/sex models would affect the leverage of extreme observations, while standardizing the final residuals primarily changes the reported scale.
- Would robust methods or a sensitivity analysis be preferable to altering all observations by default?

## 2. White-Only Sensitivity Analysis: Which Results?

The October 29 meeting proposed repeating major analyses among White participants; the November 12 report identifies **700 White participants**, but does not yet present the corresponding restricted-sample findings. Which analyses should be prioritized?

**Suggested priority for discussion (not yet agreed):**

1. **Global LGI and cognition:** the primary full-sample associations with accuracy and speed.
2. **Global LGI and psychopathology:** general psychopathology and ADHD factor correlations, plus the binary behavior-disorder findings.
3. **TD versus PS regional LGI differences:** the broad 52/68-region case–control pattern, with the smaller PS sample in the White-only subset taken into account.
4. **LGI–volume discordance and cognition:** the four-group comparisons, if the restricted sample supports adequate group sizes.

Compare **effect sizes, directions, confidence intervals, and sample sizes**, not merely whether p-values remain below a significance threshold. The more exploratory regional factor work may be a lower priority because its specific factors did not meet the determinacy criterion.

# Decisions

# Action Items

- [ ] Repeat the selected primary results in White participants and compare estimates with the full sample.

# Topics for Next Meeting
