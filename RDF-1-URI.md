## 1. URI (required)

A URI, preferably the dereferenceable URL on your own web version of the person-database. This will serve both as a pointer to the webpage with more information about your person-record (and potentially via content negotiation a pointer to the RDF itself also), and as a (stable, unambiguous) uniform resource identifier for the non-information resource allowing you to make statements about the real-world/historical person in RDF triples.

### Code example

~~~~
<http://www.lgpn.ox.ac.uk/id/V5a-35652> rdf:type lawd:Person .
~~~~
