<p align="center">
  <img src=".github/assets/logo.svg" width="150" alt="IDSM">
</p>

<p align="center">
  <strong>Template Renderer</strong>
</p>

<p align="center">
  <a href="https://github.com/surilindur/template-renderer/actions/workflows/ci.yml"><img alt="Workflow: CI" src=https://github.com/surilindur/template-renderer/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <a href="https://www.typescriptlang.org/"><img alt="TypeScript" src="https://img.shields.io/badge/%3C%2F%3E-TypeScript-%230074c1.svg"></a>
  <a href="https://opensource.org/licenses/AGPL-3.0"><img alt="License: AGPL-3.0" src="https://img.shields.io/badge/License-AGPL%203.0-%23663366.svg"></a>
</p>

Experimental library for rendering simple HTML visualisations of [RDF](https://www.w3.org/TR/rdf12-concepts/) terms
from [EJS](https://github.com/mde/ejs) templates
using the [Eta](https://github.com/bgub/eta) template rendering framework.
The primary goal of this library is to allow for simple, focused visualisations of specific types of terms,
using dedicated templates that pull in additional data using [SPARQL](https://www.w3.org/TR/sparql12-query/) queries.
The goal of this library is not to offer generic visualisations of arbitrary data.

This library is designed primarily for use in the [Integrated Database of Small Molecules](https://idsm.elixir-czech.cz/) (IDSM),
developed and maintained at [IOCB Prague](https://www.uochb.cz/)
as part of the [ELIXIR Czech](https://www.elixir-czech.cz/) infrastructure
to support life-sciences research.

## Development Setup

This repository contains the files necessary for opening it with
[Visual Studio Code Dev Containers](https://code.visualstudio.com/docs/devcontainers/containers).
Using development containers helps ensure the required dependencies and extensions are all present,
without having to make modifications to the host system.

After opening the repository in the container, install the dependencies:

```bash
yarn install --immutable
```

## Template declarations and context

The template metadata is expressed in RDF, but the templates themselves are in EJS.
For example, the template to visualise an RDF resource that may have an RDFS label available, would look like the following:

```ejs
<% // Example template for visualising a resource with label

const label = (await querySelect(`
  PREFIX rdfs: <http://www.w3.org/2000/01/rdf-schema#>

  SELECT DISTINCT ?label WHERE {
    ?term rdfs:label ?label .
  }
`, [{ term }]))?.label
%>

<a href="<%= term.value %>"><%= label?.value ?? term.value %></a>
```

This template could then be declared in RDF as follows:

```turtle
@prefix schema: <https://schema.org/> .
@prefix sh: <http://www.w3.org/ns/shacl#> .

<#namednode> a schema:SoftwareSourceCode ;
    schema:target sh:IRI ;
    schema:pattern "^." ;
    schema:programmingLanguage "Eta" ;
    schema:codeSampleType "inline" ;
    schema:target sh:IRI ;
    schema:position 0 ;
    schema:text "{template file content as string}" ;
    schema:targetProduct <https://localhost/sparq> .
```

The context available to templates in the global scope is defined by `ITemplateContext` in [types](./lib/types.ts).
There is a [SHACL](https://www.w3.org/TR/shacl/) shape available as [templates.ttl](./shapes/template.ttl).

## Issues

Please feel free to report any issues on the GitHub issue tracker.

## License

This code is copyrighted by [IOCB Prague](https://www.uochb.cz/)
and released under the [AGPL-3.0](http://opensource.org/licenses/AGPL-3.0).
