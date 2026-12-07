# Mini Data-Analysis: Deliverable 2
Kaizer Briggs

Total points available: 61

# Task 0: Setup

## 0.1: Load Packages

``` r
library(tidyverse)
library(diversedata)
library(moderndive)

# Load the same Boulder housing data selected in Deliverable 1.
boulder <- read_csv(here::here("dat", "boulder-2020-residential_sales.csv"))
```

# Task 1: Your Research Questions

## 1.1: Write Research Questions (1 point)

**Q1 (Primary):** Is there a relationship between the number of bedrooms
and the sale price of residential properties in the Boulder housing
dataset?

**Q2 (Secondary):** Does the relationship between the number of bedrooms
and sale price differ between residential properties and residential
condominiums?

# Task 2: Summarizing Your Data

## 2.1: Summarize Over Levels of a Categorical Variable (8 points)

The table below compares the average sale price across the account types
in the Boulder housing data. Sale price is converted to a numeric
variable so that it can be summarized.

``` r
# Convert sale price to numeric and keep the variables needed for this analysis.
boulder_tidy <- boulder %>%
  mutate(
    sale_price = as.numeric(str_remove_all(as.character(SALE_PRICE), "[$,]")),
    bedrooms = as.numeric(BEDROOMS),
    account_type = as.factor(ACCOUNT_TYPE)
  ) %>%
  select(sale_price, bedrooms, account_type) %>%
  filter(!is.na(sale_price), sale_price > 0,
         !is.na(bedrooms), !is.na(account_type))

# Calculate the mean sale price for each account type.
sale_price_by_type <- boulder_tidy %>%
  group_by(account_type) %>%
  summarize(
    mean_sale_price = mean(sale_price),
    number_of_properties = n(),
    .groups = "drop"
  )

sale_price_by_type
```

    # A tibble: 2 × 3
      account_type      mean_sale_price number_of_properties
      <fct>                       <dbl>                <int>
    1 RESIDENTIAL               684145.                 2556
    2 RESIDENTIAL CONDO         489660.                  496

``` r
# Values used in the written interpretation below.
type_names <- as.character(sale_price_by_type$account_type)
type_means <- sale_price_by_type$mean_sale_price
type_counts <- sale_price_by_type$number_of_properties
higher_type_index <- which.max(type_means)
lower_type_index <- which.min(type_means)
mean_price_difference <- abs(type_means[higher_type_index] - type_means[lower_type_index])
```

In this analyzed sample, **RESIDENTIAL** has the higher mean sale price.
Its average is **\$684,145**, compared with **\$489,660** for
**RESIDENTIAL CONDO**. The difference between the two group averages is
**\$194,485**. The groups contain 2556 and 496 properties, respectively.
These are unadjusted averages: they describe the properties in this
dataset and do not show that account type itself causes the price
difference.

## 2.2: Plot Distributions (8 points)

### 2.2.1: Distribution of a Numeric Variable

The histogram below shows the distribution of sale prices. Each bin
represents a \$100,000 interval.

``` r
ggplot(boulder_tidy, aes(x = sale_price)) +
  geom_histogram(binwidth = 100000, color = "white", fill = "steelblue") +
  scale_x_continuous(labels = scales::label_dollar()) +
  labs(
    title = "Distribution of Boulder Residential Property Sale Prices",
    x = "Sale price (US dollars)",
    y = "Number of properties"
  ) +
  theme_minimal()
```

![](mini-data-analysis-deliverable-2-completed_files/figure-commonmark/unnamed-chunk-3-1.png)

The sale-price distribution is **right-skewed**: the mean is \$652,538
and the median is \$543,250. The 90th percentile is \$1,060,900, while
the maximum is \$6,600,000. The higher mean and the distance between the
90th percentile and maximum are consistent with a long upper tail, where
a smaller number of expensive properties pull the mean upward.

### 2.2.2: Relative Proportions of a Categorical Variable

The bar chart below shows the proportion of observations in each account
type.

``` r
account_type_proportions <- boulder_tidy %>%
  count(account_type) %>%
  mutate(proportion = n / sum(n))

# Identify the most common account type for the written interpretation.
majority_type_index <- which.max(account_type_proportions$proportion)
majority_type <- as.character(account_type_proportions$account_type[majority_type_index])
majority_percentage <- 100 * account_type_proportions$proportion[majority_type_index]
minority_type_index <- which.min(account_type_proportions$proportion)
minority_type <- as.character(account_type_proportions$account_type[minority_type_index])
minority_percentage <- 100 * account_type_proportions$proportion[minority_type_index]

account_type_proportions
```

    # A tibble: 2 × 3
      account_type          n proportion
      <fct>             <int>      <dbl>
    1 RESIDENTIAL        2556      0.837
    2 RESIDENTIAL CONDO   496      0.163

``` r
ggplot(account_type_proportions,
       aes(x = account_type, y = proportion)) +
  geom_col(fill = "steelblue") +
  scale_y_continuous(labels = scales::label_percent()) +
  labs(
    title = "Proportion of Properties by Account Type",
    x = "Account type",
    y = "Proportion of properties"
  ) +
  theme_minimal()
```

![](mini-data-analysis-deliverable-2-completed_files/figure-commonmark/unnamed-chunk-4-1.png)

**RESIDENTIAL** is the majority account type, representing **83.7%** of
the analyzed properties. **RESIDENTIAL CONDO** represents the remaining
**16.3%**. This imbalance matters when interpreting the group averages
in Task 2.1 because the two averages are based on different numbers of
observations.

# Task 3: Exploring Relationships

## 3.1: Visualize Relationships (12 points)

### Primary Question

**Task:** Graphing Task G1 (logarithmic axis) and G3 (at least two geom
layers). The scatterplot uses a logarithmic sale-price axis because sale
prices can span a wide range. The smooth line helps show the overall
pattern between bedrooms and sale price.

``` r
# Each point represents one property; the smooth curve summarizes the trend.
ggplot(boulder_tidy, aes(x = bedrooms, y = sale_price)) +
  geom_point(alpha = 0.35, color = "steelblue") +
  geom_smooth(method = "lm", se = TRUE, color = "darkorange") +
  scale_y_log10(labels = scales::label_dollar()) +
  labs(
    title = "Relationship Between Number of Bedrooms and Sale Price",
    x = "Number of bedrooms",
    y = "Sale price (US dollars, log-scaled)"
  ) +
  theme_minimal()
```

    `geom_smooth()` using formula = 'y ~ x'

![](mini-data-analysis-deliverable-2-completed_files/figure-commonmark/unnamed-chunk-5-1.png)

**Discussion:** The fitted trend is upward: properties with more
bedrooms tend to have higher sale prices on average. The fitted slope is
0.0924 log10 price units per additional bedroom. On the model’s
multiplicative scale, this corresponds to an estimated 23.7% higher sale
price per additional bedroom on average. The points are spread around
the line, so bedroom count is not the only characteristic associated
with sale price. The dataset includes 14 properties with 0 bedrooms and
1 property with 16 bedrooms. The sale-price range is \$85,000 to
\$710,800 for the 0-bedroom properties; the single 16-bedroom property
sold for \$2,060,000. The 16-bedroom result represents only one
observation and should not be treated as a typical property. This is an
association, not proof that adding a bedroom causes a higher sale price.
A useful next step would be to examine square footage, since property
size may help explain why sale prices differ among homes with the same
bedroom count.

### Secondary Question

**Task:** Graphing Task G6 (facets). The data are separated into panels
by account type so that the bedroom-sale-price pattern can be compared
between residential properties and residential condominiums.

``` r
# Fit the interaction model once and reuse it for the facet slopes and Tasks 3.2-3.3.
boulder_model <- lm(log10(sale_price) ~ bedrooms * account_type, data = boulder_tidy)
facet_coefficients <- coef(boulder_model)
facet_interaction_term <- grep("bedrooms:account_type", names(facet_coefficients), value = TRUE)[1]
reference_account <- levels(boulder_tidy$account_type)[1]
comparison_account <- levels(boulder_tidy$account_type)[2]
reference_bedroom_slope <- unname(facet_coefficients["bedrooms"])
comparison_bedroom_slope <- unname(facet_coefficients["bedrooms"] + facet_coefficients[facet_interaction_term])

# Plot the fitted trends in separate panels.
ggplot(boulder_tidy, aes(x = bedrooms, y = sale_price)) +
  geom_point(alpha = 0.35, color = "steelblue") +
  geom_smooth(method = "lm", se = TRUE, color = "darkorange") +
  scale_y_log10(labels = scales::label_dollar()) +
  facet_wrap(~ account_type) +
  labs(
    title = "Bedrooms and Sale Price by Account Type",
    x = "Number of bedrooms",
    y = "Sale price (US dollars, log-scaled)"
  ) +
  theme_minimal()
```

    `geom_smooth()` using formula = 'y ~ x'

![](mini-data-analysis-deliverable-2-completed_files/figure-commonmark/unnamed-chunk-6-1.png)

**Discussion:** The panels show the bedroom-sale-price pattern
separately for each account type. The fitted line for **RESIDENTIAL**
has a slope of **0.0883** log10 price units per bedroom, while the
fitted line for **RESIDENTIAL CONDO** has a slope of **0.0927**. These
slopes are nearly the same. Although the condo slope is slightly higher
numerically, the difference is small, and the interaction test in Task
3.3 (p = 0.738) provides no evidence that the bedroom-sale-price
relationship differs between residential properties and residential
condominiums. The condo group is also smaller (496 properties compared
with 2,556 residential properties), so its fitted trend is based on
fewer observations.

## 3.2: Fit a Model (3 points)

A linear regression model is used to examine sale price in relation to
bedroom count and account type. Sale price is log-transformed using base
10 to reduce the influence of the wide range of sale prices. The
interaction term tests whether the relationship between bedrooms and log
sale price differs by account type.

``` r
# Print the model already fitted for the faceted comparison above.
summary(boulder_model)
```


    Call:
    lm(formula = log10(sale_price) ~ bedrooms * account_type, data = boulder_tidy)

    Residuals:
         Min       1Q   Median       3Q      Max 
    -1.55868 -0.12041 -0.02768  0.09812  1.00147 

    Coefficients:
                                            Estimate Std. Error t value Pr(>|t|)
    (Intercept)                             5.470395   0.013400 408.246   <2e-16
    bedrooms                                0.088285   0.003705  23.830   <2e-16
    account_typeRESIDENTIAL CONDO          -0.034784   0.030110  -1.155    0.248
    bedrooms:account_typeRESIDENTIAL CONDO  0.004386   0.013103   0.335    0.738
                                              
    (Intercept)                            ***
    bedrooms                               ***
    account_typeRESIDENTIAL CONDO             
    bedrooms:account_typeRESIDENTIAL CONDO    
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 0.2006 on 3048 degrees of freedom
    Multiple R-squared:  0.2204,    Adjusted R-squared:  0.2197 
    F-statistic: 287.3 on 3 and 3048 DF,  p-value: < 2.2e-16

## 3.3: Investigate Your Model (3 points)

The interaction coefficient measures how much the bedroom slope for the
second account type differs from the reference account type. Because the
response is `log10(sale_price)`, the coefficient is in log10 price units
per additional bedroom, not dollars.

``` r
# Request six decimal places so the interaction estimate retains useful precision.
model_regression_table <- moderndive::get_regression_table(boulder_model, digits = 6)
model_regression_table
```

    # A tibble: 4 × 7
      term                    estimate std_error statistic p_value lower_ci upper_ci
      <chr>                      <dbl>     <dbl>     <dbl>   <dbl>    <dbl>    <dbl>
    1 intercept                5.47      0.0134    408.      0       5.44     5.50  
    2 bedrooms                 0.0883    0.00370    23.8     0       0.0810   0.0955
    3 account_type-RESIDENTI… -0.0348    0.0301     -1.16    0.248  -0.0938   0.0243
    4 bedrooms:account_type-…  0.00439   0.0131      0.335   0.738  -0.0213   0.0301

``` r
# Identify the interaction row and use moderndive's estimate and p_value columns.
interaction_row <- model_regression_table %>%
  filter(str_detect(term, "bedrooms:account_type|account_type.*:bedrooms"))
interaction_estimate <- interaction_row$estimate[[1]]
interaction_p_value <- interaction_row$p_value[[1]]
```

Using the **estimate** and **p_value** columns from the `moderndive`
regression table, the interaction estimate is **0.004** and its p-value
is **0.738**. This estimate is the change in the bedroom slope for
**RESIDENTIAL CONDO** relative to **RESIDENTIAL**, measured in log10
sale-price units per bedroom. Exponentiating the estimate gives
**1.0102**. In other words, the per-bedroom price multiplier for
RESIDENTIAL CONDO is about **1.02%** larger than the multiplier for
RESIDENTIAL. Because this p-value is at least 0.05, this model does not
provide strong evidence that the bedroom-sale-price slopes differ by
account type. This is a comparison of fitted associations, not a causal
effect.

# Task 4: Reading and Writing Data

The code below creates the `output` folder if it does not already exist.

``` r
dir.create(here::here("output"), showWarnings = FALSE, recursive = TRUE)
```

## 4.1: Output Using `here()` (3 points)

I save the Task 2.1 summary table as a CSV file in the project’s
`output` folder. The file is recreated whenever this document is
rendered.

``` r
readr::write_csv(
  sale_price_by_type,
  here::here("output", "mean_sale_price_by_account_type.csv")
)
```

## 4.2: Input Using `here()` (3 points)

I save the fitted model as an RDS file and then read it back into R.
This preserves the fitted model object for later use.

``` r
saveRDS(
  boulder_model,
  here::here("output", "boulder_sale_price_model.rds")
)

boulder_model_loaded <- readRDS(
  here::here("output", "boulder_sale_price_model.rds")
)

# Print the model that was loaded from the RDS file.
summary(boulder_model_loaded)
```


    Call:
    lm(formula = log10(sale_price) ~ bedrooms * account_type, data = boulder_tidy)

    Residuals:
         Min       1Q   Median       3Q      Max 
    -1.55868 -0.12041 -0.02768  0.09812  1.00147 

    Coefficients:
                                            Estimate Std. Error t value Pr(>|t|)
    (Intercept)                             5.470395   0.013400 408.246   <2e-16
    bedrooms                                0.088285   0.003705  23.830   <2e-16
    account_typeRESIDENTIAL CONDO          -0.034784   0.030110  -1.155    0.248
    bedrooms:account_typeRESIDENTIAL CONDO  0.004386   0.013103   0.335    0.738
                                              
    (Intercept)                            ***
    bedrooms                               ***
    account_typeRESIDENTIAL CONDO             
    bedrooms:account_typeRESIDENTIAL CONDO    
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 0.2006 on 3048 degrees of freedom
    Multiple R-squared:  0.2204,    Adjusted R-squared:  0.2197 
    F-statistic: 287.3 on 3 and 3048 DF,  p-value: < 2.2e-16

# Task 5: Tidy Your Submission Overall

## 5.1: Coherence (2 points)

The analysis consistently uses the Boulder housing dataset and the two
research questions stated in Task 1. The summaries, visualizations, and
regression model examine sale price, bedroom count, and account type.

## 5.2: Error-free Code (2 points)

The code loads and cleans the data before producing the summaries,
visualizations, and regression model. The analysis uses the
project-relative data path `dat/boulder-2020-residential_sales.csv`.

## 5.3: README (6 points)

The repository includes a top-level `README.md` describing the project,
its files, required packages, and how to reproduce the analysis.

## 5.4: Generative AI Disclosure (3 points)

# AI Analysis

Generative AI (ChatGPT and Claude) was used to assist with this assignment in the following ways:

1. **ChatGPT** was used to review and revise existing work, clarify assignment requirements, improve written explanations of the results, and identify potential errors or bugs in the analysis.
2. **Claude** was used only to troubleshoot technical issues, including errors when rendering the Quarto document and bugs affecting the tables.

I reviewed the work, checked the results against the dataset, and take responsibility for the final assignment.

The report uses inline R calculations so that the group averages,
distribution summaries, and plotted slope comparisons are calculated from the course dataset when the QMD is rendered. I reviewed the data-based calculations and take responsibility for reviewing the rendered report and the final submission.
