Week 2 Assessment – Data Cleaning & EDA
Google Play Store Apps Dataset
Task 1: Data Understanding
Dataset Overview

The dataset contains information about Android applications on the Google Play Store, including category, rating, number of installs, pricing, size, and user engagement metrics such as reviews.

After loading the dataset, I inspected the shape, column names, and data types to understand its structure and spot inconsistencies early.

Data Quality Issues Identified

I observed the following concrete data quality problems:

Mixed data types in numeric columns
Columns like Installs, Price, and Size are stored as text because of symbols (+, $) and units (M, k).

Missing values in critical columns
Rating, Type, and Reviews contain missing values, which directly affect analysis and modeling.

Inconsistent representations in Size
Size includes values in megabytes, kilobytes, and the string “Varies with device”, making it unusable without conversion.

Extremely skewed numeric distributions
Columns like Reviews and Installs contain extreme values that distort averages and plots.

High-cardinality categorical columns
App contains unique names and provides no generalizable signal for ML.

Columns with weak analytical value
Last Updated adds little insight for this analysis and has limited modeling usefulness.

Which column looks most dangerous?

Installs is the most dangerous column.
It looks numeric but is stored as text, includes symbols, and heavily influences business conclusions. If used without cleaning, it breaks sorting, aggregation, and any ML model that expects numerical input.

Which column should NEVER be used for ML?

App should never be used for ML.
It is a unique identifier, not a feature. Including it would lead to overfitting and meaningless patterns.

Which column seems cleanest and why?

Category is the cleanest column.
It has consistent labels, minimal missing values, and clear business meaning, making it reliable for grouping and comparison.

Task 2: Missing Value Strategy

I did not apply a single blanket strategy. Each column was handled based on its role and risk.

Missing Value Actions

Rating

Missing %: moderate

Action: Filled with median

Reason: Ratings are ordinal and skewed. Median preserves the central tendency without being influenced by extremes.

Type

Missing %: low

Action: Filled with constant (“Unknown”)

Reason: Dropping would lose rows, and guessing Free/Paid would introduce bias.

Reviews

Missing %: low

Action: Filled with 0 and created an indicator column

Reason: Missing reviews often imply no engagement. The indicator preserves missingness information.

Last Updated

Missing %: high / low analytical value

Action: Dropped

Reason: Not critical for EDA or ML in this context.

Why blindly dropping missing values is dangerous

Blindly dropping rows would disproportionately remove newer or less popular apps, introducing survivorship bias. This would inflate average ratings and engagement metrics and lead to overly optimistic conclusions about app performance.

Task 4: Data Type Fixing

Several columns were incorrectly typed as objects instead of numeric values.

Columns Fixed

Installs: Removed commas and plus signs, converted to numeric

Price: Removed dollar sign, converted to numeric

Size: Converted all values to megabytes, handled unit inconsistencies

Why wrong data types break analysis

Sorting: Text-based numbers sort incorrectly (e.g., “100” < “20”).

Filtering: Numeric conditions fail or behave unpredictably.

ML models: Algorithms cannot interpret strings as magnitudes, leading to errors or invalid results.

Fixing data types was mandatory before any meaningful analysis.

Task 6 :

Q1: Bias introduced if Google removes apps with missing ratings

Removing apps with missing ratings introduces selection bias. Apps without ratings are often new, niche, or low-download apps. By removing them, the dataset becomes dominated by older and more popular apps, artificially inflating average ratings and engagement metrics. This creates the illusion that most apps are high quality, when in reality low-visibility apps are simply excluded. Any conclusions drawn would favor established developers and misrepresent the true app ecosystem.

Q2: Why “more data” is not always better than “clean data”

More data amplifies noise if the data is messy. Incorrect data types, missing values, and inconsistent units can mislead models and humans alike. Clean data ensures that patterns reflect reality rather than errors. A smaller, well-cleaned dataset produces more reliable insights and better decisions than a large dataset filled with inconsistencies and hidden biases.