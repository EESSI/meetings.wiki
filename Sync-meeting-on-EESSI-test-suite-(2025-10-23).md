## Planning

- every 2 weeks on Thursday at 14:00 CE(S)T
- next meetings:
    - Th 23rd of October: Sam, Satish, Caspar (Lara is on holiday)
    - Wed 12th of November, @14:00: Satish, Lara, Caspar, Sam may be too busy

---

## Meeting (2025-10-23)

Attending: ....

- [BLAS test](https://github.com/EESSI/test-suite/pull/268) Merged!
    - Removed single-threaded tests (1_core is still single threaded of course)
    - `herk` and `hemm` routines for 2023a seem to have poor performance, equal to single-threaded performance [#287](https://github.com/EESSI/test-suite/issues/287)
    - If he finds time, Sam may investigate further

- [TensorFlow](https://github.com/EESSI/test-suite/pull/275) & [MareNostrum config](https://github.com/EESSI/test-suite/pull/277):
    - So the _plan_ is to have a feature `FEATURES.OFFLINE`, such as is set in the MareNostrum config
    - The TF test will, if this feature is set, set the `EESSI_TEST_SUITE_DISABLE_DOWNLOAD` environment variable.
    - In the test code itself, if this variable is set, the data will not be downloaded but will be looked for in a certain path.
    - If that path does not exist, the test will call `hooks.filter_valid_for_offline_partitions`, which will add `-offline`. This way, the test will be skipped on offline systems
    - Only remaining issue is that `hooks.filter_valid_for_offline_partitions` is missing :)
    - Probably the PRs should be merged together, since both need the `FEATURES.OFFLINE` constant (or #275 also needs to add this to `constants`)
    - Since Lara is not around: if Caspar finds time soon, he'll push that hook, merge the feature branchs into one, and test.

- [1M case for OpenFOAM](https://github.com/EESSI/test-suite/pull/278) 
    - Can be merged
- [64M case for OpenFOAM](https://github.com/EESSI/test-suite/pull/281)
    - Should be tested on another system than Snellius, code should be very similar to 1M case
    - As soon as both 1M and 64M cases are merged, Satish will create a new PR to deduplicate code by using a base class

- Numpy test: use compact binding [#286](https://github.com/EESSI/test-suite/pull/286)
    - Caspar will test this end of this afternoon, and compare to the unbound numpy performance just to be sure

- Should probably make a new release
    - We have new tests, e.g. numpy