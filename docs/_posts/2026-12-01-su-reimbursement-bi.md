---
title: "Super-Utilizer Analysis: Medicare Reimbursement Dashboard"
excerpt: "Visualizing the concentration of reimbursements among top utilizers and their key characteristics using Power BI."

categories:
  - Data Analysis
  - Visualization

tags: 
  - Data Analysis
  - Visualization
  - Power BI
  - Power Query
  - DAX 

header:
  teaser: /assets/projects/su-reimbursement-bi/super_utilizer_reimbursement_analysis_1.png
sidebar:
  - title: "Purpose"
    text: |
      <ul style="padding-left: 0; list-style-position: inside;">
        <li>Illustrate the unequal distribution of reimbursements between super-utilizers and the general population.</li>
        <li>Illustrate the prevalence of key demographic characteristics of super-utilizers.</li>
        <li>Demonstrate experience with Power BI, Power Query, and DAX.</li>
      </ul>
  - title: "Problem"
    text: |
      "Super-utilizers" are a small subset of the population that account for a large percentage of healthcare spending.
  - title: "Skills Used"
    text: "Data Analysis, Visualization, Power BI, Power Query, DAX"
  - title: "Key Findings"
    text: "..."
    
link: https://app.powerbi.com/view?r=eyJrIjoiMGExMjRjODgtMTkxOS00NWI3LThiN2YtZjI0MGExMDVkYjI4IiwidCI6IjdiZjVmZmQwLWIwODQtNDA3NC1iOTYzLThhNWI1YWNmZThlNSJ9
---

---

<iframe title="super_utilizer_reimbursement_analysis" width="600" height="373.5" src="https://app.powerbi.com/view?r=eyJrIjoiMGExMjRjODgtMTkxOS00NWI3LThiN2YtZjI0MGExMDVkYjI4IiwidCI6IjdiZjVmZmQwLWIwODQtNDA3NC1iOTYzLThhNWI1YWNmZThlNSJ9" frameborder="0" allowFullScreen="true"></iframe>

## Overview
### Motivation
A large percentage of healthcare spending are used on a small population called "super-utilizers". Addressing the issue of super-utilizers is an important aspect in reducing healthcare spending and fixing other downstream problems caused by this population. 

### Approach
This project will define super-utilizers as the beneficiaries in the top 10% of reimbursements/spending and the general population as the other 90%.
#### Goal
This project will focus on quantifying and visualizing the issue of super-utilizers and their key demographic characteristics, using a synthetic Medicare dataset.   
By creating a dashboard using Power BI, this project aims to illustrate the severity of the issue and help identify the populations most at risk for high utilization.
#### Skills
* ETL using `Power Query`
* Analysis using measures created with `DAX`
* Dashboard visualization using `Power BI`


#### Dataset
CMS Medicare Claims Synthetic Public Use Files, 2008-2010 Data Entrepreneurs (DE-SynPUF)  
[2008 Beneficiary Summary File, Sample 1](https://www.cms.gov/data-research/statistics-trends-and-reports/medicare-claims-synthetic-public-use-files/cms-2008-2010-data-entrepreneurs-synthetic-public-use-file-de-synpuf/de10-sample-1)
(116,353 beneficiaries)

#### Outline
* Select cohort and transform dataset for analysis
* Create Lorenz Curve and calculate Gini Index to quantify the unequal distribution of reimbursements
* Compare spending between both population groups (super-utilizers and general population)
* Find prevalence of demographic characteristics in both population groups
* Calculate prevalence ratio with a 95% confidence interval to show changes in prevalence for different characteristics


### Summary of Results
[Link to Github](https://github.com/tt219493/super-utilizer-reimbursement-analysis-bi)  
[Link to Dashboard](https://app.powerbi.com/view?r=eyJrIjoiMGExMjRjODgtMTkxOS00NWI3LThiN2YtZjI0MGExMDVkYjI4IiwidCI6IjdiZjVmZmQwLWIwODQtNDA3NC1iOTYzLThhNWI1YWNmZThlNSJ9)

* ...

<!--
## Methodology
As a simpler starting point, this project only utilizes one data source: a table containing information about all beneficiaries. 
### ETL
After importing the beneficiary data from the CSV file into Power BI, Power Query was used to transform the data.


## Results
...

## Discussion
...
-->
