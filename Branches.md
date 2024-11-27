1. Class that interacts with the plos API.
2. File to define the functions to store the results --> data/...
3. File for preprocessing the results received from the PLOS API to integrate them with CoLRev.
4. Convert to format .bib
5. Tests


Branches:
1. main
2. search_plos (related to 1)
3. PlosAPIClass (EndPorint, HTTPRequest...)
4. PlosRecords: 
    4.1. retrieve PLOS records
    4.2. transform them appropriately (pre-processing)
5. load_recods --> data/recods.bib
6. tests