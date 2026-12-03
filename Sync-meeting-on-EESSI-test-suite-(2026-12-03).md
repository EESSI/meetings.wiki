## Planning

- every 2 weeks on Thursday at 14:00 CE(S)T
- next meetings:
    - Thu 17 December 2026 @ 14:00-15:00
    - Expected: Lara, Satish, Sam, Caspar 

## Meeting (2026-12-03)
**Merged**
- [#362](https://github.com/EESSI/test-suite/pull/362) don't hardcode EESSI version environments
- [#352](https://github.com/EESSI/test-suite/pull/352) add warning if no modules are found by find_modules
- [#367](https://github.com/EESSI/test-suite/pull/367) Improve checking of Lmod version & add override option to use EESSI's Lmod in run_reframe.sh

**Open PRs**
- [#370](https://github.com/EESSI/test-suite/pull/370) Discover EasyBuild toolchains eagerly to work around ReFrame sys.path corruption
    - Status: Caspar will take into account the restoration of `sys.path`
- [#356](https://github.com/EESSI/test-suite/pull/356) add config file for sofia (draft)
    - Status: no activity since 8 Nov; was waiting for Sam's review

**Open issues**
- [#368](https://github.com/EESSI/test-suite/issues/368) Wrong thread-binding for Numpy test on RISC-V system
    - Maybe just ask Julian?
- [#369](https://github.com/EESSI/test-suite/issues/369) Getting a GCC key error

**Discussion**
- Revision-release to get the automatic EESSI version detection out there => Caspar will do it
- `run_reframe.sh` should also install easybuild so that the BLAS tests are run http://github.com/EESSI/test-suite/issues/371 => Lara will look at this