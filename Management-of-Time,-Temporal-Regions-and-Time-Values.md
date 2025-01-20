This is a major issue in historical research and more generally in all disciplines concerned with the past.

### References

*   [Time Ontology in OWL](https://www.w3.org/TR/owl-time/)
    *   Regarding the treatment of different calendars and/or ways of defining time in different contexts, cf. following paper that was integrated into the W3C Time Ontology: Cox Simon J. D., « Time ontology extended for non-Gregorian calendar applications », Semantic Web 7 (2), 01.01.2016, pp. 201‑209, [https://doi.org/10.3233/SW-150187.](https://doi.org/10.3233/SW-150187.)
*   CIDOC CRM 7.1.3, paragraphe "Temporal Relations" and scope notes
*   DOLCE Deliverable D-18

### Main Issues

* A _Temporal Entity_ in CIDOC CRM is an observable phenomenon happening over a limited extent in time. The ontological substance of this class is therefore different than the OWL-Time specification _Temporal entity_ which is "A temporal interval or instant" and therefore corresponds to the _crm:E52 Time-Span_ class.
* A second relevant difference and issue is that the CIDOC CRM declares the Allen properties (relative situation of temporal entities) at the level of the crm:E2 Temporal Entity class while the Time ontology declares them with the class time:ProperInterval, a subclass of time:TemporalEntity
* The third issue is the explicit situation of a time-span or event (two different ontological substances) with regard to time reference systems, e.g. the Julian or Gregorian Calendar. OWL-Time combines properties declared at the level of time:TemporalEntity (:hasBeginning, :hasEnd and :hasTemporalDuration ) with those declared in relation to the time:TemporalPosition class and subclasses. The CIDOC CRM declares some properties as proper to time-spans (P81 ongoing throughout: E61 Time Primitive; P82 at some time within: E61 Time Primitive) while the definition of time primitives is declared as being out of the scope of this ontology.
* Finally there is the issue of the time reference system (Gregorian Calendar or any other calendar as frame of the time-span declaration), not addressed in the CIDOC CRM regarding crm:E52 Time-Span (or devoluted to the crm:E61 Time Primitive definition in implementing projects) — and explicitely addressed at the time:TemporalPosition level with subclasses allowing to virtually cope with most situation in ancient or not standard calendars.

### SDHSS Solution

* We first apply the DOLCE analysis and declare crm:E52 Time-Span, time:TemporalEntity and time:TemporalPosition as regions in the temporal, conventional space. They are therefore Abstracts in the sense of DOLCE. In contrast, the crm:E2 Temporal Entity class is a DOLCE perdurant, with no correspondence in the Time Ontology.
* We consider that temporal entities, as observable phenomena happening in time, can be certainly associated with their projection in conventional time-spans, be this crm:E52 Time-Span instances (with the projection expressed by the crm:P4 has time-span property) or time:TemporalEntity instances
* But we also consider that as phenomena happening in time (whatever time philosophically is) these phenomena can be directly situated in relation to temporal positions, understood as equivalent to time:TemporalPosition and subclasses, i.e. as DOLCE abstracts, "the temporal location of an occurrence, whose quale is a region in the temporal space"
* We therefore propose to enrich the expressivity of the CIDODC CRM using SDHSS new properties that directly associate the class crm:E2 Temporal Entity with the new sdh:C... Temporal Location class:
  * hasBeginningAfter
  * hasBeginningOn
  * hasBeginningAfter
  * atSomeTimeWithin
  * hasEndAfter
  * hasEndOn
  * hasEndBefore
* sdh:C... Temporal Location instances will be identified with URI as they can be, e.g. the 19th century, 1945, July 2003, and will provide an explicit relation to a temporal reference systems (all possible different calendars) with different properties to provide temporal definition properties in string or other formats.
* We consider to use the Allen properties as declared in CIDOC CRM at crm:E2 Temporal Entity level, which is really meaningful in the sense of situationg events in relation to one another, and will also provide a 'duration' property for the events themselves (and not just their projection into time-spans).
