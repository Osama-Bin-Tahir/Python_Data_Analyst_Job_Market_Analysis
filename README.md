# 📊 Data Analyst Job Market Analysis Using Python  

Welcome to this **Python-powered exploration of the US data analyst job market**! 🚀  

This project dives deep into **skills, demand, and salaries** to uncover which skills can give data analysts the **best opportunities for career growth**. Using real job data, I analyzed trends across the year, identified high-paying skills, and highlighted the skills most sought after by employers.  

The dataset comes from [Luke Barousse's Python Course](https://lukebarousse.com/python), featuring detailed information on **job titles, salaries, locations, and required skills**. Through Python and advanced visualization techniques, this project reveals actionable insights for anyone looking to **maximize their career potential in data analytics**.  

Whether you’re a beginner data analyst, a career shifter, or a Python enthusiast, this project showcases how **data-driven insights can guide smarter career decisions**. 📈💼

---

# 🎯 Project Goals  

This project answers the following key questions:  

1. What are the **most in-demand skills** for the top 3 most popular data roles?  
2. How are **in-demand skills trending** for Data Analysts in 2023?  
3. Which jobs and skills **offer the highest salaries** for Data Analysts?  
4. What are the **most optimal skills** for Data Analysts — high-paying and high-demand combined?  

---

# 🛠 Tools and Technologies  

I leveraged several tools to perform a thorough and professional analysis:  

- **Python** – Core programming language for analysis and visualization.  
- **Libraries:**  
    - **Pandas** – Data cleaning and manipulation.  
    - **Matplotlib** – Base visualizations.  
    - **Seaborn** – Advanced, professional plotting.  
- **Jupyter Notebook** – Documentation, experimentation, and step-by-step analysis.  
- **Visual Studio Code** – Code execution and organization.  
- **Git & GitHub** – Version control, sharing, and showcasing the project.  

---

# 🧹 Data Preparation  

To ensure accurate results, I performed extensive data cleaning:  

1. Imported the dataset and checked for inconsistencies.  
2. Filtered the data to focus on **U.S.-based job postings**.  
3. Exploded skill lists to analyze skills individually.  
4. Calculated key metrics like **skill count, skill percent**, and **median salary**.  

These steps ensured that all visualizations and insights were based on **clean, reliable data**.  

---

# 📈 Analysis and Insights  

## 1️⃣ Most In-Demand Skills for Top Data Roles  

I identified the **top 3 popular roles** (Data Analyst, Data Scientist, Data Engineer) and analyzed the **top 5 skills** for each.  

View detailed steps here: [2_Skill_Demand](2_Skill_Demand.ipynb)  

### Visualization  

![Likelihood of Skills Requested in the US Job Postings](images/Likelihood_of_Skills_Requested_in_US_Job_Postings.png)  

*Bar chart visualizing the frequency of top skills requested for each role.*  

### Key Insights  

- **SQL** is the most requested skill for Data Analysts and Data Engineers.  
- **Python** is essential for Data Engineers, Data Scientists, and Analysts.  
- Data Engineers often require more specialized technical skills like **AWS, Spark, and Azure**, while Analysts rely on foundational tools like **Excel and Tableau**.  

---

## 2️⃣ Trending Skills for Data Analysts in 2023  

I tracked **Data Analyst skills over time** to identify trends by month for 2023.  

View notebook: [3_Skills_Trend](3_Skills_Trend.ipynb)  

### Visualization  

![Trending Top Skills for Data Analysts in the US](images/Trending_Top_Skills_for_Data_Analysts_in_the_US.png)  

*Line chart showing monthly skill trends.*  

### Key Insights  

- **SQL** remains consistently high in demand but slightly declines toward year-end.  
- **Excel** saw a sharp increase in demand in the latter part of the year.  
- Skills like **Python** and **Tableau** are stable and essential, while **Power BI** shows slow growth.  

---

## 3️⃣ Salary Analysis for Data Analyst Jobs  

I analyzed **median salaries** across common data roles to understand which skills and roles offer higher pay.  

View notebook: [4_Salary_Analysis](4_Salary_Analysis.ipynb)  

### Visualization  

![Salary Distributions of Data Jobs in the US](images/Salary_Distributions_of_Data_Jobs_in_the_US.png)  

*Box plot showing salary distribution for top data roles.*  

### Key Insights  

- Senior roles like **Senior Data Scientist** and **Senior Data Engineer** have the highest salary potential (~$500K).  
- **Data Analyst** roles are more consistent with fewer outliers.  
- Salary increases with **seniority and specialization**, reflecting industry valuation of experience and technical expertise.  

### Highest Paid vs Most In-Demand Skills  

![Highest Paid vs Most in Demand](/images/Highest_Paid_and_Most_In_Demand_Skills_for_Data_Analysts_in_the_US.png)  

### Key Insights  

- Specialized skills like **GitLab, dplyr, and Bitbucket** command high salaries (~$200K).
- Foundational skills (**Excel, SQL, PowerPoint**) are most demanded but pay less. 
- Data Analysts should balance **high-demand foundational skills** with **high-paying specialized skills** for career growth.

## 4️⃣ Optimal Skills for Data Analysts 

I identified the skills that are **both high-paying and highly demanded** using a scatter plot of **median salary vs skill demand.**

View notebook: [5_Optimal_Skills](5_Optimal_Skills.ipynb)  

### Visualization  

![Salary Distributions of Data Jobs in the US](/images/Most_Optimal_Skills_for_Data_Analysts_in_the_US.png)

### Key Insights  

- Oracle has the highest median salary (~$97K) but lower prevalence.
- Excel, SQL, Python, Tableau provide balance: moderately high pay and broad demand.
- Focusing on both demand and pay helps prioritize skills for career advancement.

## 💡 Key Learnings
- Advanced Python Techniques: Pandas, Matplotlib, Seaborn, and adjustText enhanced data exploration.
- Data Cleaning Matters: Preprocessing was essential to maintain reliable insights.
- Strategic Career Planning: Understanding the relationship between skill demand and salary informs smarter learning choices.

## 🔍 Insights & Takeaways
- Demand vs Pay: High-demand skills are not always the highest paying.
- Specialized Skills Pay More: Skills like Oracle and Python for advanced roles command higher salaries.
- Trends Change: Keeping up with market trends ensures competitive advantage.

## ⚠ Challenges
- Handling missing or inconsistent data required careful cleaning.
- Balancing clarity in visualization vs information richness was tricky.
- Prioritizing depth vs breadth in analysis to maintain focus and readability.

## 🏁 Conclusion
This project provided a comprehensive view of the U.S. data analyst job market, highlighting which skills are essential, lucrative, and trending. These insights guide learning priorities and career development strategies, helping aspiring data analysts make informed decisions.