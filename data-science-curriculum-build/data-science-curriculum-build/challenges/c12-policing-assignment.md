Massachusetts Highway Stops
================
Joseph Vazhaeparampil
2020-

- [Grading Rubric](#grading-rubric)
  - [Individual](#individual)
  - [Submission](#submission)
- [Setup](#setup)
  - [**q1** Go to the Stanford Open Policing Project page and download
    the Massachusetts State Police records in `Rds` format. Move the
    data to your `data` folder and match the `filename` to load the
    data.](#q1-go-to-the-stanford-open-policing-project-page-and-download-the-massachusetts-state-police-records-in-rds-format-move-the-data-to-your-data-folder-and-match-the-filename-to-load-the-data)
- [EDA](#eda)
  - [**q2** Do your “first checks” on the dataset. What are the basic
    facts about this
    dataset?](#q2-do-your-first-checks-on-the-dataset-what-are-the-basic-facts-about-this-dataset)
  - [**q3** Check the set of factor levels for `subject_race` and
    `raw_Race`. What do you note about overlap / difference between the
    two
    sets?](#q3-check-the-set-of-factor-levels-for-subject_race-and-raw_race-what-do-you-note-about-overlap--difference-between-the-two-sets)
  - [**q4** Check whether `subject_race` and `raw_Race` match for a
    large fraction of cases. Which of the two hypotheses above is most
    likely, based on your
    results?](#q4-check-whether-subject_race-and-raw_race-match-for-a-large-fraction-of-cases-which-of-the-two-hypotheses-above-is-most-likely-based-on-your-results)
  - [Vis](#vis)
    - [**q5** Compare the *arrest rate*—the fraction of total cases in
      which the subject was arrested—across different factors. Create as
      many visuals (or tables) as you need, but make sure to check the
      trends across all of the `subject` variables. Answer the questions
      under *observations*
      below.](#q5-compare-the-arrest-ratethe-fraction-of-total-cases-in-which-the-subject-was-arrestedacross-different-factors-create-as-many-visuals-or-tables-as-you-need-but-make-sure-to-check-the-trends-across-all-of-the-subject-variables-answer-the-questions-under-observations-below)
- [Modeling](#modeling)
  - [**q6** Run the following code and interpret the regression
    coefficients. Answer the the questions under *observations*
    below.](#q6-run-the-following-code-and-interpret-the-regression-coefficients-answer-the-the-questions-under-observations-below)
  - [**q7** Re-fit the logistic regression from q6 setting `"white"` as
    the reference level for `subject_race`. Interpret the the model
    terms and answer the questions
    below.](#q7-re-fit-the-logistic-regression-from-q6-setting-white-as-the-reference-level-for-subject_race-interpret-the-the-model-terms-and-answer-the-questions-below)
  - [**q8** Re-fit the model using a factor indicating the presence of
    contraband in the subject’s vehicle. Answer the questions under
    *observations*
    below.](#q8-re-fit-the-model-using-a-factor-indicating-the-presence-of-contraband-in-the-subjects-vehicle-answer-the-questions-under-observations-below)
  - [**q9** Go deeper: Pose at least one more question about the data
    and fit at least one more model in support of answering that
    question.](#q9-go-deeper-pose-at-least-one-more-question-about-the-data-and-fit-at-least-one-more-model-in-support-of-answering-that-question)
  - [Further Reading](#further-reading)

*Purpose*: In this last challenge we’ll focus on using logistic
regression to study a large, complicated dataset. Interpreting the
results of a model can be challenging—both in terms of the statistics
and the real-world reasoning—so we’ll get some practice in this
challenge.

<!-- include-rubric -->

# Grading Rubric

<!-- -------------------------------------------------- -->

Unlike exercises, **challenges will be graded**. The following rubrics
define how you will be graded, both on an individual and team basis.

## Individual

<!-- ------------------------- -->

| Category | Needs Improvement | Satisfactory |
|----|----|----|
| Effort | Some task **q**’s left unattempted | All task **q**’s attempted |
| Observed | Did not document observations, or observations incorrect | Documented correct observations based on analysis |
| Supported | Some observations not clearly supported by analysis | All observations clearly supported by analysis (table, graph, etc.) |
| Assessed | Observations include claims not supported by the data, or reflect a level of certainty not warranted by the data | Observations are appropriately qualified by the quality & relevance of the data and (in)conclusiveness of the support |
| Specified | Uses the phrase “more data are necessary” without clarification | Any statement that “more data are necessary” specifies which *specific* data are needed to answer what *specific* question |
| Code Styled | Violations of the [style guide](https://style.tidyverse.org/) hinder readability | Code sufficiently close to the [style guide](https://style.tidyverse.org/) |

## Submission

<!-- ------------------------- -->

Make sure to commit both the challenge report (`report.md` file) and
supporting files (`report_files/` folder) when you are done! Then submit
a link to Canvas. **Your Challenge submission is not complete without
all files uploaded to GitHub.**

*Background*: We’ll study data from the [Stanford Open Policing
Project](https://openpolicing.stanford.edu/data/), specifically their
dataset on Massachusetts State Patrol police stops.

``` r
library(tidyverse)
```

    ## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ## ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ## ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ## ✔ ggplot2   4.0.3     ✔ tibble    3.3.1
    ## ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ## ✔ purrr     1.2.2     
    ## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ## ✖ dplyr::filter() masks stats::filter()
    ## ✖ dplyr::lag()    masks stats::lag()
    ## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
library(broom)
```

# Setup

<!-- -------------------------------------------------- -->

### **q1** Go to the [Stanford Open Policing Project](https://openpolicing.stanford.edu/data/) page and download the Massachusetts State Police records in `Rds` format. Move the data to your `data` folder and match the `filename` to load the data.

*Note*: An `Rds` file is an R-specific file format. The function
`readRDS` will read these files.

``` r
## TODO: Download the data, move to your data folder, and load it

filename <- "data/ma_statewide.rds"
df_data <- readRDS(filename)
```

# EDA

<!-- -------------------------------------------------- -->

### **q2** Do your “first checks” on the dataset. What are the basic facts about this dataset?

``` r
head(df_data)
```

    ## # A tibble: 6 × 24
    ##   raw_row_number date       location      county_name   subject_age subject_race
    ##   <chr>          <date>     <chr>         <chr>               <int> <fct>       
    ## 1 1              2007-06-06 MIDDLEBOROUGH Plymouth Cou…          33 white       
    ## 2 2              2007-06-07 SEEKONK       Bristol Coun…          36 white       
    ## 3 3              2007-06-07 MEDFORD       Middlesex Co…          56 white       
    ## 4 4              2007-06-07 MEDFORD       Middlesex Co…          37 white       
    ## 5 5              2007-06-07 EVERETT       Middlesex Co…          22 hispanic    
    ## 6 6              2007-06-07 MEDFORD       Middlesex Co…          34 white       
    ## # ℹ 18 more variables: subject_sex <fct>, type <fct>, arrest_made <lgl>,
    ## #   citation_issued <lgl>, warning_issued <lgl>, outcome <fct>,
    ## #   contraband_found <lgl>, contraband_drugs <lgl>, contraband_weapons <lgl>,
    ## #   contraband_alcohol <lgl>, contraband_other <lgl>, frisk_performed <lgl>,
    ## #   search_conducted <lgl>, search_basis <fct>, reason_for_stop <chr>,
    ## #   vehicle_type <chr>, vehicle_registration_state <fct>, raw_Race <chr>

``` r
summary(df_data)
```

    ##    raw_row_number         date                 location      
    ##  Length   :3416238   Min.   :2007-01-01   Length   :3416238  
    ##  N.unique :3416238   1st Qu.:2009-04-22   N.unique :    350  
    ##  N.blank  :      0   Median :2011-07-08   N.blank  :      0  
    ##  Min.nchar:      1   Mean   :2011-07-16   Min.nchar:      3  
    ##  Max.nchar:      7   3rd Qu.:2013-08-27   Max.nchar:     18  
    ##                      Max.   :2015-12-31   NAs      :   6666  
    ##                                                              
    ##     county_name       subject_age                     subject_race    
    ##  Length   :3416238   Min.   :10.00    asian/pacific islander: 166842  
    ##  N.unique :     14   1st Qu.:25.00    black                 : 351610  
    ##  N.blank  :      0   Median :34.00    hispanic              : 338317  
    ##  Min.nchar:     12   Mean   :36.47    white                 :2529780  
    ##  Max.nchar:     17   3rd Qu.:46.00    other                 :  11008  
    ##  NAs      :   6666   Max.   :94.00    unknown               :  17017  
    ##                      NAs    :158006   NAs                   :   1664  
    ##  subject_sex              type         arrest_made     citation_issued
    ##  male  :2362238   pedestrian:      0   Mode :logical   Mode :logical  
    ##  female:1038377   vehicular :3416238   FALSE:3323303   FALSE:1244039  
    ##  NAs   :  15623                        TRUE :92019     TRUE :2171283  
    ##                                        NAs  :916       NAs  :916      
    ##                                                                       
    ##                                                                       
    ##                                                                       
    ##  warning_issued      outcome        contraband_found contraband_drugs
    ##  Mode :logical   warning :1146078   Mode :logical    Mode :logical   
    ##  FALSE:2269244   citation:2171283   FALSE:28256      FALSE:36296     
    ##  TRUE :1146078   summons :      0   TRUE :27474      TRUE :19434     
    ##  NAs  :916       arrest  :  92019   NAs  :3360508    NAs  :3360508   
    ##                  NAs     :   6858                                    
    ##                                                                      
    ##                                                                      
    ##  contraband_weapons contraband_alcohol contraband_other frisk_performed
    ##  Mode :logical      Mode :logical      Mode :logical    Mode :logical  
    ##  FALSE:53237        FALSE:3400070      FALSE:51708      FALSE:51029    
    ##  TRUE :2493         TRUE :16168        TRUE :4022       TRUE :3602     
    ##  NAs  :3360508                         NAs  :3360508    NAs  :3361607  
    ##                                                                        
    ##                                                                        
    ##                                                                        
    ##  search_conducted         search_basis      reason_for_stop   
    ##  Mode :logical    k9            :      0   Length   :3416238  
    ##  FALSE:3360508    plain view    :      0   N.unique :      7  
    ##  TRUE :55730      consent       :   6903   N.blank  :      0  
    ##                   probable cause:  25898   Min.nchar:      5  
    ##                   other         :  18228   Max.nchar:     24  
    ##                   NAs           :3365209   NAs      :1659589  
    ##                                                               
    ##     vehicle_type     vehicle_registration_state      raw_Race      
    ##  Length   :3416238   MA     :3053713            Length   :3416238  
    ##  N.unique :      7   CT     :  82906            N.unique :      8  
    ##  N.blank  :      0   NY     :  69059            N.blank  :      0  
    ##  Min.nchar:      2   NH     :  51514            Min.nchar:      1  
    ##  Max.nchar:     11   RI     :  39375            Max.nchar:     45  
    ##  NAs      :   4963   (Other): 109857            NAs      :   1664  
    ##                      NAs    :   9814

**Observations**:

- What are the basic facts about this dataset?
  - Seems to be a record of pilce stops made in MA
  - Each stop has the following
    - RowNum
    - Date (
    - Location
    - country
    - Subject age, race, sex
    - type
    - whether an arrest was amde, citation issued, warning issued, or
      contraband found
      - where drugs, weapons, alc, or other contrabound was found
    - where a search was conducted
    - wether a frisk was conducted
    - outcome
    - search basis
    - reason for stop
    - vehicle type
    - vehicle reg state
    - and raw_race
- …

Note that we have both a `subject_race` and `race_Raw` column. There are
a few possibilities as to what `race_Raw` represents:

- `race_Raw` could be the race of the police officer in the stop
- `race_Raw` could be an unprocessed version of `subject_race`

Let’s try to distinguish between these two possibilities.

### **q3** Check the set of factor levels for `subject_race` and `raw_Race`. What do you note about overlap / difference between the two sets?

``` r
## TODO: Determine the factor levels for subject_race and raw_Race
class(df_data$raw_Race)
```

    ## [1] "character"

``` r
cat("Subject Race Levels\n")
```

    ## Subject Race Levels

``` r
levels(df_data$subject_race)
```

    ## [1] "asian/pacific islander" "black"                  "hispanic"              
    ## [4] "white"                  "other"                  "unknown"

``` r
cat("Raw Race Levels\n")
```

    ## Raw Race Levels

``` r
unique(df_data$raw_Race)
```

    ## [1] "White"                                        
    ## [2] "Hispanic"                                     
    ## [3] "Black"                                        
    ## [4] "Asian or Pacific Islander"                    
    ## [5] "Middle Eastern or East Indian (South Asian)"  
    ## [6] "American Indian or Alaskan Native"            
    ## [7] NA                                             
    ## [8] "None - for no operator present citations only"
    ## [9] "A"

**Observations**:

- What are the unique values for `subject_race`?
  - Asian/Pacific Islander
  - Black
  - Hispanic
  - White
  - Other
  - Unknown
- What are the unique values for `raw_Race`?
  - White
  - Hispanic
  - Black
  - Asian or Pacific Islander
  - Middle Eastern or East Indian
  - American Indian or ALaskan Native
  - NA
  - None - for no operator present citations only
  - “A”
- What is the overlap between the two sets?
  - White
  - Hispanic
  - Black
  - Asian/Pacific Islander
- What is the difference between the two sets?
  - capitalization and wording differences
  - Unknwon and other are only in subject race
  - raw race is more specifc than asian/pacific islander
    - classified into asian/pacific islander into 2 subsategories
      - (middle eastern or east idian
      - asian or pacific islander
    - race race included american indian or alaskan native explicity

### **q4** Check whether `subject_race` and `raw_Race` match for a large fraction of cases. Which of the two hypotheses above is most likely, based on your results?

*Note*: Just to be clear, I’m *not* asking you to do a *statistical*
hypothesis test.

``` r
## TODO: Devise your own way to test the hypothesis posed above.

race_map <- tibble::tribble(
  ~raw_label,                                        ~subject_label,
  "White",                                             "white",
  "Hispanic",                                          "hispanic",
  "Black",                                             "black",
  "Asian or Pacific Islander",                         "asian/pacific islander",
  "Middle Eastern or East Indian (South Asian)",       "asian/pacific islander",
  "American Indian or Alaskan Native",                 "other",
  "None - for no operator present citations only",     NA_character_,
  "A",                                                 NA_character_
)

comparison <- df_data %>%
  mutate(
    subject = tolower(trimws(as.character(subject_race))),
    raw = trimws(as.character(raw_Race))
  ) %>%
  left_join(race_map, by = c("raw" = "raw_label")) %>%

  mutate(
    race_status = case_when(
      is.na(subject) | is.na(raw) ~ "missing value",
      is.na(subject_label)       ~ "unmapped raw race",
      subject != subject_label   ~ "mismatch",
      TRUE                       ~ "match"
    )
  )
matching_rows <- comparison %>%
  filter(race_status %in% c("match")) %>%
  select(-subject, -raw)

# Full rows that don't match, including unmapped raw-race labels
nonmatching_rows <- comparison %>%
  filter(race_status %in% c("mismatch", "unmapped raw race", "missing value")) %>%
  select(-subject, -raw)

head(matching_rows[c("subject_race", "raw_Race", "race_status")])
```

    ## # A tibble: 6 × 3
    ##   subject_race raw_Race race_status
    ##   <fct>        <chr>    <chr>      
    ## 1 white        White    match      
    ## 2 white        White    match      
    ## 3 white        White    match      
    ## 4 white        White    match      
    ## 5 hispanic     Hispanic match      
    ## 6 white        White    match

``` r
nonmatching_rows[c("subject_race", "raw_Race", "race_status")]
```

    ## # A tibble: 18,683 × 3
    ##    subject_race raw_Race                                      race_status      
    ##    <fct>        <chr>                                         <chr>            
    ##  1 <NA>         <NA>                                          missing value    
    ##  2 unknown      None - for no operator present citations only unmapped raw race
    ##  3 unknown      None - for no operator present citations only unmapped raw race
    ##  4 unknown      None - for no operator present citations only unmapped raw race
    ##  5 unknown      None - for no operator present citations only unmapped raw race
    ##  6 unknown      None - for no operator present citations only unmapped raw race
    ##  7 unknown      None - for no operator present citations only unmapped raw race
    ##  8 unknown      None - for no operator present citations only unmapped raw race
    ##  9 unknown      None - for no operator present citations only unmapped raw race
    ## 10 unknown      None - for no operator present citations only unmapped raw race
    ## # ℹ 18,673 more rows

**Observations**

Between the two hypotheses:

- `race_Raw` could be the race of the police officer in the stop
- `race_Raw` could be an unprocessed version of `subject_race`

which is most plausible, based on your results?

- It seems like race_Raw is an unprocessed version of subject race
  - ## when mapping the raw race label to valid subject race labels assuming these referred to the same person (the subject), they seemed to match based on the the following categorization:

    | Raw_Label                                   | Subject Label          |
    |---------------------------------------------|------------------------|
    | White                                       | white                  |
    | Hispanic                                    | hispanic               |
    | Black                                       | black                  |
    | Asian or Pacific Islander                   | asian/pacific islander |
    | Middle Eastern or East Indian (South Asian) | asin/pacific islander  |
    | American Indian or Alaskan Native           | other                  |
    |                                             |                        |

  - If we were to map raw labels to subject labels, The only rows that
    dont map are all unkown/missing/unmapped, so its unlikely these
    refer to different people

## Vis

<!-- ------------------------- -->

### **q5** Compare the *arrest rate*—the fraction of total cases in which the subject was arrested—across different factors. Create as many visuals (or tables) as you need, but make sure to check the trends across all of the `subject` variables. Answer the questions under *observations* below.

(Note: Create as many chunks and visuals as you need)

``` r
agerates <- df_data %>%
  filter(!is.na(subject_age), !is.na(arrest_made)) %>%
  group_by(subject_age) %>%
    summarise(
      total_cases = n(),
      arrested_cases = sum(arrest_made == "TRUE"),
      arrest_rate = arrested_cases / total_cases
    )

sexrates <- df_data %>%
  filter(!is.na(subject_sex), !is.na(arrest_made)) %>%
  group_by(subject_sex) %>%
  summarise(
    total_cases = n(),
    arrested_cases = sum(arrest_made == "TRUE"),
    arrest_rate = arrested_cases / total_cases
  )

racerates <- df_data %>%
  filter(!is.na(subject_race), !is.na(arrest_made)) %>%
  group_by(subject_race) %>%
  summarise(
    total_cases = n(),
    arrested_cases = sum(arrest_made == "TRUE"),
    arrest_rate = arrested_cases / total_cases
  )

ggplot(agerates, aes(x = subject_age, y = arrest_rate)) +
  geom_point() +
  geom_line() +
  labs (
    x = "Age",
    y = "Arrest Rate",
    title = "Arrest Rate by Age"
  ) + 
  theme_minimal()
```

![](c12-policing-assignment_files/figure-gfm/unnamed-chunk-2-1.png)<!-- -->

``` r
ggplot(sexrates, aes(x = subject_sex, y = arrest_rate)) +
  geom_col() +
  labs (
    x = "Sex",
    y = "Arrest Rate",
    title = "Arrest Rate by Sex"
  ) + 
  theme_minimal()
```

![](c12-policing-assignment_files/figure-gfm/unnamed-chunk-2-2.png)<!-- -->

``` r
ggplot(racerates, aes(x = subject_race, y = arrest_rate)) +
  geom_col() +
  labs (
    x = "Race",
    y = "Arrest Rate",
    title = "Arrest Rate by Race"
  ) + 
  theme_minimal()
```

![](c12-policing-assignment_files/figure-gfm/unnamed-chunk-2-3.png)<!-- -->

**Observations**:

- How does `arrest_rate` tend to vary with `subject_age`?
  - Seems to spike up in the late teenage years and peak again around
    late twenties, after which it decreases
- How does `arrest_rate` tend to vary with `subject_sex`?
  - Male subjects seemed to get arrested more than women
- How does `arrest_rate` tend to vary with `subject_race`?
  - Hispanics seemed to get arrested more often

# Modeling

<!-- -------------------------------------------------- -->

We’re going to use a model to study the relationship between `subject`
factors and arrest rate, but first we need to understand a bit more
about *dummy variables*

### **q6** Run the following code and interpret the regression coefficients. Answer the the questions under *observations* below.

``` r
## NOTE: No need to edit; inspect the estimated model terms.
fit_q6 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ),
    family = "binomial"
  )

fit_q6 %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -2.67    0.0132      -202.  0        
    ## 2 subject_age           -0.0142  0.000280     -50.5 0        
    ## 3 subject_racehispanic   0.513   0.0119        43.3 0        
    ## 4 subject_racewhite     -0.380   0.0103       -37.0 3.12e-299
    ## 5 subject_sexfemale     -0.755   0.00910      -83.0 0

**Observations**:

- Which `subject_race` levels are included in fitting the model?
  - white, clack, hispanic
- Which `subject_race` levels have terms in the model?
  - hispanic, white

You should find that each factor in the model has a level *missing* in
its set of terms. This is because R represents factors against a
*reference level*: The model treats one factor level as “default”, and
each factor model term represents a change from that “default” behavior.
For instance, the model above treats `subject_sex==male` as the
reference level, so the `subject_sexfemale` term represents the *change
in probability* of arrest due to a person being female (rather than
male).

The this reference level approach to coding factors is necessary for
[technical
reasons](https://www.andrew.cmu.edu/user/achoulde/94842/lectures/lecture10/lecture10-94842.html#why-is-one-of-the-levels-missing-in-the-regression),
but it complicates interpreting the model results. For instance; if we
want to compare two levels, neither of which are the reference level, we
have to consider the difference in their model coefficients. But if we
want to compare all levels against one “baseline” level, then we can
relevel the data to facilitate this comparison.

By default `glm` uses the first factor level present as the reference
level. Therefore we can use
`mutate(factor = fct_relevel(factor, "desired_level"))` to set our
`"desired_level"` as the reference factor.

### **q7** Re-fit the logistic regression from q6 setting `"white"` as the reference level for `subject_race`. Interpret the the model terms and answer the questions below.

``` r
## TODO: Re-fit the logistic regression, but set "white" as the reference
## levglm(
fit_q7 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ) %>% 
      mutate(
        subject_race = factor(
          subject_race,
          levels = c("white", "black", "hispanic")
        ),
      ),
    family = "binomial"
  )

fit_q7 %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -3.05    0.0109      -279.  0        
    ## 2 subject_age           -0.0142  0.000280     -50.5 0        
    ## 3 subject_raceblack      0.380   0.0103        37.0 3.12e-299
    ## 4 subject_racehispanic   0.893   0.00859      104.  0        
    ## 5 subject_sexfemale     -0.755   0.00910      -83.0 0

**Observations**:

- Which `subject_race` level has the highest probability of being
  arrested, according to this model?
  - Hispanic
- Which has the lowest probability?
- White
- What could explain this difference in probabilities of arrest across
  race? List **multiple** possibilities.
  - Racism from police officers
  - Race imbalance in highly policed neighborhoods
  - Differing levels of trust in police officers from different racial
    communities
  - Cultural differences between subjects
  - Differing probabilities of getting searched for each race after
    getting stopped
    - Can lead to different probabilities of getting caught with
      contraband
- Look at the set of variables in the dataset; do any of the columns
  relate to a potential explanation you listed?
  - Posession of contraband weapons

One way we can explain differential arrest rates is to include some
measure indicating the presence of an arrestable offense. We’ll do this
in a particular way in the next task.

### **q8** Re-fit the model using a factor indicating the presence of contraband in the subject’s vehicle. Answer the questions under *observations* below.

``` r
## TODO: Repeat the modeling above, but control for whether contraband was found
## during the police stop
fit_q8 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex + contraband_found,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        !is.na(contraband_found),
        subject_race %in% c("white", "black", "hispanic")
      ) %>% 
      mutate(
        subject_race = factor(
          subject_race,
          levels = c("white", "black", "hispanic")
        )
      ),
    family = "binomial"
  )

fit_q8 %>% tidy()
```

    ## # A tibble: 6 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -1.72    0.0339      -50.8  0        
    ## 2 subject_age            0.0225  0.000866     26.0  2.19e-149
    ## 3 subject_raceblack     -0.0511  0.0270       -1.90 5.80e-  2
    ## 4 subject_racehispanic   0.221   0.0237        9.31 1.32e- 20
    ## 5 subject_sexfemale     -0.306   0.0257      -11.9  1.06e- 32
    ## 6 contraband_foundTRUE   0.609   0.0192       31.7  4.29e-221

**Observations**:

- How does controlling for found contraband affect the `subject_race`
  terms in the model?
  - the race coefficiencts got much smaller
- What does the *finding of contraband* tell us about the stop?
  - The contraband was recorded as found during a stop
- What does it *not* tell us about the stop?
  - Whether the stop/potential search was justified

  - Why the stop happened

### **q9** Go deeper: Pose at least one more question about the data and fit at least one more model in support of answering that question.

**Quesiton**:

- What if we were to look specifically at weapons contraband

``` r
## TODO: Repeat the modeling above, but instead of making a model for arrests, making a model for frisked
fit_q8 <-
  glm(
    formula = frisk_performed ~ subject_age + subject_race + subject_sex,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        !is.na(contraband_found),
        subject_race %in% c("white", "black", "hispanic")
      ) %>% 
      mutate(
        subject_race = factor(
          subject_race,
          levels = c("white", "black", "hispanic")
        )
      ),
    family = "binomial"
  )

fit_q8 %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic  p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>    <dbl>
    ## 1 (Intercept)          -2.59      0.0633    -41.0   0       
    ## 2 subject_age          -0.00603   0.00189    -3.19  1.44e- 3
    ## 3 subject_raceblack     0.0114    0.0543      0.209 8.34e- 1
    ## 4 subject_racehispanic -0.0179    0.0494     -0.362 7.17e- 1
    ## 5 subject_sexfemale    -0.624     0.0631     -9.89  4.76e-23

**Observations**:

- There doesnt seem to be a super strong relation between race / age and
  whether the subject was frisked at a stop
- It seems that women were less likely to be frisked at a stop than men

## Further Reading

<!-- -------------------------------------------------- -->

- Stanford Open Policing Project
  [findings](https://openpolicing.stanford.edu/findings/).
