# Tool Use And Chaining

Choose a workflow, find matching tools in the
[registry](../references/software-registry.yaml), and run them in the
environment you configure. Check releases and compatibility in the
[November toolwatch](toolwatch-2026-11-13.md).

## Choose A Tool

Check the version, input format, dependencies, terms, and expected outputs.
Use the tool's smoke command to check availability. Use upstream documentation
for the processing command.

## Callable Tools

| Need | Entry point | Behavior |
| --- | --- | --- |
| Public accession metadata | [Metadata helper](../scripts/cryocore/fetch_public_accession_metadata.py) | Builds accession links; `--fetch` requests metadata and records response status and hashes |
| Coordinate analysis | [T2R14 demo](../scripts/cryocore/t2r14_open_dossier.py) | Fetches public coordinates, computes chain contacts and ligand neighborhoods, and writes SVG figures |
| Structure or density images | [PyMOL helper](../scripts/cryocore/render/pymol_render.py) | Run through installed PyMOL for map/model views, cartoons, density selections, or turntables |
| ChimeraX scenes | [ChimeraX helper](../scripts/cryocore/render/chimerax_render.py) | Prepares a command script; `--execute` runs it through an available, authorized ChimeraX installation |
| FSC curves | [FSC plotter](../scripts/cryocore/render/fsc_plot.py) | Plots supplied curve files with matplotlib; `--demo` produces an illustrative curve |
| Output checks | [Schema checker](../scripts/cryocore/schema_check.py), [figure checker](../scripts/cryocore/figure_manifest_check.py) | Check declared fields, files, and figure records before handoff |

The [micrograph QC guide](micrograph-qc-and-output-checks.md) covers the Miffi
and CZI adapters, MRC header repair, and scientific environment setup.

See the [scripts index](../scripts/README.md) for more commands.

## A Small Runnable Chain

From the repository root, build a metadata record and pass it to the schema
checker. These calls stay offline and write only under `.runtime/`:

```bash
python3 scripts/cryocore/fetch_public_accession_metadata.py \
  --emdb EMD-43816 --pdb 9ASJ \
  --out .runtime/tool-chain/metadata.json

python3 scripts/cryocore/schema_check.py \
  --schema modules/schemas/public-accession-metadata.v1.schema.json \
  --instance .runtime/tool-chain/metadata.json --json
```

The schema checker validates the metadata record. To fetch metadata as well,
add `--fetch` to the first call and check each response status. To analyze
coordinates and generate figures, run `make demo-local`.

## Connect Scientific Tools

The [processing module](../modules/lane-modules/raw-to-map.v1.json) declares
motion correction, CTF estimation, picking, classification, refinement, and
map postprocessing. The [model-building module](../modules/lane-modules/map-to-model.v1.json)
consumes map references, entity information, and processing records. The
[figure module](../modules/lane-modules/figure-dossier.v1.json) consumes reviewed
maps or models and a figure specification.

These are composition contracts. Configure the actual commands and any format
conversion for the installed software. For each handoff, record:

| Record | What it establishes |
| --- | --- |
| Tool version, command, and parameters | Which invocation produced the result |
| Input IDs, paths, and hashes | Which data the tool used |
| Output paths and required fields | What the next call can consume |
| Format, units, coordinate frame, and entity mapping | Whether the next tool can interpret the result |
| Exit status, file checks, and scientific validation | Whether the result is ready for the intended next step |

Use the [validation requirements](../references/validation-gates.md) to check
scientific outputs before passing them downstream. For agent setup, see
[skill installation](skill-installation.md).
