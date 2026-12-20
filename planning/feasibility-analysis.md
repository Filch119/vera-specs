# Feasibility Analysis

TITLE: Development of a Web and Android-based Mastery-Based Study and Practice App using React, Capacitor, and Supabase for DOST Scholarship and JLSS Examinees
TEAM: Verifai

## Items

```csv
# Exploration summary (10% discount rate, Year 0-10; funding benchmark Conventional Tech: founder pay 55% in Year 3-4 rising to 100% by Year 10, staff 85% rising to 100% by Year 7):
# Prior model (500 supporters x PHP 99 plus 2 SUCs) gave NPV -PHP 6,039,715 on full salaries; Conventional Tech alone gave -PHP 5,389,345.
# Revised model: free MVP, then Season Pass at PHP 249/yr (1,000 buyers Year 2-3, 3,000 Year 4, 6,000 Year 5-10; 0.9% to 5.5% of the 109,209 TAM) plus SUC cohort licenses held to 2 (Year 3-4) and 4 (Year 5-10), about 6% of Year 10 inflows.
# Revised model at 5% growth: NPV +PHP 334,999, payback in Year 7. Balanced (8%) +PHP 688,396; Aggressive (20%) +PHP 2,357,893.
# Pricing and volumes are targets to validate in the Year 1 pilot, not forecasts; no price evidence is documented yet.
# What-ifs turn it negative: 25% slower adoption -PHP 1,237,262; 20% lower pricing -PHP 922,810; 1-year launch delay -PHP 949,774.
# Result depends most on Season Pass reach (5.5% of TAM by Year 5) and the Conventional Tech pay ramp.
Type,Category,Item,Description,Value per Year,From Year,Thru Year,Stable,Staff
Inflow,Core Inflows,Feature upgrades,"Season Pass: 1,000 buyers x PHP 249/yr (0.9% of TAM)",249000,2,3,No,
Inflow,Core Inflows,Feature upgrades,"Season Pass: 3,000 buyers x PHP 249/yr (2.7% of TAM)",747000,4,4,No,
Inflow,Core Inflows,Feature upgrades,"Season Pass: 6,000 buyers x PHP 249/yr (5.5% of TAM)",1494000,5,10,No,
Inflow,Enterprise Sales,Enterprise customization,"SUC JLSS prep cohort license: 2 SUCs x PHP 25,000/yr",50000,3,4,No,
Inflow,Enterprise Sales,Enterprise customization,"SUC JLSS prep cohort license: 4 SUCs x PHP 25,000/yr",100000,5,10,No,
Outflow,Equipment and Machinery,ICT equipment,"Shared Android test device for Capacitor offline and timer QA",12000,0,0,Yes,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","DTI registration, barangay clearance, mayor's permit, BIR setup",4500,0,0,Yes,
Outflow,Intangible Assets,Computer software,"Google Play Console one-time developer registration fee",1450,0,0,Yes,
Outflow,Personnel Services,Honoraria,"3 founder-developers honoraria during initial 3-year lean phase",108000,1,3,Yes,
Outflow,Labor and Wages,Labor and wages,"3-person core dev team salaries on Conventional Tech ramp: founder 55% to 100%, staff 85% to 100%",,4,10,Yes,Technical Lead;Android Developer;Back-end Developer
Outflow,Operating Expenses,Others,"Domain, Supabase Pro, and Gemini batch API tokens after free tier",18000,1,10,No,
Outflow,Operating Expenses,Advertising,"Targeted Facebook and TikTok student ads during JLSS season",6000,1,10,No,
Outflow,Communication Expenses,Internet subscription,"Team fiber and mobile data allowance for remote sync and ops",18000,1,10,Yes,
Outflow,"Taxes, Insurance, and Other Fees","Taxes, duties, and licenses","Annual LGU business permit renewal and BIR compliance",3500,1,10,Yes,
Outflow,Professional Services,Auditing,"Annual bookkeeping and BIR tax filing assistance",12000,2,10,Yes,
Outflow,Financial Expenses,Bank charges,"GCash, Maya, and PayMongo gateway fees on supporter/SUC inflows",3500,2,10,No,
Outflow,Equipment and Machinery,ICT equipment,"Mid-cycle replacement of 3 dev laptops and test Android device",135000,4,4,Yes,
Outflow,Equipment and Machinery,ICT equipment,"Year 8 replacement of 3 dev laptops and test Android device",135000,8,8,Yes,
```
