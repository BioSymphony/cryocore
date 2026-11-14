![BioSymphony CryoCore, AI tools for cryo-EM workflows](docs/assets/cryocore-banner.jpg)

# BioSymphony CryoCore

CryoCore gives your agent the tool knowledge and workflow instructions to plan
and run computational experiments in cryo-EM and cryo-ET. Point your agent at
this repository with your scientific question, data, and compute limits. Ask
it to reconstruct a protein complex, compare candidate conformations, or test
which analysis method works best on your data.

## Agent Prompt

Give your agent this prompt and replace the bracketed text with your task.

```text
Use https://github.com/BioSymphony/cryocore for this study.
Investigate [scientific question] using [data and metadata].
Produce [outputs] using [compute access] within [budget].

Read skills/cryocore/SKILL.md and the relevant software registry entries.
Choose methods, define comparison criteria, and plan the tool calls.
Prepare the software and run the workflow within my stated scope.
Handle format conversions and resolve recoverable failures. Check each
result before passing it downstream. Return the scientific outputs,
comparisons, commands, versions, and unresolved questions.
```

## What Your Agent Can Do

The [software registry](references/software-registry.yaml) covers over 100 tools
and resources. Records track tool roles, upstream sources and versions, setup
and hardware requirements, license terms, and readiness. Your agent uses these
records to select tools and prepare the required runtimes.

| Task | Tools in the catalog |
| --- | --- |
| Find public data | EMPIAR for image sets, EMDB for maps, RCSB PDB for coordinates, and the CryoET Data Portal for tomograms and annotations. [Accession APIs](docs/public-accession-apis.md) |
| Correct movies and check micrographs | MotionCor3 for motion correction, GCtfFind or CTFFIND for contrast transfer function (CTF) estimation, and Miffi for image quality scores. [Micrograph QC](docs/micrograph-qc-and-output-checks.md) |
| Pick particles and reconstruct a map | Topaz and crYOLO for picking, RELION and CryoSPARC for classification and refinement, and pyem for converting CryoSPARC metadata to STAR. [Processing contract](modules/lane-modules/raw-to-map.v1.json) |
| Process tilt series | AreTomo3, WarpTools, and IMOD for alignment and tomogram reconstruction. |
| Locate features in tomograms | PyTom Match Pick for template matching, OCTOPI for particle proposals, ETSAM for membrane segmentation, and copick for managing picks and annotations. |
| Postprocess maps | LocScale and CryoCodex for map enhancement, and IsoNet2 for tomogram restoration. |
| Build and refine models | ModelAngelo, CryoAtom, and EM3DFold for building atomic models, Coot for inspecting and editing them, and Servalcat and Phenix for refinement. [Model-building contract](modules/lane-modules/map-to-model.v1.json) |
| Check map support | EMDA for map comparison, DAQplugin and checkMySequence for local model and sequence-register checks, and wwPDB for deposited validation reports. [Map/model review](docs/recipes/map-model-dossier.md) |
| Compare conformations | cryoDRGN, RECOVAR, and DynaMight for single-particle heterogeneity, and tomoDRGN for subtomogram heterogeneity. [Heterogeneity review](docs/recipes/heterogeneity-jury.md) |
| Make figures and review scenes | PyMOL and ChimeraX for map/model overlays, Mol* for browser views, Blender for animation, and matplotlib for Fourier shell correlation (FSC) plots. [Rendering guide](docs/recipes/rendering.md) |

## Example Tasks

Your agent can assemble these workflows using CryoCore's scripts, workflow
contracts, and upstream tools.

### Reconstruct And Model A Protein Complex

Start with acquired movies, microscope metadata, and the specimen sequence.
Run MotionCor3 for alignment, GCtfFind for CTF estimation, and Topaz for
picking. RELION combines corrected micrographs, CTF metadata, and pick
coordinates for extraction, classification, and refinement. Use the map and
sequence with ModelAngelo to build a candidate model, then refine it against
the matching half-maps with Servalcat and render overlays in ChimeraX.

Request particle counts at each stage, maps and half-maps, model coordinates,
fit and geometry reports, and reproducible figures. Preserve particle IDs and
half-set membership through processing.

### Locate Particles And Membranes In Tomograms

Reconstruct acquired tilt series with AreTomo3. Supply a density template and
mask to PyTom Match Pick to locate candidate particles. In parallel, evaluate
ETSAM membrane segmentation. Register the tomogram, picks, and masks in copick
with matching voxel sizes and coordinate frames.

Request scored particle coordinates, membrane masks, and distances between
candidate particles and membranes. Use independent annotations to evaluate
localization and segmentation.

### Compare Candidate Conformations

Give cryoDRGN and RECOVAR the same particle cohort with compatible orientation
and CTF metadata, plus the mask required by the selected method. Select
candidate maps by particle membership or a specified structural feature.
Use EMDA to compare the maps at a common grid and resolution, then render
the differences in ChimeraX.

Request map comparisons, associated particle sets, and a repeat analysis on
independent subsets. Identify which differences persist across methods and
repeated runs.

### Review A Deposited Structure

For EMDB map EMD-43816 and PDB model 9ASJ, retrieve the map, coordinates, and
wwPDB validation report. Check map/model alignment and density support, then
render weakly supported regions for inspection. Return a review with source
accessions, local fit metrics, and annotated figures.

## Plan A Computational Experiment

Ask your agent to define the comparison before choosing a preferred result.
For example, test whether particle picking changes reconstruction quality.

```text
Compare Topaz and crYOLO on this dataset. Reserve annotated micrographs
for evaluation and define precision, recall, and the matching distance
before tuning. Carry each pick set through RELION with matched particle
counts and refinement settings. Compare retained particles, half-map FSC,
and local density quality.

Plan the GPU environment, storage, and compute cost for the full dataset.
If a pilot is useful, specify how it leads into the full comparison.
Run within my budget and return the comparison with commands and results.
```

Use the same approach to compare model builders against an experimental map,
evaluate map enhancement against original half-maps, or plan a parameter
sweep on a Slurm cluster.

## Example Tool Chain

Each handoff carries the data and metadata the next tool needs. For motion
correction followed by CTF estimation, the corrected pixel size must follow
the micrograph.

![MotionCor3 produces a corrected micrograph and a motion trajectory. The agent checks the MRC dimensions and pixel size, then passes the micrograph to GCtfFind for defocus estimates and a CTF spectrum.](docs/assets/cryocore-overview.svg)

## Tool Selection And Setup

Your agent runs bundled scripts through its terminal and invokes upstream tools
in the environments it prepares. CryoCore includes adapters for micrograph
scoring and motion/CTF comparisons, accession helpers, renderer scripts, and
output checks. [Callable scripts](scripts/README.md)

Use the tool-use guide for commands and format conversions. It explains how
to match units and coordinate frames before passing outputs to the next tool.
[Tool use and chaining](docs/tool-use-and-chaining.md)

- [Agent quickstart](docs/agent-quickstart.md) for task-specific skills.
- [Workflow modules](docs/module-catalog.md) and [recipes](docs/recipes/README.md) for planning experiments.
- [Compute backends](docs/compute-backends.md) for local, cloud, or HPC setup.
- [Toolwatch](docs/toolwatch-2026-11-13.md) for recent releases and preprints.
- [Documentation](docs/README.md) and [MIT license](LICENSE).
