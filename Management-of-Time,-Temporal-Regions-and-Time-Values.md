[Francesco Beretta, 25 January 2025; revised 28 April 2026 and 21 October 2026]

Documenting time is a major issue in historical research and more generally in all disciplines concerned with the past.

### References

* [Time Ontology in OWL](https://www.w3.org/TR/owl-time/)
  * Regarding the treatment of different calendars and/or ways of defining time in different contexts, cf. following paper that was integrated into the W3C Time Ontology: Cox Simon J. D., « Time ontology extended for non-Gregorian calendar applications », Semantic Web 7 (2), 01.01.2016, pp. 201‑209, [https://doi.org/10.3233/SW-150187.](https://doi.org/10.3233/SW-150187.)
* CIDOC CRM 7.1.3, paragraphe "Temporal Relations" and scope notes
* DOLCE Deliverable D-18

### Main Issues

* A _Temporal Entity_ in CIDOC CRM is an observable phenomenon happening over a limited extent in time. The ontological substance of this class is therefore different than the one of _Temporal entity_ in the OWL-Time W3C specification which is "A temporal interval or instant" and therefore has the same [**Note** : "similar" would be more appropriate thant "the same" - **Answer**: I don't agree: both are extents in abstract time, same substance then ] ontological substance of the _crm:E52 Time-Span_ class.
* A relevant difference is that the CIDOC CRM 7 declares the Allen properties (i.e. the relative situation of temporal entities to one another) at the level of the crm:E2 Temporal Entity class, i.e. the temporal phenomenon, while the *Time ontology* declares them for the class time:ProperInterval, a subclass of time:TemporalEntity. [**Note** : This makes sense because, from the OTO perspective, the entity with which a time:Temporal Entity is associated is not necessarily equivalent to a crm:E2 Temporal Entity; it was therefore necessary to introduce Allen’s relations at the level of the time:Temporal Entity. For CIDOC CRM, the problem doesn't arise as it is event-centred. **Answer**: I don't agree: you can sue a time span that is declared as "done in a business contract" (see the scope note). This is also a time-span, no corresponding temporal entity]
* The third observation we can make is about the explicit situation of a time-span or a temporal event (with their two different ontological substances) with regard to time reference systems, e.g. the Julian or Gregorian Calendar [**Note** : In other words, we are dealing here with absolute chronology, i.e. the position of the time trace within a time frame **Answer**: the time span is an extent at some position, the calendar comes with the time primitives]. OWL-Time combines properties declared at the level of time:TemporalEntity (:hasBeginning, :hasEnd and :hasTemporalDuration ) with those declared in relation to the time:TemporalPosition class and subclasses. The CIDOC CRM declares some properties as proper to time-spans (P81 ongoing throughout: E61 Time Primitive; P82 at some time within: E61 Time Primitive) while the definition of time primitives is declared as being outside the scope of this ontology. Regarding instances of crm:E2 Temporal Entity, they are associated to their projection in time, crm:E52 Time Span, using just one property, the _crm:P4 has time-span_ property.
* Finally there is the question of the time reference system (Gregorian Calendar or any other calendar as frame of the time-span declaration), not addressed in the CIDOC CRM regarding _crm:E52 Time-Span_ (or devoluted to the _crm:E61 Time Primitive_ definition in implementing projects) — and explicitely addressed at the time:TemporalPosition level with subclasses allowing to virtually cope with most situations in ancient or not standard calendars.
* [**Note**: there is also the issue of managing the uncertainty of the explicit temporal reference expressed in a particular TRS, an uncertainty which had been implemented in the BHP. This issue is not addressed directly in the CIDOC CRM as it falls within the scope of the ‘crm:Time Primitive’ level, but is mentioned in relation to the implementation of the model in RDF. **Answer** in CIDOC CRM it is managed with the notion of the fuzzy borders, (P81 ongoing throughout: E61 Time Primitive; P82 at some time within: E61 Time Primitive)]

### SDHSS Solution and Proposal

* We first apply the DOLCE ontological analysis and observe that crm:E52 Time-Span and time:TemporalEntity can be interpreted as being regions or extensions in the temporal, abstract space that can be situated in conventional temporal reference systems using respectively crm:E61 Time Primitive or time:TemporalPosition instances. These classes appear to have the ontological substance of Abstracts in the sense of DOLCE. In contrast, the crm:E2 Temporal Entity class is a DOLCE perdurant, with no correspondence in the Time Ontology.
* We further consider that CIDOC CRM temporal entities, as observable phenomena happening in time, can be certainly associated with their projections in the abstract temporal space conceptualised as distinct entities belonging to the class crm:E52 Time-Span (or time:TemporalEntity in OWL Time). But again, in the perspective of the analyis of DOLCE, *temporal extents of perdurants* can be interpreted as *qualities that inhere to observable temporal phenomena*, that are therefore defined by them and cannot exist independently from them. A _crm:E52 Time-Span_ as a "real time-span during which the phenomena making up the temporal entity instance were active" (cf. the scope note of the  _crm:P4 has time-span_ property, v. 7.1.3) is the extent in time occupied by and inseparable from the observed phenomenon, that can be situated in an abstract reference temporal space : "the temporal location of an occurrence [is a quality] whose quale is a region in the temporal space" (DOLCE, Wonderweb D18).
* An instance of the crm:E52 Time-Span class is a temporal extent at a given position in the abstract space of time [**Note**: it would be clearer to refer to a ‘temporal extent’, as the term ‘position’ implies a system of temporal localisation and is more closely associated with the concept of a ‘Time Primitive’ or ‘Temporal Position’ **Answer**: adapted, hope is more clear now]. It is therefore somewhat comparable to a crm:E54 Dimension instance, such as 3 kg, which is simply a position in an abstract reference space or weight, with a value and a measurement unit [Note : the value and the unit are the primitive value **Answer**: only the value, the unit is a type identified by a URI].
* From this point of view, we can consider that perdurants, as phenomena that occur in time (whatever time is philosophically), and that possess the quality of temporal extent, could be directly related to temporal positions defined in an abstract, conventional space without the need of additional, intermediate instantiation of the crm:E52 Time-Span class to represent the extension in time of each of them. In other words, the extension in time is an intrinsic quality of perdurants (crm:E2 Temporal Entity) that cannot be separated from them and which can be approximated using time coordinates. [**Note**: the crm:E52 Time-Span is this "intrinsic quality of a perdurant" if you suppress it you remove it you remove this quality and the entity is no more a perdurant **Answer**: precisely not, it's an additional entity, distinct in substance and identity, that can be defined as a projection of a temporal entity in the abstract space of time (one thing) or as declarative time-spans defined by some declaration - the extent in time is inherent to Temporal entities ]
* Instances of crm:E52 Time Span are temporal extents [**Note** : temporal position stricto sensu as a position in an abstract, conventional space are not instances of crm52 Time Span, they are Time Primitives and indeed are equivalent to time:Temporal Position ** Answer** Temporal extent not position, corrected] and have the same ontological substance as instances of time:TemporalPosition and subclasses, i.e. they can be interpreted as DOLCE abstracts, i.e. as non phenomenal "regions in the temporal space". They should be provided with a clear definition (e.g. "the year 1901") allowing to clearly identify them in view of associating them, if needed, to multiple perdurants (instances of crm:E2 Temporal Entity). [**Note** : The association of a crm:E52 Time Span with several enduring entities can only be exceptional, as the temporal quality of an enduring entity is specific and intrinsic to it (DOLCE); the crm:E52 Time Span of two crm:E2 Temporal Entities is identical only in the case of total simultaneity (CIDOC CRM) **Answer** That's precisely the reason not to follow the conceptualisation of CIDOC CRM that introduces inconsistency and redundancy: two possible, quite different substances of crm:E52 Time Span; many temporal entities could have the same time span (cf. the quantifiers of crm:P4), which is hardly observable; if just de facto one time span per temporal entity, as an intrinsic quality why this overkill of an additional distinct URI ? ]
* We thus conclude that there are two possible scenarii:
  - instances of the crm:E2 Temporal Entity class are directly situated in time reference systems just using time primitives and new specific properties
  - instances of the crm:E52 Time-Span class are created as well identified periods, e.g. 'Mai 1968', and several temporal phenomena (strikes, elections, etc.) can be situated in relation to them, also using new, specific properties.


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

[**Note** : This relates more to crm:E61 Time Primitive and can be handled using properties that are not described in the CIDOC CRM standard 7.1.3 but are provided as part of its RDF implementation (P81a, P81b, P82a and P82b)]

* the crm:E52 Time-Span instances as targets of these properties will be identified with IRIs and clear definitions allowing them to be reused in different contexts.
  * e.g. we will create the 19th century, 1945, July 2003, 7 June 2005, the 4th PM hour of 25th of January 2025.
  * the intended instances are moments in conventional time spaces and therefore a dedicated property will associate the time span to a specific calendar: Gregorian, Julian, French revolutionary (a subclass of crm:E55 Type).
  * it should be avoided to recreate the same time-span in the same project with a different URI. As declaratively defined time-spans these instances should be clearly identifiable.
[**Note** : The proposal would instead be to create a crm:E52 Time Span for each crm:E2 Temporal Entity (we have no choice from an ontological perspective; otherwise, it would not be a temporal entity), but not to reuse them (barring exceptions).
This Time Span may have several names, each defined according to the relevant TRS (French Revolutionary Calendar, Hijri year, etc.)]
  * According to the scope note of the  _crm:E52 Time-Span_ class, instances of it can be also used in order to provide arbitrary, "abstract temporal extents" (according to one of the two intensions expressed in the CIDOC CRM scope note, v. 7.1.3), whose existence is independent from specific temporal phenomena but result from "a declaration of a temporal extent" and that are useful in different contexts (e.g. defining instances of the crm:E93 Presence class or the extent of a business contract, as stated in the CIDOC CRM scope note)
* for positioning these time-spans in reference spaces of values, we can use properties already defined for the crm:E52 Time-Span class, and notably [crm:P81 ongoing throughout](https://ontome.net/property/71/namespace/188 "CIDOC CRM version 7.1.3") → [crm:E61 Time Primitive](https://ontome.net/class/335/namespace/188).
* We create a specific subclass of crm:E61 Time Primitive: [sdh-short:C1 Standard Date-Time](https://ontome.net/class/1888), that explicitely defines the format dates should have in information systems adopting the SDHSS best practices. 
  * As a subclass of CRM E61 'Time Primitive', instances of this class can be used straightforwardly to provide standard datations of time spans. They can also be used as targets of shortcut properties that directly associate crm:E2 Temporal entity instances to time primitives (see below). 
* We adopt the Allen properties as declared in CIDOC CRM at crm:E2 Temporal Entity level because they allow to easily situate events in temporal relative relation to one another [ OK]
* We will also provide a 'duration' property for the temporal phenomena themselves (and not just their projection into time-spans), given that we consider the temporal extent as being a quality that inheres to the temporal phenomena themselves [**Note** : Duration is a property of ‘time span’; in a sense, it characterises this temporal extension. It is therefore preferable to place it at this level rather than at the level of crm:E2 Temporal Entity. Indeed, this is what OTO does, where duration relates to ‘time:Temporal Entity’, and what CIDOC CRM does (crm:P191: has duration).]




#### Shortcuts approach

* SDHSS provides shortcut properties to directly express the position of temporal phenomena in relation to a standard time expression, e.g. crm:E2 Temporal Entity -> [sdh-short:P1 at some time within](https://ontome.net/property/3086/namespace/327) -> [sdh-short:C1 Standard Date-Time](https://sdhss.org/ontology/crm-supplement/C39)
[**Note**: We should discuss the specific use cases where this shortcut might be useful, as they are not clearly defined.]

