## What we need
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


## Solution:
The scrapers mostly follow a common schema. Therefore it will be easy to create a relational DB to store the info. 

Regardless of DB choice, we are thinking of making the following tables: https://dbdiagram.io/d/604a3f7dfcdcb6230b23b486
- Table 1 (locations): for storing location info
- Table 2 (scraper_runs): for storing each run's metadata (which locations generated data)
- Table 3 (availabilities): for storing each run's availability info

Specific possible solutions:
- Postgres
- Fauna

Comparison of Postgres vs Fauna: https://docs.fauna.com/fauna/current/comparisons/compare-faunadb-vs-postgres
Highlights of the page
- `Postgres offers SQL as a query language, while Fauna supports GraphQL and FQL.` - Any of these should be fine for our needs.
- `Fauna’s architecture originates in the serverless era, and is designed for scalable access from globally distributed applications over the public internet.` We'd like to choose something serverless so we don't have to worry about managing infrastructure.
- `To enforce specific schemas within Fauna, you can use application-side checks, or use functions (stored procedures) for writes, which lets the database run custom logic before transactions are committed. Declarative schemas are on the Fauna roadmap.`
- `Another difference is that Fauna also has graph database roots. For example, in Postgres and other relational databases, one-to-many relationships would be constructed via join tables. In Fauna, a join collection works well, but you can also choose to directly refer from one document to another via references (foreign keys) within the documents, and index whatever query patterns you want to pre-materialize. The index functions as a system-managed join table, simplifying the data model.`
- Also, with Fauna we have the support provided via Fauna's Slack channel and we've corresponded with the CTO (hi Evan if you're reading this) who has offered to help.

**Given the need for a relational DB, but our desire to keep our infra serverless (and therefore spend less time on infra management), we are going to move forward with Fauna for now.**


Things we should do with Fauna:
- enforce STRICT data structures output from scrapers
- stand up an almost-identical dev DB for testing


What else *might* we want to store? (nvm - Diana's team is already doing this)
~~- Patient information: name, birthdate, insurance info, email address, phone number, availability, etc. The schema here is a lot clearer and should probably be implemented with a SQL database (perhaps Postgres). But we can punt on this decision until we need a solution for this.~~
