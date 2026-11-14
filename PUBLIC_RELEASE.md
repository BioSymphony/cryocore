# Public Releases

## Prepare An Update

1. Start a branch from public `main`.
2. Review the changed files, examples, and figures. Refresh the bundled skill
   references when their source documents change.
3. Run the release checks with Gitleaks installed.

   ```bash
   make release-check REQUIRE_GITLEAKS=1
   ```

4. Submit the reviewed changes in a pull request. Merge after review and the
   required checks pass.

The release check validates links, contracts, tool records, tests, and
repository content. To exercise the optional MRC adapters, install their
dependencies in a Python 3.11 environment and run the focused tests.

```bash
python3 -m pip install numpy==1.26.4 mrcfile==1.5.4
python3 -m pytest tests/test_em_tool_miffi_worker_v1.py \
  tests/test_em_tool_czi_worker_v1.py tests/test_normalize_mrc_header_v1.py
```

## Check A Versioned Release

Create a `v*` tag on the reviewed commit and check the tagged checkout.

```bash
python3 scripts/cryocore/public_release_report.py \
  --repo-root . --publish-ready --public-summary --json
```

For publication, push the tag and inspect the source archive, checksums, and
public summary. The release workflow builds them when Actions is enabled.

See the [release checklist](docs/public-switch-checklist.md) and
[contributing guide](CONTRIBUTING.md).
