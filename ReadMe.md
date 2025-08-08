# Bank Customer Data Analysis

## Problem Statement

The bank wants to understand its customers better to improve retention and increase product usage. Using the dataset of customer demographics, finances, and engagement details, the goal is to find patterns and insights that explain customer behavior and help the bank make better decisions.

## Objectives

- Get customers informations.

- Examine and profile the data.

- Identifying trends and pattern in customer engagement, and highlighting potential areas for business improvement (e.g., customer retention or service optimization).

- Prepare visualization.

- Draw conculsions and recommendation.


## Data

The dataset folder contains two worksheets (Customer info and Account info) which was cleaned by merging the worksheets, checking and discovering (4) duplicates which were ignored as they were under the Surname column that was not needed for the analysis, filling up the null cells under Age column with its average (37.0) and changing Age data type to integer from float data type.

CustomerId: A unique identifier for each customer.

Surname: The customer's last name.

CreditScore: A numerical value representing the customer's credit score.

Geography: The country where the customer resides (France, Spain or Germany).

Gender: The customer's gender (Male or Female).

Age: The customer's age.

EstimatedSalary: The estimated salary of the customer.

Balance: The customer's account balance.

NumOfProducts: The number of bank products the customer uses (e.g., savings account, credit card).

HasCrCard: Whether the customer has a credit card (1 = yes, 0 = no).

Tenure: The number of years the customer has been with the bank.

IsActiveMember: Whether the customer is an active member (1 = yes, 0 = no).

Exited: Whether the customer has churned (1 = yes, 0 = no).

Age_Category: Categorizing customer age (less than 30 = young adult, 30-54 = middle aged adult, 55 and above = senior citizen).

CrScore_Category: categorizing customer credit score (less than 400 = low, 400-599 = medium, 600 and above = high).

Tenure_Category: categorizing customer tenure (less than 5 = low tenure, 5 - 7 = medium, 8 and above = high).

Salary_Category: categorizing customer estimated salary (less than 100,168 = low, 100,168 - 149,381 = medium, 149382 and above = high).

## Insights

- 20.37% customers already exit is low compared to 79.63% of retained customers which indicates engagement or product satisfaction.

- 736 customers (15%) with credit cards exited while 4416 customers with credit cards retained, which indicates limited issues with the credit cards.

- Less than 3% of customers with credit card use more than 2 products.

- Less than 4% of customers with high credit score using 3+ products may churn due to complexity or dissatisfaction.

- 1140 Female customers exited with (56%) compared to males.

- Middle Aged customers may be more likely to churn, or simply less committed.

- Inactive customers exit more (63.9%), Active engagement helps retention.

-  Newer customers are more likely to exit, suggesting onboarding experience is critical.

-  German customers has highest exit compared to Spain.

- Customers with low salary retain more, possibly they feel value in keeping funds in the account.

## Conclusions 

. Most customers (nearly 80%) stay, showing good overall satisfaction.

. Credit cards are not a major reason for customer exits.

. Few credit card users use more than two products.

. Some high credit score customers using many products still leave.

. More women than men are leaving.

. Middle-aged customers are more likely to leave.

. Inactive customers leave more often than active ones.

. New customers leave more, showing onboarding is important.

. More German customers leave than those from Spain.

. Lower-income customers tend to stay longer.

## Recommendation

- Improve onboarding for new customers to reduce early exits.

- Encourage customers to use more products.

- Make complex products easier to use for high-value customers.

- Understand why more women and middle-aged customers are leaving and address it.

- Engage inactive customers to keep them interested.

- Look into why German customers are leaving and adjust services.

- Continue to support loyal low-income customers with useful offers.
