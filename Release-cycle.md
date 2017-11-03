TODO: UPDATE TAG NAMES IN THIS TEXT

Contiki-NG development takes place in the `develop` branch, with all contributions done through pull requests.
Features are merged when they are deemed useful and fulfill the contribution guidelines (see [doc:contributing]).
They get consolidated gradually, as more and more developers use them.
Meanwhile, continuous integration guarantees non-regression on the master branch.

Twice a year -- once in the fall and in the spring, a new release is planned.
A tag is added, e.g. `4.1-rc0`, and a new branch created, e.g., `release-4-1`.
While normal development continues on `develop`, the release branch undergoes a feature-freeze:
only bug fixes will be integrated there.
Meanwhile, the maintainers carry out more extensive testing of various features on different hardware, check the consistency of documentation and tutorials, etc.
After a 2--4 weeks, when things stabilize, the release branch is merged into `master`, the release is tagged, e.g. `4.1`, and the release is announced.
The release branch continues to exist in case hot fixes need to be incorporated.
When this happens, a new sub-release will be issued.
Changelogs are keps at [doc:releases].

[doc:contributing]: https://github.com/contiki-ng/contiki-ng/wiki/Contributing
[doc:releases]: https://github.com/contiki-ng/contiki-ng/wiki/Releases