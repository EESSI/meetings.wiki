# EESSI test suite sync meetings

## Planning

- every 2 weeks on Thursday at 14:00 CE(S)T
- next meetings:
    - Wed 17 May 14:00 => OK
    - Wed 31 May 14:00 => OK

## Previous meetings

- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-04-20)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-03-30)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-03-10) (incl. 2023-02-23)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-02-09)

## Notes for 2023-05-03 meeting

- [PR #26](https://github.com/EESSI/test-suite/pull/26) is ready to merge => merged!
- There's some opportunity to work together with The Alliance on a common test suite
    - Current pain point is that they're using a hierarchical module naming scheme
    - We should ask Bart for input on this?
- TODO next month
    - [Sam, Caspar] get [PR #28](https://github.com/EESSI/test-suite/pull/28) merged?
    - [Kenneth] fix namespace stuff ([issue #25](https://github.com/EESSI/test-suite/issues/25))
    - [Sam] add comments to GROMACS test
    - [Sam] use constant for 'CI' tag in GROMACS test (via eessi.constants) [issue #30](https://github.com/EESSI/test-suite/issues/30)
    - [Kenneth] GitHub Actions workflow to run GROMACS test? ([issue #6](https://github.com/EESSI/test-suite/issues/6))
        - Using ReFrame's dry run?
    - [Lara] Hortense config file [PR #24](https://github.com/EESSI/test-suite/pull/24)
    - [Bart?] support HMNS [issue #32](https://github.com/EESSI/test-suite/issues/32)
    - [Satish] OSU test
    - Start running EESSI test suite on a regular basis
        - in AWS CitC cluster
        - in dedicated Slurm cluster on AWS created with AWS ParallelCluster