# Soil observation encodings

Authors: Kathi Schleidt, Max Vercruyssen, Paul van Genuchten

## Background

At the core of environmental information systems across environmental media, we see a recurrent pattern pertaining to data requirements. The system can be broken down into the following core concepts:
- **Spatial Features** (in Geo-Informatics, digital objects are referred to as `Features`): a digital representation of real world objects relevant to the domain. Usually consists of basic identification information together with geometry. These `Features` differ in dependence on the thematic domain, e.g., when dealing with water data, these will be water related `Features` such as rivers, lakes or aquifers. For the soil domain there is a detailed `Feature` model for the representation of soil sites, plots, profiles as well as layers and horizons. In addition, wider spatial objects such as soil bodies are defined.
  - Note: in some cases, `Features` without spatial reference are utilized. A typical case are Specimens that have been taken from a real-world Spatial Features for the purpose of further analysis in a laboratory. In these cases, the Specimens reference the Spatial Feature they were extracted (sampled) from, assuring real-world context.
- **Properties on these `Features`**: in addition to identification and geometry, additional information on the `Features` is required. Experience has shown that these properties fall into two distinct categories:
  - **Simple Properties** requiring only the provision of a simple value: examples of such properties could be administrative information, e.g., responsible parties, but could also include general classification information without further provenance such as land cover classifications.
  - **Detailed Properties** requiring additional contextual information: cases where contextual information is essential include various measurements, where the value without information on the unit-of-measurement or measurement method becomes meaningless.

Simple Properties are often integrated into the data model for the `Feature`, e.g. the model for a soil site may include attributes containing information on the organization responsible for maintaining the site.

Observation data from field campaigns or analysis on soil samples from laboratories is typically captured according to the Observations, Measurements and Samples (OMS) principles. For each observation or measurement at minimal the `Observable Property`, the `Observing Procedure`, the `Feature-of-Interest` (the Feature on which the observation or measurement has been performed), and the result with the relevant `unit-of-measure` is captured. In order to avoid duplication, concepts such as the `Observable Property`, the `Observing Procedure` or applicable `unit-of-measure` are usually provided via a registry; a reference to the relevant entry in this registry is provided with the data.

Various encoding conventions exist to store or exchange such observation data. In this effort we explore a number of these conventions. Including sample code, data and tools.

## Standardized Models

Above we have explained how environmental information systems rely on a model representing domain features together with a mechanism for adding additional observational data to these features. In the sections below we describe existing standards underpinning these requirements.

### Existing Soil Models: INSPIRE Soil, ISO 28258 and GloSIS

The INSPIRE Soil, ISO 28258 and GloSIS data models are each based on the [OMS core datamodel](#oms-observational-data-model), and thus largely interoperable. All three models were designed sequentially by the soil community over a time-span of about 10 years, whereby each model built on the previous one, retaining what was useful while integrating refinements. While some parts of these models may seem identical, there are also notable differences between the models.

The main difference between the INSPIRE and ISO 28258 models pertains to the spatial features defined to represent aspects of soil investigations. While there is clear consensus on the core `FeatureTypes` required, specifically `Site`, `Plot`, `Profile` and `ProfileElements` (`Layers` and `Horizons`), the 2 models then diverge on various aspects:
- `Specimen`: only provided under ISO 28258
- Derived Types: `DerivedSoilProfile`, `SoilDerivedObject`, `SoilBody` only available under INSPIRE
- Soil Mapping: `SoilMap` with the associated classes `SoilMappingUnitCategory`, `SoilTypologicalUnit` and `SoilMappingUnit` are only provided under ISO 28258
- Projects and related Analysis Requests are only provided under ISO 28258

[Read more about the differences in common encodings](./COMMON/SoilDataModels.md)

### OMS Observational Data Model

The [OGC/ISO Observations Measurements and Samples](https://www.ogc.org/standards/om/, ISO 19156:2023) (previously `Observations & Measurements`) working group of the Open Geospatial Consortium has a long history of interoperability of (sensor) observation data. Over time the group has refined the OMS UML model, a model to exchange interoperable observation data. Thematic extensions have been created providing both a set of Spatial Object types as well as applicable `Observable Property` and `Observing Procedure` sets.

Adopting one of the models for research data has the following benefits:
- The models assist in identifying what aspects are typically captured on an observation: which `Observable Property` is observed utilizing which `Observing Procedure` on which `Feature-of-Interest`, in which `unit-of-measure` the result values are provided, as well as when and by whom has the observation been made. (Note: For some soil properties the procedure used substantially effects the result or uncertainty thereof).
- When you encode the above information in standardised ways, other users (humans and machines) can easily locate and understand the information
- Various software tools are available which support workflows on standardised observation data, such as conversion tools, validation tools, provision APIs, visualisation tools, so you don't need to write custom software or data models.

[Read more about OMS principles](./COMMON/OMS.md)

** NOTE: Write COMMON/OMS.md **

### Vocabularies for Properties, Procedures and Units

Clear communication relies on common vocabularies, a common language. Environmental data flows require a set of common concepts describing the provided data, e.g.:
-	`Observable Properties` describing aspects of soil values are determined for, together with the `Observing Procedure` (method) used for their determination
-	Soil Types, e.g., WRB Reference Soil Groups (RSG) or Soil Texture Classes
- `Units-of-Measurement`, both for concrete units as well as more generalized `QuantityKind` concepts

While in some cases use of simple strings together with conventions for use may suffice, data FAIRness is greatly enhanced when using terms from commonly agreed resources to represent common concepts.

[Read more about Vocabularies](./COMMON/Vocabs.md) 

** NOTE: Write COMMON/Vocabs.md **

## Soil observation data encodings

We explore some of the commonly used encodings and how to traverse between them.
The encodings explored are: 

- [Annotated tabular data](#annotated-tabular-data)
  - [Excel Templates](#excel-templates)
  - [OMS Table](#oms-table)
  - [CSVW - CSV on the Web](#csvw---csv-on-the-web)
  - [R2RML - RDB to RDF Mapping Language](#r2rml---rdb-to-rdf-mapping-language)
-  FAIR Approaches
  - [RO-Crate](#ro-crate)
  - [FAIR Digital Objects](#fair-digital-objects)
  - [DataPackage - TableSchema](#datapackage---tableSchema)
- Relational OMS/SOSA Based Approaches
  - [OMS as GML](#oms-as-gml)
  - [SensorThings API](#sensor-things-api-sta)
  - [Relational databases](#relational-databases)
  - [Semantic web](#semantic-web)


### Annotated tabular data

In the soil science domain it is quite common to share soil observation data in a tabular format (Excel, CSV, DBF). Samples are listed as rows and observed properties as columns. Column contents are further explained in a readme file, data dictionary or report. Various initiatives exist to standardise the syntax of these data dictionary documents, so also machines can parse this information. 

Some existing initiatives for guidance on data dictionaries:
- [data.gouv.fr](https://recherche.data.gouv.fr/en/category/33/guide/readme-template)
- [OSF](https://help.osf.io/article/217-how-to-make-a-data-dictionary)
- [FAIR-squared](https://fair-squared.github.io/fair2-spec/v1.3.0/specification/data-dictionary/#7-csv-excel-core-dictionary-columns)

We have not identified a single approach which can describe an observation in its full richness, as well as derive this information from a set of csv's in a user friendly way. For that reason we propose a dedicated approach to annotate observation data, using a structured data dictionary.

Examples of dataset deposits including a data dictionary:

- [Soils for africa campaign](https://zenodo.org/records/20810351?preview_file=soils4africa_spectral_predictions_metadata.csv)
- [EJP Flanders double sampling soil data](https://zenodo.org/records/15114209?preview_file=EJPsoil_LUCAS22_Double_sampling_BE_Flanders_Soildata.csv)
- [10.1073/pnas.2317332121](https://doi.org/10.1073/pnas.2317332121) See `README.txt` in script.zip

Our main aim is to provide guidance on increasing the machine reuse of the data dictionary efforts.

#### Excel templates

We've used excel templates to design the approach. We've identified typical layouts of observation datasets, and for each of them created an Excel template to identify the relevant metadata elements.

The template approach is an interesting starting point to understand the OMS conventions. The template illustrates the aspects involved in capturing data about an observation on a soil profile or measurement on a prepared soil sample.

[Read more about the Excel Templates](./ExcelTemplates/)

#### OMS Table

The work on ExcelTemplates resulted in an approach to capture data model specific metadata on a dataset consisting of one or more csv files containing (soil) observation data. It structures current data dictionary efforts, to make those efforts more reusable.

[Read more about OMS-tab](./OMS-tab/)

#### CSVW - CSV on the Web

CSV on the Web (CSV-W) used to be a working group at W3C, which has drafted an approach for annotating CSV data on the Web. The initiative provides a valuable framework of documentation and tooling to enrich tabular data on the web.

Our research on CSV-W indicated that it is possible to use the technology to annotate tabular data in such a way, that tooling is able to render rich semantic data from tabular data. The approach is valid for relatively simple data structures such as DCAT records in a catalogue, SKOS concepts in a vocabulary. However observation data is quite complex in nature, and pushes the CSV-W standard to its limits, requiring expert skills for setting up the CSV-W metadata. 

[Read more about our CSV-W explorations](./CSVW/)

#### R2RML - RDB to RDF Mapping Language

[R2RML](https://www.w3.org/TR/r2rml/) is a W3C standard language designed to map relational database content into RDF (Resource Description Framework) datasets. It allows users to define customized mappings that transform relational data into RDF, enabling integration with the Semantic Web. The mappings are expressed as RDF graphs using Turtle syntax. 

R2RML is powerfull in transforming observation csv data to rdf. However it is not a technology easily adopted by soil scientists. Our idea is to write tooling which is able to transform OMS-tab to RML, and subsequently use RML tooling to transform the csv data to RDF. The RDF data itself can then be included in the repository deposit.

[Read more about our work on RML](./RML/)

### RO-Crate

RO-Crate (Research Object Crate) is a lightweight, machine-readable packaging standard for research data, metadata, workflows, and related digital objects.
It builds on web standards such as JSON-LD and schema.org to create FAIR (Findable, Accessible, Interoperable, Reusable) research assets.
An RO-Crate bundles data files together with rich metadata describing their contents, provenance, creators, and relationships.
The approach is domain-agnostic and has been adopted across multiple scientific disciplines.
By using linked data principles, RO-Crate enables both human and machine interpretation of research outputs.
Community-developed profiles extend the core specification for particular research domains and use cases.

RO-Crate, combined with [FAIR signposting](https://signposting.org/FAIR), offers a way for machines to identify which (meta)data files are included in a repository deposit. 

Within the RO-Crate community there is also an extension which condiders the aspect of describing the dataset in such a way, a machine is able to
parse the data in the relevant context. We've further explored this datamap convention to further describe datasets. 

[Read more about RO-Crate](./RO-CRATE/)


### FAIR Digital Objects

FAIR Digital Objects (FDO) originate from the academic FAIR community. Where RO-Crate and TableSchema are quite flexible, FDO is more strict to enable machine actionability. However the implementation of an FDO can actually contain RO-Crate or TableSchemas.

[Read more about FDO](./FDO/)

### DataPackage - TableSchema

TableSchema within DataPackage is a packaging approach for tabular data originating from the Open Data Community. It is a leightweight approach to annotate observation datasets. Minor extension is required to capture the full richness of observation data.

[Read more about TableSchema](./DATAPACKAGE/)


### OMS as GML

Traditionally data following the UML based models are exchanged via a GML/XML encoding. The OGC [Sensor Observation Service](https://www.ogc.org/standards/sos/) protocol is typically used to exchange observational data encoded in such GML documents, although the OGC [Web Feature Service (WFS)](https://www.ogc.org/standards/wfs) may also be used.

On the web various datasets are available in this encoding. For example via the [EU data portal](https://data.europa.eu/).

The [Hale Desktop](https://github.com/halestudio/hale) software is an interesting utility to create or consume these GML documents. This software is also often used to transform other formats, e.g., GeoPackage encoding, to standardized XML encodings, e.g. to align with INSPIRE data.

Over the years challenges have been identified with this encoding, such as complexity of the GML syntax, large file sizes, limited support in common software tools. Newer encodings are explored below to address these challenges.

[Read more about the GML encoding](./GML/)


### Sensor Things API (STA)

The [SensorThings API](https://www.ogc.org/standards/sensorthings/) provides a modern mechanism to interact with observation data (advanced select and filter options). STA builds on the [ODATA protocol](https://odata.org) and REST principles. An efficient implementation of the API is provided by the [Frost Server](https://github.com/FraunhoferIOSB/FROST-Server) software. Recent version of QGIS include a [STA interface](https://docs.qgis.org/3.40/en/docs/user_manual/working_with_ogc/ogc_client_support.html#sensorthings) to visualise observation data from STA services. 

Beyond the API definition, STA has introduced some conventions on top of OMS, which could be interesting to explore in the scope of using STA model in a file format.

[Read more](./STA/)


### Relational databases

Over time various groups have worked on initiatives to encode observation data following the OMS UML model in a relational database such as SQLite (GeoPackage), MS Access or PostGreSQL.

Based on the [INSPIRE good practice for geopackage encoding](https://github.com/INSPIRE-MIF/gp-geopackage-encodings) CREA, in the scope of the EJP Soil project, explored [options to encode INSPIRE soil data in a GeoPackage format](https://github.com/ejpsoil/inspire_soil_gpkg_template). GeoPackage is a spatial extension to the common SQLite database format. In the SoilWise project the work is further [extended and tested](https://github.com/soilwise-he/Geopackage-so). The SQLite format is focussed on data exchange.

At ISRIC - World Soil Information, a [relational database model for soil data](https://github.com/ISRICWorldSoil/iso-28258) based on ISO 28258:2013 has been developed. This model is targetting the PostGreSQL database. The model is optimised for use in an operational multi user Soil Information System.  

[Read more](./GPKG/)


### Semantic web

In the project [Sino-EU Soil Observatory for intelligent Land Use Management (SIEUSOIL)](https://cordis.europa.eu/project/id/818346) the group developed a Semantic Web Ontology based on ISO28258, [GLOSIS-LD](https://github.com/glosis-ld/glosis), using existing ontologies, such as [SSN/SOSA](https://www.w3.org/TR/vocab-ssn/). This work extends on previous work of the [GLOSIS working group](https://github.com/FAO-SID/GloSIS) of FAO/GSP. The GLOSIS-LD initiative provides mechanisms to encode soil observation data in RDF. The ontology is quite rich in listing Observable properties and observation procedures. These Codelists are also used outside the semantic web context.

These days the [Schema.org](https://schema.org) ontology provides options to capture various aspects of observation data via its [Observation](https://schema.org/Observation) class and [variableMeasured](https://schema.org/variableMeasured) property.

Other relevant ontologies in this domain are [iMash](https://archive.researchdata.leeds.ac.uk/42/), [Sweet](https://earthportal.eu/ontologies/SWEET), [iAdopt](https://i-adopt.github.io/ontology/) and [ISO11074](https://www.iso.org/standard/83168.html).

[Read more](./RDF/)

## Alternative models not (yet) explored in this effort

Some alternative/complemetary models used to describe observation data in our domains, but not further explored here, are:
- The [ISA (Investigation, Study, Assay)](https://isa-tools.org) framework is a platform designed for managing experimental metadata in life sciences, environmental, and biomedical research.
- The Observation class in [schema.org](https://schema.org/Observation) aims to capture observation data, including unit and measurement method. However, this model continues to morph over time, and clean alignment with OMS is not possible.
- [GBIF/DwC/EML](https://doi.org/10.35035/doc-ynvs-eh84) aims to collect information about biological organisms observed in a specific area at a given time
- [MIAPPE (Minimum Information About Plant Phenotyping Experiments)](https://www.miappe.org/) is a data standard designed to harmonize data from plant phenotyping experiments

