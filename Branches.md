1. Class that interacts with the plos API.
2. File to define the functions to store the results --> data/...
3. File for preprocessing the results received from the PLOS API to integrate them with CoLRev.
4. Convert to format .bib
5. Tests


Branches:
# Branch Structure for PLOS API Integration

## Branches

### `main`
The main branch contains the stable and production-ready version of the project. All features and bug fixes are merged here after thorough testing.

### `search-plos`
Branch dedicated to the initial integration of the PLOS API to perform searches. Includes:
- Definition of basic interaction methods with the PLOS API.
- Initial exploration of API functionalities.

### `plos-api-class`
Branch for the creation of the `PlosAPI` class that encapsulates the interaction logic with the PLOS API. Includes:
- Methods for API connection.
- URL construction and parameter handling.
- Error handling for API interactions.

### `plos-records-fetch`
Branch focused on methods to retrieve records from the PLOS API and transform them into a format suitable for CoLRev. Includes:
- Record fetching logic.
- Data transformation and normalization.

### `load-records`
Branch for loading records retrieved from the PLOS API into the `data/records.bib` file of the project.

### `tests`
Branch for unit and integration tests. Includes:
- Test cases for interactions with the PLOS API.
- Validation of record transformation and loading functionalities.
- Mocking API responses for reliable testing.

