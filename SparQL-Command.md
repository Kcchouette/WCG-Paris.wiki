## Query to return latitudes and longitudes for Paris

```
PREFIX wd: <http://www.wikidata.org/entity/>
PREFIX wdt: <http://www.wikidata.org/prop/direct/>
PREFIX wikibase: <http://wikiba.se/ontology#>
PREFIX p: <http://www.wikidata.org/prop/>
PREFIX v: <http://www.wikidata.org/prop/statement/>
PREFIX q: <http://www.wikidata.org/prop/qualifier/>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
PREFIX ps: <http://www.wikidata.org/prop/statement/>
PREFIX psv: <http://www.wikidata.org/prop/statement/value/>

  # Query to return latitudes and longitudes
  # Paris

    SELECT ?lat ?long WHERE {
       wd:Q90 p:P625/psv:P625/wikibase:geoLatitude ?lat .
       wd:Q90 p:P625/psv:P625/wikibase:geoLongitude ?long .
    }
```

## Query to return the name, adress, district and coordinate of coffee at 1€
 
name (_nom_), adress (_adresse_), district (_arrondissement_) and coordinate (_geoPoint_)

```
PREFIX dsiw: <http://localhost:9091/siw/liste-des-cafes-a-un-euro-csv#> 
SELECT ?nom ?adresse ?arrondissement ?geoPoint WHERE { 
   ?resource dsiw:nom-du-cafe ?nom . 
   ?resource dsiw:adresse ?adresse . 
   ?resource dsiw:arrondissement ?arrondissement . 
   ?resource dsiw:geoloc ?geoPoint
}
```