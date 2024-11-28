## Planning

- every 2 weeks on Thursday at 14:00 CE(S)T
- next meetings:
    - 11 December 16:00-17:00 => should work for Sam, Satish, Caspar, Lara
    - 9 January 15:30-16:30 => should work for Sam, Satish, Caspar (not for Lara)

---

## Meeting (2024-11-28)

Attending: Sam, Satish, Lara, Caspar

- Merged PRs
    - Use ReFrame generated topology for hortense cpu partitions [#195](https://github.com/EESSI/test-suite/pull/195)
    - MPI4py using `EESSI_Mixin` [#203](https://github.com/EESSI/test-suite/pull/203)
    - Stage lammps and cp2k data using fixture [#205](https://github.com/EESSI/test-suite/pull/205)
    - Rephrase error messages [#208](https://github.com/EESSI/test-suite/pull/208)
    - Docs on creating tests using `eessi_mixin` [#340 @ EESSI/docs](https://github.com/EESSI/docs/pull/340)

- Open PRs
    - Collect additional info in mixin [#206](https://github.com/EESSI/test-suite/pull/206)
        - Review comments processed. Needs re-review.
    - General config and `run_reframe.sh` for local and EESSI stack [#200](https://github.com/EESSI/test-suite/pull/200)
        - This is waiting for Lara to process review comments
    - First attempt at a common staging class [#209](https://github.com/EESSI/test-suite/pull/209)
        - Discuss if we need/want this, if this particular implementation is the way to go, etc.
        - See [#211](https://github.com/EESSI/test-suite/issues/211)

- TODO:
    - Port more tests to `mixin` class.
    - OpenFOAM test - WIP.