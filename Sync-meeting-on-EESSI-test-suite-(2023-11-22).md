# EESSI test suite sync meetings

## Planning

- every 2 weeks on Thursday at 14:00 CE(S)T
- next meetings:
    - Wed 6 Dec'23 15:30 CET: OK for all
    - Wed 20 Dec'23 14:00 CET: OK for those who want to be there
    - Wed 3 Jan'24 15:30 CET: unclear for some, to be confirmed
    - Thu 18 Jan'24 14:00 CET

---

## Meeting (2023-11-22)

- attending: Caspar, Satish, Xin, Kenneth, Lara, Sam

- merged PRs
    - add scales `1_cpn_2_nodes` and `1_cpn_4_nodes` ([PR #94](https://github.com/EESSI/test-suite/pull/94))
- OSU test ([PR #54](https://github.com/EESSI/test-suite/pull/54))
    - Sam's suggestions have been processed (put not pushed to PR yet)
    - `cpus-per-task` is missing when using `2_nodes`
        - will be fixed by new `assign_default_num_cpus_per_node` hook introduced in PR #95 when that's called from OSU test
    - also need to specify `--mem` to make sure enough memory is available
        - config files need to be updated to specify how to request amount of memory
        - would also be useful to known max mem per node from config file (nice to have)
        - required to fix test failure on Hortense because default memory per core is not efficient
        - also requires update to docs
        - => follow-up PR after merging PR #54
    - Sam did not look at collective test yet
- Updated CI driving scripts ([PR #93](https://github.com/EESSI/test-suite/pull/93))
    - issue on AWS cluster with 2-node tests
        - it's not overlapping partitions
        - probably just a configuration issue with the clusters
        - can easily create additional nodes to rule out problem with CI config
    - Caspar also has a config ready for Karolina EuroHPC system
        - not tested on GPU partition (since we don't have access)
        - Caspar had to ask to also install CVMFS on login nodes
- split off `assign_default_num_cpus_per_node` into its own hook ([PR #95](https://github.com/EESSI/test-suite/pull/95))
    - only code restructing, no functional changes
    - dry run in CI confirms nothing got broken
    - will be useful for OSU PR
- GPU test
    - GPU support in EESSI is coming soon (tm), see https://hackmd.io/CT1cMyT5SIShddFFTMqqjA?view
    - OSU test in ReFrame hpctestlib also supports GPU
    - smoke test: run CUDA sample binary
    - GROMACS
- using --cpu-only + --gpu-only options supported by ReFrame ([issue #83](https://github.com/EESSI/test-suite/issues/83))
    - we set `gpus_per_nodes` after setup phase, so ReFrame is not aware of it
    - feature request for ReFrame to filter generated tests after we set `gpus_per_nodes`?
    - `--cpu-only` and `--gpu-only` are being deprecated in favor of `-E` option
- plan a meeting with Vasileious/ReFrame
    - interested in joining: Caspar, Kenneth, Sam, Satish
    - on making tests more portable w.r.t. performance checks
    - could ReFrame always log perf data in machine-readable format (JSON?)
- extras in configuration file
    - currently only "equals" comparison is possible
    - would be nice to do >= check (for memory for example)
    - so tests that require too much memory would not be generated
    - other alternative is to skip tests based on available memory specified in config file (after tests were generated)
    - should open issue on this?
- Xin is planning to play with test suite
    - run test suite on SURF's Spider cluster
    - OpenFOAM test
    - also (relevant for MultiXscale)
        - Espresso
            - https://espressomd.github.io/doc/introduction.html#sample-scripts
        - LAMMPS
            - https://github.com/lammps/lammps/tree/develop/examples
        - have good contacts for this in the project
- GROMACS test fails when there's too many cores per node
    - should skip CI on 192-core Genoa nodes on SURF

-------

## Previous meetings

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