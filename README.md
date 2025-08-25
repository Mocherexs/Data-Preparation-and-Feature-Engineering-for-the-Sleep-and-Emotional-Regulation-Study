# Data-Preparation-and-Feature-Engineering-for-the-Sleep-and-Emotional-Regulation-Study
Data Cleaning For a Survey


The objective of this project was to transform raw survey data on sleep habits and emotional regulation into a structured dataset suitable for analysis. The original dataset contained inconsistencies, missing values, and categorical formats that limited its analytical potential. A systematic cleaning and feature engineering process was therefore essential.

The first step involved data loading and assessment to identify key issues. This revealed inconsistent column names, missing entries, and non-numerical categories, all of which could compromise analysis if left unaddressed. Establishing these challenges upfront allowed for a focused and efficient cleaning strategy.

One major issue was missing data in the column capturing reasons for insufficient sleep. Instead of discarding incomplete rows, which risked losing valuable information, we applied imputation. All empty cells were replaced with the category “Undecided”, preserving dataset completeness while maintaining interpretability.

Attention then shifted to standardization and type conversion. Time-related entries were particularly problematic: for example, incorrect values like “11-12 AM” were corrected to “11-12 PM”. Categorical ranges (e.g., “10-11 PM”) were translated into numerical equivalents (e.g., 22.5 hours from midnight). This conversion enabled mathematical manipulation, critical for quantitative analysis. Sleep duration ranges such as “4-5 hours” were similarly converted into numerical midpoints like 4.5.

With these corrections in place, feature engineering was conducted to extract meaningful variables. A new feature, Sleep_Duration_Hours, was created by subtracting numerical bedtime from wake-up time. This derived metric provided a precise, quantifiable measure of actual sleep duration, offering deeper insights into sleep’s role in emotional regulation.

Through this structured process, raw and inconsistent data was transformed into an analysis-ready dataset. The careful balance of cleaning, imputation, and feature engineering illustrates the critical role of preparation in uncovering reliable insights in data science project
