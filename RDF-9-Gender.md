## 9. Gender

SNAP does not distinguish between biological, socio-cultural, or chosen sex and gender, but simply recommends that projects indicate the recorded gender of persons (where available) using an open and inclusive property from the [FOAF](http://xmlns.com/foaf/spec/#term_gender) ontology: `foaf:gender`. For most historical projects the suggested values are "`male`" and "`female`", but where needed any other string may be used as the object of this property.

~~~~
<https://iospe.kcl.ac.uk/indices/person/record/person181.html> rdf:type lawd:Person ;
        foaf:name "Agathe daughter of Palk—"@en , "Ἀγ̣ά̣τη υἱὸς τῆς Παλκου"@grc
        foaf:gender "female" .

<http://www.lgpn.ox.ac.uk/id/V5b-45246> rdf:type lawd:Person ;
        foaf:name "Ἀπολλώνιος"@grc ;
        foaf:gender "male" .
~~~~

From the FOAF spec: “Note that FOAF's notion of gender isn't defined biologically or anatomically—this would be tricky since we have a broad notion that applies to all Agents (including robots—e.g. Bender from Futurama is 'male'). As stressed above, FOAF's notion of gender doesn't attempt to encompass the full range of concepts associated with human gender, biology and sexuality. As such it is a (perhaps awkward) compromise between the clinical and the social/psychological. In general, a person will be the best authority on their gender. […] We have tried to be respectful of diversity without attempting to catalogue or enumerate that diversity.”
