You can find [here](../SparQL-Command) the sparql command.

***

## For the WikiData Query (coordinate of Paris)

SPARQL queries can be submitted directly to the SPARQL endpoint with a GET request to 
`https://query.wikidata.org/sparql?query={SPARQL}` or `https://query.wikidata.org/bigdata/namespace/wdq/sparql?query={SPARQL}` (POST and other method requests will be denied with a "403 Forbidden"). 
<br>The result is returned as XML by default, or as JSON if either the query parameter format=json or the header Accept: application/sparql-results+json are provided.

## For the three others query
### Download the CSV

I just have downloaded the .csv file available at:

* Coffee: http://opendata.paris.fr/explore/dataset/liste-des-cafes-a-un-euro/export/
* Green Places: http://opendata.paris.fr/explore/dataset/parcsetjardinsparis2010/export/
* HotSpot: http://opendata.paris.fr/explore/dataset/liste_des_sites_des_hotspots_paris_wifi/export/

### Create a sparql endpoint

1. Download [Datalift](http://datalift.org/development/download/)
 * The binary > last version
1. Launch it (`./datalift.sh` or `datalift.exe`)
1. Click on 
 * `Projet Workspace`
 * `New Project`; name will be **siw**
 * Go to `http://localhost:9091/project/siw` (localhost depends on where datalift is launch)
 * add sources with **+** in the bottom left
   * import in CSV; be careful at _separated by_, in our case it's semicolon (;)
   * add
 * return on description and do
   * _(1) direct mapping csv to rdf_
   * fill data typing for more details; validate it
 * return on description and do
   * _(7) Data Publishing to Public RDF Store_
 * at the end, try to execute query (for example [this](../SparQL-Command#query-to-return-the-name-adress-district-and-coordinate-of-coffee-at-1))