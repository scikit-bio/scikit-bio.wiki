How
---
scikit-bio development versions are currently named as ``<last-release-version>-dev``, where ``<last-release-version>`` is replaced with the version number of the last official release. For example, in the development cycle following the ``0.2.3`` release, the ``__version__`` variable is set to ``0.2.3-dev``. 

Why
---
An alternative strategy that we've tried in the past is ``<planned-next-version>-dev``. This is problematic because the planned next version is not always the actual next version. For example, as of this writing we're post-0.2.3, and are planning the next release to be ``0.3.0``. If we used the ``<planned-next-version>-dev`` strategy, we'd set the version string to ``0.3.0-dev``. If we then found that we had to do a ``0.2.4`` bug fix release prior to ``0.3.0``, we would release ``0.2.4``, and then the version string would again be set to ``0.3.0-dev``. **So, the version prior to and after ``0.2.4`` would be ``0.3.0-dev``, which is unacceptably ambiguous.**

In this scenario, with the ``<last-release-version>-dev`` strategy, the version prior to the ``0.2.4`` release would be ``0.2.3-dev``, and the version after the release would be ``0.2.4-dev``.

A problem and our current solution
----------------------------------
One problem with this strategy is that it doesn't necessarily play nicely with how python package managers interpret dependency requirements. If the last release of scikit-bio is ``0.2.3`` (so the current development version is ``0.2.3-dev``), and the next planned version is ``0.3.0`` which may not be backward compatible, you can expect that backward incompatible changes will start to appear in ``0.2.3-dev``. A version requirement of the form ``skbio >= 0.2.0, < 0.3.0`` would allow for version ``0.2.3-dev``, and therefore could cause errors due to backward incompatibility. 

For now, when packages depend on the scikit-bio API, we recommend using release versions of scikit-bio only (e.g., ``0.2.3`` or ``0.3.0``, but not ``0.2.3-dev``). ``pip`` won't install a development version (unless you're explicitly pointing at a specific skbio tarball or URL, which you wouldn't when it's a dependency of your package), so this is not an issue that would ever come up for users, and it's the issue that [virtualenv](https://virtualenv.pypa.io/en/latest/) solves for developers. 


