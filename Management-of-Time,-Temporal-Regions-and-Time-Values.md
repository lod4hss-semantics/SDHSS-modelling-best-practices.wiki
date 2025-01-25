[FB, 25 January 2025]

This is a major issue in historical research and more generally in all disciplines concerned with the past.

### References

*   [Time Ontology in OWL](https://www.w3.org/TR/owl-time/)
    *   Regarding the treatment of different calendars and/or ways of defining time in different contexts, cf. following paper that was integrated into the W3C Time Ontology: Cox Simon J. D., « Time ontology extended for non-Gregorian calendar applications », Semantic Web 7 (2), 01.01.2016, pp. 201‑209, [https://doi.org/10.3233/SW-150187.](https://doi.org/10.3233/SW-150187.)
*   CIDOC CRM 7.1.3, paragraphe "Temporal Relations" and scope notes
*   DOLCE Deliverable D-18

### Main Issues

*   A _Temporal Entity_ in CIDOC CRM is an observable phenomenon happening over a limited extent in time. The ontological substance of this class is therefore different than the OWL-Time specification _Temporal entity_ which is "A temporal interval or instant" and therefore corresponds to the _crm:E52 Time-Span_ class.
*   A second relevant difference and issue is that the CIDOC CRM declares the Allen properties (i.e. the relative situation of temporal entities to one another) at the level of the crm:E2 Temporal Entity class while the Time ontology declares them for the class time:ProperInterval, a subclass of time:TemporalEntity.
*   The third issue is the explicit situation of a time-span or a temporal event (two different ontological substances) with regard to time reference systems, e.g. the Julian or Gregorian Calendar. OWL-Time combines properties declared at the level of time:TemporalEntity (:hasBeginning, :hasEnd and :hasTemporalDuration ) with those declared in relation to the time:TemporalPosition class and subclasses. The CIDOC CRM declares some properties as proper to time-spans (P81 ongoing throughout: E61 Time Primitive; P82 at some time within: E61 Time Primitive) while the definition of time primitives is declared as being outside the scope of this ontology.
*   Finally there is the issue of the time reference system (Gregorian Calendar or any other calendar as frame of the time-span declaration), not addressed in the CIDOC CRM regarding _crm:E52 Time-Span_ (or devoluted to the _crm:E61 Time Primitive_ definition in implementing projects) — and explicitely addressed at the time:TemporalPosition level with subclasses allowing to virtually cope with most situations in ancient or not standard calendars.

### SDHSS Solution

*   We first apply the DOLCE analysis and observe that crm:E52 Time-Span, time:TemporalEntity and time:TemporalPosition can be interpreted as being regions or extensions in the temporal, conventional space. In this case they appear to be Abstracts in the sense of DOLCE. In contrast, the crm:E2 Temporal Entity class is a DOLCE perdurant, with no correspondence in the Time Ontology.
*   We consider that temporal entities, as observable phenomena happening in time, can be certainly associated with their projections in conventional time-spans as distinct entities, being these crm:E52 Time-Span instances (with the projection expressed by the crm:P4 has time-span property) or time:TemporalEntity instances. But again, in the perspective of the analyis with DOLCE temporal locations of perdurants, they appear to be qualities that inhere to observable temporal phenomena. A _crm:E52 Time-Span_ as a "real time-span during which the phenomena making up the temporal entity instance were active" (cf. the scope note of the  _crm:P4 has time-span_ property, v. 7.1.3) is the extent in time occupied by and inseparable from the observed phenomenon, that can be situatied in an abstract reference temporal space : "the temporal location of an occurrence [is a quality] whose quale is a region in the temporal space". 
*   We therefore regard perdurants as phenomena that occur in time (whatever time is philosophically) and possess a quality of temporal extent  that can be directly related to temporal positions in an abstract, conventional space with no need of additional, intermediate instances of the the _crm:E52 Time-Span_ class. Temporal positions in SDHSS are equivalent to instances of time:TemporalPosition and subclasses, i.e. they can be interpreted as DOLCE abstracts.
*   We therefore propose to enrich the expressivity of the CIDOC CRM ontology using new SDHSS properties that directly associate the class crm:E2 Temporal Entity with the new sdh:C... Temporal Position class:
    *   hasBeginningAfter
    *   hasBeginningOn
    *   hasBeginningBefore
    *   atSomeTimeWithin
    *   hasEndAfter
    *   hasEndOn
    *   hasEndBefore
* sdh:C... Temporal Position instances will be identified with IRIs as they can be reused in different contexts, e.g. the 19th century, 1945, July 2003, the 4th PM hour of 25th of January 2025, and will provide an explicit relation to a temporal reference systems (all possible different calendars, Julian, ) with different properties to provide temporal definition properties in string or other formats similarly to those of time:TemporalPosition and subclasses.
* We adopt the Allen properties as declared in CIDOC CRM at crm:E2 Temporal Entity level because they allow to easily situate events in relation to one another
* We will also provide a 'duration' property for the events themselves (and not just their projection into time-spans), givent that the temporal location is a quality that inheres in them
*  A temporal position is somewhat comparable to crm:E54 dimensional instances, such as 3 kg, which are simply positions in an abstract reference space or weight.
*  Instances of the _crm:E52 Time-Span_ class can be used in order to provide "abstract temporal extents" (according to one of the two intesions expressed in the CIDOC CRM scope note, v. 7.1.3), whose existence is independent from specific temporal phenomena but result from "a declaration of a temporal extent" that are useful in different contexts (e.g. defining instances of the crm:E93 Presence class)
* SDHSS will provide at least to properties () to define the extent of _crm:E52 Time-Span_ in relation to time position in conventional time extent
