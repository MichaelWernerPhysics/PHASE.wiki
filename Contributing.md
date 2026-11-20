Contributions are welcome: bug reports, questions about the physics, new geometries, noise models and fixes.

## Reporting a problem

Open an [issue](https://github.com/MichaelWernerPhysics/PHASE/issues) with

- a minimal script that shows the problem,
- the PHASE version (`phase.__version__`) and the Python version,
- the full error message, or the result you get and the one you expect, ideally with the analytic expression or the reference.

## Development setup

```bash
git clone https://github.com/MichaelWernerPhysics/PHASE.git
cd PHASE
pixi install
```

Before you open a pull request:

```bash
pixi run test        # Full test suite; -m "not slow" for a quick run
pixi run lint        # ruff
pixi run typecheck   # mypy
```

## Style

- Code, comments and documentation are in English.
- Keyword arguments are written with spaces, `name = value`, as in the existing code. Only ruff's lint rules are used: do not run `ruff format`, it would rewrite this style everywhere.
- Public functions have type annotations, and mypy checks them.
- Data files (spectra, lookup tables) live next to the module that reads them and are found via `Path(__file__)`.

## Changes to the physics

- Add a test that compares with an analytic result, as the existing tests and the tutorial do.
- Say in the pull request which results change and by how much, e.g. "changes the FSL correction of the Raman MZI by 1e-3 relative".
- The tutorial has to keep running (`pixi run tutorial`).

## Releases

The version is defined once, as `__version__` in [src/phase/__init__.py](https://github.com/MichaelWernerPhysics/PHASE/blob/main/src/phase/__init__.py). `CITATION.cff` has to carry the same version, which `tests/test_package.py` checks.

## License

PHASE is released under the [MIT License](https://github.com/MichaelWernerPhysics/PHASE/blob/main/LICENSE). Contributions are accepted under the same license.
