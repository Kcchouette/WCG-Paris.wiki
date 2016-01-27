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

## Query to return the name, adress, district and coordinates of coffee at 1€
 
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

## Query to return the name, adress, district, code and coordinates of free wifi hotspot in Paris

name (_nom_), adress (_adresse_), district (_arrondissement_), code (_code_) and coordinate (_geoPoint_)

```
PREFIX dsiw: <http://localhost:9091/siw/liste-des-sites-des-hotspots-paris-wifi-csv#> 
SELECT ?nom ?adresse ?arrondissement ?code ?geoPoint WHERE { 
   ?resource dsiw:nom-du-site ?nom . 
   ?resource dsiw:adresse ?adresse . 
   ?resource dsiw:arrondissement ?arrondissement .
   ?resource dsiw:code-site ?code .   
   ?resource dsiw:geo-point-2d ?geoPoint
}
```

## Query to return the name, adress, district, opening year, status, surface area and coordinates of green places in Paris which are open

name (_nom_), adress (_adresse_), district (_arrondissement_), opening year (_anneeOuverture_), status (_statut_) and coordinate (_geoPoint_)

```
SELECT ?nom ?adresse ?arrondissement ?anneeOuverture ?statut ?surface ?geoPoint WHERE {
   PREFIX dsiw: <http://localhost:9091/siw/parcsetjardinsparis2010-csv#> 
   ?resource dsiw:nom-ev ?nom . 
   ?resource dsiw:adresse ?adresse . 
   ?resource dsiw:arrondissement ?arrondissement . 
   ?resource dsiw:annee-ouverture ?anneeOuverture . 
   ?resource dsiw:statut ?statut . 
   ?resource dsiw:surface-administrative-m2 ?surface . 
   ?resource dsiw:geo-point ?geoPoint 
   FILTER (?statut = "O")
}
```