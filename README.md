# Exploring Sleep Patterns and Well-being in College Students

## Overview

This project analyzes the **SleepStudy** dataset to explore how sleep habits, academic patterns, and lifestyle factors relate to college students’ academic and emotional well-being.

The report focuses on hypothesis testing across 10 research questions involving GPA, class year, chronotype, missed classes, happiness, sleep quality, alcohol use, stress, bedtime, and weekend sleep.

---

## Dataset

This project uses the **SleepStudy** dataset from Lock5Stat.

The dataset contains:

- **253 observations**
- **27 variables**

It includes variables related to:

- Sleep habits
- GPA
- Early classes
- Chronotype (lark vs owl)
- Missed classes
- Depression status
- Happiness
- Alcohol use
- Stress
- Bedtime
- Weekend sleep

Source used in the report:
`https://www.lock5stat.com/datasets3e/SleepStudy.csv`

---

## Research Questions

This project investigates the following questions:

1. Is there a significant difference in average GPA between male and female college students?
2. Is there a significant difference in the average number of early classes between lower-year and upper-year students?
3. Do students who identify as larks have significantly better cognitive scores than owls?
4. Is there a significant difference in classes missed between students with early classes and those without?
5. Is there a significant difference in happiness between students with normal depression levels and those with moderate or severe depression?
6. Is there a significant difference in sleep quality between students who pulled an all-nighter and those who did not?
7. Do students who abstain from alcohol have significantly different stress scores than heavy alcohol users?
8. Is there a difference in average drinks per week between genders?
9. Is there a difference in weekday bedtime between high-stress and normal-stress students?
10. Is there a difference in weekend sleep hours between lower-year and upper-year students?

---

## Methods Used

The project mainly uses **two-sample t-tests** to compare group means across the research questions.

The workflow includes:

- Data loading
- Group creation with `ifelse()`
- Filtering subsets
- Hypothesis testing with `lessR::ttest()`
- Interpreting group differences

---

## Tools and Libraries

- **R**
- **lessR**

---

## Analysis Highlights

This report examines how academic performance and student well-being relate to:

- Gender
- Class year
- Sleep chronotype
- Early classes
- Depression status
- All-nighters
- Alcohol use
- Stress level

The summary section notes patterns such as:

- Lower-year students having more early classes
- All-nighters and early classes relating to poorer outcomes
- Alcohol use and depression being associated with stress and happiness measures
- Sleep and lifestyle behaviors connecting to academic and emotional well-being

---

## How to Run

Open the R Markdown file in RStudio or Posit and knit it to HTML.

Or open the completed report directly:

- Project2.html
