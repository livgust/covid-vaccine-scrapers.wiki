What do we need to store?
- availability data generated from each scraper run (they run every 1 min)
- we need to store the data *over time* so we can query for it historically

What do we want that we don't get with the current approach? (publish a new JSON file to S3 every 1 min)
- ability to more easily and reliably aggregate data
- better data maintainability (for example, we can have ONE entry for Gillette East instead of some phantom ones lying around - it's easier to manage)
- ability to query data different ways for data analysis

Priorities: 
- easy to migrate to
- easy to know if availability occurs (how many and when) - in order to do notifications
- nice-to-have: easy aggregation to gain insights from historical data

Solution:
The scrapers mostly follow a common schema. (We should enforce this.) But if we do have a common schema, it will be easy to create a relational DB to store the info. 

See tables here: https://dbdiagram.io/d/604a3f7dfcdcb6230b23b486
- Table 1 (locations): for storing location info
- Table 2 (scraper_runs): for storing each run's metadata (which locations generated data)
- Table 3 (availabilities): for storing each run's availability info

Specific solutions:
- Postgres
- Fauna

Comparison of Postgres vs Fauna: https://docs.fauna.com/fauna/current/comparisons/compare-faunadb-vs-postgres
Note: Postgres offers SQL as a query language, while Fauna supports GraphQL and FQL.

Things we gotta be careful with if we choose Fauna:
- we need to have STRICT data structures
- how easy is it to stand up an almost-identical dev DB?

What else *might* we want to store? (nvm - Diana's team is already doing this)
~~- Patient information: name, birthdate, insurance info, email address, phone number, availability, etc. The schema here is a lot clearer and should probably be implemented with a SQL database (perhaps Postgres). But we can punt on this decision until we need a solution for this.~~
