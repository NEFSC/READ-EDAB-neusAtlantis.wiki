## NEUS Atlantis

* [Documentation guidelines](https://github.com/NOAA-EDAB/atneus_RM/wiki/Documentation)
* [Meeting minutes](https://github.com/NOAA-EDAB/atneus_RM/wiki/Meeting-minutes)

## Modeling standards 

* [Calibrating ecosystem models](https://www.sciencedirect.com/science/article/pii/S0304380019303308)
    1. Unfished system: produce stable biomass through time under stable-environmental forcing
        + keep all groups from going extinct
        + obtain stable biomasses that are not oscillating more than a certain percentage from initial values
    1. constant fishing: reproduce realistic responses to a range of fishing pressures
    1. historical fishing and environmental drivers: reproduce historical trends in biomass when forcing the model with historical fishing and environmental drivers


* [Minimum performance standards](https://academic.oup.com/icesjms/article/73/7/1715/2458746#41177690) These were developed specifically to use an Atlantis model for strategic management applications. The California Current model was successfully reviewed for use by the Pacific FMC using these criteria.
    1. All  functional groups persist ([more info](https://github.com/NOAA-EDAB/atneus_RM/wiki/All-functional-groups-persist))
    1. Model stabilizes for the last ~20 years of an unfished, unperturbed 80-100 year run ([more info](https://github.com/NOAA-EDAB/atneus_RM/wiki/Model-stabilizes-for-the-last-~20-years-of-an-unfished,-unperturbed-80-100-year-run))
    1. Hindcast period established where we have survey/assessment time series with error bounds
    1. Species groups totaling ~80% of system biomass should qualitatively match hindcast biomass trends
    1. Patterns of temporal variability captured (emergent or forced with e.g. recruitment time series)
    1. Productivity for groups totaling ~80% of system biomass should qualitatively match FMSY or life history expectations
    1. Natural mortality decreases with age for majority of groups
    1. Age and length structure qualitatively matches expectations for majority of groups
    1. Diet predicted qualitatively matches empirical diet comp for majority of groups
    After achieving this, sensitivity analyses are needed:
        + Best practice is to retain multiple parameterizations that meet the above criteria. Parameter uncertainty should be addressed. A simple method uses bounding (e.g. base, low bound, and high bound productivity scenarios).