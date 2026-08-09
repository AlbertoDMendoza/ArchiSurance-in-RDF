The ArchiSurance Case Study is a fictitious example developed to illustrate the use of the ArchiMate® modeling language in the context of the TOGAF® framework.

ArchiSurance model has been converted from XML to RDF using the ArchiMate Ontology, from the ArchiMate 3.1 Exchange XML case study file (`archisurance_3.1-revised.xml`) via the [archimate2xml](https://github.com/AlbertoDMendoza/archimate2xml) canonical converter.

`ArchiSurance.ttl` uses the canonical Mendoza ArchiMate RDF form: elements as typed resources, relationships as native RDF object-property triples, and relationship metadata (identifier, name, description) attached via RDF-star on the quoted triple.

10 of the 610 relationships in the source model are `Association`s that connect to another relationship rather than to an element (e.g. an association annotating a `Flow`). The canonical form has no addressable resource for a relationship, so these 10 could not be represented and were omitted.
