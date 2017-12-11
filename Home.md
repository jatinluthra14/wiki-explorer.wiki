# Introduction

Wikipedia explorer is a javascript based website which can be used to get search results from [Wikipedia](https://www.wikipedia.org).

This website displays search results for a particular term with links to their original Wikipedia Page.

# API

Wikipedia Explorer uses the Wikipedia's [API](https://www.mediawiki.org/wiki/API:Main_page) for processing these searches.
The Opensearch action of this API is used to get pages whose name matches the given string. When limit is reached, results are ordered by number of incoming links.

To explore more about Wikipedia's API, See the [Using the Wikipedia API Document](https://github.com/jboss-outreach/wiki-explorer/blob/master/doc/API.md)

# TODO
* Better UI
* Sorting based on positive rating
* Search based of relevance of user current geolocation