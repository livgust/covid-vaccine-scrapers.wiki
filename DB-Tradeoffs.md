What do we need to store?
- JSON representing availability data
- We need to store the data *over time* so we can query for it historically

Priorities: 
- easy to migrate to
- easy to know if availability occurs (how many and when) - in order to do notifications
- nice-to-have: easy aggregation to gain insights from historical data

Solution:
The scrapers mostly follow a common schema. (We should enforce this.) But if we do have a common schema, it will be easy to create a relational DB to store the info. 

Tables needed:
- Table 1 for storing scrapers and info (id, name, signup link)
- Table 2: BIG log-event-based table: each time it runs, add a row to table (link back to id for location)
  * plus add a "view" on it - latest output table - a fake table generated from a real table; just grab the most recent
- Table 3: Each location for each run of scraper - distinguish between stale data and no data (to show we scraped for everything)

Specific solutions:
- Postgres
- Fauna

Note: Postgres offers SQL as a query language, while Fauna supports GraphQL and FQL.



What else *might* we want to store? (nvm - Diana's team is already doing this)
~~- Patient information: name, birthdate, insurance info, email address, phone number, availability, etc. The schema here is a lot clearer and should probably be implemented with a SQL database (perhaps Postgres). But we can punt on this decision until we need a solution for this.~~
