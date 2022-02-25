## 8.a Associated place (optional)

You may have several places of different kinds associated with a person, recorded in your RDF as attributes or associated with events. SNAP is only concerned with a place association that might help to identify a person, which we ask that you record as follows:

~~~~
<http://www.trismegistos.org/person/1234#this>
        snap:associatedPlace <http://pleiades.stoa.org/places/246474#this> .
 
<http://www.lgpn.ox.ac.uk/id/V5a-41349>
        snap:associatedPlace  <http://pleiades.stoa.org/places/550496#this> ;
        foaf:name "Aristoboulos"@grc-Latn .
<http://pleiades.stoa.org/places/550496#this>
        rdf:type lawd:Place ;
        rdfs:label "Chios"@en .
 
<http://www.trismegistos.org/person/181#this>
        snap:associatedPlace <http://www.trismegistos.org/place/1628#this> .
<http://www.trismegistos.org/place/1628#this>
        rdf:type lawd:Place ;
        rdfs:label "Egypt, U04a - Pathyris (Gebelein)" .
~~~~

If you only have a text string, rather than a Pleiades URI, for the place, you should mint a URI for this purpose, to which a text string will be attached:

~~~~
<http://iospe.kcl.ac.uk/person/789#this>
        snap:associatedPlace <http://iospe.kcl.ac.uk/person/789#place1> .
<http://iospe.kcl.ac.uk/person/789#place>
        rdf:type lawd:Place ;
        rdfs:label "Chersakes"@en , "Χέρσακες"@grc .

<http://db.pbw.kcl.ac.uk/pbw2011/entity/person/107658#this>
        rdf:type lawd:Person ;
        snap:associatedPlace
                <http://db.pbw.kcl.ac.uk/pbw2011/entity/person/107658#place-1> ,
                <http://db.pbw.kcl.ac.uk/pbw2011/entity/person/107658#place-2> ,
                <http://db.pbw.kcl.ac.uk/pbw2011/entity/person/107658#place-3> ;

<http://db.pbw.kcl.ac.uk/pbw2011/entity/person/107658#place-1>
        rdf:type lawd:Place ;
        rdfs:label "Mesembria (Bulgaria)" ;
        rdfs:comment "Is this the Mesemvriya at http://www.geonames.org/729147/ ?".
<http://db.pbw.kcl.ac.uk/pbw2011/entity/person/107658#place-2>
        rdf:type lawd:Place ;
        rdfs:label "Radolibos (Macedonia)" .
<http://db.pbw.kcl.ac.uk/pbw2011/entity/person/107658#place-3>
        rdf:type lawd:Place ;
        rdfs:label "Soudaga (Macedonia)" .
~~~~