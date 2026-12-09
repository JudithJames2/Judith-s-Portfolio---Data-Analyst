# Judith-James-Portfolio---Data-Analyst
####  Hi I'm Judith and this portfolio includes analysis I did on case studies in Tableau!

#### Here is a 'About Me' page to learn who I am:

<img width="600" height="300" alt="About Me" src="https://github.com/user-attachments/assets/aca37c54-c7b2-4a07-b539-914d0441d146" />

Now let me showcase my analytical skills through some projects that I did!

# 1) Harvard Case Study 1 - Participatory Budgeting in Richmond

Here is the final recommendation slide which shows the most vital data I generated organized into a dashboard:

<img width="600" height="300" alt="Richmond Case Study Dashboard" src="https://github.com/user-attachments/assets/95cd0b8b-9e4b-44ee-8b13-4d8e5d3e0c48" />

## Project Overview
The primary objective was to analyze if a participatory budget program with approval voting would fit Richmond, Virginia using data collected from a similar program in in Ursynów, a district of Warsaw. 
###### Data Source
<img width="500" height="600" alt="Richmond Case-3" src="https://github.com/user-attachments/assets/7997d7ec-252d-4902-a9b0-b1ce89bedb92" />


The analysis discovered that overall vote share was fairly even across different demographics even with people with disabilities falling slightly behind.

##### Limitation
As you can tell from the slides the some limitations that show up include no data surrounding where votes are casted as well the fact that the data can only show the votes per project not who voted. This is important because we need to see how the project budget with the most votes funding it matches the need for it. Therefore, a major insight is to keep in mind that vote share isn't the same as fairness.

## Problem Statement
The major concerns surrounding the participatory budget program was focused on if it would end up favoring certain demographic and risk overspending on certain categories. 

## Approach 
#### Exploratory Analysis 
 Graphs revolved around on focusing on category, demographic, and cost.

 Category - Vote share to funding share from 9 categories. Public space led both with 25.7% of votes, 22.5% of funding, 61 projects 
 
 Demographic - Vote share across target groups where people with disabilities hold about 14%
 
 Cost - Plotted projects by average cost against average votes with a trend line. Costs of the project didn't drastically affect chance of its selection

 #### Methods Used
 Proportionality Test: Each group's funding share to its vote share. Over 1 means over-funded relative to votes. Below 1 means under-funded.

 Discrepancy Analysis: For each demographic, calculated the gap between funding share and vote share with the actual outcome and the cost rule.

 Trend Line: Linear fit on cost vs. votes. 

 ## Result and Impact

 #### Initial Question 1: Does approval voting skew outcomes?
 ###### Essential Findings
 1) There weren't any skew when analyzing voter participation by target group, so there's no obvious demographic takeover for the vote.
 2) Funding followed votes closely for the top category, but not perfectly. Public transit is the most obvious case of a category getting more than its votes justify, which is the overspending risk.
#### Initial Question 2: What policy change could help?
###### Essential Findings
1) A cost-based rule will shift about 1 point of funding toward youth, children and adults. It also pushed seniors and people with disabilities below their vote share, and eliminate about 4 high-cost, high-vote projects.
2) The cost rule doesn't fix the problem. It just moves the imbalance to different groups.

#### Implication and Bottom Line for Initial Richmond Stakeholder
The Ursynów data showcases that approval voting is reasonably fair across demographics but produces some modest skews

# 2) Midterm Project - Examining the Real Estate Market in Northwestern Texas

## Project Overview
This Analysis focused on examining the factors that affect property listings in the Mansfield area in Texas.

<img width="516" height="483" alt="image" src="https://github.com/user-attachments/assets/c8c32946-5883-4283-806b-df95a04c5de2" />

###### Data Source Snapshot

<img width="500" height="400" alt="Real Estate-1" src="https://github.com/user-attachments/assets/1bf66851-e297-45c0-9b1c-70f442b48837" />

##### Limitations
1) Missing variables, doesn’t include year built or the neighborhoods
2) Small market, most listings are for Mansfield Tx, results may not be relevant to other areas
3) Snapshot only, data is only within a single timeframe and likely outdated
   
## Problem Statement 
What factors affect the value of a property? How do we rank it based on how drastically it affects it?

## Approach 
#### Exploratory analysis
Main factors compared are:

Location and price -  A geospatial scatter chart showed which maps the areas have larger, pricier properties, colored by price 

Type of sale and price - A bar graph with median price by type of sale,listing counts on each bar

Size and price - A scatter plot with a trend line showed price rising as square footage rises

Bedrooms and price per sq ft - A bar graph colored by median price per sq ft showed darker shades for homes with more bedrooms, which are also larger
 #### Methods Used
 Descriptive statistics: Medians and counts by category.
 Derived metric: Price per sq ft, to separate "bigger" from "pricier per unit of space."
 Trend line: A linear fit on size vs. price, used visually.
 Cross-checking: Tieing the bedroom finding back to the size, since more bedrooms means larger homes.

 ## Results and Impact
 
 #### Initial Question 1: What factor affect value?
  ###### Essential Findings
  1) Size is a clear price driver.Bigger homes list higher.
  2) The sales process affects value independently from the house's physical attributes. A buyer can pay less for a comparable property based on how it's sold.
  3) Bedrooms overlap with size aren't a seperate driver
  4) Realtor-listed properties are the most volatile, so averages for that variable can mislead.

#### Initial Question 1:How do the factors rank?
###### Essential Findings - Ranked
1) Size - Strongest indicator
2) Type of Sale
3) Location 
4) Bedrooms

#### Implications for Investors
Target 3-5 bedroom homes, which are the most in demand and worth roughly $200k-$400k. Foreclosures are a possible entry point, but the data shows price, not condition or rehab cost, so returns can't be judged from this analysis alone.

# 3) Final Project - Employment Patterns by Generation

## Project Overview

This objective of this analysis was to see where  Millennials were in the job market in comparison to Baby Boomers. The final outcome was that Boomers added more jobs than Millennials over the period.

<img width="676" height="457" alt="Generational Job Gap" src="https://github.com/user-attachments/assets/a0ba101f-33c9-4e8b-9357-17e5034899c9" /> <img width="589" height="441" alt="Pattern of Job Change" src="https://github.com/user-attachments/assets/59fba135-454e-4612-9728-dbfd2c245785" />

###### Data Source Snapshot
<img width="500" height="400" alt="Employment" src="https://github.com/user-attachments/assets/b9263c77-3eca-4700-b91e-4156f60a1e07" />


##### Limitations
1) Only two years provided showing an incomplete timeframe
2) Didn’t include a “Not in Labor Force” factor
3) No feature including the job stage each generation is in

## Problem Statement 
How did the employment between Millennials and Boomers shift in the US between 2007 and 2013? 

## Approach 
#### Exploratory analysis
The Data is categorized into:

National level - Compared total job growth for each generation

Metro level - A heat-map table of growth gaps, a scatter of Boomer vs. Millennial growth for every metro, and a dumbbell chart of 2007 vs. 2013 jobs in the largest metros

State level - A filled map colored by average percent job change

Occupation level - Bar charts of the jobs with the largest gains and losses, split by generation

 #### Methods Used

 LOD (Level of Detail) calculations: Used { FIXED [Generation] : SUM([Job Change]) } / { FIXED [Generation] : SUM([2007 Jobs]) } for national growth per generation and a similar FIXED [City] version for growth by metro.

 Growth rate: Job change divided by 2007 jobs, which compares places and groups of very different sizes.

 Growth gap: Millennial growth minus Boomer growth per metro, where a negative gap means Boomers grew more. This is how you found the 363 of 366 metros

 Weighted vs. simple averages: Compared the true national rate (9.5% and 0.5%) against averages of metro rates (8.4% and 0.2%) and found the averages understate both. 

 Correlation and trend line: Plotted Boomer vs. Millennial metro growth with a trend line and saw a correlation of  0.83. Outliers (oil and energy towns like Odessa and Midland) were identified visually.

 ## Results and Impact
 
 #### Initial Question : How did the employment between Millennials and Boomers shift in the US between 2007 and 2013? 
  ###### Essential Findings

1)Employment grew almost mostly on the Boomer side, with a generational job gap of about 1.7M jobs.
2) The pattern of job growth for Boomers is nationwide, not driven by a few places.
3) Millennial job opportunity varies sharply by metro, even though the national picture is flat.
4) Millennial growth is limited in a few job industries, not spread across the economy.
5) Current economic conditions drive job growth for both generations. Where the economy is strong, both gain, and the generational gap will narrow.


#### Implications for Employers
The Millennial labor supply is large relative to the jobs available to it, since Millennial employment barely grew. That favors employers that are hiring, but it also means Boomers are still holding a growing share of positions.Balancing the age mix of hiring teams helps widen the talent pool and diversify management.










