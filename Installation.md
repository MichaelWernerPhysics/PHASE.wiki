PHASE needs Python 3.12 or newer (tested up to 3.14) and depends on numpy, scipy, matplotlib, astropy and obspy. It is not on PyPI yet, so you install it from the repository.

## With pixi (recommended)

[pixi](https://pixi.sh) creates a reproducible environment from `pixi.lock` (Python 3.12, packages from conda-forge) and installs PHASE in editable mode.

```bash
git clone https://github.com/MichaelWernerPhysics/PHASE.git
cd PHASE
pixi install
```

The workspace defines four tasks:

| Task | What it does |
| --- | --- |
| `pixi run tutorial` | Runs [examples/phase_tutorial.py](https://github.com/MichaelWernerPhysics/PHASE/blob/main/examples/phase_tutorial.py) (about six seconds) |
| `pixi run test` | Runs the test suite. `pixi run test -m "not slow"` skips the slow tests |
| `pixi run lint` | ruff on `src`, `tests` and `examples` |
| `pixi run typecheck` | mypy on `src`, `tests` and `examples` |

The lock file covers `osx-arm64` and `linux-64`. On other platforms (Windows, Intel Macs), use pip, or add the platform to `[tool.pixi.workspace]` in `pyproject.toml` and run `pixi install` to re-solve.

## With pip

Into an existing environment with Python 3.12 or newer:

```bash
pip install git+https://github.com/MichaelWernerPhysics/PHASE.git     # Install directly from GitHub
# or, from a local clone, in editable mode:
pip install -e .
```

If pip cannot install obspy on your platform, install obspy from conda-forge first (`conda install -c conda-forge obspy`) and then PHASE with pip.

## Check the installation

```bash
python -c "import phase; print(phase.__version__)"
```

Then run the tutorial. It compares every result with the analytic expectation, so it doubles as a quick self-test.

## Known pitfall: cloud-synced folders

If the clone lives in a folder synced by iCloud (for example `~/Documents` on macOS), `import phase` can fail with `ModuleNotFoundError` after an editable install. iCloud sets the macOS `hidden` flag on files in the environment, and Python ignores hidden `.pth` files. Keep the environment out of the synced folder. With pixi:

```bash
rm -rf .pixi/envs .pixi/envs.nosync
mkdir .pixi/envs.nosync && ln -s envs.nosync .pixi/envs
pixi install
```

iCloud does not sync folders whose name ends in `.nosync`.
