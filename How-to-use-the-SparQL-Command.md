You can find [here](SparQL-Command) the sparql command.

***

* For the WikiData Query (coordinate of Paris)

SPARQL queries can be submitted directly to the SPARQL endpoint with a GET request to 
`https://query.wikidata.org/sparql?query={SPARQL}` or `https://query.wikidata.org/bigdata/namespace/wdq/sparql?query={SPARQL}` (POST and other method requests will be denied with a "403 Forbidden"). 
The result is returned as XML by default, or as JSON if either the query parameter format=json or the header Accept: application/sparql-results+json are provided.