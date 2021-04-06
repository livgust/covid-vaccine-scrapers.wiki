We store documents in a few Collections, and we make associations between the Collections using a few Indexes.

The schema is represent in the following diagram: https://dbdiagram.io/d/606b73e9ecb54e10c33ec955 and explained below.

### Collections (main):
- **locations**: one document represents one vaccination location (contains name, address, etc)
- **scraperRuns**: one document represents one run of a scraper, associated with a particular location
- **appointments**: one document represents appointment availability information for one date, associated with a particular scraperRun

### Indexes (main):
- **scraperRunsByLocationRefSortByTimestamp**: given a location's ref (unique id), return all the associated scraperRuns, in order from newest-to-oldest
- **appointmentsByScraperRun**: given a scraperRun's ref, return all the associated appointment documents

### Uses
We use these main Collections/Indexes in the following way: 
- To WRITE data, on a given scraper's output, we check if the location exists already - if not, we write it. Then we add a scraperRun and any associated appointments, if there are dates where the number of appointments is greater than zero.
- To READ data, we will have a lambda that executes the following: for each location document, grab the newest associated scraperRun, and any associated appointments. 

### Collections (supplementary):
- **parentLocations**: one document represents a parent location's name, address etc. For example, Walgreens and MAImmunizations have several "child" locations, and thus are "parent" locations.
- **parentScraperRuns**: one document represents one run of a scraper, associated with a particular parent location

### Indexes (supplementary):
- **locationsByParentLocationRef**: given a parent location's ref, return all the associated "child" locations
- **scraperRunsByParentScraperRunRef**: given a parent scraperRun, return all the associated "child" scraperRuns (more precisely, the scraperRuns of child locations)

### Uses
- To WRITE data, if a scraper is a "parent" (Walgreens, MAImmunizations, etc), write to both the parentLocations collection and once per child to the locations collection. Add a parentScraperRun for the parent and a scraperRun for each child, too. If the scraper is not a "parent", only write to the locations and scraperRuns collections. Add entries to the appointment collection, associating each entry with a particular scraperRun.
- To READ data, we will have a lambda that executes the following: for each location's document, if there is no associated parentLocation, grab the newest associated scraperRun, and any associated appointments. If that location has an associated parentLocation, instead grab the newest parentScraperRun, and any associated appointments.


Curious about Fauna's combo document / relational model? "FaunaDB’s model combines relational correctness and integrity with the ease of use of documents." Read more here: https://fauna.com/blog/unifying-relational-document-graph-and-temporal-data-models