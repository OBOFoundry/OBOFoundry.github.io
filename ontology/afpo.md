---
layout: ontology_detail
id: afpo
title: African Population Ontology
contact:
  email: mcmelek@msn.com
  github: Melek-C
  label: Melek Chaouch
  orcid: 0000-0001-5868-4204
description: AfPO is an ontology that can be used in the study of diverse populations across Africa. It brings together publicly available demographic, anthropological and genetic data relating to African people in a standardised and structured format. The AfPO can be employed to classify African study participants comprehensively in prospective research studies. It can also be used to classify past study participants by mapping them using a language or ethnicity identifier or synonyms.
domain: organisms
homepage: https://github.com/h3abionet/afpo
license:
  label: CC BY 4.0
  url: https://creativecommons.org/licenses/by/4.0/
preferredPrefix: AfPO
products:
- id: afpo.owl
  title: AfPO (OWL edition)
  description: The main ontology in OWL. Contains all MP terms and links to other OBO ontologies
- id: afpo.obo
  title: AfPO (OBO edition)
  description: A direct translation of the AfPO (OWL edition) into OBO format
  page: https://github.com/h3abionet/afpo
- id: afpo.json
  title: AfPO (obographs JSON edition)
  description: A direct translation of the AfPO (OWL edition) into OBOGraph JSON format
  page: https://github.com/h3abionet/afpo
repository: https://github.com/h3abionet/afpo
tags:
- ancestry
tracker: https://github.com/h3abionet/afpo/issues
activity_status: active
usages:
- description: The H3Africa Phenotype Data Collection Toolkits (AfriGen-D) provide standard data collection forms and REDCap templates for building research databases and harmonising phenotype data across African studies. AfPO terms are integrated in the dropdown list associated with ethnicity, so that participants can be classified by population or ethnolinguistic group using standardised labels.
  examples:
  - description: AfPO terms available in the ethnicity dropdown of the AfriGen-D Phenotype Collection Toolkits
    url: https://github.com/AfriGen-D/Phenotype_Collection_Toolkits
  seeAlso: https://doi.org/10.1155/2023/6693323
  type: classification
  user: https://github.com/AfriGen-D
  usages:
- description: The eLwazi Metadata Harmonisation Tool is a web application that maps study dataset variables onto a canonical target codebook, with AI-assisted matching and manual review. Studies with population or ethnicity variables can be checked against AfPO terms; this option is off by default and is enabled from the Initialise page.
  examples:
  - description: AfPO check of population and ethnicity variables, enabled from the Initialise step of the app
    url: https://github.com/atwine/metadata-harmonisation-tool-app
  seeAlso: https://elwazi.github.io/metadata-harmonisation-tool-docs/
  type: annotation
  user: https://github.com/atwine/metadata-harmonisation-tool-app
---
