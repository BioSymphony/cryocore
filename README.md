![BioSymphony CryoCore, AI tools for cryo-EM workflows](docs/assets/cryocore-banner.jpg)

# BioSymphony CryoCore

Point your agent at CryoCore to plan and run cryo-EM and cryo-ET workflows.
Your agent can use the tool registry and workflow guides to choose methods,
prepare software environments, and connect tool calls.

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

The [software registry](references/software-registry.yaml) covers over 100 tools
and resources. Records track tool roles, upstream sources and versions, setup
and hardware requirements, license terms, and readiness. Check the record
before choosing a tool or checkpoint.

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

Use one of these tasks in the agent prompt.

- **Benchmark particle picking.** Compare Topaz and crYOLO on the same held-out
  micrographs with manual annotations. Report pick coordinates, precision,
  and recall at a stated matching distance.
- **Reconstruct and annotate a tomogram.** Align the supplied tilt series with
  AreTomo3, reconstruct a tomogram, and locate candidate particles with PyTom
  Match Pick. Export picks with voxel size and coordinate frame.
- **Review a deposited model.** Compare EMDB map EMD-43816 with PDB model 9ASJ.
  Use the wwPDB validation report and map-fit checks to flag weakly supported
  regions, then render overlays for review.
- **Compare candidate conformations.** Analyze the same particle stack with
  cryoDRGN and RECOVAR. Compare candidate maps and identify differences that
  recur when you repeat the analysis on independent particle subsets.
- **Prepare a GPU run.** Plan a RELION refinement on a Slurm cluster. Specify
  the container, GPU and storage requirements, input checks, and files to
  collect.

## Example Tool Chain

Ask your agent to correct movies with MotionCor3, estimate CTF with GCtfFind,
and return motion and defocus estimates for each micrograph.

![MotionCor3 produces a corrected micrograph and a motion trajectory. The agent checks the MRC dimensions and pixel size, then passes the micrograph to GCtfFind for defocus estimates and a CTF spectrum.](docs/assets/cryocore-overview.svg)

## Tool Selection And Setup

Your agent can call the [bundled scripts](scripts/README.md) through its
terminal and invoke upstream tools in the environments it prepares. The
[tool-use guide](docs/tool-use-and-chaining.md) covers availability checks,
commands, and how to match formats, units, and coordinate frames at each
handoff.

- [Agent quickstart](docs/agent-quickstart.md) for task-specific skills.
- [Workflow modules](docs/module-catalog.md) and [recipes](docs/recipes/README.md) for planning experiments.
- [Compute backends](docs/compute-backends.md) for local, cloud, or HPC setup.
- [Toolwatch](docs/toolwatch-2026-11-13.md) for recent releases and preprints.
- [Documentation](docs/README.md) and [MIT license](LICENSE).
