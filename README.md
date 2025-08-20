# Customer Segmentation using Machine Learning  

This project applies **unsupervised learning techniques** to segment customers based on demographic details, service usage, and billing attributes. The workflow includes preprocessing, dimensionality reduction, clustering with KMeans, and evaluation using silhouette analysis.  

---

## 🔗 Dataset Attributes  
1. **Customer’s ID** – unique identifier for each customer  
2. **Gender** – gender of the individual  
3. **Birth Date** – the birth date of the individual  
4. **Married** – whether the customer is married (yes/no)  
5. **Dependents** – whether the customer has dependents (yes/no)  
6. **Number of Dependents** – count of dependents  
7. **Country** – customer’s country  
8. **City** – customer’s city of residence  
9. **Number of Referrals** – total referrals made by the customer  
10. **Tenure in Months** – total duration as a customer (months)  
11. **Avg Monthly Long Distance Charges** – average monthly long-distance charges (USD)  
12. **Internet Service** – whether the customer subscribes to internet service  
13. **Internet Type** – type of internet service used  
14. **Avg Monthly GB Download** – average download usage (GB)  
15. **Premium Tech Support** – subscription to premium tech support (yes/no)  
16. **Streaming Movies** – subscription to movie streaming services (yes/no)  
17. **Streaming Music** – subscription to music streaming services (yes/no)  
18. **Contract** – contract type by duration  
19. **Paperless Billing** – whether billing is paperless (yes/no)  
20. **Payment Method** – payment method used by the customer  
21. **Monthly Charge** – average monthly charge (USD)  
22. **Total Refunds** – total refunds given to the customer  
23. **Satisfaction Score** – satisfaction score provided by the customer  

---

## 🔧 Features  

### Data Preprocessing  
- Handling missing values and inconsistencies  
- Encoding categorical variables using **OrdinalEncoder** and **OneHotEncoder**  
- Feature scaling with **StandardScaler** and **MinMaxScaler**  

### Dimensionality Reduction  
- Applied **Principal Component Analysis (PCA)** to reduce dimensionality and visualize clusters  

### Clustering Model  
- **KMeans clustering** for customer segmentation  
- Cluster evaluation using **Silhouette Score** and **Silhouette Samples**  


### Visualization  
- Cluster distribution plots using Matplotlib & Seaborn  
- PCA scatter plots for cluster visualization  
- Silhouette plots for cluster quality analysis  

---

## 🧠 Concepts Used  
- Unsupervised learning with **KMeans**  
- **PCA** for dimensionality reduction and visualization  
- Data preprocessing & encoding for mixed categorical/numerical datasets  
- Cluster evaluation using **Silhouette Score**  
- Customer segmentation for business insights  

---
