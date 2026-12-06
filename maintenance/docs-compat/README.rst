Sphinx, MyST and Docutils compatibility
========================================

The current stack uses official Sphinx 9.2.0, MyST 5.2.0 and Docutils 0.23.1.
Install the project documentation and test extras with the repository constraints::

   python -m pip install -c maintenance/dependency-constraints.txt -e ".[test,docs]"
   python -m pytest maintenance/docs-compat/test_compatibility.py

The checks cover RST and Markdown, references, footnotes, includes, CSV tables,
code, mathematics and HTML, text and LaTeX output. An explicit duplicate target
keeps the Docutils informational diagnostic and resolves to the correct heading.

The historical MyST 5.1.0+kraken2 build recipe targets Docutils 0.23 and
Sphinx 9.2.0. To reproduce its wheel and source archive in an isolated
environment, run::

   python maintenance/docs-compat/build_compat_wheels.py --cache-dir .local/docs-upstream --output-dir .local/docs-compat-wheels

The corresponding constraints are in the historical source revision.
The builder verifies upstream hashes and RECORD entries and preserves source
licenses. The upstream MyST test snapshot adaptation remains available in
``prepare_myst_tests.py``.

``provenance.json`` records that archived MyST build. The earlier private Sphinx
9.1.1 and MyST build is recorded in ``provenance-20261020.json``.
