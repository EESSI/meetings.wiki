# EESSI test suite sync meetings

## Planning

- every 2 weeks on Thursday at 14:00 CE(S)T
- next meetings:
    - **Wed** 4 Oct 15:00 CEST: OK for all
    - Thu 19 Oct 14:00 CEST: OK for all
    - **Wed** 8 Nov 14:00 CEST
    - to be discussed
        - Wed 22 Nov 14:00 CEST
        - Wed 6 Dec 14:00 CEST
        - Wed 20 Dec 14:00 CEST

## Meeting (2023-09-20)

- merged PRs
    - [PR #84](https://github.com/EESSI/test-suite/pull/84): added new genoa partition to Snellius configuration + clarify comments on CPU auto-detection
- open PRs
    - [PR #85](https://github.com/EESSI/test-suite/pull/85): align settings_example.py with instructions from docs
- other
    - VSC Hortense configuration is missing `prepare_cmds` to pick up on EESSI (Lara)
- follow-up on progress towards v0.1
    - docs: https://hackmd.io/TUjhmb32SnertH9nD2Flaw + https://github.com/EESSI/docs/pull/110
        - split up in separate pages
            - install + configuration
            - using
        - clean up README, point to docs page
    - pip install issue => still need to figure out what's going on
        - mistake in `setup.cfg`?
        - version check on setuptools in `setup.py`?
        - try to reproduce in CI by force installing older `setuptools` with Python 3.6?
    - OSU test
        - maybe try to first get point-to-point variant of test, and disable collective variants for now?
    - EasyBuild sanity check
        - `eb --sanity-check-only`
    - meeting with SURF visualisation team: to be planned by Caspar
        - to join: Caspar, Kenneth, Lara, Sam, Satish
        - for MXS Task 5.2: also Bob, Thomas, Alan

------------------------------------------------------------------------------------------------------------------------

## Previous meetings

- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-09-06)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-08-25)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-08-09)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-software-testing-(27%E2%80%9007%E2%80%902023)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-06-28)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-06-15)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-05-31)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-05-17)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-04-20)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-03-30)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-03-10) (incl. 2023-02-23)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-02-09)