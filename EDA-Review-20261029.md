# Summary

Global LGI showed positive associations with several cognitive domains, particularly motor efficiency, including after adjustment for intracranial volume. Evidence for regional LGI–psychopathology associations was limited, and age and sex adjustment substantially changed the clinical results. Next steps focus on demographic adjustment, `dxpmrv7`-based psychosis classification, and separate analysis of cognitive speed and accuracy.

# Links

- [Presentation Report](https://zsheff1.github.io/extra_long_reports/20261029/presentation.html)
- [Scratch Report](https://zsheff1.github.io/extra_long_reports/20261029/scratch.html)
- [Release](https://github.com/zsheff1/extra_long_analysis/releases/tag/eda-2026-10-29)
- [Completed Milestone](https://github.com/zsheff1/extra_long_analysis/milestone/2)
- [Upcoming Milestone](https://github.com/zsheff1/extra_long_analysis/milestone/3)

# Findings and Discussion

## 1. Revised Clean Subsample

The "Clean Subsample" was redefined to include participants meeting the following criteria:

- Passed LGI quality control.
- Reported no trauma exposure.
- Identified as White.
- Classified as Typically Developing.
- Included 25 males and 25 females selected closest to their respective sex-specific median eTIV.

The revised sample better balances sex and restricts variation in intracranial volume. However, the limited sample size and restrictive selection criteria may influence the observed relationships. Findings from this subsample should therefore be interpreted cautiously and compared with analyses using the full cohort.

## 2. Global LGI and Cognition

Associations between global LGI and CNB cognitive domains were examined.

**Without eTIV adjustment in the full sample**, higher LGI was significantly associated with:

- Overall efficiency
- Complex efficiency
- Social efficiency
- Memory efficiency
- Motor efficiency (speed)

Executive functioning was not significantly associated with LGI.

**With eTIV adjustment in the full sample**, significant positive associations remained for:

- Overall efficiency
- Complex efficiency
- Social efficiency
- Motor efficiency (speed)

The memory association did not remain significant after adjustment. Motor efficiency exhibited the strongest relationship with LGI.

**Without eTIV adjustment in the clean subsample**, higher LGI was significantly associated with:

- Motor efficiency (speed)

This finding did not survive correction for eTIV. This was not found in the previous clean subsample and the previous finding of LGI negatively associated with executive efficiency with and without eTIV adjustment were not reproduced.

**Discussion:**

The group considered whether the association between LGI and cognitive performance might be driven primarily by processing speed rather than accuracy. This is because the motor domain consistently shows the strongest association and it only has a speed aspect. Future analyses should separately examine speed and accuracy measures, with appropriate adjustment for age, sex, and brain volume.

## 3. Regional LGI and Psychosis

### 3.1.  Lobe-Level Analysis

Regional LGI measurements were aggregated at the lobe level to reduce dimensionality and improve anatomical interpretability.

**Findings:**

- Frontal lobe LGI exhibited a negative association with positive psychosis factor scores.
- No other notable lobe-level associations were identified.

**Discussion:**

Lobe-level aggregation offers a more interpretable alternative to testing numerous highly correlated individual cortical regions. However, the group emphasized the importance of accounting for age and sex, particularly because cortical gyrification and psychosis-related measures may both vary with development.

The frontal association should be reassessed after covariate adjustment before drawing conclusions about regional specificity.

### 3.2. Factor Analysis

Factor analysis was used to investigate whether regional LGI measurements could be summarized into a smaller number of meaningful dimensions.

**Findings:**

- A dominant general LGI factor was identified.
- After removing global LGI effects, eight additional regional factors were extracted.
- None of the regional LGI factors were significantly associated with psychosis factors.

**Discussion:**

The results suggest that much of the shared variance among cortical regions is captured by global LGI. Although additional regional factors can be extracted, their stability, reliability, and interpretability remain uncertain.

The group discussed the need to distinguish statistical factor extraction from evidence that those factors represent meaningful biological dimensions.

Further evaluation should include:

- Scree plots following age and sex adjustment.
- Bifactor model reliability metrics.
- Factor determinacy, with a target of $FD > 0.80$.
- Assessment of whether regional factors provide meaningful information beyond global LGI.

Regional analyses will remain exploratory unless additional evidence supports their reliability and interpretability.

### 3.3. Binary Regional Analysis

It was found that nearly all regions ($62 / 68$) has significantly lower LGI in those with psychosis relative to those without psychosis.

**Discussion:**

The current binary clinical analyses reply on GOASSESS $smry\\_psy\\_cat = 4$ vs $smry\\_psy\\_cat ≠ 4$. This is problematic because the GOASSESS only assesses positive psychosis symptoms. The team agreed that binary clinical anlyses for psychosis should instead rely on $dxpmrv7 = PS$ vs $dxpmrv7 = TD$. This distinction will improve the clinical interpretability of group comparisons and avoid conflating psychosis-spectrum classification with endorsement of individual psychosis-related symptoms. Existing LGI group comparisons should be repeated using these classifications.

## 4. Global LGI and Psychopathology

Associations between global LGI and clinical factor scores were examined before and after accounting for age and sex.

**Before age and sex adjustment**, significant negative associations were observed for:

- General psychopathology
- Depression
- Positive psychosis
- Negative psychosis

**After age and sex adjustment**, significant associations remained only for:

- General psychopathology
- ADHD

Associations with depression and psychosis factors were no longer significant.

**Discussion:**

These findings indicate that age and sex adjustment materially changes the observed relationships between global LGI and clinical symptoms.

Age was identified as a particularly important potential confounder. The team agreed that demographic adjustment should be incorporated more consistently throughout the analyses.

The GAM-based residualization approach will be used to account for nonlinear age effects and sex differences.

## 5. LGI Beyond Brain Volume

The group discussed whether cortical gyrification provides meaningful information about cognition beyond measures of brain volume.

**Discussion:**

Although several LGI–cognition associations remained significant after controlling for eTIV, the group proposed examining individuals with discordant LGI and brain volume characteristics.

One proposed strategy was to divide participants into tertiles based on LGI and brain volume, then compare cognitive performance across combinations of these categories.

Of particular interest are participants with:

- High LGI but relatively low brain volume.
- Low LGI but relatively high brain volume.

These comparisons may help clarify whether LGI captures structural characteristics associated with cognition that are not adequately represented by volumetric measures.

# Decisions

1. **Prioritize global LGI.** Global LGI will remain the primary measure of interest. Regional factor analyses will remain exploratory until their reliability and incremental value are established.

2. **Standardize age and sex adjustment.** Major analyses will incorporate age and sex correction, including nonlinear age effects using GAM-based approaches where appropriate.

3. **Revise psychosis classifications.** Diagnostic group comparisons will use DXPMR classifications, with TD and PS compared directly and OP examined separately.

4. **Separate cognitive speed and accuracy.** Future CNB analyses will examine processing speed and accuracy independently rather than relying exclusively on efficiency scores.

5. **Evaluate LGI independently of brain volume.** Additional analyses will investigate whether LGI provides information beyond eTIV and other volumetric measurements.

6. **Conduct sensitivity analyses.** Major analyses will be repeated in White-only participants to assess whether results are consistent across sample definitions.

# Action Items

- [ ] Re-run binary psychosis regional lgi comparisons using `dxpmrv7` classifications.
- [ ] Add age and sex adjustment to lobe-level LGI–psychosis analyses.
- [ ] Generate scree plots after removing age and sex effects to reassess regional factor structure.
- [ ] Calculate bifactor reliability metrics and factor determinacy, evaluating $FD > 0.80$, using `BifactorIndicesCalculator::bifactorIndices()`.
- [ ] Separate CNB measures into processing speed and accuracy and examine their relationships with LGI.
- [ ] Create LGI–volume tertile groups and compare cognitive performance across groups.
  - [ ] Show "Ruben-Style" Cognitive Profiles in LGI-volume tertile groups.
- [ ] Repeat major analyses after adjusting LGI and clinical measures for age and sex.
- [ ] Incorporate sex adjustment into CNB factor scores.
- [ ] Repeat major analyses in a $Race = White$ subsample as a sensitivity analysis.
  - [ ] Measures will need to be re-regressed. Filter first regress second.


# Topics for Next Meeting

1. **LGI and brain volume:** Does LGI explain cognitive variation beyond traditional volumetric measurements?
2. **Cognitive speed versus accuracy:** Are the observed LGI–cognition relationships primarily driven by processing speed?
3. **Demographic adjustment:** Which associations remain significant after controlling for age and sex?
4. **Sensitivity analyses:** Are findings consistent when restricting analyses to White participants?
5. **Psychosis classification:** How do results change when using `dxpmrv7` classifications?
6. **Regional factor structure:** Do the scree plots, reliability measures, and factor determinacy estimates justify continued regional LGI analyses?
