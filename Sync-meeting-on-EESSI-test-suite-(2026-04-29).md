- every 2 weeks on Thursday at 14:00 CE(S)T
- next meetings:
    - Wed 19th May @ 13:00: (Expected: Sam, Satish Caspar. Excused: Lara)

---

## Meeting (2026-04-29)

Attending: Lara, Sam, Caspar, Satish


**Merged**
- Update to AWS MC cluster config file [#327](https://github.com/EESSI/test-suite/pull/327)
- Copy HPCtestlib files into EESSI testsuite [#328](https://github.com/EESSI/test-suite/pull/328)

**Open**
- Support multiple EESSI versions through ReFrame environments [#326](https://github.com/EESSI/test-suite/pull/326)
    - TODO Caspar: Broke the CI by making `set_common_required_config` appends, fix is discussed in the PR.
    - TODO Sam: implement caching - discussed the complication, possible solution in https://github.com/EESSI/test-suite/pull/326#issuecomment-4344700356

- Loop over EESSI_VERSION to also enable testing 2025.06 by default => renamed to "Provide option to use EESSI modules instead of init script" [#313](https://github.com/EESSI/test-suite/pull/313)
    - TODO Caspar: Remove the looping behavior. Just makes sure the use `EESSI_VERSION` to define which EESSI environments are being tested. Also: implement fallback for when `USE_EESSI_MODULE=FALSE`.

**Action items**
See above
- Sam:
    - Work on wrapping ReFrames `find_modules` function to cache the result.


**Discussed**
Satish: working on trying to merge `eessi_mixing` class into internal test suite at SURF. 
    - Satish: we will use a submodule to pull in the EESSI testsuite. That way things stay in sync => Was able to get it in, but still need to test if the tests in the submodule can actually wrong
    - Satish: tried to run ML perf storage, but will also add IO500.
    
Sam: time for a new release? We have many new goodies => We'll wait for the multi-EESSI version support through ReFrame environments to be there

Sam: will do the release :)