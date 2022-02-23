## 5. Name (recommended) 

It is recommended you provide a human-readable and searchable name string as a `foaf:name` (even if you also have unambiguous and machine-actionable URIs for names). It may be useful to provide this in several languages or transliteration schemes (e.g. original language; Latin transliteration; common English or other modern language form).

### Examples

~~~~
<http://db.pbw.kcl.ac.uk/pbw2011/entity/person/107658>
        rdf:type lawd:Person ;
        foaf:name "Leon Diabatenos, protovestes"@en , "κυρῶ Λέοντι"@grc .

<http://catalog.perseus.org/catalog/urn:cts:greekLit:tlg0003>
        rdf:type lawd:Person ;
        foaf:name "Thucydides"@en , "Θουκυδίδης"@grc .
~~~~

You may also link to a name entity which has more information, e.g. on normalized/declined forms and other name variants, using the `lawd:hasName` property.

### Examples

~~~~
<http://www.lgpn.ox.ac.uk/id/V5a-35652#this>
  	foaf:name "Ἀπολλώνιος"@grc , "Apollwnios"@grc-Latn ,
        	"Apollonius"@en , "ابولونيوس"@ar
  	lawd:hasName <http://www.lgpn.ox.ac.uk/nym/nApollw1nios> .
 
<http://www.trismegistos.org/person/181#this>
  	foaf:name "Πετεαρσεμθευς"@grc ;
  	lawd:hasName <http://www.trismegistos.org/name/860#this> .
~~~~

If you have other tables, i.e. of personal names, these may also be encoded in SNAP RDF as top-level entities with type `lawd:PersonalName`, e.g.:

~~~~
<http://www.lgpn.ox.ac.uk/nym/nSuntu1ch>
  	rdf:type lawd:PersonalName ;
  	lawd:primaryForm "Συντύχη"@grc ,
        	"Suntuch"@grc-Latn .
 
<http://www.paregorios.org/resources/roman-elites/names/pir2/a-0653>
  	rdf:type lawd:PersonalName ;
  	lawd:primaryForm "APPIVS ANNIVS GALLVS"@lat .
 
<http://www.trismegistos.org/name/860#this>
  	rdf:type lawd:PersonalName ;
  	lawd:primaryForm "Πετεαρσεμθευς"@grc ,
        	"Peteharsomtous"@en .
~~~~

Names can have primary and variant forms, and can, like Persons, have Attestations:

~~~~
<http://www.trismegistos.org/name/509#this>
  	rdf:type lawd:PersonalName ;
  	dct:publisher <http://www.trismegistos.org> ;
  	lawd:primaryForm "Νεχθανούπιος"@grc , "Nechtanoupis"@en ;
  	lawd:variantForm ""@egy-Egyd ;
  	lawd:hasAttestation <http://www.trismegistos.org/ref/852#this> .
~~~~

If you do not have uris for names in your database, the `lawd:hasName` property above may be omitted.
