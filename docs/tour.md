# Tour

Run a local coordinate review, inspect its outputs, and find the workflow files
that define the next step.

## Run The Demo

From the repository root, run `make demo-local` with Python 3.10 or newer and
Make. The demo fetches RCSB metadata and coordinates for PDB `9W0Q` and cites
the linked EMDB entry `EMD-65512`. Its analysis uses the deposited coordinates.

## Inspect The Output

List the files the demo wrote.

```bash
ls .runtime/t2r14-open-dossier/artifacts/
```

- Open `report.html` for contact and ligand-neighborhood figures and methods.
- Read `claim_ledger.md` for the conclusions the coordinate analysis supports.
- Read `dossier_manifest.json` for accessions and figure paths, and
  `provenance.md` for source URLs.

The [preview directory](../examples/t2r14-open-dossier-preview/) contains sample
records. To try a fixture check without accessing the network, run
`make public-metadata-check`.

## Find The Next Workflow

Read [AGENTS.md](../AGENTS.md) for the repository rules. Pick a
[workflow module](module-catalog.md) to see its input and output requirements.
For a different task or dataset, copy an
[example prompt](../examples/agent-tasks/README.md) or follow a
[recipe](recipes/README.md).

## Tour Prompt For Your Agent

```text
Read docs/tour.md. Run the local coordinate demo and list its outputs. Open the
report, read the claim ledger, and identify which input supports each finding.
Use AGENTS.md and the workflow module catalog to find the next step.
```
