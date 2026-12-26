# Marketing Performance Analysis Dashboard

## Overview
An interactive Power BI dashboard that analyzes the performance of 10K marketing campaigns across Facebook, Snapchat, TikTok, and Instagram from 2022 to 2025. It covers budget efficiency, pricing and promotions, customers and subscriptions, and time trends. The goal is to show which platforms, budgets, prices, and discounts generate the best return and where marketing spend is wasted.


## Business Questions
1. How much revenue and profit do marketing campaigns generate, and how has this changed from 2022 to 2025?
2. Which platforms and keywords drive the most revenue and the best conversion rates?
3. Does a bigger campaign budget lead to more revenue, and how many campaigns fail to break even?
4. How do bundle prices and discount levels affect revenue and customer satisfaction?
5. Which subscription tiers and subscription lengths generate the most revenue and satisfaction?
6. Which days and months produce the highest revenue?

## Data
- Source: Marketing and product performance dataset (fictional company)
- Period: 2022 to 2025
- Scale: 10K campaigns, 25M clicks, 5M conversions, and 1M units sold
- Platforms: Facebook, Snapchat, TikTok, Instagram
- Keywords: Affordable, Innovative, Durable, Stylish
- Subscription tiers: Basic, Standard, Premium
- Data model: a campaign-level table (marketing_and_product_performance) enriched with calculated columns, plus a dedicated Measures Table
- Calculated columns: Break-even Status, Budget Band, Bundle Price Band, Discount Band, Subscription Length Band, Day Name, and Day Number
- Measures: Total Budget, Total Revenue, Profit, Total Clicks, Total Conversions, Total Units, Conversion Rate, Cost Per Click, Cost Per Conversion, Revenue Per Click, Revenue Per Conversion, ROAS, Average ROI, Average Revenue, Average Satisfaction, Life Time Value, High ROI Campaigns, No of Campaigns, No of Campaigns under breakeven, Campaigns with revenue below budget, and % Campaigns with revenue below budget

## Dashboard Pages

### 1. Home Page
A cover page with the dashboard title and navigation buttons to all pages.

![Home Page](images/Home_Page.png)

### 2. Overview
KPI cards for Total Budget, Total Revenue, Total Profit, Total Clicks, Total Conversions, Conversion Rate, Cost Per Click, Total Units, Number of Campaigns, and the percentage of campaigns below budget, plus revenue versus budget by year.

![Overview](images/Overview.png)

### 3. Platform and Keyword Performance
Revenue and budget by platform, number of campaigns by platform, conversion rate by platform, and revenue by keyword, with a Budget Band slicer.

![Platform and Keyword Performance](images/Platform_and_Keyword_Performance.png)

### 4. Budget Efficiency
Revenue, budget, and average revenue by budget band, a budget versus revenue scatter plot for each campaign, and the number of campaigns under break-even by budget band, with a Break-even Status slicer.

![Budget Efficiency](images/Budget_Efficiency.png)

### 5. Pricing and Promotions
Revenue by bundle price band and discount band, average revenue by platform, and average satisfaction by discount band, with a Bundle Price Band slicer.

![Pricing and Promotions](images/Pricing_and_Promotions.png)

### 6. Customers and Subscriptions
Average satisfaction by subscription tier and platform, revenue by subscription tier and subscription length band, and the number of campaigns by tier, with a Subscription Length Band slicer.

![Customers and Subscriptions](images/Customers_and_Subscribtions.png)

### 7. Time Trends
Revenue by day of the week, by month and quarter, and by year, with a Day Name slicer.

![Time Trends](images/Time_Trends.png)

## Key Findings

### Overall performance
- Campaigns spent 252.64M and generated 500.39M in revenue and 247.75M in profit, about 1.98 in revenue for every 1 spent and a profit equal to roughly 49.5% of revenue.
- The 25M clicks produced 5M conversions, a 20.10% conversion rate, at a cost per click of 10.18.
- Revenue was stable from 2022 to 2024 (125.5M, 124.9M, 130.3M) and then dropped 8.2% to 119.6M in 2025, even though budget fell only about 6% (66M to 62M). Revenue per unit of budget slipped from about 2.03 in 2022 to 1.93 in 2025.
- 25.06% of campaigns (about 2,500) earn less revenue than their budget.

### Platforms and keywords
- Facebook dominates with 391.17M in revenue (about 78% of the total) and 7.8K campaigns. Snapchat follows with 76.64M, while TikTok (17.46M) and Instagram (15.13M) are small.
- Instagram is the most efficient platform despite its size. It has the highest return (about 2.09 in revenue per 1 spent), the highest conversion rate (21.84%), and the highest average revenue per campaign (52K), with only 0.3K campaigns.
- Snapchat has the lowest return (about 1.96), and its conversion rate (19.98%) and average revenue per campaign (49K) are among the lowest.
- Conversion rates are close across platforms (19.93% to 21.84%), so the real differences come from scale and cost.
- The Affordable keyword leads with 130.35M in revenue, followed by Innovative (125.58M), Durable (122.26M), and Stylish (122.2M). Affordable beats Stylish by about 7%.

### Budget efficiency
- A bigger budget does not bring more revenue. Every budget band earns between 96M and 103M in revenue, and the average revenue per campaign stays at 49K to 51K in all bands.
- Under 10K campaigns use only about 4% of the total budget (9.99M) yet generate about 19% of revenue (96.43M), a return of about 9.65 per 1 spent.
- 40k-50k campaigns use about 37% of the budget (93.11M) but generate only 20% of revenue (101.4M), a return of about 1.09 per 1 spent, close to break-even.
- The break-even problem grows with budget: 986 campaigns in the 40k-50k band fall below break-even, then 669 in 30k-40k, 508 in 20k-30k, 272 in 10k-20k, and only 71 under 10K.
- The 10k-20k band is the sweet spot with the highest revenue (103.16M) on a small budget (30.26M), a return of about 3.4 per 1 spent.

### Pricing and promotions
- Bundles priced under 100 are the weak spot, with 53M in revenue, less than half of any other price band. The other four bands earn 109M to 114M each, led by 200-300 (114M).
- Discounts do not drive revenue. All six discount bands earn between 81M and 85M, and the deepest discounts (60-69%) produce the lowest revenue (81M).
- Satisfaction peaks at the 40-49% discount band (2.56) and is lowest at 60-69% (2.45), against an overall average of 2.50.
- Average revenue per campaign is similar across platforms (49K to 52K).

### Customers and subscriptions
- Basic subscribers generate the most revenue (171M) and the most campaigns (34.16%), ahead of Standard and Premium (165M each). Premium customers do not generate more than Standard.
- Revenue falls for the longest subscriptions: 31-35 months brings 73M, about 16% less than 7-12 months (87M). The other length bands earn 83M to 87M.
- Satisfaction depends on the tier and platform combination. Standard on TikTok scores highest (2.67) and Premium on Instagram follows (2.61), while Premium on TikTok scores lowest (2.40) and Basic on TikTok follows (2.43).

### Time trends
- Friday is the strongest day (74.87M), about 10% above the weakest day, Tuesday (68.26M). Sunday (72.7M) and Monday (72.55M) follow.
- May is the peak month (45.2M) and February the lowest (38.6M), a gap of about 17%. Other strong months are June (43.6M), October (43.6M), and August (42.9M).
- Q2 is the strongest quarter (130.3M) and Q1 the weakest (120.9M).

## Recommendations
1. Reallocate budget toward smaller campaigns. Average revenue per campaign is about 50K whatever the budget, so large budgets add cost without adding revenue. Set a ceiling for campaign budgets, require approval for campaigns above 30K, and shift spend toward the under 10K and 10k-20k bands. Validate the shift with controlled tests before scaling.
2. Build an early-warning system for break-even. With 25.06% of campaigns losing money, set stop-loss rules that pause or reduce campaigns trailing their budget after a set period, and score new campaigns by budget band and platform before launch. Prioritize the 40k-50k and 30k-40k bands, which hold about two-thirds of the unprofitable campaigns.
3. Reduce dependence on Facebook and test Instagram. Facebook accounts for about 78% of revenue and budget, which is a concentration risk. Instagram has the best return (about 2.09), conversion rate (21.84%), and revenue per campaign (52K), so run incremental budget tests there and scale only if the results hold.
4. Rethink the discount strategy. Revenue is flat across discount bands, and deep discounts (60-69%) give the lowest revenue and satisfaction. Cut deep discounts and focus on the 20-49% range, where revenue and satisfaction are highest.
5. Restructure low-priced bundles. Bundles under 100 earn less than half of other bands. Combine them into higher-value bundles, use them as entry offers with upsells, or reduce their marketing spend, and put more weight on the 100-300 bundles that bring in about 227M.
6. Lead with the Affordable message. It earns the most revenue (130.35M), but the gaps between keywords are small, so A/B test Stylish and Durable creative before changing the whole messaging.
7. Align spend with seasonality and weekdays. Increase budgets in May, Q2, and October, and add promotions to counter February and September. Shift budget toward Friday through Monday, and design specific offers to lift Tuesday and Wednesday.
8. Investigate the 2025 decline. Revenue dropped 8.2% and returns slipped each year. Audit creative fatigue, audience saturation, and bidding, and refresh the campaigns that lost performance.
9. Redesign the subscription offer. Premium earns no more than Standard, so review the Premium value proposition and pricing. Launch a retention program for customers in the 31-35 month band, where revenue falls about 16%, and tailor offers by platform and tier, since satisfaction ranges from 2.40 to 2.67.
10. Make efficiency metrics part of regular reporting. Track ROAS, ROI, and break-even rate by platform and budget band monthly, and set minimum targets so underperforming campaigns are caught early.

## Tools Used
- Power BI (data modeling, DAX measures, calculated columns, interactive dashboard design)
- Power Query (data cleaning and transformation)
- Excel and CSV (source data)
