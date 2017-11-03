TODO: UPDATE TAG NAMES IN THIS TEXT

The Contiki-NG development cycle follows Gitflow [gitflow].

Releases are done on the `master` branch, with a tag for each release.
Development takes place in the `develop` branch, with all contributions done through pull requests (user-hosted feature branch).
Features are merged when they are deemed useful and fulfill the contribution guidelines (see [doc:contributing]).
They get consolidated gradually, as more and more developers use them.
Continuous integration guarantees non-regression of `develop`.

Twice a year -- once in the fall and in the spring, a new release is planned.
A tag is added on `develop`, e.g. `4.1-rc0`, and a new branch created, e.g., `release-4.1`.
While normal development continues on `develop`, the release branch undergoes a feature-freeze:
only bug fixes and pre-release polishing are done on `release-4.1`.

Meanwhile, the maintainers carry out more extensive testing of various features on different hardware, check the consistency of documentation and tutorials, etc.
After a 2--4 weeks, when things stabilize, the release branch is merged into `master` as well as back into `develop` (so it also takes advantage of all pre-release work).
The release is tagged on `master`, e.g. tag `4.1`, the release branch deleted, and the release is announced.

In case a hot fix is needed, it will be done in a new `hotfix` branch directly forked off `master`.
When the hot fix is ready, it is merged to both `master` and `develop`, and a new minor version is released.
Changelogs are keps at [doc:releases].

[doc:contributing]: https://github.com/contiki-ng/contiki-ng/wiki/Contributing
[doc:releases]: https://github.com/contiki-ng/contiki-ng/wiki/Releases
[gitflow]: https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow