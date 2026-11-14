# Contributing

Use the [tour](docs/tour.md) to inspect a local demo and the
[validation command matrix](docs/validation-command-matrix.md) to choose checks
for your change.

## Local Workflow

1. Set up the [development environment](docs/local-installation.md).
2. Make and test your change. Keep core validators usable with the Python
   standard library. Put extra dependencies in optional adapters and use
   small, deterministic test fixtures.
3. Before opening a pull request, install Gitleaks and run the release checks.

   ```bash
   make release-check REQUIRE_GITLEAKS=1
   ```

4. Review the diff for material that belongs outside the repository. Use the
   [data policy](docs/data-policy.md) for examples, fixtures, and generated files.

## Add An Example

Add a directory under `examples/` with a campaign manifest and a README that
names its inputs, outputs, and evidence limits. Use a public accession or
a small synthetic fixture. Add a stage contract for long-running or GPU work.
See the [module catalog](docs/module-catalog.md) and
[claim levels](docs/claim-levels.md).

Use tracker-neutral IDs such as `CRYOCORE-W00` in issue templates.

## Add A Skill

Add `skills/<skill-id>/SKILL.md` and `agents/openai.yaml` under the skill
directory. Update `skills/index.yaml` and add an
[example prompt](examples/agent-tasks/README.md) when it clarifies the workflow.
Run `make skill-check` to verify the skill metadata.

Use ASCII text in docs. For publication steps, see the
[release procedure](PUBLIC_RELEASE.md).
