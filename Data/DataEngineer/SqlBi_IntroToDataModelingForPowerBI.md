# SQL BI: Introduction to data modeling for Power BI
- URL: https://www.sqlbi.com/learn/introduction-to-data-modeling-for-power-bi-video-course/0/

## Introduction to data
- Data granularity: the higher granualarity, the larger number of columns & rows
- Split data into "normalized" tables, connected by "**relationship**"
  - Avoid repetition --> reduce size
  - Easy to query
- Normalize: 
  - Pros: Good for consistency, storage
  - Cons: complex relationship
- Why data model/re-model
  - Easier to navigate
  - Simple calculation with no/minimum DAX 
  - End result: maintainability & performance

## Star Schemas
- **Fact** table: describe *quality* of event (e.g. value of a sales)
- **Dimension** tables: describe *attributes* of the fact (e.g. where, who is the buyer/saleman, etc.)
  - Often dimension tables are about "*business entities*"
- **Star Schema**: one-fact <--> many-dimension
  - Each *fact* table, with related *dimension* tables form a star schema
  - *Dimention* tables can be shared