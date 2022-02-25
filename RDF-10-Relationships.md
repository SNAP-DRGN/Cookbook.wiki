## 10. Relationship(s) (optional)

Familial relationships and similar bonds that are part of the identity of a person may be expressed by means of the `snap:hasBond` property, pointing to a generated identifier for each relationship. The relationships are then defined by means of (1) one or more classes (e.g. “`FatherOf`”, “`WifeOf`”, “`AdoptedFamilyRelationship`”)(n1); (2) a target with the property `snap:bondWith`, indicating the person with whom this relationship is held.

~~~~
<http://www.trismegistos.org/person/181>
        snap:hasBond <http://www.trismegistos.org/person/181#rel-father-180> ;
        snap:hasBond <http://www.trismegistos.org/person/181#rel-son-531> ;
        snap:hasBond <http://www.trismegistos.org/person/181#rel-spouse-13423> .
<http://www.trismegistos.org/person/181#rel-father-180>
        rdf:type snap:SonOf ;
        snap:bondWith <http://www.trismegistos.org/person/180> ;
        rdfs:label "Father: Panebchounis" .
<http://www.trismegistos.org/person/181#rel-son-531>
        rdf:type snap:SonOf ;
        snap:bondWith <http://www.trismegistos.org/person/531> ;
        rdfs:label "Mother: Maithoytes alias Kobaethesis" .
<http://www.trismegistos.org/person/181#rel-spouse-13423>
        rdf:type snap:SpouseOf ;
        snap:bondWith <http://www.trismegistos.org/person/13423> ;
        rdfs:label "Wife: Senesis" .
~~~~

In the next example, we do not have formal identifiers for a father and mother, just their names, so use only the `rdfs:label` notation, without a `snap:bondWith`.

~~~~
<http://www.lgpn.ox.ac.uk/id/V5a-52993>
        snap:hasBond <http://www.lgpn.ox.ac.uk/id/V5a-52993#relationship-1> ,
                <http://www.lgpn.ox.ac.uk/id/V5a-52993#relationship-2> .
<http://www.lgpn.ox.ac.uk/id/V5a-52993#relationship-1>
        rdf:type snap:DaughterOf ;
        rdfs:label "d. Ἀπολλώνιος" .
<http://www.lgpn.ox.ac.uk/id/V5a-52993#relationship-2>
        rdf:type snap:DaughterOf ;
        snap:uncertain "yes" ; /* see below (n2) */
        rdfs:comment "The source is not explicit, but scholars generally assume she was the daughter of Apphias.".
        rdfs:label "d. Ἀφφιάς" .
~~~~

(n1) [2] The common relationship classes available in the SNAP ontology include: `MotherOf`, `FatherOf`, `DaughterOf`, `SonOf`, `SisterOf`, `BrotherOf`, `WifeOf`, `HusbandOf`, `SpouseOf`, `AuntOf`, `UncleOf`, `NieceOf`, `NephewOf`, `GrandmotherOf`, `GrandfatherOf`, `GranddaughterOf`, `GrandsonOf`, `SlaveOf`, `FreedmanOf`, `FreedwomanOf`. Optionally you can dual class the bond to indicate the relationship axis. Examples include: AdoptedFamilyRelationship, StepFamilyRelationship, InLawFamilyRelationship, MaternalFamilyRelationship, PaternalFamilyRelationship. (See the ontology for the full list of currently defined classes: http://snapdrgn.net/ontology).

(n2) The snap:uncertain property is a simple boolean whose only meaningful value is “yes”, meaning that the relationship here declared is in some way insecure or uncertain. Rdfs:comment may be used here (or attached to any top-level entity—person, name, attestation, citation, place, relationship, etc.) to make a general comment or prose description that is not catered for by the ontology, but which might be useful to a human reader.
