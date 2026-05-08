# From Flat to Snowflake: Data Modeling in Power BI

This project explores the evolution of analytical data modeling in Power BI through a series of progressively more scalable schema designs using the Adventure Works dataset.

The case study covers the transition from a denormalized flat schema to a fully normalized snowflake schema, including relationship management, data cleaning, hierarchical modeling, and performance-oriented design decisions.


## Overview
The objective of this project was to design and refine multiple BI data models capable of supporting reliable reporting and scalable analytics workflows.

The project includes:
- Building flat schemas from single and multiple data sources
- Cleaning and validating transactional sales data
- Removing duplicate records
- Merging datasets through relational keys
- Designing Star and Snowflake schemas
- Configuring relationships, cardinality, and filter direction
- Normalizing hierarchical dimensions for improved scalability

## Project Stages
### 1. 🧱 Flat Schema
A single denormalized table was imported into Power BI and configured as a flat schema model with the goal of establishing a simple analytical structure for quick reporting and exploration.

**Tasks**
- Loaded the dataset into Power BI
- Renamed and configured table properties
- Removed duplicate OrderID values
- Validated row counts after cleanup
- Configured column formats and data types

<center><img width="421" height="577" alt="Model view of the flat schema" src="https://github.com/user-attachments/assets/6bb65d82-46a9-4237-8189-bd8ce9b31027" /></center>


### 2. 🧱 Flat Schema with Multiple Sources
Sales and employee datasets were consolidated into a unified analytical table. The goal was to create a consolidated reporting dataset while preserving relational consistency across multiple data sources.

**Tasks**
- Removed duplicate SalesOrderNumber values
- Merged Sales and Salesperson tables using EmployeeID
- Expanded employee-related attributes into the sales dataset
- Disabled unnecessary query loads to maintain a clean final model
- Standardized column names and formats

<center><img width="460" height="565" alt="Model view of the flat schema from multiple sources" src="https://github.com/user-attachments/assets/67f9ac0e-bca7-4d74-ac22-248079d5249c" /></center>


### 3. ⭐ Star Schema
The data model was redesigned into a Star schema architecture centered around a transactional sales fact table. Here, the goal was to improve model scalability, analytical clarity, and filtering bahaviour.

**Fact Table**
- Sales

**Dimension Tables**
- Product
- Region
- Salesperson

**Relationships**
- Product[ProductKey] → Sales[ProductKey]
- Region[SalesTerritoryKey] → Sales[SalesTerritoryKey]
- Salesperson[EmployeeKey] → Sales[EmployeeKey]

**Configuration**
- One-to-many cardinality
- Single-direction filtering
- Manual relationship management
- Disabled automatic relationship detection

<center><img width="1232" height="817" alt="Model view of the star schema" src="https://github.com/user-attachments/assets/056a119e-2a1f-4a21-866a-7b8c8650922f" /></center>


### 4. ❄️ Snowflake Schema
The star schema was further normalized by separating hierarchical product attributes into dedicates lookop dimension. The goal with this was to reduce redundancy, improve maintainability, and support hierarchical product analysis.
Note: The source dataset did not contain explicit hierarchy IDs, so normalized lookup tables were reconstructed using distinct attribute values in DAX.

**Added Tables**
- Category
- SubCategory

**Relationships**
- Category[Category] → SubCategory[Category]
- SubCategory[SubCategory] → Product[SubCategory]
- Product[ProductKey] → Sales[ProductKey]

<center><img width="1243" height="818" alt="Model view of the snowflake schema" src="https://github.com/user-attachments/assets/49bae299-cf22-44eb-bd6c-982fbbb97768" /></center>


## Key Learnings
This project reinforced the importance of thoughtful data model architecture in business intelligence workflows.

Through progressively evolving the schema design, I explored how different modeling approaches impact:
- maintainability
- scalability
- relationship complexity
- analytical flexibility
- reporting performance

The transition from flat to snowflake schema also highlighted the tradeoffs between simplicity and normalization in real-world BI systems.


## Tools
- Power BI
- Power Query
- DAX
- Excel
