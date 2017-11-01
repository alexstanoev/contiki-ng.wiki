Contiki-NG development takes place in the `master` branch, with all contributions done through pull requests.
Features are merged when they are deemed useful and fulfill the contribution guidelines (see [doc:contributing]).
They get consolidated gradually, as more and more developers use them.
Meanwhile, continuous integration guarantees non-regression on the master branch.

Twice a year -- once in the fall and in the spring, a new release is planned.
A tag is added, e.g. `4.1-rc0`, and a new branch created, e.g., `release-4-1`.
While normal development continues on `master`, the new branch undergoes a feature-freeze:
only bug fixes will be integrated to the release branch.
Meanwhile, the maintainers carry out more extensive testing of various features on different hardware, check the consistency of documentation and tutorials, etc.
After a 2--4 weeks, when things stabilize, a new tag, e.g. `4.1` is placed on the release branch, and the release is announced.
Changelogs are keps at [doc:releases].

[doc:contributing]: https://github.com/contiki-ng/contiki-ng/wiki/Contributing
[doc:releases]: https://github.com/contiki-ng/contiki-ng/wiki/Releases