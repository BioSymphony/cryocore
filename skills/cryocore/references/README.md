![BioSymphony CryoCore, AI tools for cryo-EM workflows](docs/assets/cryocore-banner.jpg)

# BioSymphony CryoCore

Point your agent at CryoCore to plan and run cryo-EM and cryo-ET workflows.
The tool registry, scripts, and guides help your agent choose methods, set up
scientific software, and connect tool calls.

## Agent Prompt

Give your agent this prompt and replace the bracketed text with your task.

```text
Use https://github.com/BioSymphony/cryocore for [goal, inputs, and desired outputs].
Read skills/cryocore/SKILL.md and the relevant entries in
references/software-registry.yaml.
Choose tools and explain why they fit. Plan the workflow, prepare the
required environment, and run the steps I authorize. Check each output
before passing it to the next tool. Report results, commands, tool
versions, and any failed checks.
```

## What Your Agent Can Do

| Task | Tools and outputs |
| --- | --- |
| Find public data | Look up EMPIAR, EMDB, and RCSB PDB records and fetch accession metadata. [Accession APIs](docs/public-accession-apis.md) |
| Check micrograph quality | Use Miffi to score micrographs and inspect flagged crops. Compare MotionCor3 trajectories and GCtfFind defocus estimates with reference runs. [Micrograph QC](docs/micrograph-qc-and-output-checks.md) |
| Reconstruct a single-particle map | Use Topaz for particle picking and RELION for classification and refinement. [Single-particle processing contract](modules/lane-modules/raw-to-map.v1.json) |
| Reconstruct a tomogram | Choose WarpTools or AreTomo3 to align tilt series and reconstruct volumes. [Software registry](references/software-registry.yaml) |
| Build or validate a model | Build candidate models with ModelAngelo or CryoAtom, refine with Servalcat, or check a deposited model against its map and wwPDB validation report. [Map/model review](docs/recipes/map-model-dossier.md) |
| Compare conformations | Use cryoDRGN or tomoDRGN to investigate heterogeneity and compare candidate state maps. [Heterogeneity review](docs/recipes/heterogeneity-jury.md) |
| Make figures | Render map and model overlays with PyMOL or ChimeraX and plot Fourier shell correlation curves. [Rendering guide](docs/recipes/rendering.md) |

## Example Tool Chain

Ask your agent to correct movies with MotionCor3, estimate the contrast
transfer function (CTF) with GCtfFind, and return motion and defocus estimates
for each micrograph.

![MotionCor3 produces a corrected micrograph and a motion trajectory. The agent checks the MRC dimensions and pixel size, then passes the micrograph to GCtfFind for defocus estimates and a CTF spectrum.](docs/assets/cryocore-overview.svg)

## Tool Selection And Setup

The [software registry](references/software-registry.yaml) lists upstream
sources, versions, install methods, hardware needs, license terms, and
availability checks. Your agent can call the [bundled scripts](scripts/README.md)
through its terminal and invoke upstream tools in the environments it prepares.
The [tool-use guide](docs/tool-use-and-chaining.md) explains how to check file
formats, units, and coordinate frames before chaining tools.

- [Agent quickstart](docs/agent-quickstart.md) for task-specific skills.
- [Compute backends](docs/compute-backends.md) for local, cloud, or HPC setup.
- [Toolwatch](docs/toolwatch-2026-11-13.md) for recent releases and preprints.
- [Documentation](docs/README.md) and [MIT license](LICENSE).
