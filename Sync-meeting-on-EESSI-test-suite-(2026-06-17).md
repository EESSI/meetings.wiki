## Planning

- every 2 weeks on Thursday at 14:00 CE(S)T
- next meetings:
    - Wed 1 July @ 15:00

---

## Meeting (2026-06-17)

Attending: Lara, Satish, Sam, Caspar


**Merged**
- Fix CI failure due to hpctestlib not being present in ReFrame 4.10 onwards [#341](https://github.com/EESSI/test-suite/pull/341)


**Open**
- Support multiple EESSI versions through ReFrame environments [#326](https://github.com/EESSI/test-suite/pull/326)
    - Can this be merged now? Does @Lara still need to test [this](https://github.com/EESSI/test-suite/pull/326#issuecomment-4640309778)
        - TODO: Lara will do a final test with the local modules, using the command that Sam put in the PR comments
- Provide option to use EESSI modules instead of init script [#313](https://github.com/EESSI/test-suite/pull/313)
    - TODO Caspar: once Lara merges #326, merge main into this
    - TODO Sam: once Caspar did the merge of main, review this PR

**Closed**
- Remove setup.py pkg_resources dependency [#339](https://github.com/EESSI/test-suite/pull/339) (AI contribution? No longer relevant if we drop support for pre-python 3.8)

**Action items**

Sam: When [#326](https://github.com/EESSI/test-suite/pull/326) is (and #313 if it's an easy merge) merged, make a new release

**Discussed**

Satish: comment from Kenneth "cover openfoam.org as well". Working on that test now. Will make a draft PR.

Satish: still working on internal test suite to merge tests into EESSI. First step is to make it into the EESSI format. use mixin class. Did a sprint on IOR. Currently paused because of work on the AI factory.