Throughout our data analysis, many separate dataframes were created in order to conduct separate analyses. We also began with many datasets in order to assess different researcher questions. As such, our full analysis contains many datasets. Our codebook includes all datasets which appear in the directory after running the full code. Many of these are initial datasets required to run the code, and others are cleaned versions which are then downloaded. For ease of understanding the many different datasets, we listed all variables that are in any dataset and then stated which datasets contain that variable. We also list the source for each variable, and whether it was used in our final analysis. 

Dataset sources: 

* U.S. Bureau of Labor Statistics (BLS) Employment Projections (2022-32, 2023-33, 2024-34, and 2025-35)  
  * Developed using the BLS Occupational Employment and Wage Statistics (OEWS) survey, the Current Employment Statistics (CES) survey, and the monthly Current Population Survey (CPS)  
* BLS CPS Labor Force Statistics (2025)  
* BLS OWES Major Groups   
  * Not used in the final project. 

| Raw dataset | Number of observations | Source |
| :---- | :---- | :---- |
| ai\_job\_exposure.csv | 836 | BLS Employment Projections (2025-35)  |
| bls\_2022\_occupations.csv | 23 | BLS Employment Projections (2022-32) |
| bls\_2023\_occupations.csv | 23 | BLS Employment Projections (2023-33) |
| bls\_2024\_occupations.csv | 23 | BLS Employment Projections (2024-34) |
| soc\_structure\_2018.csv | 1447 | BLS OWES Major Groups |

Cleaned/edited datasets:

* ai\_jobs\_clean.csv \- 812 observations  
* joint\_data.csv \- 271 observations  
* major\_soc\_df.csv \- 867 observations

| Column name | Meaning | Values, if applicable | Dataset(s) with this variable | Source | Used for analysis in the final project? |
| :---- | :---- | :---- | :---- | :---- | :---- |
| Occupation | Name of occupation | An occupation, e.g. ‘Legislator’ | ai\_job\_exposure.csv ai\_jobs\_clean.csv bls\_2022\_occupations.csv bls\_2023\_occupations.csv bls\_2024\_occupations.csv jobs\_demo.csv joint\_data.csv major\_soc\_df.csv soc\_structure\_2018.csv | BLS Employment Projections | Yes |
| Employment, 2025 | Number of nationally employed individuals (in thousands) within each category |  | ai\_job\_exposure.csv ai\_jobs\_clean.csv joint\_data.csv | BLS Employment Projections (2025-35) | Yes |
| Employment, 2035 | Number of projected employed individuals (in thousands) within each category |  | ai\_job\_exposure.csv ai\_jobs\_clean.csv joint\_data.csv | BLS Employment Projections (2025-35) | Yes |
| Employment change, numeric, 2025-35 | Number of individuals changed per occupation type  from 2025 and 2035 projected employment  |  | ai\_job\_exposure.csv ai\_jobs\_clean.csv joint\_data.csv  | BLS Employment Projections (2025-35) | Yes |
| Employment change, percent, 2025-35 | Employment change percentage comparing 2025 and 2035 projected employment  |  | ai\_job\_exposure.csv ai\_jobs\_clean.csv joint\_data.csv | BLS Employment Projections (2025-35) | Yes |
| Percent self-employed, 2025 | Percentage of self-employed workers in 2025  |  | ai\_job\_exposure.csv ai\_jobs\_clean.csv joint\_data.csv | BLS Employment Projections (2025-35) | No |
| Occupational openings, 2025-35, annual average | Projected number of job openings for workers entering the occupation per year, on average.  |  | ai\_job\_exposure.csv ai\_jobs\_clean.csv joint\_data.csv | BLS Employment Projections (2025-35) | No |
| Median annual wage, dollars, 2025 | The median annual wage in 2025 for each occupation.  |  | ai\_job\_exposure.csv ai\_jobs\_clean.csv joint\_data.csv | OWES | Yes |
| Typical education | Degree Type  | 0 \- No formal educational credential 1 \- High school diploma or equivalent 2 \- Some college, no degree 3 \- Associate’s degree 4 \- Postsecondary nondegree award 5 \- Bachelor’s Degree  6 \- Master’s Degree  7 \- Doctoral or professional degree | ai\_job\_exposure.csv ai\_jobs\_clean.csv joint\_data.csv | American Community Survey (ACS), Occupational Information Network (O\*NET), National Center for Education Statistics (NCES) | Yes |
| Related work experience | Work experience related to occupation type  | 1 \- 5 years or more  2 \- Less than 5 years  3 \- None  | ai\_job\_exposure.csv ai\_jobs\_clean.csv joint\_data.csv | ACS, O\*NET, NCES | Yes |
| Typical on-the-job training | Degree of training per occupation type  | 0 \- None 1 \- Short-term on-the-job training  2 \- Moderate-term on-the-job training 3 \- Long-term on-the-job training 4 \- Internship/residency | ai\_job\_exposure.csv ai\_jobs\_clean.csv joint\_data.csv | ACS, O\*NET, NCES |  |
| Relative AI exposure | Relative AI exposure per occupation  | 0 \- Low 1 \- Moderate 2 \- High 3 \- Very High | ai\_job\_exposure.csv ai\_jobs\_clean.csv joint\_data.csv | 5 external academic papers combined by BLS | Yes |
| Total Employed | How many individuals are employed by occupation based on the demographic dataset |  | jobs\_demo.csv joint\_data.csv  | BLS CPS Labor Force Statistics (2025) | Yes |
| Women | Percentage of women in each occupation type  |  | jobs\_demo.csv joint\_data.csv | BLS CPS Labor Force Statistics (2025) | Yes  |
| White | Percentage of White individuals |  | jobs\_demo.csv joint\_data.csv | BLS CPS Labor Force Statistics (2025) | Yes |
| Black or African American | Percentage of Black or African-American individuals  |  | jobs\_demo.csv joint\_data.csv | BLS CPS Labor Force Statistics (2025) | Yes |
| Asian | Percentage of Asian  individuals  |  | jobs\_demo.csv joint\_data.csv | BLS CPS Labor Force Statistics (2025) | Yes |
| Hispanic or Latino | Percentage of Hispanic or Latino individuals  |  | jobs\_demo.csv joint\_data.csv | BLS CPS Labor Force Statistics (2025) | Yes |
| Major Group | Major Occupational Category  | 1 \-  Management  2 \- Business and Financial  3 \- Computer and Mathematical 4 \- Architecture and Engineering 5 \- Life, Physical, and Social Science 6 \- Community and Social Service  7 \- Legal 8 \- Educational Instruction and Library  9 \- Arts, Design, Entertainment, Sports, and Media  10 \- Healthcare Practitioners and Technical  11 \- Healthcare Support  12 \- Protective Service  13 \- Food Preparation and Serving Related  14 \- Building and Grounds Cleaning and Maintenance  15 \- Personal Care and Service  16 \- Sales and Related  17 \- Office and Administrative Support  18 \- Farming, Fishing, and Forestry  19 \- Construction and Extraction  20 \- Installation, Maintenance, and Repair  21 \- Production  22 \- Transportation and Material Moving   | major\_soc\_df.csv soc\_structure\_2018.csv | BLS OWES Major Groups (May 2025\)  | No |
| Percent change, 2022–32 | Employment change percentage comparing 2022 and 2032 projected employment  |  | bls\_2022\_occupations.csv  | BLS Employment Projections (2022-32) | Yes |
| Percent change, 2023–33 | Employment change percentage comparing 2023 and 2033 projected employment  |  | bls\_2023\_occupations.csv | BLS Employment Projections (2023-33) | Yes |
| Percent change, 2024–34 | Employment change percentage comparing 2024 and 2034 projected employment  |  | bls\_2024\_occupations.csv | BLS Employment Projections (2024-34) | Yes |

