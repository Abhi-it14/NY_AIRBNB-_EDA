🌐 Airbnb Listings EDA Project | New York 2024
📌 Project Overview

Performed Exploratory Data Analysis (EDA) on 20,000+ Airbnb listings in New York to uncover pricing trends, customer preferences, and host behaviors. Utilized Pandas, NumPy, Matplotlib, and Seaborn for data cleaning, visualization, and insight generation.

🎯 Objectives

Analyze room types, pricing trends, and availability across neighborhoods.

Understand host behaviors and detect professional multi-listing hosts.

Identify and handle outliers to ensure accurate insights.

Provide data-driven recommendations for guests, hosts, and business stakeholders.

📂 Dataset

20,765 records | 22 features, including:

Listing Info → id, name, room_type

Host Details → host_name, host_id

Location Data → neighborhood_group, latitude, longitude

Key Metrics → price, availability_365, reviews_per_month

🛠 Project Workflow
1️⃣ Data Cleaning

Managed missing values in price, beds, and neighborhood.

Converted last_review into a datetime format for time-based analysis.

Capped price outliers above $1,000 to reduce skewness.

2️⃣ Exploratory Data Analysis (EDA)

Room Type Analysis → Entire homes/apartments dominate, while private rooms are budget-friendly.

Neighborhood Insights → Manhattan leads with highest prices, Brooklyn offers affordable options.

Price Trends → Most listings fall within $50–$300, defining the competitive pricing range.

Availability Patterns → High-availability listings have lower prices and more reviews.

Host Behavior → Detected professional hosts managing 5+ properties.

Review Patterns → Correlation observed between number of reviews, pricing, and availability.

3️⃣ Visualizations

📊 Bar Charts → Room types and neighborhood-wise distribution.

📈 Histograms & Boxplots → Price distribution and outlier detection.

🌡 Heatmaps → Correlations between price, reviews, and availability.

🔗 Pair Plots → Relationship analysis between multiple variables.

🔍 Key Insights

Pricing Strategy → Optimal pricing lies between $50–$300 for maximum occupancy.

Customer Segmentation →

Budget Travelers → Prefer private rooms.

Premium Guests → Choose entire homes/apartments.

Professional Hosting → Multiple-property hosts dominate high-revenue segments.

Seasonality Impact → Availability patterns suggest dynamic pricing models could maximize revenue.

🏁 Conclusion

This project converts raw Airbnb listing data into actionable insights for pricing strategies, customer segmentation, and inventory optimization. It highlights data analysis, visualization, and storytelling skills.