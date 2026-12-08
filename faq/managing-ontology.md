---
layout: faq
title: Ontology management
---

## How should I manage and curate my ontology throughout its lifecycle?

The [OBOOK (Open Biological and Biomedical Ontologies Organized Knowledge)](https://oboacademy.github.io/obook/) is a useful reference for creating and working with ontologies.
In particular, the [Ontology Curator Pathway section](https://oboacademy.github.io/obook/pathways/ontology-curator/) describes in detail two major approaches to
curating an ontology and managing it throughout its life cycle, with descriptions of best practices and tools to help you with the process.
Tools covered in this guide include git, GitHub, ROBOT (a command-line tool for working with ontologies) and the Ontology Development Kit (ODK).

## How should I version my ontology?

Use Git to track edits to the ontology source. The [OBOOK daily curator workflow](https://oboacademy.github.io/obook/howto/daily-curator-workflow/) explains how to manage changes with branches and pull requests.

Assign each official release a unique version IRI and keep its versioned PURL pointing to the unchanged release file. See [Principle 4 implementation](../principles/fp-004-versioning.html#implementation) for the version IRI format and the [OBOOK release workflow](https://oboacademy.github.io/obook/tutorial/odk-tutorial-2/#the-release-workflow) for publishing a release with ODK. The [OBO PURL Domain page](../docs/OBOPURLDomain.html) links to the PURL configuration instructions.
