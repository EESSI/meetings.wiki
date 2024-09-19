## Planning

- every 2 weeks on Thursday at 14:00 CE(S)T
- next meetings:
    - 19 September 14:00-15:00
    - 10 October 14:00-15:00

---

## Meeting (2024-08-22)

Attending: Sam, Lara, Satish, Caspar, Xin

- Merged PRs
    - Lammps added [#131](https://github.com/EESSI/test-suite/pull/131) and relax sanity check [#169](https://github.com/EESSI/test-suite/pull/169)
    - Make EESSI optional in common_eessi_init to make it easier to use test suite on local modules [#166](https://github.com/EESSI/test-suite/pull/166)
    - Fix tag names for Snellius config [#168](https://github.com/EESSI/test-suite/pull/168)
 
- Open PRs
    - MetalWalls: 
        - Caspar did initial review
        - Code scales quite porly, should probably skip if there are too many ranks. Caspar made that suggestion
        - Lara tested, took very long on 1/8 th node. Why?
        - Rerun at scale, both Lara and Caspar
        - Maybe Caspar should be more explicit about the `skip_if` suggestion

    - mpi4py:
        - Moved to specific tutorial prefix
        - Reviewed by Sam, adapted a bit

- Lot of progress on docs: "Writing a portable test for the EESSI test suite" [#262](https://github.com/EESSI/docs/pull/262)
    - Review from Sam, processed comments
    - Could still use review from a fresh set of eyes, someone not familiar with EESSI test suite (but familiar with ReFrame)

- Apply memory limits using memory hook for _all_ tests
    - Caspar will go through the tests and update them where needed
    - Way to do it is now documented in [#262](https://github.com/EESSI/docs/pull/262)

- OpenFOAM test
    - Satish has a test that works, but no ReFrame test => No progress
        - Switching to different test case, inspired by ExaFOAM project (lid-driven cavity case).
        - The Slurm batch jobs are working. Output needs to be checked but OpenFOAM is not accepting the file write frequency for me to check. It prints only the first time step which is correct.

- Are there other tests we thing we need?
    - More tests for solvers from e.g. the PETSc library, Trilinos, etc. (Satish)
    - IOR test, can maybe be serve as a test case for the documentation. Caspar will check internally if someone at SURF who is _not_ familiar yet with EESSI can port this as a test.
    - Other low level tests: HPL, Stream, HPCG
    - WRF (high level application)