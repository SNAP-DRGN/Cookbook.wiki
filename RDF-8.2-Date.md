## 8.b Date

Your database may express a complex set of dating information related to your person, the sources for her, specific or approximate, certain or otherwise, etc.; or it may contain only a document date, only a date of death, an undifferentiated “floruit”, or no dating information at all. Many large datasets will not have the capacity to distinguish between dates relating to a person and associated dates relating to events or documents, and so the SNAP recommendations allows in the first instance a single date in as simple a form as possible, using the property `snap:associatedDate` to record a best-guess date range that can reasonably be assumed to overlap with the life of the person.

Please express this date as an ISO 8601 date (`YYYY[-MM-DD]`) or time interval (`<start>`/`<end>`)

~~~~
<http://www.example.com/person/123>
        snap:associatedDate "0101/0200" .
                /* (example of a “second century” person) */

<http://www.example.com/person/456>
        snap:associatedDate "0212-03-15/0270-12" .
                /* (example of a person known to have been born on March 15th 212 CE
                and to have died some time in December 270.) */

<http://www.trismegistos.org/person/181>
        snap:associatedDate "-0199/-0062" .
 
<http://www.lgpn.ox.ac.uk/id/V5a-47783>
        snap:associatedDate "0183/0183" .
                /* (example of a person whose sole or primary attestation is in a text
                or regarding an event dated to precisely 183 CE, at the time of which
                their age was presumably not known.) */
~~~~

#### Note

There is curently discussion as to where to recommend (a) more finely grained types of dates (subclass: floruit, reign, birth/death, etc.), and/or (b) explicit imprecision in date spans (e.g. `periodo:earliestDate` and `latestDate`).

TBA
