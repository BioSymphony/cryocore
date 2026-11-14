# GitHub Repo Profile

Use this when creating or switching the public GitHub repository.

## Suggested Description

Cryo-EM and cryo-ET tools for agents to process movies, review maps and
models, compare conformations, and make figures.

## Suggested Topics

- `cryo-em`
- `cryoem`
- `cryo-electron-microscopy`
- `structural-biology`
- `protein-structure`
- `computational-biology`
- `bioinformatics`
- `scientific-workflows`
- `research-agents`
- `agent-tools`
- `ai-agents`
- `agentic-workflows`
- `workflow-validation`
- `reproducibility`
- `provenance`
- `runpod`
- `emdb`
- `pdb`
- `public-data`
- `open-science`

## Homepage

Leave blank until a stable public docs page exists, or point to the repository
README.

## Social Preview

Use `docs/assets/cryocore-banner.jpg` as the source social-preview image.

Do not upload screenshots containing private paths, provider IDs, private run
logs, unpublished structures, or heavy/generated scientific artifacts.

## Pinned README Sections

Open with the banner and the agent prompt. Follow with named tools, scientific
use cases, and an example tool chain.

## Initial Announcement

Suggested wording:

```text
Point your agent at BioSymphony CryoCore to choose cryo-EM and cryo-ET tools,
prepare their environments, and connect tool calls. Use it to process movies,
reconstruct maps, review fitted models, or compare conformations.
```

Avoid claiming:

- full cryo-EM processing engine
- turnkey provider execution
- clinical or therapeutic conclusions
- license clearance for gated tools
- publication-grade mechanism claims from demos alone

## Release-Switch Checklist

Before publishing:

```bash
make clean
make release-check
python3 scripts/cryocore/public_release_report.py --repo-root . --json
git remote -v
```

Expected:

- no private remotes
- no tracked runtime output
- no private markers or secret-like content
- no heavy scientific artifacts
- public release report `ok: true`
