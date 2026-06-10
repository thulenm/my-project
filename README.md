**Case Scenario**: Following an acquisition, a company has been closing several branches across France as a result of a headcount reduction scheme. 

**The Problem**: However, in France, we cannot just fire employees after an acquisition. The process involved the termination of certain employee contracts and the implementation of compensation packages for affected staff ( a Rupture Conventionnelle Collective (RCC) is a negotiated agreement allowing companies to voluntarily reduce staff numbers collectively without resorting to redundancy). 

**The Purpose**: The project aims at using analytics to predict acceptance probabilities of each individual of the Lyon branch, and optimize which groups of employees to offer RCC, using predicted probabilities. 

**The Methodology**: Using a historical dataset containing employee profiles and attrition outcomes from a previous branch, the following steps were carried out: 
1. Develop a predictive model that identifies employees who are most likely to leave after being offered RCC.
2. The model will be applied to a new branch (Lyon dataset) to estimate attrition risk, enabling the company to plan compensation and retention strategies more effectively.
3. Perform clustering analysis to divide Lyon employees to different groups for optimization

Two datasets were provided by the lecturer, in which dataset 1 contained list of employees, demographics and attrition status. Dataset 2 is list of employees and demographics of suggested closure. 
employee_attrition_previous_closure.csv: dataset 1
employee_attrition_lyon.csv: dataset 2 

