Throughout our data analysis, many separate dataframes were created in order to conduct separate analyses. We also began with many datasets in order to assess different researcher questions. As such, our full analysis contains many datasets. Our codebook includes all datasets which appear in the directory after running the full code. Many of these are initial datasets required to run the code, and others are cleaned versions which are then downloaded. For ease of understanding the many different datasets, we listed all variables that are in any dataset and then stated which datasets contain that variable. 

Raw datasets are: 

* ai\_job\_exposure.csv \- 836 observations  
* bls\_2022\_occupations.csv \- 23 observations  
* bls\_2023\_occupations.csv \- 23 observations  
* bls\_2024\_occupations.csv \- 23 observations  
* jobs\_demo.csv \- 602 observations  
* soc\_structure\_2018.csv \- 1447 observations

Cleaned/edited datasets are:

* ai\_jobs\_clean.csv \- 812 observations  
* joint\_data.csv \- 271 observations  
* major\_soc\_df.csv \- 867 observations

| Column name | Meaning | Values, if applicable | Dataset(s) with this variable |
| :---- | :---- | :---- | :---- |
| Occupation | Name of occupation | An occupation, e.g. ‘Legislator’ | ai\_job\_exposure.csv ai\_jobs\_clean.csv bls\_2022\_occupations.csv bls\_2023\_occupations.csv bls\_2024\_occupations.csv jobs\_demo.csv joint\_data.csv major\_soc\_df.csv soc\_structure\_2018.csv |
| Employment, 2025 | Number of nationally employed individuals (in thousands) within each category |  | ai\_job\_exposure.csv ai\_jobs\_clean.csv joint\_data.csv |
| Employment, 2035 | Number of projected employed individuals (in thousands) within each category |  | ai\_job\_exposure.csv ai\_jobs\_clean.csv joint\_data.csv |
| Employment change, numeric, 2025-35 | Number of individuals changed per occupation type  from 2025 and 2035 projected employment  |  | ai\_job\_exposure.csv ai\_jobs\_clean.csv joint\_data.csv  |
| Employment change, percent, 2025-35 | Employment change percentage comparing 2025 and 2035 projected employment  |  | ai\_job\_exposure.csv ai\_jobs\_clean.csv joint\_data.csv |
| Percent self-employed, 2025 | Percentage of self-employed workers in 2025  |  | ai\_job\_exposure.csv ai\_jobs\_clean.csv joint\_data.csv |
| Occupational openings, 2025-35, annual average | Projected number of job openings for workers entering the occupation per year, on average.  |  | ai\_job\_exposure.csv ai\_jobs\_clean.csv joint\_data.csv |
| Median annual wage, dollars, 2025 | The median annual wage in 2025 for each occupation.  |  | ai\_job\_exposure.csv ai\_jobs\_clean.csv joint\_data.csv |
| Typical education | Degree Type  | 1 \- Bachelor’s Degree,  2 \- No formal educational credential, 3 \- Master’s Degree  | ai\_job\_exposure.csv ai\_jobs\_clean.csv joint\_data.csv |
| Related work experience | Work experience related to occupation type  | 1 \- 5 years or more,  2 \- Less than 5 years,  3 \- None  | ai\_job\_exposure.csv ai\_jobs\_clean.csv joint\_data.csv |
| Typical on-the-job training | Degree of training per occupation type  | 1 \- Short-term on-the-job training,  2 \- None | ai\_job\_exposure.csv ai\_jobs\_clean.csv joint\_data.csv |
| Relative AI exposure | Relative AI exposure per occupation  | 1 \- Very High,  2 \- High,  3 \- Moderate,  4 \- Low   | ai\_job\_exposure.csv ai\_jobs\_clean.csv joint\_data.csv |
| Total Employed | How many individuals are employed by occupation based on the demographic dataset |  | jobs\_demo.csv joint\_data.csv  |
| Women | Percentage of women in each occupation type  |  | jobs\_demo.csv joint\_data.csv |
| White | Percentage of White individuals |  | jobs\_demo.csv joint\_data.csv |
| Black or African American | Percentage of Black or African-American individuals  |  | jobs\_demo.csv joint\_data.csv |
| Asian | Percentage of Asian  individuals  |  | jobs\_demo.csv joint\_data.csv |
| Hispanic or Latino | Percentage of Hispanic or Latino individuals  |  | jobs\_demo.csv joint\_data.csv |
| Major Group | Major Occupational Category  | 1 \-  Management  2 \- Business and Financial  3 \- Computer and Mathematical 4 \- Architecture and Engineering 5 \- Life, Physical, and Social Science 6 \- Community and Social Service  7 \- Legal 8 \- Educational Instruction and Library  9 \- Arts, Design, Entertainment, Sports, and Media  10 \- Healthcare Practitioners and Technical  11 \- Healthcare Support  12 \- Protective Service  13 \- Food Preparation and Serving Related  14 \- Building and Grounds Cleaning and Maintenance  15 \- Personal Care and Service  16 \- Sales and Related  17 \- Office and Administrative Support  18 \- Farming, Fishing, and Forestry  19 \- Construction and Extraction  20 \- Installation, Maintenance, and Repair  21 \- Production  22 \- Transportation and Material Moving   | major\_soc\_df.csv soc\_structure\_2018.csv |
| Percent change, 2022–32 | Employment change percentage comparing 2022 and 2032 projected employment  |  | bls\_2022\_occupations.csv  |
| Percent change, 2023–33 | Employment change percentage comparing 2023 and 2033 projected employment  |  | bls\_2023\_occupations.csv |
| Percent change, 2024–34 | Employment change percentage comparing 2024 and 2034 projected employment  |  | bls\_2024\_occupations.csv |

