---
layout: post
title: Imputing missing data
---
   
Data scientists are understandably wary of missing data. In the life sciences space where I work it's unfortunately a common fact of life: people stop coming to their follow-up visits, sample labels fade and become unreadable, _etc._ How should we handle missing data ?

### Alternatives to imputation

Before taking the time and effort to impute data, a logical question to ask is whether imputation is _necessary_ in the first place. For example, if you're analyzing a dataset where only one dimension of data is missing and the other dimensions are independent, perhaps some conclusions can still be drawn over the data that you do have ("available case analysis" instead of "complete case analysis").
Alternatively, it may be possible to obtain the missing data after the initial collection, such as re-revisiting people who weren't home when you first performed the survey.

### Types of missingness

Missing data has different impacts on your analysis depending on the relationship between the present and missing data: 

**Missingness Completely At Random** (MCAR): the missing data has nothing to do with any variables in the dataset, the reduced sample size enlarges standard errors, but does not cause bias. 

**Missingness At Random** (MAR): the missing data relates to some other variables being collected, but not the variable being studied.

**Missingness Not At Random** (MNAR): the missing data is specifically related to what is being studied. This is the most problematic kind of missing data since it presents a skewed view of the population you are trying to study.

### Single imputation

_Single imputation_ provides a single replacement value for the missing data. Once this value has been calculated, we treat it as part of the original dataset.  Some imputation methods involve filling in the missing values with mean, median or mode. This has the advantage of being simple to understand and computationally efficient to implement. For time series data, one single imputation method is last observation carried forward (LOCF) or next observation carried backward (NOCB). However, single imputation methods are more fragile and often lead to increased bias.

### Multiple imputation

_Multiple imputation_ repeatedly estimates the missing values to calculate their variance and are generally recommended over single imputation. 

### Software packages to perform imputation

The R package [simputation](https://cran.r-project.org/web/packages/simputation/vignettes/intro.html) provides functions for single and multiple imputation. [MICE](https://amices.org/mice/) performs multiple imputations for multivariate data and is another popular R package. Visualizing and performing statistical tests on missing data can be performed using the [naniar](https://naniar.njtierney.com/index.html) package.

### Further reading

The Mailman School of Public Health has a good [overview of missing data and imputation](https://www.publichealth.columbia.edu/research/population-health-methods/missing-data-and-multiple-imputation) that includes many references. Thomas Love's course notes for his [undergraduate class at Case Western](https://thomaselove.github.io/2020-432-book/dealing-with-missingness-single-imputation.html) has a nice section on imputation. 