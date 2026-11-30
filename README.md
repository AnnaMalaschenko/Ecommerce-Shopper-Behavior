## Project Summary
Why do some visitors to an online store buy something while most leave empty-handed? In this dataset, only about 1 in 6 visits ended in a purchase. This project studies about 12,000 browsing sessions to find out what sets the buyers apart. First I sorted the sessions into four natural groups of shoppers. The most common group (62% of visits) browses briefly and buys only 4% of the time, while a smaller group (17%) buys 61% of the time. Then I built a model to measure which factors are most tied to buying. Visits to pages with a history of generating sales, and visits where the shopper didn't leave quickly, were the strongest signs of a purchase. The month mattered too: November visits had about double the odds of a purchase, while May visits had less than a third. Certain traffic sources also stood out as worth investigating for marketing. The goal is to understand what drives purchases, not to predict a single shopper's behavior in the moment. The findings are patterns, not proof of cause, and they come from one public dataset.


## Repo Structure
data/ - Raw and processed datasets
notebooks/ - EDA, preprocessing, and modeling notebooks
results/data - Saved model output data for Tableau
results/images - Charts and dashboard
results/reports - Final report



## Data Dictionary
The dataset consists of 10 numerical and 8 categorical attributes.
The 'Revenue' attribute can be used as the class label.

"Administrative", "Administrative Duration", "Informational", "Informational Duration", "Product Related" and "Product Related Duration" represent the number of different types of pages visited by the visitor in that session and total time spent in each of these page categories. The values of these features are derived from the URL information of the pages visited by the user and updated in real time when a user takes an action, e.g. moving from one page to another. The "Bounce Rate", "Exit Rate" and "Page Value" features represent the metrics measured by "Google Analytics" for each page in the e-commerce site. The value of "Bounce Rate" feature for a web page refers to the percentage of visitors who enter the site from that page and then leave ("bounce") without triggering any other requests to the analytics server during that session. The value of "Exit Rate" feature for a specific web page is calculated as for all pageviews to the page, the percentage that were the last in the session. The "Page Value" feature represents the average value for a web page that a user visited before completing an e-commerce transaction. The "Special Day" feature indicates the closeness of the site visiting time to a specific special day (e.g. Mother’s Day, Valentine's Day) in which the sessions are more likely to be finalized with transaction. The value of this attribute is determined by considering the dynamics of e-commerce such as the duration between the order date and delivery date. For example, for Valentina’s day, this value takes a nonzero value between February 2 and February 12, zero before and after this date unless it is close to another special day, and its maximum value of 1 on February 8. The dataset also includes operating system, browser, region, traffic type, visitor type as returning or new visitor, a Boolean value indicating whether the date of the visit is weekend, and month of the year.

## Setup
### Requirements
pandas, numpy, scikit-learn, matplotlib, seaborn, scipy, statsmodels
Run notebooks in order: anna_eda.ipynb -> preprocessing_v1.ipynb -> model_v1.ipynb -> preprocessing_v2_month_bucketing.ipynb -> model_v2.ipynb

## Final Dashboard of the Findings
https://public.tableau.com/app/profile/anna.malaschenko/viz/E-commerceShopperData/Dashboard1#1

## Areas for Further Exploration
These dataset columns are highly right-skewed:

Administrative_Duration
Informational_Duration
ProductRelated_Duration

After EDA, There were no obvious signs of time out or bot sessions. These variables were especially interesting however, as each type of page had ~1,000 or more outliers out of ~12,000 rows, making up a significant part of the dataset. The percent of sessions with a favorable purchase outcome inside of those outliers were *higher* (up to 2x) than that of the full dataset, and therefore were not outright dropped. Exploration and modeling can be done on the outlier sessions alone in order to identify any trends and patterns among them. 

After modeling the data, it was clear that page durations for each type of page were some of the *least* influential variables for the model's outcome, and thus digging deeper into these outliers will be left for a different day.

If I had to update a feature and rerun the model, I would bin more traffic types together. In my EDA I decided on a threshold of 200 when picking the traffic types to keep as their own features. During preprocessing I lowered the threshold to 100 (which in reality binned the same rows as 200 would have), to capture more traffic types' affects. When I ran my model and evaluated it's coefficients, many traffic types won out as some of the biggest influences in the model. However, picking to bin at a lesser threshold included a traffic type with 247 sessions, as well as traffic types with 1000+ rows of data. What I would do if I continued from here on is include 5 distinct traffic types with 700+ sessions, and bin the rest under 'Other_Traffic', to see how the coefficients of the kept traffic types, as well as other variables are affected.

Another change I would make is exclude 'PageValues_log' as a feature and use 'has_page_value' instead. Both are highly correlated to Revenue and to each other- but 'has_page_value' being more interpretable would make explaining the effect of page values more easy (ie, sessions with page values had '#x' odds of leading to a purchase, instead of a less clear explanation on the lines of, 'a one-unit increase in log space leads to...").

Lastly, the VIF value for ExitRates was high, but I did not inspect the correlation between 'high_exit_rate' and 'ExitRates', which I would implement in a 3rd preprocessing notebook alongside the other changes above.

## Citation
Sakar, C. & Kastro, Y. (2018). Online Shoppers Purchasing Intention Dataset [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5F88Q.

## AI Use Disclosure
Claude was used to draft the Project Summary in this file.
