We have try to develop a code easily editable and configurable.


* [sparql query](../SparQL-Command) are not only on this wiki. You can edit it to your own use by modifying the [first line of our project](../../blob/master/js/app.js)
 * `requestWikidata` for the sparql query for the location of Paris
 * in `data`, the `sparql` line.

The `data` var is really interesting because you can add/remove/modify all the data/url/link in two operations.

1. `name` is used for the request. If you change the data that we receive, change the way we build the `xmlParser` function!
1. `sparql` is the sparql query.
1. `baseURL` that indicate where to send the sparql query (to datalift in our case). We send it in **POST**
1. an `icon` and `title` from **Font Awesome**, to show sources in the _about_ tab