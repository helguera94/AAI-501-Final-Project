
# Online Shoppers Purchasing Intention
This project is a part of the AAI-501 course in the Applied Artificial Intelligence Program at the
University of San Diego (USD).

-- Project Status: [Completed]

## Project Intro/Objective

The main purpose of this project is to determine whether browsing behaviors are different across visitor groups and which factors influence purchasing decisions. Through exploratory data analysis, clustering, classification, and regression, we aim to identify browsing patterns across visitor groups, predict whether a browsing session will result in a purchase, and examine the factors associated with the average time visitors spend on product-related pages. 

The potential impact of this project is that a business can better understand its customers' browsing behaviors and purchasing decisions. This understanding could help it develop targeted marketing strategies to increase sales.


## Team Members
- James Famodimu
- Matthew Olivo 
- Jennifer Helguera

## Methods Used
- Descriptive Statistics
- Box Plot
- Scatter Plot
- Distribution Analysis
- Correlation Analysis
- K-means
- Gaussian Mixture Model
- Principal Component Analysis
- Logistic Regression
- Random Forest
- Dummy Classifier
- Linear Regression
- Mean Baseline
## Technologies
- Python
- Jupyter Notebook


# Project Description
The Online Shoppers Purchasing Intention dataset contains information about 12,330 online browsing sessions. Each observation contains 18 attributes, of which 10 are numerical and 8 are categorical. For our analysis, we use Revenue as our target variable to determine whether a browsing session results in a purchase. 

** Dataset Source: ** [Online Shoppers Purchasing Intention Dataset](https://archive.ics.uci.edu/dataset/468/online+shoppers+purchasing+intention+dataset)

### Research Questions

 1. How do browsing behaviors differ across visitor groups, and which factors influence purchasing decisions?
 2. How does the time visitors spend on product pages differ across regions, and how does this relate to their purchasing behavior?

### Data Dictionary

| Variable | Type | Description |
| --- | --- | ---|
| Administrative | Integer | Number of administrative  pages (account, login,  checkout) visited in the session |
| Administrative_Duration | Numeric (seconds) | Total time spent on administrative pages |
| Informational | Integer | Number of informational pages (about, contact, policies) visited |
| Informational_Duration | Numeric (seconds) | Total time spent on informational pages |
| ProductRelated | Integer | Number of product pages visited |
| ProductRelated_Duration | Numeric (seconds) | Total time spent on product pages |
| BounceRates | Numeric (0 - 0.2) | Google Analytics: average share of visitors who entered on the pages visited and left without another request |
| ExitRates | Numeric (0 - 0.2) | Google Analytics: average share of pageviews of the pages visited that were the last in a session |
| PageValues | Numeric | Google Analytics: average value of the pages visited, based on pages viewed before completed transactions |
| SpecialDay | Numeric (0 - 1) | Closeness of the visit date to a special day such as Mother’s Day | 
| Month | Categorical (10 values) | Month of the visit; January and April are absent |
| OperatingSystems | Categorical (integer code) | Visitor’s operating system, anonymised |
| Browser | Categorical (integer code) | Visitor’s browser, anonymised |
| Region | Categorical (integer code, 1–9) | Visitor’s region, anonymised |
| TrafficType | Categorical (integer code) | Source that brought the visitor (banner, SMS), anonymised |
| VisitorType | Categorical | Returning visitor, new visitor |
| Weekend | Boolean | Whether the visit was on a weekend |
| Revenue | Boolean (target) | Whether the session ended in a purchase |

We used exploratory data analysis to examine missing values, duplicates, zero values, potential outliers, feature distributions, and correlations. We used clustering to identify visitor groups with similar browsing behaviors, classification to predict whether a browsing session resulted in a purchase, and regression to predict the average time visitors spend on product-related pages.



