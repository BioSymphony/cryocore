# Local Installation

Use a Git checkout with Python 3.10 or newer and Make. Run commands from the
repository root.

## Check The Checkout

```bash
make doctor
```

The command prints a public release readiness report. For the CPU demo, see the
[public quickstart](public-quickstart.md).

## Set Up Development

```bash
python3 -m venv .runtime/venv
. .runtime/venv/bin/activate
python3 -m pip install -r requirements-dev.txt
make readonly-check
```

Run the full [release checks](../PUBLIC_RELEASE.md) before submitting changes.
Install the tools needed for a scientific workflow in separate environments and
review their [license terms](tooling-and-licensing.md).
