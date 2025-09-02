
**Description**

The Kittelson Financial Forecasting Tool is a Power-BI tool to display dashboards of their accounting, compliance, and financial data. The user is the Kittelson Accounting Department and their executives. The tool is designed as a decision support system that enables leadership to manage the complex and sometimes conflicting priorities of financial stewardship, regulatory compliance, and employee rewards. This project will use Kittelson's own databse system

***

**Feature List**

* Users can view dashboards of accounting and financial data
* Users can input data to be analyzed and displayed
* Users can see forecasted 
    * Accrual Operating Income
    * Overhead Rate
    * Available Bonus Pool
    * Year-End Cash Balance
    * Estimated Taxable Income
    * Shareholder Book & Goodwill Balances
* The system will distinguish between user permissions
* The system will produce audit trails
* The system will follow compliance regulations
* The user can see visualized estimated taxable income
* The user will be able to access the web-page on multiple platforms
* The users can search by accounting information
* The users will receive automated scenario outlook based off of forecasted data

***

# Technologies Used

* Azure SQL - central repository used for storing actuals/data
* Power BI Dataflow - this will be used for ETL and feeding the dashboard itself
* Deltek ERP/InfoSis will feed into Kittleson & Associates's main db which we will get a copy of - Kittleson's source system for accounting data (Joshua Bare)

* Web-Based tool - used for financial forecasting which allows users to see visualized dashboards and control user inputs (Joshua Bare)
1.  Java backend (Joshua Bare)
1.  Spring Boot API
1.  Python microservice that Spring Boot API will call
1.  Python is stronger for AI/ML//num calculations 
1.  We can use Hugging Face models already built
1.  React Front-end
1.  Containerize and they will deploy on Azure. 
***


* Power BI Integration - used for visualization and export of forecasts and the dashboard itself

***

# Team Communication 
 * (Victor Stoneburner)
* The team is using a mixture of microsoft teams to communicate with Kittleson and discord/imessage for communicatition within the team

***

# Team Members
 * (Victor Stoneburner)
* Joshua Bare - jbb2525@uncw.edu (Project Manager)
* Charlie Riesmeyer - C.riesmeyer7@outlook.com (Lead Developer)
* Liam Frey - lmf4222@uncw.edu (Developer)
* Tyler Gregory - tmg8962@uncw.edu (Developer)
* Dimitri Montgomery - djm9825@uncw.edu (Developer)
* Victor Stoneburner - vts2963@uncw.edu (Developer)

***

# Platform
* (Victor Stoneburner)
* The software will be developed as a web application, It will include:
    * A browser based tool used by accounting staff
    * A power BI dashboard integrated in the web application for visualization purposes
# Implementation Technologies
* Programming Languages: Python, Javascript, Java
   * Frameworks/Tools:
        * SQL (Azure) - data storage
        * Power BI - dashboard/visualization
        * ETL - data ingestion
        * React - front-end web interface
        * Spring Boot - API and backend in Java
        * Python ML Library (huggingface/scikit learn) - Used for forecasting model
   * Hosting platform - Microsoft Azure Cloud
