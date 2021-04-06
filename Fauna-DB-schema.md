We store documents in a few Collections, and we make associations between the Collections using a few Indexes.

### Collections (main):
- locations: one document represents one vaccination location (contains name, address, etc)
- scraperRuns: one document represents one run of a scraper, associated with a particular location
- appointments: one document stores appointment information for one date (we only create a document if numberAppointments > 0 for that date), associated with a particular scraperRun

### Indexes (main):
- scraperRunsByLocationRefSortByTimestamp: given a location's ref (unique id), return all the associated scraperRuns, in order from newest-to-oldest
- appointmentsByScraperRun: given a scraperRuns' ref, return all the associated appointment documents

### Uses
We use these main Collections/Indexes in the following way: 
- To WRITE data, on a given scraper's output, we check if the location exists already - if not, we write it. Then we add a scraperRun and any associated appointments, if there are any.
- To READ data, we will have a lambda that executes the following: for each locations document, grab the newest associated scraperRun, and any associated appointments. 

### Collections (supplementary):
- parentLocations:
- 


Curious about Fauna's combo document / relational model? "FaunaDB’s model combines relational correctness and integrity with the ease of use of documents." Read more here: https://fauna.com/blog/unifying-relational-document-graph-and-temporal-data-models