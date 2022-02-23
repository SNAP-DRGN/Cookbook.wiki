## 4. Publisher and Collection (required)

Every top-level entity for which you are responsible (`lawd:Person`, `lawd:PersonalName`, `lawd:Attestation`, `lawd:Bond`, etc.) should include a `dct:publisher` property, specifying the project or publisher that was responsible for the creation or curation of this information. The URI of the publisher is often but not always the home page of the project, and should be defined once in your contributed RDF (see below). Top-level entities that are derived from records in an external project should all have one publisher, and form part of one collection. One publisher may be associated with one or many collections; in the latter case, the URI of the collection needs to be different from, and more specific than, that of the publisher. Each top level entity should therefore also include a `dct:isPartOf` property, pointing to a `prov:Collection` defined in the RDF (see below).

### Code example

~~~~
<http://www.lgpn.ox.ac.uk/id/V5a-35652#this>
        rdf:type lawd:Person ;
        dct:publisher <http://www.lgpn.ox.ac.uk/> ;
        dct:isPartOf <http://www.lgpn.ox.ac.uk/> .

<http://www.trismegistos.org/person/181#this> rdf:type lawd:Person ;
        dct:publisher <http://www.trismegistos.org/> ;
        dct:isPartOf <http://www.trismegistos.org/ref/> .

<http://www.paregorios.org/resources/roman-elites/persons/pir2-a-0653>
  	rdf:type lawd:Person ;
        dct:publisher <http://www.paregorios.org/> ;
        dct:isPartOf <http://www.worldcat.org/oclc/15383355> .

<http://www.paregorios.org/resources/roman-elites/persons/pir1-s-0553>
  	rdf:type lawd:Person ;
        dct:publisher <http://www.paregorios.org/> ;
        dct:isPartOf <http://www.worldcat.org/oclc/4164655> .
~~~~

### 4.a Description of publisher (required once per publisher)

The publisher is the person, project, institution or corporation responsible for creating, curating or hosting the dataset at the heart of the current RDF collection. One publisher may be responsible for multiple collections. Usually a publisher need only be described once per dataset.

#### Code example

~~~~
<http://www.trismegistos.org>
        rdf:type dct:Agent ;
    	dct:description "An interdisciplinary portal of papyrological and epigraphical resources dealing with Egypt and the Nile valley between roughly 800 BC and AD 800 currently expanding its geographical scope to the Ancient World in general." ;
    	dct:title "Trismegistos" ;
    	bibo:shortTitle "TM" ;
    	foaf:homepage <http://www.trismegistos.org/> .

<http://www.lgpn.ox.ac.uk/>
        rdf:type dct:Agent, prov:Collection ;
        dct:title "Lexicon of Greek Personal Names" ;
        bibo:shortTitle "LGPN" ;
        foaf:homepage <http://www.lgpn.ox.ac.uk/> .
~~~~

### 4.b Description of contributing project (required once per dataset)

A summary of the essential information describing your project, including the full title, the standard abbreviation, and the URL of the homepage. You only need to provide this information once per project (not repeated for each person, e.g.). This format is closely based on the VoID data structure.

#### Code example

~~~~
<http://www.trismegistos.org/ref/>
        rdf:type prov:Collection ;
        dct:title "Trismegistos People" ;
        bibo:shortTitle "TM People" ;
        foaf:homepage <http://www.trismegistos.org/ref/> .

<http://www.worldcat.org/oclc/4164655>
        rdf:type prov:Collection ;
        dct:title "Prosopographia Imperii Romani (first edition)" ;
        bibo:shortTitle "PIR¹" ;
        dcterms:source <http://pir.bbaw.de/> .

<http://www.worldcat.org/oclc/15383355>
        rdf:type prov:Collection ;
        dct:title "Prosopographia Imperii Romani (second edition)" ;
        bibo:shortTitle "PIR²" ;
        dcterms:source <http://pir.bbaw.de/> .
~~~~
