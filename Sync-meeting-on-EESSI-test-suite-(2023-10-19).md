# EESSI test suite sync meetings

## Planning

- every 2 weeks on Thursday at 14:00 CE(S)T
- next meetings:
    - Thu 19 Oct 14:00 CEST: OK for all
    - **Wed** 8 Nov 14:00 CET
        - because 2 Nov is a bank holiday in Belgium
    - to be discussed
        - Wed 22 Nov'23 14:00 CET
            - Thu 23 Nov does not work for Kenneth
        - Wed 6 Dec'23 15:30 CET
            - Thu 7 Dec at 14:00 clashes with EESSI update meeting
            - Wed 6 Dec at 14:00 clashes with EasyBuild 5.0 sync meeting
            - **move to Wed 6 Dec later in afternoon?**
        - Wed 20 Dec'23 14:00 CET
            - Kenneth has leave on Thu 21 Dec, only working afternoon of Wed 20 Dec that week
        - into 2024
            - Wed 3 Jan'24 15:30 CET
                - clash with EESSI update meeting on Thu + EasyBuild 5.0 sync meeting on Wed at 14:00
            - Thu 18 Jan'24 14:00 CET

---

## Meeting (2023-10-19)

- OSU test [PR #54](https://github.com/EESSI/test-suite/pull/54)
    - Sam is working on PR review (but has not tested it yet)
    - Lara has tested it
        - bandwidth test is failing with out-of-memory errors on Hortense
        - 2GB/core is not sufficient for 2-core pt2pt test
        - Sam can try to reproduce in Hydra @ VUB
    - how to deal with not having enough memory to run the test
        - option 1) skip test if not enough memory (per core) is available
            - how to figure out how much mem/core is available?
        - option 2) specify mem requirements in Slurm job via --mem
            - better to use `--mem` than `--mem-per-cpu` because Slurm may be configured to automatically request more cores for high memory request (instead of refusing to submit the job is `mem-per-cpu` is too high)
            - can be done in neutral way via options specified in configuration file
            - see https://reframe-hpc.readthedocs.io/en/stable/tutorial_advanced.html#adding-job-scheduler-options-per-test
            - could be tricky due to site-specific configuration of Slurm
                - getting more cores
                - hard limits on memory size request?
            - to compute `mem` value we need to take into `num_nodes` as well (cfr. new scales like `1_cpn_2_nodes`)
        - option 3) tweaking OSU command line options to lower mem/core, but that's not a general fix
        - **=> option 2 seems like best way forward**
    - why is `D D` in the `osu_bw` command?
        - should only be used when running `osu_bw` for GPU to GPU tests
        - blindly added by ReFrame hpctestlib OSU test when running pt2pt
- add scales `1_cpn_2_nodes` and `1_cpn_4_nodes` ([PR #94](https://github.com/EESSI/test-suite/pull/94))
    - should test use of new scales before merging PR
    - docs should be updated @ https://www.eessi.io/docs/test-suite/usage/#scale-tags
    - Caspar: these won't work on Snellius @ SURF because multi-node jobs with partial nodes are not allowed
        - or does it?
        - see Satish's experiments with OSU
        - it'll set cores-per-task to # cores per node
- Updated CI driving scripts ([PR #93](https://github.com/EESSI/test-suite/pull/93))
    - Caspar needs to test this on new EESSI Slurm cluster (Magic Castle) + create configuration file
    - someone should review `README` that was added and try to set it up, for example on Hortense

---

## Previous meetings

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