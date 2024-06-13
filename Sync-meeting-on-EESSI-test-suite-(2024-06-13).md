# EESSI test suite sync meetings

## Planning

- every 2 weeks on Thursday at 14:00 CE(S)T
- next meetings:
    - Thu 27 June 14:00 CEST (excused: Sam)

---


## Meeting (2024-06-13)

Attending: Samuel Moors, Satish Kamath, Caspar van Leeuwen

- Next step / 0.3.0 [milestone](https://github.com/EESSI/test-suite/milestone/4), what do we want in here?
    - For sure:
        - Request memory hook [merged]
        - ESPResSo [merged]
        - QE [merged]
        - Update docs:
            - new tag names
            - cover new tests in the docs
            - add small section on debugging if a test doesn't succeed
                - Where to find the full logs
                - How to run manually
            - Satish will go through the docs
        - Do release on PyPI
        - Apply memory limits using memory hook for _all_ tests
            - Caspar will go through the tests and update them where needed
    - Optionally:
        - PyTorch are _probably_ close enough to being done (PyTorch depends on if things work on other systems...)
        - LAMMPS/CP2K?
        - Other features we really 'need'?

- start fleshing out structure for "Best practices" part in test suite docs on writing tests
    - Caspar started with an mpi4py-based all-reduce. It's easy to sanity check.

- OpenFOAM test
    - Satish has a test that works, but no ReFrame test

- Merged PRs
    - ESPResSo test [#144](https://github.com/EESSI/test-suite/pull/144)
        - Now includes P3M test
        - One caveat: this test scales very badly, and takes _very_ long on high core counts
        - Satish is working on adding lj
    - QuantumESPRESSO [#128](https://github.com/EESSI/test-suite/pull/128)

- Open PRs
    - Use MiB per node as unit [#152](https://github.com/EESSI/test-suite/pull/152)
        - Caspar will review today
    - PyTorch [#130](https://github.com/EESSI/test-suite/pull/130)
        - Sam is reviewing it
        - Caspar will sync with main
    - CP2K [#133](https://github.com/EESSI/test-suite/pull/133)
        - Now depends on [#152](https://github.com/EESSI/test-suite/pull/152)
        - Only need to update the memory unit in this PR
        - Ready to be reviewed
    - LAMMPS [#131](https://github.com/EESSI/test-suite/pull/131)
        - "Check with Tilen if we can implement a sanity check that checks scientific correctness of the result" <= Does this still need to be done? => Lara wasn't present, we don't know :)
        - Will use a hook from [#133](https://github.com/EESSI/test-suite/pull/133), so that needs to be merged first.