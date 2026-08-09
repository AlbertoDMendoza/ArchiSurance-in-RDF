The ArchiSurance Case Study is a fictitious example developed to illustrate the use of the ArchiMate® modeling language in the context of the TOGAF® framework.

ArchiSurance model has been converted from XML to RDF using the ArchiMate Ontology, from the ArchiMate 3.1 Exchange XML case study file (`archisurance_3.1-revised.xml`) via the [archimate2rdf](https://github.com/bp4mc2/archimate2rdf) transformer.

`ArchiSurance.ttl` uses the [ArchiMate Ontology](https://github.com/AlbertoDMendoza/archimate_ontology) as the canonical RDF form: elements as typed resources, relationships as native RDF object-property triples, and relationship metadata (identifier, name, description) attached via RDF-star on the quoted triple.

Note: 10 of the 610 relationships in the source model are `Association` relationships that connect to another relationship rather than to an element. The canonical form has no addressable resource for a relationship to relationship (yet), so these 10 could not be represented and were omitted.
