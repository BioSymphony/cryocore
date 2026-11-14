# Agent Quickstart

Give your agent the [CryoCore prompt](../README.md#agent-prompt) with your
goal, inputs, and desired outputs. For a ready-made task, choose an
[example prompt](../examples/agent-tasks/README.md).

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

## Choose, Run, And Connect Tools

1. Find candidate methods in the [software registry](../references/software-registry.yaml).
   Compare source versions, runtime requirements, and terms before choosing a tool.
2. Use the [tool-use guide](tool-use-and-chaining.md) to select a bundled script
   or compose an upstream command. Match each command to your inputs and
   prepare the required [compute environment](compute-backends.md).
3. Check results against the [validation requirements](../references/validation-gates.md).
   Match file formats, units, and coordinate frames at each handoff.
   Record the commands, versions, and output files.
