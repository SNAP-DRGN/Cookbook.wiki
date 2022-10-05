## 8.c Occupation/Title

Your data may record one or several offices, occupations, dignities or other titles, describing the everyday activity of a person or some kind of honour bestowed on them. Again SNAP is principally concerned with occupations or titles that might help to identify a person (e.g. disambiguating between Plato philosophus and Plato comicus), which we ask that you encode as follows:

~~~~
<http://db.pbw.kcl.ac.uk/pbw2011/entity/person/107658>
        rdf:type lawd:Person ;
        snap:occupation “Katepano” , “Protovestes” , “Vestarches” , “Vestes” .

<http://catalog.perseus.org/catalog/urn:cts:greekLit:tlg0003>
        rdf:type lawd:Person ;
        foaf:name "Thucydides"@en ;
        snap:occupation "Historian" .
~~~~
