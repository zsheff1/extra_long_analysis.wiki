**Attendees:** Zachary Heffernan, Kosha Ruparel, Tyler Moore

# Summary

This meeting examined LGI in relation to brain volume, psychosis, psychopathology, and cognition using brain parenchymal volume (`BrainSegVolNotVent`) in place of eTIV, with age- and sex-adjusted analyses, `dxpmrv7`-derived TD/PS comparisons, separated cognitive accuracy and speed, and LGI–volume tertile comparisons. Switching volume measures did not materially change cross-sectional results. The group agreed eTIV should be retained rather than discarded, and that the central task is now to establish whether LGI carries information *over and above* volume — to be tested by carrying volume explicitly through the regional and group analyses and by modeling LGI as a dependent variable. The developmental "main effect versus interaction" question is best addressed with the forthcoming longitudinal ExtraLong sample. The presentation also included exploratory age, sex, SES, and trauma associations, including a cross-sectional age × trauma interaction.

# Links

- [Presentation Report](https://zsheff1.github.io/extra_long_reports/20261112/presentation.html)
- [Scratch Report](https://zsheff1.github.io/extra_long_reports/20261112/scratch.html)
- [Release](https://github.com/zsheff1/extra_long_analysis/releases/tag/eda-2026-11-12)
- [Completed Milestone](https://github.com/zsheff1/extra_long_analysis/milestone/3)
- [Upcoming Milestone](https://github.com/zsheff1/extra_long_analysis/milestone/4)

# Findings and Discussion

## 1. Sample Definition and Brain Volume Measure

The GO1 imaging sample includes 1,587 participants. The clean subsample consists of 50 White, trauma-unexposed, typically developing participants (25 male, 25 female), selected as the 25 eligible individuals of each sex with `BrainSegVolNotVent` closest to the sex-specific median of the full sample. Imaging analyses presented use FreeSurfer's `BrainSegVolNotVent` (brain parenchymal volume) instead of eTIV. The global LGI–volume correlation used 1,536 complete observations (reported $df = 1534$), fewer than the full imaging cohort.

**Findings:**

- After age and sex adjustment, global LGI is positively correlated with brain parenchymal volume ($r \approx 0.48$).
- Regional LGI–volume correlations are significant in 66 of 68 regions (bilateral temporal poles excepted), ranging from $r = 0.088$ in the right frontal pole (weakest positive) to $r = 0.567$ in the left rostral anterior cingulate (strongest).
- The meeting discussion indicated that changing the volume measure and adding age adjustment did not meaningfully alter the cross-sectional LGI–volume relationship. The presented report shows the parenchymal-volume results, but no side-by-side eTIV comparison.

**Discussion:**

The rationale for the switch: eTIV reflects fixed intracranial capacity and would neither capture psychosis-related neurodegeneration with age nor vary across longitudinal time points (FreeSurfer's longitudinal stream fixes eTIV to the common subject template while allowing parenchymal volume to change), making brain parenchymal volume better suited to the developmental question.

We will **retain eTIV** regardless, since it is the established head-size adjustment in the literature and reviewers will ask why ventricles were excluded. A possible interpretation of the LGI–volume relationship: because the skull constrains total size, increasing volume may be accommodated through increased gyrification. The group accepted this as a reasonable interpretation whose strength varies by region.

## 2. Regional LGI, Psychosis, and Factor Structure

**Findings:**

- After age and sex adjustment, no individual regional LGI measures and no lobe-level measures were significantly associated with positive or negative psychosis factor scores.
- The eight specific regional factor **scores** had insufficient factor determinacy for downstream use (FD = 0.579–0.764, all below the selected threshold of 0.80), whereas the general factor had high determinacy (FD = 0.995). The exploratory bifactor model was fitted to the original regional LGI measures after a scree plot of global-LGI-residualized regions informed the eight-factor specification.
- Using `dxpmrv7`-derived TD versus PS groups with age/sex adjustment, the PS group showed significantly lower LGI in 52 of 68 regions after FDR correction (Cohen's $d$ among significant regions approximately 0.14–0.28). These models control for age and sex but **not** volume.

**Discussion:**

It was noted that both the volume effects and the LGI effects are modest, and that with an LGI–volume correlation of ~0.48, some—but not all—of the LGI signal is likely attributable to volume. This motivated requests to carry volume explicitly through the regional analyses: running LGI and volume together in a single model, displaying their effects as parallel brain plots, providing a supporting table with covariates, and color-coding the LGI–volume scatter by diagnosis/psychopathology to test the intuition that controls cluster in the high-volume/high-LGI corner.

The broader conceptual question of what LGI indexes over and above volume and surface area was raised. Volume reflects thickness and surface area (which evolve differently genetically), whereas LGI is more related to folding/sulcal depth; this remains poorly characterized in the literature, and we may need to consult a radiologist. A related tension was discussed: if folding is largely determined around birth, it is unclear why LGI changes over development and whether observed change is driven by its correlation with volume.

## 3. Global LGI and Psychopathology

**Findings:**

- After residualizing LGI and clinical factor scores for nonlinear age and sex, only general psychopathology ($r = -0.067$, $pFDR = 0.02641$) and ADHD ($r = -0.090$, $pFDR = 0.00260$) were significant; in both, higher LGI is associated with lower symptom burden. Depression, mania, positive psychosis, and negative psychosis were not significant.
- Among binary GOASSESS categories, behavior disorders were the only category significantly associated with lower global LGI ($d = 0.208$, $pFDR = 0.00036$). At the individual-disorder level, conduct disorder and oppositional defiant disorder remained significant after age/sex adjustment.

**Discussion:**

It was discussed whether the conduct/ODD findings may partly reflect a race effect, since race is not currently controlled. A race-stratified sensitivity analysis (White-only and Black-only) is the appropriate way to probe this.

## 4. Global LGI and Cognitive Accuracy Versus Speed

**Findings:**

- **Full sample — accuracy:** After age and sex adjustment, higher global LGI was positively associated with accuracy in all five domains.
- **Full sample — speed:** Associations were negative for executive and memory speed and positive for complex cognition speed; others were not significant.
- **Clean subsample (n = 50) — accuracy:** No significant associations remained after FDR correction.
- **Clean subsample — speed:** Significant negative associations appeared for overall, executive, memory, and motor speed, but not complex or social speed.

The speed/accuracy split—and the difference between full-sample and clean-subsample results—means that the LGI–cognition relationship should not be summarized simply as an efficiency effect.

**Discussion:**

The agreed next step is to repeat these analyses pulling volume out of both LGI and the cognitive scores, to test whether LGI relates to cognition beyond volume.

## 5. Cognitive Profiles of LGI–Volume Tertile Groups

After residualizing LGI and brain parenchymal volume for age and sex, participants were classified into tertiles on each measure, focusing on four extreme combinations: low LGI/low volume, high LGI/low volume, low LGI/high volume, and high LGI/high volume.

**Findings:**

- **Accuracy:** The low-volume/low-LGI group consistently showed the worst accuracy profile. Differences between the low-volume/low-LGI and low-volume/high-LGI groups were **not** significant, and differences between the two high-volume groups were also not significant. Holding volume constant and changing only LGI did not significantly change the cognitive profile; groups differed primarily when volume differed.
- **Speed:** The picture was much messier and effects weaker. Overall group differences were significant for overall, executive, complex, and social speed, but not memory or motor. No within-volume, between-LGI pairwise contrast was significant in the reported Tukey comparisons.

**Discussion:**

The overlapping tertile-profile plots are hard to interpret visually and pressed for a **formal model on this reduced (extreme-tertile) sample** — LGI and volume (plus an age spline) entered together with their interaction — so the result can be stated cleanly: a main effect of LGI would mean folding matters after accounting for volume; a main effect of volume would mean size matters with LGI in the model; a significant interaction would require a different interpretive approach. The reduced sample is biased toward extremes but argued it should still reveal whether there is a real effect.

## 6. Analytic Strategy: Cross-Sectional Versus Longitudinal

**Discussion:**

The central scientific question is whether the brain differs from the start (a main effect) or whether psychopathology alters the brain over time (an interaction). Longitudinal data can definitively distinguish these, though the group-by-time interaction has historically been difficult to recover (e.g., in the longitudinal DTI work). The clinical (psychosis factor score) trajectories themselves are less certain than the imaging data.

To examine diagnostic trajectories, we will fit GAM models with an age spline allowed to differ by diagnosis (separate PS/TD curves) and/or interacting with clinical factor scores. We will include age-at-baseline in the model as a covariate alongside age-at-scan, to account for potential differences in participants recruited at different ages.

# Decisions

1. **Keep both volume measures.** `BrainSegVolNotVent` will be the primary parenchymal measure, but eTIV will be retained for head-size adjustment and to satisfy literature/reviewer expectations.

2. **Carry volume explicitly through regional and group analyses.** Regional psychosis and TD/PS analyses will be rerun accounting for volume. For clinical-outcome models, LGI and volume can be entered together as predictors, allowing parallel brain plots of their adjusted coefficients and a supporting covariate table. This is distinct from the separate LGI-as-outcome analysis below.

3. **Model LGI as a dependent variable.** For the group comparison, explicitly include diagnosis/group as a predictor in a model of LGI with an age spline, sex, head size/eTIV, and regional volume. This will test whether group differences persist over and above volume—directly addressing the recurring "why LGI over volume?" question. Related joint-predictor models will be used for clinical and cognitive outcomes.

4. **Run formal cognition models on the extreme-tertile sample.** Rather than relying on the visually overlapping profile plots, fit cognitive accuracy and speed outcomes as functions of LGI, volume, and LGI × volume (with appropriate age/sex adjustment). Interpret effects cautiously because the sample was selected based on extreme predictor values. This interaction is distinct from a longitudinal diagnosis × age interaction.

5. **No Winsorization; normalize via z-scored residuals.** Winsorization is unnecessary (and unhelpful for the clinical scores). LGI and volume will be z-scored, computed as residuals first and z-transformed second.

6. **Move toward the longitudinal Extra-Long sample.** Analyses will transition from the GO1 cross-section to the longitudinal sample, incorporating diagnosis-by-age GAM interactions and age-at-baseline as a covariate.

7. **Conduct race-stratified sensitivity analyses.** Psychopathology findings (especially conduct/ODD) will be repeated in White-only and Black-only subsamples.

# Action Items

- [ ] Re-make the LGI–volume correlation scatter plot with points color-coded by diagnosis/psychopathology.
- [ ] Re-run the binary regional psychosis analysis including volume in the model; produce two parallel brain plots (LGI effect and volume effect) from a single joint model, with a supporting covariate table.
- [ ] Model LGI as the dependent variable, explicitly including diagnosis/group with an age spline, sex, eTIV, and regional volume, to test whether group effects persist over and above volume.
- [ ] Repeat the cognition analyses pulling volume out of both LGI and the CNB scores; consider a heat map of all relationships after residualizing volume (and sex/age) from everything.
- [ ] Fit formal cognition-outcome models with LGI, volume, and LGI × volume (with age/sex adjustment) on the extreme-tertile sample; assess the implications of selection on extreme predictor values.
- [ ] Z-score LGI and volume, computing residuals first and z-transforming second (no Winsorization).
- [ ] Correlate $LGI \sim \frac{SA}{eTIV}$.
- [ ] Re-make the LGI-over-lifespan trajectory plot controlling for volume and sex; add the analogous surface-area trajectory.
- [ ] Fit GAM models with an age spline allowed to differ by diagnosis (separate PS/TD curves) and/or interacting with clinical factor scores, including age-at-baseline as a covariate.
    - [ ] `lgi ~ s(age, by = dx)`
    - [ ] `lgi ~ s(age, by = clinical_factor) + clinical_factor`
- [ ] Repeat psychopathology analyses (esp. conduct disorder and ODD) separately in White-only and Black-only subsamples.
- [ ] Finish processing the final Extra-Long participants and update the dataset to the full longitudinal sample.
- [ ] Look at longitudinal trajectory of psychosis factor scores in the PS group. Do symptoms worsen over time?
- [ ] Produce demos table for tertile groups, including dx.

# Topics for Next Meeting

1. **LGI beyond volume:** Results of the volume-controlled models — regional psychosis, LGI-as-dependent-variable, and cognition — and whether LGI carries information over and above volume.
2. **Extreme-tertile model:** Does the formal LGI × volume model show a main effect of LGI, a main effect of volume, or an interaction?
3. **Longitudinal sample:** First look at the full Extra-Long longitudinal LGI data and the diagnosis-by-age GAM models.
4. **Surface area and folding:** What do the surface-area/eTIV and trajectory analyses suggest about what LGI indexes?
5. **Race sensitivity:** Do the conduct/ODD and other psychopathology findings hold within White-only and Black-only subsamples?
6. **Toward a finding:** Is there a concrete, exciting result worth writing up for a future SOBP submission?
