# EESSI test suite sync meetings

## Planning

- every 2 weeks on Thursday at 14:00 CE(S)T
- next meetings:
    - Wed 6 Dec'23 15:30 CET: OK for all
    - Wed 20 Dec'23 14:00 CET
        - OK for Caspar, Satish, Xin?
        - maybe Kenneth (depends on prep for EB conf call)
        - maybe Sam
    - Wed 3 Jan'24 15:30 CET: unclear for some, to be confirmed
        - Probably not: Sam, Caspar
        - Probably yes: Kenneth, Xin
    - Thu 18 Jan'24 14:00 CET

---

## Meeting (2023-12-06)

- test-suite on Hortense 
    - Issue [2970](https://github.com/reframe-hpc/reframe/issues/2970) was opened in ReFrame 24 Aug by @vkarak. 
    - Linked to the following issue [68](https://github.com/EESSI/test-suite/issues/68) in the test-suite.
    - I did some testing to see if adding more parameters in the jobsubmission command would work. 
    - On Tier-2 at the Ugent this bypasses the SLURM settings that are set and allows you to submit to the right cluster with specifying --clusters in command
    - On Hortense however passing --partitions in the command does not overwright the ste enviroment and the job is submitted to the wrong partition
        - For testing the EESSI software stack, one solution could be to just purge the sticky modules before running the ReFrame command _or_ unset `SBATCH_PARTITION`
        - For testing the local software stack, you might want to keep the modules and _only_ unset `SBATCH_PARTITION`
        - E.g. `0 0 * * * unset SBATCH_PARTITION; EESSI_CI_SYSTEM_NAME=<cluster_name> /path/to/test-suite/CI/run_reframe_wrapper.sh`
        - or 0 0 * * * module purge --force; EESSI_CI_SYSTEM_NAME=<cluster_name> /path/to/test-suite/CI/run_reframe_wrapper.sh`
- Merged [#96](https://github.com/EESSI/test-suite/pull/96) which adds `--mem` to configuration files
    - Will be used in OSU test
- OSU tests
    - Sam reviewed, comments need to be checked by Satish
        - E.g. device_type should be parameter, since CUDA based module can/should also do CPU based tests
    - Lara tested on Hortense CPU, had issues on GPU but those seemed not specific to OSU
    - We will keep collectives 'as is' (though we change the obvious things that will also be changed for pt2pt)
- Merged CI config [PR #93](https://github.com/EESSI/test-suite/pull/93)
- Merged "split off `assign_default_num_cpus_per_node` into its own hook" ([PR #95](https://github.com/EESSI/test-suite/pull/95))
- bot now picks up on `bot/test.sh` and `bot/check-test.sh` script in target repo
    - currently as part of the build phase, in build environment

- Xin tested docs to see if it was clear how to run (tested on Snellius)
    - Some issues, you have to be quite careful in what you do
    - Xin will create issue / PR with suggestions for improvement
    - can split up Installation & Configuration page into 3 pages:
        - Installation
        - Basic configuration:
            - minimal required things to get EESSI test suite working
            - template configuration file to copy-paste
            - step-by-step guide
            - default configuration that can be updated
                - via ReFrame configuration hierarchy support?
                - via `default_configuration` that is imported into ReFrame configuration file?
        - Advanced configuration
- goals for next weeks
    - Caspar/Kenneth/Lara: finish MultiXscale deliverable
    - Sam/Satish: finish OSU PR
    - Sam
        - CUDA samples
        - maybe look into GROMACS CI test
        - maybe port over test from VUB test suite to EESSI test suite
    - Xin:
        - docs
        - Espresso test
    - fix GROMACS CI test when there's too many cores
        - skip if there's too many cores available per node
        - print message that there's too many cores available, give useful suggestion

-------

## Previous meetings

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