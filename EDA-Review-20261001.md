# Links

[Release](https://github.com/zsheff1/extra_long_analysis/releases/tag/eda-2026-10-01)<br/>
[Scratch Report](https://zsheff1.github.io/extra_long_reports/20261001/scratch.html)

# Question

  - What main effects contribute to Global LGI in the PNC Cross Sectional sample?
  - What is the relationship between age and sex with respect to Global LGI?

# Findings

  - There is a significant nonlinear effect of Age on Global LGI, where Global LGI declines with Age.
  - There is a significant positive correlation between Socioeconomic Status and Global LGI.
  - There is a significant nonlinear effect of Trauma Exposure on Global LGI, where those with higher Trauma Exposure have lower Global LGI.
  - There is a significant difference in Global LGI between sexes, with Males having higher Global LGI than Females.
  - There is a significant decreasing trend in Global LGI across increasing levels of GOASSESS Psychosis Scores.
<br/><br/>
  - There are no significant linear or nonlinear interactions between age and sex. The most complex model supported is `lgi ~ s(age) + sex`.

# Action Items
- [x] Add demos table
- [x] What is the relationship between LGI, volume, and wm_volume?<br/>
    - [x] Do bigger heads have bigger LGI?
    - [ ] Do we need to control for eTIV?
- [x] Remaining 2-way interactions
- [x] Brief narrative summary on LGI
- [x] Relationship between LGI and GOASSESS core psychopathologies<br/>
    - [x] Start at the category level and then drill down to the disorder level for categories that seem interesting
    - [x] Try looking at it with Spider Charts and with Ellyn Butler style bar graphs
    - [x] Look at comorbidity using UpSet plots where GOASSESS scores are binned as `{0, 1, 2, 3}` vs `{4}`