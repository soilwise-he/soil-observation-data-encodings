# DataPackage

[Frictionless Data](https://frictionlessdata.io/) provides a lightweight, practical approach to describing, validating and sharing tabular data. At its core is [Table Schema](https://specs.frictionlessdata.io//table-schema/), a specification for describing the structure and semantics of tabular datasets. It defines fields, data types, constraints and metadata in a machine-readable, JSON-based format.  
Rather than relying on implicit conventions in CSV files, Table Schema makes the structure of data explicit.  
It can describe column names, types, formats, missing values and validation rules.  
This allows datasets to be validated consistently, independently of the tools used to create or process them.  
Table Schema is closely associated with the [Data Package](https://specs.frictionlessdata.io/data-package/) specification. A Data Package brings together one or more data resources and a metadata descriptor (`datapackage.json`). The descriptor links the data files to their schemas and provides additional information about the package as a whole. This separation between data, structure and metadata makes datasets easier to exchange and reuse.  
The approach is deliberately format-agnostic, although CSV is its most familiar application. It supports interoperability through simple, transparent conventions rather than requiring a complex infrastructure. In the broader landscape of data standards, Frictionless Data occupies an important complementary position.  

For a dataset

observation_id | site_id | sampling_date | depth_top_cm | depth_bottom_cm | N | P | K | bulk_density | clay
--- | --- | --- | --- | --- | --- | --- | --- | --- | ---  
SO001 | SITE01 | 2026-05-10 | 0 | 10 | 1.25 | 18.5 | 85 | 1.32 | 24
SO002 | SITE01 | 2026-05-10 | 10 | 30 | 0.95 | 12.2 | 72 | 1.41 | 28
SO003 | SITE02 | 2026-05-11 | 0 | 10 | 1.42 | 22.1 | 91 | 1.27 | 19

Which is described in the table_schema section of a (tabular)datapackage:

```json
{
  "profile": "tabular-data-package",
  "title": "Soil observations",
  "description": "Soil physical and chemical properties measured at sampling locations and depths",
  "resources": [{
    "name": "data",
    "path": "data.csv",
    "schema": {
      "fields": [{
          "name": "observation_id",
          "type": "string",
          "title": "Observation identifier",
          "constraints": {
            "required": true,
            "unique": true
          }
        },
        {
          "name": "site_id",
          "type": "string",
          "title": "Sampling site identifier"
        },
        {
          "name": "sampling_date",
          "type": "date",
          "title": "Sampling date",
          "format": "default"
        },
        {
          "name": "depth_top_cm",
          "type": "number",
          "title": "Upper sampling depth",
          "unit": "cm"
        },
        {
          "name": "depth_bottom_cm",
          "type": "number",
          "title": "Lower sampling depth",
          "unit": "cm"
        },
        {
          "name": "N",
          "type": "number",
          "title": "Total nitrogen concentration",
          "description": "Total nitrogen in soil.",
          "unit": "g/kg",
          "sosa:observedProperty": "https://example.org/properties/total-nitrogen",
          "sosa:hasProcedure": "https://example.org/methods/total-nitrogen-method"
        },
        {
          "name": "P",
          "type": "number",
          "title": "Extractable phosphorus concentration",
          "unit": "mg/kg",
          "sosa:observedProperty": "https://example.org/properties/extractable-phosphorus",
          "sosa:hasProcedure": "https://example.org/methods/olsen-phosphorus"
        },
        {
          "name": "K",
          "type": "number",
          "title": "Exchangeable potassium concentration",
          "unit": "mg/kg",
          "sosa:observedProperty": "https://example.org/properties/exchangeable-potassium",
          "sosa:hasProcedure": "https://example.org/methods/ammonium-acetate-potassium"
        },
        {
          "name": "bulk_density",
          "type": "number",
          "title": "Soil bulk density",
          "unit": "g/cm3",
          "sosa:observedProperty": "https://example.org/properties/soil-bulk-density",
          "sosa:hasProcedure": "https://example.org/methods/core-bulk-density"
        },
        {
          "name": "clay",
          "type": "number",
          "title": "Clay fraction",
          "unit": "%",
          "sosa:observedProperty": "https://example.org/properties/clay-content",
          "sosa:hasProcedure": "https://example.org/methods/particle-size-analysis"
        }],
      "primaryKey": "observation_id"
    }
  }]
}
```

In the above example we added 2 extensions to the core schema. 
- sosa:observedProperty
- sosa:hasProcedure

Both aspects are borrowed from the [SSN/SOSA](https://www.w3.org/TR/vocab-ssn-2023) ontology.

These properties enrich the metadata format with specific properties relevant to observation data. In some cases tableschema:rdfType is used to reference a soil property, but this is not optimal. In stead we suggest to extend the schema for both the observed property as well as the observation method. 