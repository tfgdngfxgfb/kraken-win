Local SymPy and optional W&B compatibility pairs
================================================

The earlier PyLaia 1.2.11 Windows bundle provides SymPy 1.14.0+pylaia1 with
mpmath 1.4.1, and optional W&B 0.31.0+pylaia2 with cwevals 0.0.1b3.
Only dependency metadata and version strings differ from upstream. Numerical
code and W&B's native backend remain byte-identical to the official packages.
No PyTorch binding files are changed.

build_compatibility.py is adapted from that bundle under the accompanying
MIT license. provenance.json records source hashes, adaptations and supplied
artifacts. All compatibility wheels were reproduced byte-identically.
The builder checks pinned artifacts and RECORD hashes and preserves licenses,
native payloads and executable permissions.

The current Kraken constraints use upstream SymPy 1.15.0rc3, mpmath 1.4.1
and the optional W&B 0.31.3/cwevals 0.0.1b3 pair from PyLaia 1.2.14.
Install the Kraken and documentation dependencies from PyPI::

   python -m pip install -c maintenance/dependency-constraints.txt -e ".[test,pdf,docs]"

To repeat the numerical checks on an installed environment, run
``python maintenance/python-compat/verify_numerics.py --report numerical-check.json``.
With the optional shared PyLaia dependencies installed, ``--check-cwevals``
tests both the synchronous and asynchronous clients using mock transports.
With official CUDA wheels, ``--require-cuda`` also checks CUDA gradients.

The compatibility builder reproduces the patched wheels used in older
distributions. Omit ``--sympy-only`` to build the historical W&B wheel too.
The current package selections are in ``maintenance/dependency-constraints.txt``.

``provenance-20261020.json`` retains the earlier PyLaia 1.2.8 compatibility record.
