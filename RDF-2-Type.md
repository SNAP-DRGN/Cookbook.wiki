## 2. Type (required)

A type drawn from this list:

* lawd:Person
* lawd:Deity
* lawd:Group

Or, if you cannot distinguish between the above categories, use the catch-all:

* lawd:Agent

When exporting your prosopographical dataset to the SNAP RDF format, you should use whichever of these classes best define the people in your database. Most of these will presumably be people; you may also have groups, families and corporate bodies distinguished, or you may have deities so defined. If you are unable reliably to distinguish between these types in your data, or if you have types that do not fit under any of these four headings, you should use the super-class lawd:Agent encode such persons. (See further [Cayless in SNAP blog 2014-10-10](https://snapdrgn.net/archives/302.html).)

### Code examples
~~~~
<http://www.lgpn.ox.ac.uk/id/V5a-35652> rdf:type lawd:Person .
 
<http://www.trismegistos.org/person/181#this> rdf:type lawd:Person .
 
<http://www.paregorios.org/resources/roman-elites/persons/pir2-a-0653> rdf:type lawd:Person .

<http://data.perseus.org/people/smith:athena-1> rdf:type lawd:Deity .
~~~~

### Definitions from LAWD Ontology

(See [https://github.com/lawdi/LAWD/](https://github.com/lawdi/LAWD/))

**Agent** = prov:Agent

subclasses: Person, Group, Deity

An Agent is an abstract entity which has agency or is considered capable of acting in some way. LAWD Agents are equivalent to PROV-O Agents.

**Person** = crm:E21_Person

Any person, whether real or fictional.

**Group**

Any group, association, family, etc. which may be referred to as a single entity.

**Deity**

Any god, divinity or other sacred being from myth or cult
