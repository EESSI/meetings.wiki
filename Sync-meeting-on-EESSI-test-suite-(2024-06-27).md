# EESSI test suite sync meetings

## Planning

- every 2 weeks on Thursday at 14:00 CE(S)T
- next meetings:
    - Thu 11 July'24 14:00 CEST (Flemish holiday -> cancel???)
    - Thu 25 July'24 14:00 CEST (excused: Kenneth, Lara)
    - Thu 8 Aug'24 14:00 CEST

---

## Meeting (2024-06-27)

Attending: Kenneth Hoste, Lara Peeters, Satish Kamath, Caspar van Leeuwen

- Most of this meeting was repurposed to talk about the MultiXscale milestone 3

- Next step / 0.3.0 [milestone](https://github.com/EESSI/test-suite/milestone/4), what do we want in here?
    - We release today, for the milestone of MultiXscale (end June 2024), with what we have _today_
    - Near future:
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

- start fleshing out structure for "Best practices" part in test suite docs on writing tests
    - Caspar started with an mpi4py-based all-reduce. It's easy to sanity check. => No progress

- OpenFOAM test
    - Satish has a test that works, but no ReFrame test => No progress

- Merged PRs
    - ESPResSo test [#155](https://github.com/EESSI/test-suite/pull/155)
        - Now includes lj test
    - ... Didn't discuss the rest
 
- Open PRs
    - CP2K [#133](https://github.com/EESSI/test-suite/pull/133)
        - Lara had failures on Hortense. Would check again.
        - Worked for Caspar on Karolina
    - ... Didn't discuss the rest



-------

## Previous meetings

- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2024-06-13)
https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2024-05-23)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2024-05-03)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2024-04-18)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2024-03-28)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2024-03-14)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2024-02-29)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2024-02-15)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2024-02-01)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2024-01-18)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-12-06)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-11-22)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-11-08)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-10-19)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-10-04)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-09-20)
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