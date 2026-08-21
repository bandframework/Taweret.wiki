Only Taweret gatekeepers are allowed to publish releases and at present one gatekeeper is responsible for publishing a fully-tested source distribution and a fully-tested universal binary wheel to PyPI.  While the following procedure provides a rough outline of what steps should be taken to do this, the gatekeeper is responsible for determining the actual steps to carry out.

__Releases:__ A release is only tagged once it has been deemed a ``well-studied commit" on `main`. This means that the required PR to merge changes has been reviewed, the GitHub Actions triggered by the commits to this PR have passed, and the PR has been merged into `main`. Once this has been done, the necessary GitHub Actions triggered by this merge will need to have passed, and the resulting artifacts inspected. The steps below in the Pre-Release Procedure outline these checks.

__Pre-Release Procedure:__

1. Make desired changes to the package by committing on a branch or fork of the package.
2. Open a new PR into `main` from this branch/fork and ensure that all GitHub Actions are passing. At this step, also check that the GitHub Actions that are running on the pushes to the PR and that will be run when the PR is merged into `main` are sufficient to test the new information included in the PR.
3. The PR is reviewed by the gatekeeper and approved for merging into `main`. The gatekeeper may also check Actions logs to ensure they are all passing as expected and no other problems are occurring. The gatekeeper then merges this PR into `main`.
4. Once the PR has been merged, all GitHub Actions running on this merge must be passing. At this step, it may also be useful to check Actions logs again to ensure they are correctly running.
5. Download the artifacts from the tests after the PR merge and ensure that they are correct and contain the necessary information, e.g., license info, version number, etc., before moving on to the Release Procedure below.

__How to determine the version tag of the release:__ If a release is to fix a bug or add some documentation that is significant enough to garner a new release, update the Z number of the version tag. If the work done is a new mixing method or model that does not substantially alter the user interface, i.e., keeps the original structure of the package intact, update the Y number. If the release alters the user interface to the extent that the package becomes significantly different to run or invoke than previously, or if a new addition entangles with older mixing methods or models, then update the X number of the release.

__Release Procedure__:

1. Create and push a tag `vX.Y.Z` on `main` corresponding to the release. This will trigger the `release` GitHub action and build the distributions that can then be tested before uploading to PyPI.
2. Create a __draft__ release with the correct tag `vX.Y.Z`.
3. Confirm that all jobs pass from step 1. The source distributions can also be downloaded and tested locally if desired at this point, but this is not necessary since the same testing will occur later in the procedure.
4. Change the state of the release to __publish__ once all checks are finished and the release is ready for publishing to PyPI.
5. Confirm that the `release` GitHub action is triggered and all jobs pass.
6. Download the source distribution and binary wheel artifacts from the action run in Steps 1-3 and test locally to confirm correctness.
7. Run `tar tvfz` on each and confirm correct contents including the presence of the LICENSE file.
8. Create a clean virtual environment, update `pip`, and install `twine`.
9. Use that venv to publish the distributions to TestPyPI first following the [twine instructions](https://twine.readthedocs.io/en/stable/index.html#using-twine). Note that to upload distributions, you will need to know either your username and password or an API token that you can generate on the TestPyPI website under your personal settings. You will also need this for the real upload to PyPI. These are also completely different accounts, so you will need to be a user of both TestPyPI and PyPI to perform these actions.
10. Inspect the README page and the distributions to ensure they are correct. Check that all links and images are accessible and render on the front page of TestPyPI.
11. Use `twine` again to now upload to PyPI.
12. For both the source distribution and universal binary wheel, in a clean virtual environment:
    * install the new release from PyPI with pip,
    * `import Taweret`
    * `Taweret.__version__` and confirm correct version number of new release
    * `Taweret.test()` and confirm success

Note that the twine instructions mention signing the packages with GPG, but [it appears](https://blog.pypi.org/posts/2023-05-23-removing-pgp/) that this is no longer meaningful.