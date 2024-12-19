1. In colrev "NUMBER" and "VOLUMEN", the equivalent for PLOS are "eissn" and "volumen", we think so. In Crossref the number ("issue") needs to be processed, but the volume don't. We think in PLOS is not necessary to process none of them. Just in case those are the equivalences.

2. Are the flag_retacts needed for PLOS? Because the type retraction does not exist for PLOS.
Actually they exist. On the api.org the article types are [this ones](https://api.plos.org/solr/search-fields/)
But if you enter this [query](https://api.plos.org/search?q=article_type:retraction), it does return results.

3. As in PLOS we are only taking the article, the method _set_forthcoming makes sense on PLOS?


4. What is the field retracted? (ask related to the method plos_prep_record)

##Meeting 19/12/20024
1. Resct to the author, how do i detect institutional authors?  
    - particles = {"de", "del", "la", "van", "von", "der", "di", "da", "le"}


