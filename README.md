# E-commerce Customer Retention and Churn Prediction

This is my second data analyst project. In my first project I only looked at what already happened. In this project I also tried to find which customers may stop buying.

![Dashboard](images/churn_dashboard.png)

## Questions I tried to answer

1. Which customers give the most money?
2. Which good customers have stopped coming and should we try to bring back first?
3. Do new customers keep buying in the next months?
4. Can we guess which customers will stop buying?

## Data

I used Amazon US purchase data from 2019 and 2020. This data was collected by MIT researchers from people who shared their Amazon purchase history. It is not data given by Amazon.

- Total purchases: 485,370
- Total customers: 4,809
- Total money: $9,729,561.81
- Average money per purchase: $20.05
- Average purchases by one customer: 100.93

## Cleaning

I did the cleaning in Python using pandas in Google Colab.

- I gave short names to the columns.
- I changed the date column to a real date type.
- Quantity was in decimal type, so I changed it to whole numbers.
- Some rows had no state, title, category or product code. I wrote "Unknown" there instead of deleting the rows, because deleting them would remove money from the total.
- I made a new column: `total_amount = price x quantity`.
- I checked the data type of every column before starting the analysis.

## RFM segments

I divided customers into groups using three things:

- **Recency:** how many days ago they last bought
- **Frequency:** how many times they bought
- **Monetary:** how much money they spent

| Segment | Customers | Money | Meaning |
|---|---|---|---|
| Champions | 1,276 | about $5.61M | Buy often and spend the most |
| Loyal | 994 | about $2.16M | Buy again and again |
| At Risk | 615 | about $1.18M | Used to buy a lot, now not coming for about 38 days |
| Regular | 615 | about $0.32M | Buy sometimes |
| Lost | 1,309 | about $0.46M | Not seen for about 131 days |

Champions are only 26.5% of customers but they give about 58% of the money. At Risk customers are the first group the company should try to bring back.

## Cohort analysis

I grouped customers by the first month they appear in the data. Then I checked how many of them came back in the next months.

I found that the biggest drop comes in the first month. After that, the customers who stay keep coming back. So the first month is the most important time to keep a new customer.

## Churn model

First I had to decide what churn means. I took this rule: if a customer did not buy anything in October, November and December 2020, I marked that customer as churned.

To train the model I only used data from before 1 October 2020. I did this so the model does not see the future. This mistake is called data leakage.

Out of 4,749 customers, 564 were churned. That is 11.88%.

My first models showed about 88% accuracy, but they caught only 21 to 30% of the real churned customers. This is because most customers did not churn, so even a weak model looks good in accuracy.

My final model is Logistic Regression with balanced class weights. It caught 80.5% of churned customers in the test data, that is 91 out of 113. Some of its warnings were wrong, but I think missing a customer who is leaving is a bigger loss than a wrong warning.

The two most useful things for guessing churn were recency and frequency. In simple words, how long a customer has been away and how often they used to buy.

## Dashboard

I made a one page dashboard in Power BI. It shows churn rate, total money, total customers and average purchases per customer. There is a segment filter, two bar charts, a monthly purchases line chart and a segment table.

December was the biggest month in both years. There were 26,298 purchases in December 2019 and 33,554 in December 2020.

## Files in this project

- `notebook/ecommerce_customer_retention_churn.ipynb` - cleaning, analysis, RFM, cohort and model
- `data/customer_segments.csv` - segment of every customer
- `data/segment_summary.csv` - customers and money in every segment
- `data/cohort_retention.csv` - cohort table
- `data/churn_features.csv` - model data for every customer
- `images/churn_dashboard.png` - dashboard photo

The clean purchase file is very big, so I did not upload it here. The notebook downloads the data and cleans it again.

## Tools I used

Python, pandas, scikit-learn, Google Colab, Power BI and GitHub.

## Problems in this data

- This data came from people who agreed to share it, so it may not show all Amazon customers.
- A customer's first purchase in this data may not be their real first purchase. This is a big problem for January 2019 because the data starts from there.
- There were 3,909 duplicate rows. I kept them because there is no order id or order time, so I cannot know if they are real repeat purchases or mistakes.
- State means the shipping state. It may not be the customer's home state.
- Churn here only means no purchase for 90 days. Some of these customers may come back later.

