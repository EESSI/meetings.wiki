# EESSI test suite sync meetings

## Planning

- every 2 weeks on Thursday at 14:00 CE(S)T
- next meetings:
    - Wed 20 Sept 14:00 CEST (except Satish)
    - Wed 4 Oct 15:00 CEST (except Sam)
    - Thu 19 Oct 14:00 CEST: OK for all

-------------------------------------------------------------------------------------------

## Meeting (2023-09-06)

- follow-up on progress towards v0.1
    - https://github.com/EESSI/test-suite/milestone/2

- `pip install` doesn't seem to with Python 3.6 (RHEL8) ([issue #82](https://github.com/EESSI/test-suite/issues/82))
    - but we're testing this in CI (with Python 3.6!)
    - may be due to `setuptools` or `pip` version?
    - Kenneth will look into it
- Sam's [PR #80](https://github.com/EESSI/test-suite/pull/80) to use common config section for logging
    - some errors popped up in Caspar's testing, performance data for multiple test variants are being logged to the same file @ Snellius (while it works fine on Vega)
    - could be due to different ReFrame versions (4.2.0 vs 4.2.1)
- WIP docs for EESSI test suite @ https://hackmd.io/TUjhmb32SnertH9nD2Flaw


------------------------------------------------------------------------------------------------------------------------

## Previous meetings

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