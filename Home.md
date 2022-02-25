The SNAP:DRGN cookbook includes guidelines of two kinds:

1. General recommendations for making digital publications of historical person-data or prosopography interoperable, including the use of stable, dereferenceable URIs, open standards, linking to other datasets, among other things.
1. A proposal for the use of RDF and a working ontology for expressing a minimalist subset of any given person-dataset or prosopography to maximise interoperability.

Together these are intended to enable the alignment of datasets collecting historical person and the annotation of person references in digital editions and other sources to disambiguated authorities of person records. (For example, a scholar might create merge statements about two person-datasets, neither of which she was responsible for. You might annotate your texts with person uris without having any role in creating or encoding the prosopography to which you are normalizing.)

SNAP takes inspiration from and is an active member of the [Pelagios Network](http://pelagios.org/).

## Table of contents

### “Scenario 1”: advice for digital publications of person-data

* [General advice](General-advice)

### “Scenario 2”: RDF interchange format for person-data

* [Namespace prefixes used in this cookbook](RDF-Namespaces)

#### Required components

1. [URI](RDF-1-URI)
2. [Type](RDF-2-Type)
3. [“Human-readable” citation](RDF-3-Citation)
4. [Publisher and collection](RDF-4-Collection)

#### Recommended components

5. [Name·s](RDF-5-Names)
6. [Attestation and citations](RDF-6-Attestation)
7. [Other identifiers](RDF-7-Other-identifiers)

#### Optional components

8. [Disambiguators](RDF-8-Disambiguator):
   1. [Associated place](RDF-8.1-Place)
   1. [Associated date](RDF-8.2-Date)
   1. [Occupation or titles](RDF-8.3-Titles)
   1. [Associated event](RDF-8.4-Event)
9. [Gender](RDF-9-Gender)
10. [Relationships](RDF-10-Relationships)

### “Scenario 3”: Alignment between person-records

1. See “7. [Other identifiers](RDF-7-Other-identifiers)” above.
2. A recommendation similar to Pelagios' [Linked Places Format](https://github.com/LinkedPasts/linked-places-format) may be added at a future stage of work.
3. Previous versions of the SNAP Cookbook recommended a solution that involved minting "SNAP URIs" for merged person records, but this is no longer part of the SNAP recommendations.

### “Scenario 4”: Scholarly annotation of person-records

* _perhaps to be added at a future stage of work_

### “Scenario 5”: Annotating your text with a SNAP URI

* We recommend the use of the [Web Annotation Format](https://www.w3.org/TR/annotation-model/) for annotating person references in digital texts with person URIs, along the lines of the usage recommended by the [Pelagios Network](https://pelagios.org/) and the [Recogito](https://recogito.pelagios.org/) tool for place annotations.

## Authors

#### 2014–15 Team

* Gabriel Bodard (University of London)
* Hugh Cayless (Duke University)
* Mark Depauw (KU Leuven)
* Leif Isaksen (University of Exeter)
* K. Faith Lawrence (The National Archives)
* Sebastian Rahtz (Oxford University)

#### Other contributors

* Tom Gheldof (KU Leuven)
* Greta Hawes (Australian National University)
* Richard Light (Free UK Genealogy)
* R. Scott Smith (University of New Hampshire)
* Rada Varga (Babeș-Bolyai University, Cluj-Napoca)

## Further reading

* Bodard G. 2021. “Linked Open Data for Ancient Names and People,” in _Linked Open Data for the Ancient Mediterranean: Structures, Practices, Prospects_ (edd. Bond, Dilley, Horne). _ISAW Papers_ 20 (2021). Available: http://dlib.nyu.edu/awdl/isaw/isaw-papers/20-4/
* Bodard G., Cayless H., Depauw M., Isaksen L., Lawrence K.F., Rahtz S.† 2017. “Standards for Networking Ancient Person-data: Digital approaches to problems in prosopographical space.” _Digital Classics Online_ 3.2 (2017). Available: http://dx.doi.org/10.11588/dco.2017.0.37975
* Lawrence K.F., Bodard G. 2015. "Prosopography is Greek for Facebook: The SNAP:DRGN Project." _Proceedings of the ACM Web Science Conference_ (New York: Association for Computing Machinery, 2015). DOI: http://dx.doi.org/10.1145/2786451.2786496 
* Bodard G., Giovanetti F., Jean-Marie E., King E., Rublack A., Ying K. 2015. “Networking Ancient People - Engaging New Researchers.’ In ed. Andrew Prescott, _Big Data in The Arts and Humanities: Some Arts and Humanities Research Council Projects_ (University of Glasgow Press, 2015)
