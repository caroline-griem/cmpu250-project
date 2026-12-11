# CMPU 250 \- AI Exposure and Employment Data Analysis Project

# Authors   
The authors of this project are Ashley Barmore, Caroline Griem, Ellah Shaphir, and Avery Owen-Lara. 

# Introduction and Motivation  
The rapid and continuous improvement of generative AI models begs the question: how will AI affect the U.S. workforce? Amid growing public fear that AI integration is contributing to employment, we seek to explore which occupations and demographic groups will be most impacted by AI. Using datasets from the U.S. Bureau of Labor Statistics (BLS), we analyze occupational data as it relates to AI Exposure, which is defined by the BLS as “how well the capabilities of the technology match the work performed by the occupation.” AI Exposure categories (Low, Moderate, High, Very High) should not necessarily be interpreted as a prediction of AI augmentation or automation.  

We are also motivated by how different methods of measuring AI exposure can produce substantially different conclusions, because findings on AI’s societal impact vary widely depending on who conducts such research and what they stand to gain from it, and these findings have real influence on government policy. 

# Datasets

* U.S. Bureau of Labor Statistics (BLS) Employment Projections (2022-32, 2023-33, 2024-34, and 2025-35)  
* Current Population Survey (CPS) Labor Force Statistics (2025)

A more in-depth description of our data can be found in the data folder. 

# Research Questions

1) How are different demographics (e.g., race, gender) affected by AI exposure? Are there significant relationships between demographic percentages and employment change?  
2) Does the BLS data reflect that relative AI exposure will have an impact on projected employment? What kinds of occupations are predicted to grow or decline?  
3) How do the BLS findings have a real-world impact? Who are the key impacted stakeholders?   
4) How do other agencies or countries predict how AI will affect labor statistics and workforce displacement? 

# Methods  
We used linear regression, ANOVAs, post-hoc t-tests, proportional odds logistic regression, and k-means clustering to assess our data driven RQs (1 and 2). 

To assess RQs 2 and 3, we conducted a literature review looking for critiques or responses to the BLS, using the keywords ‘BLS’, ‘AI task-exposure’, ‘AI exposure,’ and ‘AI job displacement’ in Google Scholar. We decided to reference research that was not institutionally funded by AI companies themselves. We also searched for White House Release statements that address the BLS, AI policy, and educational reform. Additionally, we searched for findings on how other countries predict that AI will affect the labor market.  

# Summary of Findings

* Having a higher percentage of female workers is associated with higher odds of higher AI exposure.  
* Having a higher percentage of Hispanic or Latino workers is associated with lower odds of higher AI exposure, and a slight decrease in employment.   
* Occupations with moderate AI exposure had a greater mean percentage of Black workers than those with High or Very High AI exposure.  
* Current employment (numeric) is a significant predictor of projected change in employment (percent, 2025-23).  
* Jobs in the Low Exposure category had a more negative mean employment change (percent) than Moderate and High exposure.   
* A group of lower wage jobs consisting mostly of manual labor and clerical work was associated with employment loss.  
* A small group of high wage jobs consisting solely of CEOs, pilots, and healthcare professionals was associated with employment stability. 

Please see our final report in the final\_report folder for findings related to RQs 2 and 3\. 

# Reproducing Our Analysis  
To reproduce all of our analysis, including EDA and results we chose not to include in our final report, download final\_project/Final\_Notebook\_(With\_EDA).ipynb.   
To reproduce only the analysis we used for the final report, download final\_project/Final\_Notebook\_(Final\_Analysis\_Only).ipynb. 

To run these notebooks, you will need to upload these files (available in the data folder):

* jobs\_demo.csv  
* ai\_job\_exposure.csv  
* soc\_structure\_2018.csv  
* bls\_2024\_occupations.csv  
* bls\_2023\_occupations.csv  
* bls\_2022\_occupations.csv

# Acknowledgments   
We are grateful to Professor Logan Stapleton, along with our peer reviewers Joselyn Xa-Chin, Nidhi Pandruvada, and Neal Cusumano, for feedback and guidance. 
