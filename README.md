# OLA DASHBOARD

# Project Overview
    This project appears to be an Ola Rides Data Analysis Dashboard built to track performance metrics 
    
    such as rides, revenue, ratings, popular routes, and payment methods.

# Dashboard Overview
<img width="1134" height="617" alt="Screenshot 2025-09-28 084118" src="https://github.com/user-attachments/assets/6ad26f2b-aece-4572-b25b-ba51e50bb935" />

# Project Objective
    Understand customer and driver behavior.
    
    Identify revenue and ride trends.
    
    Highlight top-performing routes and locations.
    
    Detect areas needing improvement (ratings, payments, etc.).
# Tech Stack
    Python
    
    Streamlit – interactive UI & dashboard
    
    Pandas – data transformation & handling

    Matplotlib (optional for charts)
    
    Power BI

    Excel

    MySQL

# Data Transformation and Manupulation
    Get data through csv files
    
    load data into ETL for data transformation and manupulation
    
    after transformation load into MySQL database for sql analysis
    
    get data from MySQl database to python for data visualization by help of streamlit.

# Data Metrics covered:
    Total Rides: 60K
    
    Booking Values: 33M
    
    Average Customer Rating: 2.48
    
    Average Driver Rating: 2.48
    
    Top Drop Locations (rides count)
    
    Top Pickup Locations (distance, value, ratings)
    
    Daily ride trends
    
    Payment method distribution
    
# Insights from the Dashboard
    High-level KPIs
    
    60K rides generated a total of 33M in booking value.
    
    Avg. Customer Rating = 2.48 and Avg. Driver Rating = 2.48 → both are very low (out of 5). This is a red flag.

# Top Drop Locations
    Most rides dropped at Mysore Road (1268), Hebbal (1256), BTM Layout (1253).
    
    Top 10 drop locations are almost similar in ride volume (~1220–1268), suggesting demand spread across major Bangalore areas.

# Pickup Locations (Ride Distance, Booking Value & Ratings)
    Highest Booking Value: Jayanagar (562.92), Varthur (551.99).
    
    Highest Ride Distance: Whitefield (14.8 km).
    
    Highest Customer Rating: Koramangala (2.56), Jayanagar (2.55).
    
    Lowest Rating: Whitefield (2.47).
    
    Observation: Longer distance rides (Whitefield, Varthur) don’t necessarily mean higher ratings → 
    
    possible dissatisfaction in long routes (traffic, cost).

# Rides per Day

    Daily rides range between 1800–2022 rides/day.
    
    Peak day: 2022 rides.
    
    Lowest day: 1804 rides.

#### Observation: Stable demand, but fluctuations suggest weekday-weekend variations or external factors (weather, traffic, events).

## Payment Method

    Cash = 33K rides (54.68%)
    
    UPI = 24K rides (40.54%)
    
    Credit Card = 2K rides (3.8%)

#### Observation: Heavy reliance on Cash. Low penetration of Credit Cards. UPI adoption is strong but still less than cash.

# Problems & Solutions
### Problem 1: Very Low Ratings (2.48/5)
    
    Both customer and driver ratings are poor.
    
    Dissatisfaction exists on both sides.
    
    Possible Reasons:
    
    Long waiting times, traffic delays, driver behavior, ride cancellations, fare issues.
    
    Drivers may also be unhappy with incentives or customer behavior.
    
#### Solutions:
    
    Implement driver & customer feedback analysis (NLP on reviews).
    
    Training sessions for drivers (behavior, punctuality).
    
    Fair incentive schemes.
    
    Improve app algorithms to reduce wait times and cancellations.
    
### Problem 2: High Cash Dependency (55%)
    
    Cash leads to settlement delays, fraud risk, and operational inefficiency.
    
#### Solutions:
    
    Encourage digital payments by offering discounts, cashback, or reward points.
    
    Educate drivers to accept UPI/card payments.
    
    App-level nudges (“Pay with UPI and get ₹20 off”).
    
### Problem 3: Uneven Ratings by Location
    
    Whitefield (2.47) is the worst despite highest distance rides.
    
    Koramangala (2.56) & Jayanagar (2.55) have relatively better ratings.
    
#### Solutions:
    
    Investigate location-specific issues (traffic jams, surge pricing, late-night availability).
    
    Provide location-specific incentives for drivers.
    
### Problem 5: Customer Retention
    
    Low ratings indicate risk of losing customers.
    
#### Solutions:
    
    Loyalty programs (discounts for repeat rides).
    
    Personalized offers (based on pickup-drop pattern).
    
    Improve ride comfort (music, cleanliness ratings).
    
# Final Takeaway
    
    This project gives critical insights into Ola’s ride operations:
    
    Ola generates strong revenue (33M from 60K rides).
    
    Customer & driver satisfaction is very low (2.48 avg rating).
    
    Cash is still the dominant payment method, a challenge for digital-first growth.
    
    Certain areas (Whitefield, Varthur) need urgent attention to improve ratings.
    
    Demand is stable but fluctuating daily, requiring predictive analysis.
