# Preparation

* All examples must build.
* All unit tests must build and pass.
* The documentation must build (check readthedocs).
* Verify that the documentation is up-to-date.
* Verify that the README.md is up-to-date.
* Verify that the CHANGELOG.md is up-to-date.
* Verify that `.zenodo.json` is up-to-date, especially regarding contributors.
* Bump the version number in `alpaka/version.hpp` and `docs/source/conf.py`.
* TODO: document creating the release branch, etc.
* Test the release branch in downstream projects (e.g. picongpu).

# Release

* Set release date in CHANGELOG.md and commit to release/develop branch.
* Draft a new release on GitHub: https://github.com/alpaka-group/alpaka/releases.
    * Let Github created a tag from the release/develop branch naming it {MAJOR_VERSION}.{MINOR_VERSION}.{PATCH_VERSION}
    * Release title: "{MAJOR_VERSION}.{MINOR_VERSION}.{PATCH_VERSION}: <arbitrary pun or internet meme>"
    * Summarize the main changes of this release and put a link to the changelog into the description.
    * Publish

# Post-release

