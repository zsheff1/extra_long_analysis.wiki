# Links

[Presentation Report](https://zsheff1.github.io/extra_long_reports/20261015/presentation.html)<br/>
[Scratch Report](https://zsheff1.github.io/extra_long_reports/20261015/scratch.html)<br/>
[Release](https://github.com/zsheff1/extra_long_analysis/releases/tag/eda-2026-10-15)

# Questions

  - What is the relationship between LGI and volume?
  - How does global LGI differ between people based on psychopathology?
  - What are the main effects of age, sex, SES, and trauma exposure on LGI?
  - What two-way interactions are present between age, sex, SES, and trauma when impacting LGI?

# Findings

## LGI and volume are positively correlated.
  - Globally, this relationship is moderate $r = 0.48$
  - There is large variability in the degree to which these are correlated, from very weak ($r = 0.0832$) in the right temporal pole, to very strong ($r = 0.667$) in the right rostral middle frontal area.

## Global LGI decreases as GOASSESS symptoms severity increases.
  - This is universally true at the category level.
  - This is true of most individual disorders as well. Within the psychosis domain higher levels of hallucinations (general), auditory hallucinations (voices), auditory hallucinations (other), tactile hallucinations and visual hallucinations are associated with lower LGI. Delusions and olfactory hallucinations did not exhibit statistically significant trends.
  - No disorders were associated with increased global LGI. The literature tends to report differences between patients and controls region-by-region where it is common to see higher LGI in some regions and lower LGI in other regions.

## Main Effects
  - Global LGI decreases with age. This relationship is non-linear, with gradual decline during childhood, comparatively sharp decline during adolescence, and a return to more gradual decline in early adulthood.
    - This relationship is likely to change when the ExtraLong sample becomes available as it will increase the age range substantially.
  - Global LGI is higher in those with higher SES. This relationship is linear.
  - Global LGI is higher in males than in females.
  - Global LGI is higher in those with lower trauma exposure. This relationship is non-linear, with a sharp drop off between 0 and 1 trauma exposures, and then subsequent trauma exposures lowering LGI comparatively less.

## Two-Way Interactions
  - ***Linear age and linear trauma have a statistically significant interaction.***
    - Age and trauma are positively correlated, with people accumulating more trauma exposures as they age.
    - As trauma increases, the slope relative to age decreases. People with high trauma look "older" than they really are.
    - As age increases, the impact of trauma on LGI flattens. Trauma exposure is especially detrimental to LGI in young children.
    - When modeled together, age and trauma are both linear. Maybe the non-linearity when they were modeled separately is due to these moderately correlated terms trying to explain each other?
<br/><br/>
  - SES and the spline of age have an additive effect on global LGI.
  - Sex and the spline of age have an additive effect on global LGI.
    - In the PNC cross sectional imaging sample, there is a significant difference in age between the sexes, with females being on average older than males.
  - Sex and SES have an additive effect on global LGI.
    - In the PNC cross sectional imaging sample, there is a significant difference in SES between the sexes, with males having on average higher SES than females.
  - Sex and trauma have an additive effect on global LGI.

# Action Items

  - [ ] Relationship of Brain metrics
    - [ ] Break up LGI ratio into pial surface and outer surface
      - [ ] LGI vs surface area relationship
      - [ ] LGI x eTIV x SA
    - [ ] Chart showing conceptual relationship of brain metrics to eachother
    - [ ] Look at this in relation to ANTS metrics including grey matter density
  - [ ] Clinical variables
    - [ ] Don't use ordinal GOASSESS variables, instead bin them at {0, 1, 2, 3} and {4}
    - [x] Use clinical factor scores, basically just reproduce all clinical
  - [ ] For the goassess section, change the box plots to bar plots with confidence intervals
  - [ ] Look at regional variations.
    - [ ] Concentrate on regions implicated in SCZ
    - [ ] What regions differ in LGI between SCZ and TD?
    - [ ] Do this with and without controlling for volume.
    - [ ] Do different regions show different main effects of age sex ses or trauma?
  - [ ] Relationship between measures in sick vs healthy e.g., the correlation matrix plot
    - [ ] Do it the LMER way controlling for region and with random effects for participant rather than just throwing all data into a correlation
  - [ ] Subsample analysis
    - [x] Get a really "clean" subsample of people, n ~= 50, TD, same race (probably white), average brain size, no trauma, top half SES, sex balanced
    - [ ] What does LGI do here?
    - [ ] cognition ~ lgi
    - [ ] cognition ~ lgi + volume
    - [ ] cognition ~ lgi(roi1) + lgi(roi2) + lgi(roi3) ...