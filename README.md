# PyG personalized PageRank on macOS arm64

The comparison uses CPython 3.11 with Numba 0.60.0. Install requirements.txt in an isolated environment and run the commands in plan.json at each revision from the source root. Apply only the test diff to the base first. The first two failures in before.log are the original PyG tests. The third tests the scores of a two-node cycle. The logs replace local paths with SITE, HOME or TEMP.

matrix.log records the candidate with Numba 0.59.1, 0.60.0 and 0.68.1, using llvmlite 0.42.0, 0.43.0 and 0.50.0 respectively. Each run checks the IBMB merge helper, an isolated node, and the PageRank and graph diffusion test files. latest.log runs the same two files on Python 3.13 with PyTorch 2.16.0, Numba 0.68.1 and NumPy 2.5.5.

To check wheel selection at either revision, run the following on Python 3.13.

```sh
uv pip compile --only-binary numba,llvmlite --python python3.13 --python-version 3.13 --extra full pyproject.toml
```

The old cap rules out compatible Numba wheels. The candidate resolves 81 packages including Numba 0.68.1. This checks dependency resolution only. The entire full extra was not installed.
