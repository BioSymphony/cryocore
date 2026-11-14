# BioSymphony CryoCore

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](https://www.python.org/downloads/)

CryoCore gives coding agents a cryo-EM tool registry, workflow contracts, and
local commands for checking inputs and reviewing results. Use it for movie
processing, map and model validation, heterogeneity analysis, and figures.

![BioSymphony CryoCore banner](docs/assets/cryocore-banner.jpg)

## Quickstart

Run this from the repository root with Python 3.10 or newer and Make.

```bash
make demo-local
```

The demo fetches public RCSB metadata and mmCIF coordinates, computes chain
contacts and ligand neighborhoods, and writes an HTML report with SVG figures.
Open `.runtime/t2r14-open-dossier/artifacts/report.html`. The
[demo preview](examples/t2r14-open-dossier-preview/) lists sample outputs
you can inspect offline.

## Agent Prompt

```text
Use CryoCore for [my task]. Read skills/cryocore/SKILL.md and the registry
entries for the tools you select. Record each command, version, input, and
output. Validate each result before passing it to the next step. Report the
outputs and any failed checks.
```

## Status

CryoCore is pre-alpha. The local demo and validators run from this checkout.
Install scientific software separately for processing, model building, and
rendering. The [software registry](references/software-registry.yaml) lists
available tools, versions, license terms, and commands for checking installs.

- [Agent quickstart](docs/agent-quickstart.md) and [tool-use guide](docs/tool-use-and-chaining.md)
- [Workflow recipes](docs/recipes/README.md) and [micrograph QC](docs/micrograph-qc-and-output-checks.md)
- [November toolwatch](docs/toolwatch-2026-11-13.md) and [tool licensing](docs/tooling-and-licensing.md)
- [Documentation index](docs/README.md) and [contributing](CONTRIBUTING.md)
