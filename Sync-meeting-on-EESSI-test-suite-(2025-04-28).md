## Planning

- every 2 weeks on Thursday at 14:00 CE(S)T
- next meetings:
    - 28th April 2025: Sam, Lara, Satish, Caspar should all be able to make it.
    - 15th May 2025: Sam, Lara, Satish, Caspar should all be able to make it.

---

## Meeting (2025-04-28)

Attending: Satish, Caspar, Lara, Sam

- [Merged PRs](https://github.com/EESSI/test-suite/pulls?q=is%3Apr+is%3Aclosed+merged%3A2025-04-02..2025-04-28+)
    - [#262](https://github.com/EESSI/test-suite/pull/262) Set SLURM_EXPORT_ENV=ALL in `prepare_cmds` for example config
        - In response to some issues seen at EUM'25 hands-on, this is a good 'default'. It doesn't hurt anyone - even non-SLURM users
    - [#250](https://github.com/EESSI/test-suite/pull/250) Resolve failing to submit to Hortense GPU partition
        - Indeed resolved in the end by setting `'env_vars': [['SLURM_CONF', '/etc/slurm/slurm.conf_dodrio']]` at the `system` level
    - [#264](https://github.com/EESSI/test-suite/pull/264) Drop Python 3.6 support in tests and bump Ubuntu versions
        - Should we fix this more decently (e.g. run in container) and keep Python 3.6 support?

- Open PRs
    - OpenFOAM lid driven cavity [#243](https://github.com/EESSI/test-suite/pull/243) (Caspar: I've converted to draft)
        - Updates? => Test works now! Now adding sanity checks for each of the steps. Should be ready end-of-week (8M mesh case)
        - There are other input files with larger mesh sizes, but won't be in the _current_ test instance
        - N.B. test for .com-version of OpenFOAM

TODO
    - Satish will update the supported Python version at https://www.eessi.io/docs/test-suite/installation-configuration/ to 3.7 or higher, and provide some instructions on how to install a newer python in user space in case the system Python is <= 3.6
    - API docs: Caspar will implement the changes himself => still todo
        Sam: should we sync the update of the API docs with the test suite releases?
            Yes, good idea, instead of periodic schedule creating API docs PRs, I'll make a manual schedule that needs to be triggered _as part of the release cycle_ for the test suite
    - Satish will explore Stream => Focussed on OpenFOAM first, based on the one from the ExaFOAM project
    - Satish will make a PR on the short term to docs to update the list of tests and instructions to run it. Long term, we want this info to be in the API docs, so we want to put this in the docstring of the test class

- Other business:
    - Caspar: working on deliverable for MultiXscale "Portable test suite for shared software stack"

- Discussion
    - Test suite is a bit on the DL... how do we revive efforts? Attract others to contribute?
        - Should we focus on more tests vs more features
            - E.g. performance checking?
            - Portable library tests?
            - A more clear strategy on how to deal with dependent tests (as mixture classes don't work so well)
        - SAM: BLAS test could be a good attempt
        - Satish: getting fixtures in was difficult. Mixture class helps but _only_ if you use it in one of the classes from the fixtures.
        - Libraries that could be good to add tests for: PETSc, Trilinos, 
        - End-user software that could be good to add tests for: jax, inference-based tests for PyTorch / TensorFlow,
        - More low-level tests like: stream, HPL, GPU burn