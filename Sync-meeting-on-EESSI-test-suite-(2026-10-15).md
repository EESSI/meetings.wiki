## Planning

- every 2 weeks on Thursday at 14:00 CE(S)T
- next meetings:
    - Thu 15 October 2026 @ 15:00 - Sam, Lara, Satish, Caspar

## Meeting (2026-10-15)
**Merged**
- [#357](https://github.com/EESSI/test-suite/pull/357)
    - Caspar: Tested, merged, rebuild the version 4.10.2 in EESSI with a patch (so this is issue actually no longer persists)
- [#359](https://github.com/EESSI/test-suite/pull/359)
    - Satish: Small change in the scorecards, merged.

**Open**
- DOCS PR: [#896](https://github.com/EESSI/docs/pull/896) reflecting the up to date way on how to configure ReFrame
    - Caspar will look at it
    - In conjunction with this PR: update settings_example.py [#358](https://github.com/EESSI/test-suite/pull/358)
    - Caspar will look at it
- [#356](https://github.com/EESSI/test-suite/pull/356)
    - Lara and Sam: Need to test this on sofia.
- [#352](https://github.com/EESSI/test-suite/pull/352)
    - Satish: Has tested, still has to merge :)
- [#353](https://github.com/EESSI/test-suite/pull/353)
    - Check if the `org` version can derive from the `com` version.
        - This was a bit more difficult, can be done in a follow-up PR.
    - Lara: Will test this on Hortense.

**Discussions**
- Updated checkouts for CI/run_reframe.sh updates - bumps the test suite version used on AWS cluster to 1.0
- Dashboard: create a private repo for CasPer from the SURF Vis team today - stuff is moving :)
- No Snellius data in the dashboard - is our ingest script broken as well? Satish will have a look at the logs
- Satish: Can we do a revision? (10-12 PRs merged) (1.0.1)
    - Caspar: Fine by me
    - Satish will make release notes
    - Sam will do the release

- Satish: did Petra say there was some reviewer requirement to have a GROMACS GPU test?
    - That exists, see the dashboard data