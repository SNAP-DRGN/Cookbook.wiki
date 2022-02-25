## 8.d Associated event (optional)

When an event is an essential disambiguator to a person's identity (e.g. “the Hippomedon who took part in the attack on Thebes”, “Brutus the killer of Caesar”) the SNAP interchange data may include a link to an associated event, preferably indicated by a URI that also has a descriptive label attached.

~~~~
<https://www.wikidata.org/wiki/Q60794137> rdf:type lawd:Person ;
        foaf:name "Hippomedon"@en ;
        lawd:associatedEvent <https://www.wikidata.org/wiki/Q3119061> .

<https://www.wikidata.org/wiki/Q3119061> rdf:type lawd:Event ;
        dct:description "The (first) Seven Against Thebes" .
~~~~