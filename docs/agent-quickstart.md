# Agent Quickstart

Open the repository in your coding agent and paste the
[agent prompt](../README.md#agent-prompt) with your goal. For a ready-made task,
choose an [example prompt](../examples/agent-tasks/README.md).

## Choose A Skill

| Task | Skill |
| --- | --- |
| Choose tools and connect workflow steps | [CryoCore](../skills/cryocore/SKILL.md) |
| Compare a map with a fitted model | [Map and model review](../skills/cryocore-map-model-dossier/SKILL.md) |
| Review ensembles or conformational states | [Heterogeneity review](../skills/cryocore-heterogeneity-jury/SKILL.md) |
| Prepare structural figures | [Figure workflow](../skills/cryocore-figure-dossier/SKILL.md) |
| Verify outputs from a provider run | [Run closeout](../skills/cryocore-run-closeout/SKILL.md) |
| Review a tool release or its license | [Toolwatch](../skills/cryocore-toolwatch/SKILL.md) |
| Check changes before publication | [Public release review](../skills/cryocore-public-safety/SKILL.md) |

## Check The Result

Use the [tool-use guide](tool-use-and-chaining.md) to find the command,
required input format, and expected output for each step. The following command
checks the local checkout without fetching scientific data or launching compute.

```bash
make readonly-check
```

For an individual artifact check or a release review, see the
[validation command matrix](validation-command-matrix.md) or
[release procedure](../PUBLIC_RELEASE.md).
