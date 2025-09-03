# 🌍 Geographically Weighted Random Forest (GWRF) Dashboard
## **Spatial Analysis of Childhood Vaccination Determinants in Kenya**

🔗 **Live Dashboard:** [View Here](https://bit.ly/3Qk33mw)  

---

## 📌 Project Overview  
This project applies **Geographically Weighted Random Forest (GWRF)**, an advanced spatial machine learning technique, to uncover the determinants of childhood vaccination uptake in Kenya. Using nationally representative **Kenya Demographic and Health Survey (KDHS 2022)** data, we explored how factors such as **maternal education, poverty, ethnicity, transport access, and residence type** influence vaccination rates—while accounting for **spatial heterogeneity** across Kenya’s 47 counties.  

The results are deployed in an **interactive dashboard** that allows users to:  
✅ Visualize county-level disparities in vaccination coverage  
✅ Explore spatial autocorrelation patterns  
✅ Investigate the importance of local determinants (e.g., transport, wealth, electricity, ethnicity)  
✅ Support **policy makers, public health practitioners, and researchers** in designing targeted interventions  

---

## 🚀 Motivation  
Vaccination remains one of the most cost-effective public health interventions, yet disparities persist in Kenya. Understanding *where* and *why* uptake is low is crucial to achieving equitable health outcomes. This project bridges **data science, geospatial analysis, and health research** to provide actionable insights that go beyond national averages—helping identify **localized barriers and opportunities**.  

---

## 🛠️ Methodology  
- **Data Source:** Kenya Demographic and Health Survey (2022)  
- **Target Variable:** Childhood vaccination status (fully vaccinated vs. not)  
- **Model:** Geographically Weighted Random Forest (GWRF)  
  - Captures **non-linear relationships**  
  - Accounts for **spatial non-stationarity**  
- **Evaluation Metrics:** Mean Squared Error (MSE), R², Moran’s I (spatial dependence)  
- **Deployment:** Interactive web app/dashboard  

---

## 📊 Key Insights  
- Significant **spatial disparities** in vaccination uptake exist between counties.  
- **Transport barriers** are critical in remote regions like Turkana.  
- **Socioeconomic inequalities** (wealth index, electricity access) strongly influence coverage.  
- **Ethnicity and religion** play an important but region-specific role.  
- Urban centers generally show higher vaccination rates, while **pockets of low coverage** remain in rural and marginalized communities.  

---

## 🌟 Features of the Dashboard  
- 🗺️ **Interactive Maps** – visualize vaccination disparities across Kenya.  
- 🔍 **Variable Importance** – explore what drives vaccination in different counties.  
- 📈 **Global vs. Local Insights** – compare nationwide vs. county-level determinants.  
- 🧭 **Spatial Autocorrelation** – detect clustering patterns of low or high coverage.  

---

## 👥 Authors  
- **Dave Bryson Mang’o**  
- **Susan Muthoni Mutwiri**  

Supervised by: **Dr. Boniface Malenje**  

---

## 🙌 Acknowledgments  
- **Kenya National Bureau of Statistics (KNBS)** for KDHS data  
- **Jomo Kenyatta University of Agriculture and Technology (JKUAT)** – Department of Statistics and Actuarial Sciences  
- Open-source communities for R, Python, and spatial ML tools  

---

## 📢 Contributing  
Contributions are welcome! Whether it’s **improving the code, adding visualizations, or extending analysis to other health outcomes**, feel free to fork the repo and open a pull request.  

---

## 📜 License  
This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.  
