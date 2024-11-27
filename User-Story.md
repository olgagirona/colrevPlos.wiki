1. The user initializes a CoLRev project using colrev init.
2. He/she conducts a search operation with colrev search -a colrev.plos, specifying search parameters relevant to their topic.
3. The package retrieves records based on the parameters and saves them in the data/search directory of the project.
4. When users run colrev load, the records from the search directory are added to the data/records.bib file, which integrates all search results in the project.
5. When users run colrev search again, records are retrieved from the API, updating the existing records.