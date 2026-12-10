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

## Data modeling scenarios

### Header/details tables
- Example: Two tables: invoice and line-item
  - Pit falls: two fact tables: invoice and line-item, with relationship link the two together
- Problem analysis
  - Filter from invoice -> line-item: works as one-to-many relationship
  - Filter from line-item -> invoice: won't works as "fact" in invoice will be counted "mulitple times" for line-items
- Solution: de-nomalize the tables
  - Line-item table: link to invoice's dimension tables directly instead of via invoice

### Multiple fact tables
- Example: Sales & Costs
  - Pit falls: denomalise both tables --> no relationship between them
- Problems: unable to produce "combined" analysis of the two tables (e.g. Total sales & total costs per product)
- Solution: create a dimension table that link the two "fact" tables, then filter on it

### Handling multiple dates

### Events with different durations
