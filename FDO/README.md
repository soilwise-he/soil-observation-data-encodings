# FAIR Digital Objects (FDO): persistent identification and machine-actionable digital objects

[FAIR Digital Objects (FDOs)](https://fairdo.org/about/what_is_an_fdo) provide a framework for making digital resources independently identifiable, interpretable and actionable by machines. The approach builds on the FAIR principles and the Digital Object Architecture, combining persistent identification with structured, machine-readable information. An FDO represents a meaningful digital entity, such as a dataset, document, software component, metadata record or research output.
Its defining characteristic is that it is associated with a globally unique, persistent and resolvable identifier (PID).\
Resolving this identifier provides access to a structured FDO Record containing information about the object.
The record consists of attribute-value pairs, whose meaning and expected structure are defined through registered attribute definitions and FDO Profiles. An FDO Profile specifies the attributes that characterise a particular category of digital object. An FDO Type identifies the nature or category of the object, while the profile defines the structure of its description. 
Together, these mechanisms allow systems to discover what an object represents and how its information should be interpreted. The FDO Record can contain references to the digital content, metadata, checksums, licensing information and other relevant resources. 
Importantly, the FDO does not prescribe a single metadata schema or file format. 
Instead, it provides a common framework for connecting existing metadata standards, data formats and repository infrastructures. 
Domain communities can define their own profiles and attributes to describe specialised resources, while retaining a common identification and interoperability framework. 
This makes FDOs complementary to approaches such as RO-Crate, Data Packages and domain-specific metadata standards. 
Where Data Packages focus on describing and validating collections of data files, FDOs provide a persistent identity and machine-actionable record for a digital object. 
Where RO-Crate describes the contents and relationships of a research object, an FDO can provide a persistent identity for that object and its associated information. 
FDOs therefore address a broader infrastructure challenge: enabling digital objects to remain identifiable and interpretable across repositories, platforms and technological generations. 
Their emphasis on persistent identification, registered semantics and predictable resolution behaviour makes them particularly relevant for long-term research data management. 
The FDO approach is technology-independent and can be implemented across different infrastructures and scientific domains. It provides a foundation for a globally interoperable ecosystem in which digital objects can be discovered, accessed and reused through machine-actionable mechanisms.

## Example

Consider a soil observation dataset containing measurements of nitrogen, phosphorus, potassium, bulk density and texture.

The dataset could be packaged as a Data Package or RO-Crate, and independently identified as an FDO.

The distinction is important:

- The Data Package describes the tabular data, its files and Table Schemas.
- The RO-Crate describes the research object and its contextual relationships.
- The FDO provides the persistent identity, type and machine-actionable record associated with the digital object.

The following is an illustrative JSON representation, not a normative FDO serialization. The actual attribute names, identifiers and value encodings must follow the selected FDO Profile and registered attribute definitions.

```

{
  "id": "21.11111/soil.dataset.001",
  "attributes": {
    "FDO_Profile": "https://example.org/profiles/research-dataset",
    "FDO_Type": "https://example.org/types/soil-observation-dataset",

    "digitalObjectName": "Soil observation dataset",
    "digitalObjectType": "Research dataset",

    "digitalObjectLocation": "https://repository.example.org/data/soil-observations.zip",

    "metadataLocation": "https://repository.example.org/metadata/soil-observations.json",

    "checksum": {
      "algorithm": "SHA-256",
      "value": "a1b2c3d4..."
    },

    "format": "application/zip",
    "version": "1.0",

    "creator": "Soil Research Institute",
    "license": "https://creativecommons.org/licenses/by/4.0/",

    "relatedObjects": [
      "21.11111/soil.methods.001",
      "21.11111/soil.properties.001"
    ]
  }
}

```

A few important qualifications:

- `FDO_Profile` and `FDO_Type` represent the two central mandatory concepts in the FDO Forum's current description.
- The other attribute names above are illustrative, not necessarily registered FDO attribute identifiers.
- The actual record needs to conform to its profile, including the registered definitions and expected data types.
- The checksum should describe the actual referenced digital content.
- The PID should resolve to the FDO Record through an appropriate PID infrastructure.


