## Planning

- every 2 weeks on Thursday at 14:00 CE(S)T
- next meetings:
    - Thu 18 November 2026 @ 14:00-15:00 - Lara, Satish, Caspar, Sam (?)

## Meeting (2026-11-05)
**Merged**
- [#358](https://github.com/EESSI/test-suite/pull/358) remove deprecated common_eessi_init from settings_example.py
- [#359](https://github.com/EESSI/test-suite/pull/359) Add back scorecards GH check on PRs on main
- [#360](https://github.com/EESSI/test-suite/pull/360) Update release notes & fallback version for v1.1.0
- DOCS PR: [#896](https://github.com/EESSI/docs/pull/896) reflecting the up to date way on how to configure ReFrame
- [#361](https://github.com/EESSI/test-suite/pull/361) Update bsc (RISC-V cluster) config file to use EESSI/2026.06 only


**Open**
- [#356](https://github.com/EESSI/test-suite/pull/356)
    - Status: reviewed by Lara, now waiting for Sam
- [#352](https://github.com/EESSI/test-suite/pull/352)
    - Satish: Has tested, still has to merge :)
    - Satish requested review from Kenneth => I wouldn't count on it, just take his comment into account best you can, then merge
    - Caspar: there's no test output in the PR, would be nice to have. Then: approving review. Code looks fine to me.
    - Satish: I'll have a final test, and post the results in the final review.
- [#362](https://github.com/EESSI/test-suite/pull/362) Get EESSI environments dynamically - don't hardcode them in the config
- [#353](https://github.com/EESSI/test-suite/pull/353) OpenFOAM org
    - Tested by Lara. .com version was fine. .org version failed initially for OpenFOAM <12 because of an output change (log files). These files were parsed in the test, and that broke things. Before OF < 10 there was different input format, which this test doesn't handle well. Now we just skip anything <10 => implemented, not pushed yet. Then Lara can retest.

**Discussions**
- Lara fixed something in ingest script
- Test suite not running on Snellius for a long time, needs fixing (Caspar will look into it)