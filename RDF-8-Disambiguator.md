## 8. Disambiguators (optional)

Disambiguators in SNAP terms are pieces of information (such as home, floruit, titles, or other labels) which in addition to providing prosopographical details (that are generally beyond the scope of this interchange recommendation) that are essential to the disambiguation of a person from their homonyms, and as such may serve almost as part of the identifying nomenclature for the person. Examples include “Alexander of Aphrodisias”, “the fourth-century Dionysius”, “Plato the Dramatist”, “Apollonius of Rhodes”, “Hippomedon who took part in the attack on Thebes”, “Brutus the killer of Caesar”.

SNAP recommends four specific subcategories of Disabiguator:

   1. [Associated place](RDF-8.1-Place)
   1. [Associated date](RDF-8.2-Date)
   1. [Occupation or titles](RDF-8.3-Titles)
   1. [Associated event](RDF-8.4-Event)

### General Disambiguators

If you have general disambiguation terms that either do not fit into the three above categories, or which you cannot programmatically divide between across a large dataset, you may use the superclass property, `snap:disambiguator`.

~~~~
<http://data.perseus.org/catalog/urn:cts:greekLit:tlg2627>
        rdf:type lawd:Person ;
        foaf:name "Damianus" ;
        snap:disambiguator  "Larissaeus" , "Philosophos" .
~~~~