## <img src="axiomata/mark.svg" width="26" alt="Thompson Axiomata logo"> Plant Trait Ontology · Independent study guide

[Explore Plant Trait Ontology in WebVOWL](https://webvowl.thompsonaxiomata.com/#to-official) · [Explore the Atlas record](https://thompsonaxiomata.com/atlas/record/to/) · [Publisher resource](https://obofoundry.org/ontology/to.html)

2026-01-14 · Planteome. Release OWL. Imported files are not included. [Publisher download](https://raw.githubusercontent.com/Planteome/plant-trait-ontology/79b37249c6d0697882a1351c991b7a40fe558645/to.owl)

<a href="axiomata/ontology-map.svg"><img src="axiomata/ontology-map.svg" alt="Plant Trait Ontology (TO) architecture: reused ontologies, domain"></a>

**[Starter kit](axiomata/README.md)**: load it into Oxigraph and run sample queries.

<p align="center"><a href="https://thompson-axiomata.github.io/plant-trait-ontology/"><img src="https://raw.githubusercontent.com/thompson-axiomata/plant-trait-ontology/axiomata-docs/webvowl.png" width="860" alt="WebVOWL graph of Plant Trait Ontology, 32 of its best-connected classes"></a></p>

| | |
|---|---|
| **Documentation** | [Term reference with embedded WebVOWL](https://thompson-axiomata.github.io/plant-trait-ontology/) · 1,587 classes, 0 properties |
| **Persistent IRI** | <http://purl.obolibrary.org/obo/to.owl> ([OBO PURL](https://obofoundry.org/id-policy)) |
| **Thompson Axiomata namespace** | <https://thompsonaxiomata.com/ns/to> |
| **Atlas record** | <https://thompsonaxiomata.com/atlas/record/to/> |
| **License** | [CC BY 4.0](https://obofoundry.org/ontology/to.html) |

Describe a measurable plant trait such as height or yield. Record the trait separately from the method and the unit.

```mermaid
flowchart LR
    A["Rice plant"] -->|"shows"| B["Plant height"]
    B -->|"measured in"| C["Field trial"]
```

*Illustrative relationships in plain language. Consult the publisher for formal definitions and reuse terms.*

**Used in [RootViewer](https://rootviewer.com/)**, a 3D plant growth viewer. RootViewer is a Thompson Axiomata project, owned by Brent Thompson. Its ontology uses TO classes for traits such as plant height.

This Thompson Axiomata fork follows [Planteome/plant-trait-ontology](https://github.com/Planteome/plant-trait-ontology) at [`79b37249c6`](https://github.com/Planteome/plant-trait-ontology/commit/79b37249c6d0697882a1351c991b7a40fe558645). The diagram, documentation and links are independent additions by [Thompson Axiomata](https://thompsonaxiomata.com/atlas/).

<p><img src="https://raw.githubusercontent.com/thompson-axiomata/plant-trait-ontology/axiomata-docs/resources/brand-mark.svg" width="20" alt=""> Guide by <a href="https://thompsonaxiomata.com/about?utm_source=github&utm_medium=readme&utm_campaign=plant-trait-ontology">Brent Alexander Thompson</a>, <a href="https://thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=plant-trait-ontology">Thompson Axiomata LLC</a> · <a href="https://thompsonaxiomata.com/services/ontology-development?utm_source=github&utm_medium=readme&utm_campaign=plant-trait-ontology">Ontology development</a> · <a href="https://thompsonaxiomata.com/services/permanent-identifiers?utm_source=github&utm_medium=readme&utm_campaign=plant-trait-ontology">Permanent identifiers</a> · <a href="https://learn.thompsonaxiomata.com/?utm_source=github&utm_medium=readme&utm_campaign=plant-trait-ontology">Learn</a> · <a href="https://thompsonaxiomata.com/contact?utm_source=github&utm_medium=readme&utm_campaign=plant-trait-ontology">Book a call</a></p>

---

[![DOI](https://zenodo.org/badge/13996/Planteome/plant-trait-ontology.svg)](https://zenodo.org/badge/latestdoi/13996/Planteome/plant-trait-ontology)
[![NSF-1340112](https://img.shields.io/badge/NSF-1340112-blue.svg)](https://www.nsf.gov/awardsearch/showAward?AWD_ID=1340112)

This is the repository for the Plant Trait Ontology.

The current release version of the TO can be accessed through the official PURLs:

 * http://purl.obolibrary.org/obo/to.owl
 * http://purl.obolibrary.org/obo/to.obo
 * http://purl.obolibrary.org/obo/to/subsets/to-basic.obo

Key Ontology File Formats
- OWL (Web Ontology Language) (.owl): The standard W3C web-based language for the Semantic Web, used for complex, logic-based knowledge representation.
- OBO Format (.obo): A text-based format widely used in bioinformatics (e.g., Gene Ontology, Mondo) for its high human readability and ease of editing.

Or via http://planteome.org/

All releases can be found here:  https://github.com/Planteome/plant-trait-ontology/releases 	
