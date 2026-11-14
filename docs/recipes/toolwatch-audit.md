# Toolwatch Audit

1. Check the upstream release, repository, paper, and applicable terms.
2. Record the date, exact release or revision, workflow impact, and next check
   in a dated toolwatch note.
3. Update the [registry](../../references/software-registry.yaml) with the
   tool's role, dependencies, license, and expected outputs. Check code,
   checkpoints, and datasets separately.
4. Refresh the bundled references. Run `make registry-check skill-check docs-link-check`.

See the [toolwatch skill](../../skills/cryocore-toolwatch/SKILL.md) and
[promotion criteria](../toolwatch-to-lane-policy.md).
