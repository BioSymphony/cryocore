# Public Release Checklist

- Review source, tests, examples, and figures in the proposed diff.
- Refresh bundled copies of edited references.
- Record exact tool versions and applicable terms.
- Run `make release-check REQUIRE_GITLEAKS=1` and the optional adapter tests.
- For a versioned release, run the tagged-commit check and share its public summary.

The [release procedure](../PUBLIC_RELEASE.md) lists the commands.
