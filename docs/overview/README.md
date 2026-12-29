# Plant Trait Ontology (TO) at a glance

![Plant Trait Ontology (TO) overview: Reused ontologies; Domain](overview.svg)

Drawn from TO in this repository. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Reused ontologies | Plant Ontology (18) |
| Domain | Multi-tissue plant structure morphology trait (396), Biochemical trait (283), Collective plant structure morphology trait (194), Plant stress response trait (195), Cardinal part of a multi-tissue plant structure morphology trait (118), Plant quality trait (94), Plant growth and development trait (100), Portion of plant tissue morphology trait (62) |

## Relationships on the map

- Multi-tissue plant structure morphology trait → `part of` → Collective plant structure morphology trait
- Collective plant structure morphology trait → `inheres in` → Plant Ontology
- Portion of plant tissue morphology trait → `part of` → Multi-tissue plant structure morphology trait
- Multi-tissue plant structure morphology trait → `inheres in` → Plant Ontology
- Cardinal part of a multi-tissue plant structure morphology trait → `inheres in` → Plant Ontology
- Portion of plant tissue morphology trait → `part of` → Plant quality trait
- Cardinal part of a multi-tissue plant structure morphology trait → `part of` → Multi-tissue plant structure morphology trait
- Portion of plant tissue morphology trait → `inheres in` → Plant Ontology
- Biochemical trait → `part of` → Plant quality trait

## Try a query

This lists the largest class families. It works in any SPARQL 1.1 tool.

```sparql
# The classes with the most direct subclasses: a quick way to see how an ontology is organized.
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>
SELECT ?children (SAMPLE(STR(?l)) AS ?label) ?class WHERE {
  { SELECT ?class (COUNT(DISTINCT ?child) AS ?children) WHERE {
      ?child rdfs:subClassOf ?class FILTER(isIRI(?class) && isIRI(?child))
    } GROUP BY ?class ORDER BY DESC(?children) LIMIT 12 }
  OPTIONAL { ?class rdfs:label|skos:prefLabel ?l FILTER(LANG(?l) = "" || LANGMATCHES(LANG(?l), "en")) }
} GROUP BY ?class ?children ORDER BY DESC(?children) ?class
```

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
