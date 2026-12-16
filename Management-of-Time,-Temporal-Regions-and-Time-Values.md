[Francesco Beretta, 25 January 2025; revised 28 April 2026 and 21 October 2026]

Documenting time is a major issue in historical research and more generally in all disciplines concerned with the past.

### References

* [Time Ontology in OWL](https://www.w3.org/TR/owl-time/)
  * Regarding the treatment of different calendars and/or ways of defining time in different contexts, cf. following paper that was integrated into the W3C Time Ontology: Cox Simon J. D., « Time ontology extended for non-Gregorian calendar applications », Semantic Web 7 (2), 01.01.2016, pp. 201‑209, [https://doi.org/10.3233/SW-150187.](https://doi.org/10.3233/SW-150187.)
* CIDOC CRM 7.1.3, paragraphe "Temporal Relations" and scope notes
* DOLCE Deliverable D-18

### Main Issues

* A _Temporal Entity_ in CIDOC CRM is an observable phenomenon happening over a limited extent in time. The ontological substance of this class is therefore different than the one of _Temporal entity_ in the OWL-Time W3C specification which is "A temporal interval or instant" and therefore has the same ontological substance of the _crm:E52 Time-Span_ class.
* A relevant difference is that the CIDOC CRM 7 declares the Allen properties (i.e. the relative situation of temporal entities to one another) at the level of the crm:E2 Temporal Entity class, i.e. the temporal phenomenon, while the *Time ontology* declares them for the class time:ProperInterval, a subclass of time:TemporalEntity.
* The third observation we can make is about the explicit situation of a time-span or a temporal event (with their two different ontological substances) with regard to time reference systems, e.g. the Julian or Gregorian Calendar. OWL-Time combines properties declared at the level of time:TemporalEntity (:hasBeginning, :hasEnd and :hasTemporalDuration ) with those declared in relation to the time:TemporalPosition class and subclasses. The CIDOC CRM declares some properties as proper to time-spans (P81 ongoing throughout: E61 Time Primitive; P82 at some time within: E61 Time Primitive) while the definition of time primitives is declared as being outside the scope of this ontology. Regarding instances of crm:E2 Temporal Entity, they are associated to their projection in time, crm:E52 Time Span, using just one property, the _crm:P4 has time-span_ property.
* Finally there is the question of the time reference system (Gregorian Calendar or any other calendar as frame of the time-span declaration), not addressed in the CIDOC CRM regarding _crm:E52 Time-Span_ (or devoluted to the _crm:E61 Time Primitive_ definition in implementing projects) — and explicitely addressed at the time:TemporalPosition level with subclasses allowing to virtually cope with most situations in ancient or not standard calendars.

### SDHSS Solution and Proposal

* We first apply the DOLCE ontological analysis and observe that crm:E52 Time-Span and time:TemporalEntity can be interpreted as being regions or extensions in the temporal, abstract space that can be situated in conventional temporal reference systems using respectively crm:E61 Time Primitive or time:TemporalPosition instances. These classes appear to have the ontological substance of Abstracts in the sense of DOLCE. In contrast, the crm:E2 Temporal Entity class is a DOLCE perdurant, with no correspondence in the Time Ontology.
* We further consider that CIDOC CRM temporal entities, as observable phenomena happening in time, can be certainly associated with their projections in the abstract temporal space conceptualised as distinct entities belonging to the class crm:E52 Time-Span (or time:TemporalEntity in OWL Time). But again, in the perspective of the analyis of DOLCE, *temporal extents of perdurants* can be interpreted as *qualities that inhere to observable temporal phenomena*, that are therefore defined by them and cannot exist independently from them. A _crm:E52 Time-Span_ as a "real time-span during which the phenomena making up the temporal entity instance were active" (cf. the scope note of the  _crm:P4 has time-span_ property, v. 7.1.3) is the extent in time occupied by and inseparable from the observed phenomenon, that can be situated in an abstract reference temporal space : "the temporal location of an occurrence [is a quality] whose quale is a region in the temporal space" (DOLCE, Wonderweb D18).
* A temporal position, i.e. an instance of the crm:E52 Time-Span class, is therefore somewhat comparable to a crm:E54 Dimension instance, such as 3 kg, which is simply a position in an abstract reference space or weight, with a vealue and a measurement unit.
* From this point of view, we can consider that perdurants, as phenomena that occur in time (whatever time is philosophically), and that possess the quality of temporal extent, could be directly related to temporal positions defined in an abstract, conventional space without the need of additional, intermediate instantiation of the crm:E52 Time-Span class to represent the extension in time of each of them. In other words, the extension in time is an intrinsic quality of perdurants (crm:E2 Temporal Entity) that can be projected by an approximation of time coordinates. 
* Temporal positions (instances of the crm:E52 Time-Span class) are equivalent to instances of time:TemporalPosition and subclasses, i.e. they can be interpreted as DOLCE abstracts, i.e. as abstract, non phenomenal "regions in the temporal space". They should be provided with a clear definition (e.g. "the year 1901") allowing to clearly identify them in view of associating them, if needed, to multiple perdurants (instances of crm:E2 Temporal Entity).
* We thus conclude that there are two possible scenarii:
  - instances of the crm:E2 Temporal Entity class are situated in time just using time primitives and new specific properties
  - instances of the crm:E52 Time-Span class are created as well identified abstract periods, e.g. 'Mai 1968', and several temporal phenomena (strikes, elections, etc.) situated in relation to them, also using new, specific properties.


### Proposed extension of CIDOC CRM

We will first present the more complex treatment of temporal properties, then the shortcut properties allowing to directly associate crm:E2 Temporal Entity instances to time primitives

#### More developed approach
 
* We propose to enrich the expressivity of the CIDOC CRM ontology using new SDHSS properties that associate the class crm:E2 Temporal Entity with the crm:E52 Time-Span class providing a more specific and explicit meaning than the _crm:P4 has time-span_ property:

  * hasBeginningAfter
  * hasBeginningOn
  * hasBeginningBefore
  * atSomeTimeWithin
  * ontoingTroughout
  * hasEndAfter
  * hasEndOn
  * hasEndBefore

* the crm:E52 Time-Span instances as targets of these properties will be identified with IRIs and clear definitions allowing them to be reused in different contexts.
  * e.g. we will create the 19th century, 1945, July 2003, 7 June 2005, the 4th PM hour of 25th of January 2025.
  * the intended instances are moments in conventional time spaces and therefore a dedicated property will associate the time span to a specific calendar: Gregorian, Julian, French revolutionary (a subclass of crm:E55 Type).
  * it should be avoided to recreate the same time-span in the same project with a different URI. As declaratively defined time-spans these instances should be clearly identifiable.
  * According to the scope note of the  _crm:E52 Time-Span_ class, instances of it can be also used in order to provide arbitrary, "abstract temporal extents" (according to one of the two intensions expressed in the CIDOC CRM scope note, v. 7.1.3), whose existence is independent from specific temporal phenomena but result from "a declaration of a temporal extent" and that are useful in different contexts (e.g. defining instances of the crm:E93 Presence class or the extent of a business contract, as stated in the CIDOC CRM scope note)
* for positioning these time-spans in reference spaces of values, we can use properties already defined for the crm:E52 Time-Span class, and notably [crm:P81 ongoing throughout](https://ontome.net/property/71/namespace/188 "CIDOC CRM version 7.1.3") → [crm:E61 Time Primitive](https://ontome.net/class/335/namespace/188).
* We create a specific subclass of crm:E61 Time Primitive: [sdh-short:C1 Standard Date-Time](https://ontome.net/class/1888), that explicitely defines the format dates should have in information systems adopting the SDHSS best practices
  * As a subclass of CRM E61 'Time Primitive', instances of this class can be used straightforwardly to provide standard datations of time spans. They can also be used as targets of shortcut properties that directly associate crm:E2 Temporal entity instances to time primitives (see below). 
* We adopt the Allen properties as declared in CIDOC CRM at crm:E2 Temporal Entity level because they allow to easily situate events in temporal relative relation to one another
* We will also provide a 'duration' property for the temporal phenomena themselves (and not just their projection into time-spans), given that we consider the temporal extent as being a quality that inheres to the temporal phenomena themselves


#### Shortcuts approach

* SDHSS provides shortcut properties to directly express the position of temporal phenomena in relation to a standard time expression, e.g. crm:E2 Temporal Entity -> [sdh-short:P1 at some time within](https://ontome.net/property/3086/namespace/327) -> [sdh-short:C1 Standard Date-Time](https://sdhss.org/ontology/crm-supplement/C39)

