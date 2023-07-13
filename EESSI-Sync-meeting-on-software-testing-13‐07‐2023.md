# EESSI test suite sync meetings

## Planning

- every 2 weeks on Thursday at 14:00 CE(S)T
- next meetings:
    - Thu 13 July 14:00 => Kenneth/Sam is on summer vacation, OK for Lara/Caspar/Satish
    - Thu 27 July 14:00 => Kenneth is on summer vacation, OK for Lara/Caspar/Satish/Sam(maybe)
    - Wed 9 Aug 14:00
    - Fri 25 Aug 10:00
    - Wed 6 Sept 10:30
    - Wed 20 Sept 14:00

## Meeting notes

- TensorFlow test was reviewed by Sam, Caspar needs to look at it
- Arrange access to Vega for Satish Lara and Xin (if she doesn't have it yet)
- Snellius config PR ready to be merged
- Modify ReFrame easyconfig to add hpctestlib to the PYTHONPATH
- Rebuild ReFrame in EESSI
- Caspar added his Vega scripts as a PR.
- CPU auto detect on graviton nodes does not work on citc, rebuild of image required to build Python again.
    - Because that didn't work out of the box, Caspar will add (manually) the CPU config to the ReFrame config for the Graviton nodes. Then the PR is ready to be merged.
- GROMACS regular runs are done on vega, but multinode failing => Caspar will look into it
- Do not define scales for the OSU tests and hard code `num_tasks` and `num_tasks_per_node` with tags `1_node` and `2_nodes`.
- Collective communications default SCALES is applicable.
- Hortense: `$SLURM_PARTITIONS` environment variable overrides the command line option `--partition`, was "supposed to be" solved with `prepare_cmds` but what actually worked was force unloading the sticky slurm environment environment module.
    ```
    'prepare_cmds': ['export SLURM_PARTITION=gpu_rome_a100_40', 'source /cvmfs/pilot.eessi-hpc.org/versions/2023.06/init/bash']
    ```
    **Question for Vaselios: Are prepare commands also executed on the submit host?** [question asked](https://github.com/EESSI/test-suite/issues/68#issuecomment-1634236843)

## Previous meetings

- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-06-28)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-06-15)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-05-31)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-05-17)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-04-20)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-03-30)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-03-10) (incl. 2023-02-23)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-02-09)

## Notes for 2023-07-13

- check on progress towards v0.1 release - https://github.com/EESSI/test-suite/milestone/2



------------------------------------------------------------------------------------------------------------------------

## Notes for 2023-06-28

- see https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-06-28)

## Notes for 2023-06-15

- see https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-06-15)