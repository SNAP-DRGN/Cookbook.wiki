## 6. Attestation and Citation (recommended)

### 6.a Person Attestation

To cite a plain-text bibliographic reference, either to the primary source in which the person appears, or the secondary work that describes the existence of the person,

~~~~
<http://www.lgpn.ox.ac.uk/id/V5a-57002#this>
        rdf:type lawd:Person ;
        lawd:hasAttestation <http://www.lgpn.ox.ac.uk/id/V5a-57002#personref-1>.
<http://www.lgpn.ox.ac.uk/id/V5a-57002#personref-1>
        rdf:type lawd:Attestation ;  
        dct:publisher <http://www.lgpn.ox.ac.uk/> ;  	
        lawd:hasCitation <http://www.lgpn.ox.ac.uk/id/V5a-57002#ref-1> .
<http://www.lgpn.ox.ac.uk/id/V5a-57002#ref-1>
        rdf:type lawd:Citation , cnt:ContentAsText ;
        cnt:chars  "IG XII Suppl. p. 132 no. 796, 2" .
~~~~

If you have a web page with information about this attestation (as Trismegistos does, for example) you may use that address as the URI rather than the `#personref-n` link above. Likewise, if there is a direct link to the primary or secondary text (Papyri.info, Jstor, EDH, etc.), that can also be linked, as in the following example. In any case, it is useful to include the plain text (`ContentAsText`) citation as well as any pages or links.

~~~~
<http://www.trismegistos.org/person/1234#this>
        lawd:hasAttestation <http://www.trismegistos.org/ref/4321> .
<http://www.trismegistos.org/ref/4321>
        rdf:type lawd:Attestation ;
        lawd:hasCitation <http://www.trismegistos.org/ref/4321#citation> .
<http://www.trismegistos.org/ref/4321#citation>
        rdf:type lawd:Citation, cnt:ContentAsText ;
        cnt:chars "BGU I, 100" ; 
lawd:represents <http://papyri.info/ddbdp/bgu;1;100> .

<http://www.lgpn.ox.ac.uk/id/V5a-35652#personref-1>
        rdf:type lawd:Attestation , cnt:ContentAsText ;
        dct:publisher <http://www.lgpn.ox.ac.uk/> ;
        lawd:hasCitation <http://www.lgpn.ox.ac.uk/id/V5a-35652#ref-1> ;
        cnt:chars "Ἀπολλώνιος" .
 
<http://www.trismegistos.org/ref/965#this>
        rdf:type lawd:NameAttestation, lawd:PersonAttestation, cnt:ContentAsText ;
        dct:publisher <http://www.trismegistos.org> ;
        lawd:hasCitation <http://www.trismegistos.org/ref/965#citation> ;
        cnt:chars "Πετεαρσεμθεὺς" .
<http://www.trismegistos.org/ref/965#citation>
        rdf:type lawd:Citation, cnt:ContentAsText ;
        cnt:chars "BGU 3 994, col. 1, 4" ;
        lawd:represents <http://papyri.info/ddbdp/bgu;3;994> .
~~~~

### 6.b Name Attestation

If you separately record the attestation of the name, either as a bibliographic citation, a link to a bibliographic reference, or a link to the primary text itself, please encode this attestation as follows:

~~~~
<http://www.trismegistos.org/ref/1661#name>
        rdf:type lawd:Attestation, cnt:ContentAsText ;
        lawd:conjunctOf <http://www.trismegistos.org/ref/1661#person> ;
        dct:publisher <http://www.trismegistos.org> ;
        lawd:hasCitation <http://www.trismegistos.org/ref/1661#citation> ;
        cnt:chars "Ἀπολλώνιος" .
<http://www.trismegistos.org/ref/1661#citation>
        rdf:type lawd:Citation, cnt:ContentAsText ;
        cnt:chars "BGU 3 993, col. 3, 14" ;
lawd:represents <http://papyri.info/ddbdp/bgu;3;993#this>.
~~~~

### 6.c Citation

A Citation is a bibliographic reference to a resource like a book or an article. The Citation contains both the text of the reference and, if possible, a link to an online version of the resource.

~~~~
<http://www.trismegistos.org/ref/965#citation>
        rdf:type lawd:Citation, cnt:ContentAsText ;
        cnt:chars "BGU 3 994, col. 1, 4" ;
        lawd:represents <http://papyri.info/ddbdp/bgu;3;994> .
 
<http://www.lgpn.ox.ac.uk/id/V5a-36352#ref-1>
        rdf:type lawd:Citation , cnt:ContentAsText ;
        cnt:chars "ISmyrna 690 III, 3" .
~~~~