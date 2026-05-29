Only Taweret gatekeepers are allowed to publish releases and at present one gatekeeper is responsible for publishing a fully-tested source distribution and a fully-tested universal binary wheel to PyPI.  While the following procedure provides a rough outline of what steps should be taken to do this, the gatekeeper is responsible for determining the actual steps to carry out.

__How to determine the version tag of the release:__ If a release is to fix a bug or add some documentation that is significant enough to garner a new release, update the Z number of the version tag. If the work done is a new mixing method or model that does not substantially alter the user interface, i.e., keeps the original structure of the package intact, update the Y number. If the release alters the user interface to the extent that the package becomes significantly different to run or invoke than previously, or if a new addition entangles with older mixing methods or models, then update the X number of the release.

1. Create and push a tag `vX.Y.Z` corresponding to the release. This will trigger the `release` GitHub action and build the distributions that can then be tested before uploading to PyPI.
2. Create a __draft__ release with the correct tag `vX.Y.Z` and on the associated release branch `release/vX.Y`.
3. Confirm that all jobs pass from step 1.
4. Download the source distribution and binary wheel artifacts from that job and test locally as necessary.
5. Change the state of the release to __publish__ once all checks are finished and the release is ready for publishing to PyPI.
6. Confirm that the `release` GitHub action is triggered and all jobs pass.
7. Download the source distribution and binary wheel artifacts from the action run in Steps 1-3 and test locally to confirm correctness.
8. Run `tar tvfz` on each and confirm correct contents including the presence of the LICENSE file.
9. Create a clean virtual environment, update `pip`, and install `twine`.
10. Use that venv to publish the distributions to TestPyPI first following the [twine instructions](https://twine.readthedocs.io/en/stable/index.html#using-twine). Note that to upload distributions, you will need to know either your username and password or an API token that you can generate on the TestPyPI website under your personal settings. You will also need this for the real upload to PyPI. These are also completely different accounts, so you will need to be a user of both TestPyPI and PyPI to perform these actions.
11. For both the source distribution and universal binary wheel, in a clean virtual environment:
    * install the new release from TestPyPI with pip,
    * `import Taweret`
    * `Taweret.__version__` and confirm correct version number of new release
    * `Taweret.test()` and confirm success
12. Once the new version has been tested, repeat steps 10 and 11, but now uploading to PyPI.

Note that the twine instructions mention signing the packages with GPG, but [it appears](https://blog.pypi.org/posts/2023-05-23-removing-pgp/) that this is no longer meaningful.