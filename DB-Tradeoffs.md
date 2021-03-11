What do we need to store?
- JSON representing availability data
Question:
- How do we store data *over time* so that we can query for it historically? Each row in the table = data-time, and then each value is the JSON document?

Given the nature of the JSON availability data, the structure of which differs per scraper and can change over time, we should probably use a NoSQL database.

A couple options:
- DynamoDB
- Fauna



What else *might* we want to store?
- Patient information: name, birthdate, insurance info, email address, phone number, availability, etc. The schema here is a lot clearer and should probably be implemented with a SQL database (perhaps Postgres). But we can punt on this decision until we need a solution for this.
