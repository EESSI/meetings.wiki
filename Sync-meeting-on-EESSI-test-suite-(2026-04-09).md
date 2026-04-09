## Planning

- every 2 weeks on Thursday at 14:00 CE(S)T
- next meetings:
    - Th 23th of April @14:00: EasyBuild user meeting, no test suite sync
    - Th 30 April @ 14:00: regular test suite meeting (Expected: Lara, Sam, Satish Caspar)

---

## Meeting (2026-04-09)

Attending: Sam, Lara, Caspar

**How to deal with multiple EESSI versions?**


**Merged**
- HCA config file [#314](https://github.com/EESSI/test-suite/pull/314)

**Open**
- Support multiple EESSI versions through ReFrame environments [#326](https://github.com/EESSI/test-suite/pull/326)
    - https://github.com/reframe-hpc/reframe/pull/3613 was merged, should be released with ReFrame 4.10.
    - https://github.com/EESSI/test-suite/pull/326 now contains logic to check ReFrame version, and if 4.10 or newer, use the support for combining 'sys:part +feat' syntax. Otherwise, we rely on `valid_sysenv_comb` (an internal method) to set our `valid_systems`.
    - TODO Caspar: make sure `set_common_required_config` appends environments, if existing ones are already defined.
    - TODO Sam: implement caching

- Loop over EESSI_VERSION to also enable testing 2025.06 by default => renamed to "Provide option to use EESSI modules instead of init script" [#313](https://github.com/EESSI/test-suite/pull/313)
    - TODO Caspar: Remove the looping behavior. Just makes sure the use `EESSI_VERSION` to define which EESSI environments are being tested. Also: implement fallback for when `USE_EESSI_MODULE=FALSE`.
    - @lara: is using the EESSI module still an issue at UGent?
        - No, no longer an issue, so we will drop sourcing of the init script as an option.

- Add CClake, icelake, SR, zen4 to AWS config [#327](https://github.com/EESSI/test-suite/pull/327)
    - TODO: Caspar: test on AWS cluster...

- Copy used HPCtestlib files into EESSI testsuite [#328](https://github.com/EESSI/test-suite/pull/328)
    - Ready for final review
    - TODO: Caspar will review


**Action items**
See above
- Sam:
    - Work on wrapping ReFrames `find_modules` function to cache the result.


**Discussed**
Satish: working on trying to merge `eessi_mixing` class into internal test suite at SURF. 
    - Concern: could be that if you clone `eessi_mixin` to ocal repo it goes out of sync
    - Satish: we will use a submodule to pull in the EESSI testsuite. That way things stay in sync.
    - Ultimately this should lead to 5-6 additional tests being added, specifically to I/O.
    
Sam: time for a new release? We have many new goodies.

Sam: will do the release :)