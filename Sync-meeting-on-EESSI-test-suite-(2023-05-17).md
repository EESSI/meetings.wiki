# EESSI test suite sync meetings

## Previous meetings

- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-04-20)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-03-30)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-03-10) (incl. 2023-02-23)
- https://github.com/EESSI/meetings/wiki/Sync-meeting-on-EESSI-test-suite-(2023-02-09)

## Notes for 2023-05-17 meeting

- PR #28 (https://github.com/EESSI/test-suite/pull/28)
    - confusion between test.gpus_per_node (our own variable) and test.num_gpus_per_node (standard ReFrame variable)
- test for OSU Microbenchmarks
    - based on ReFrame library test, see https://reframe-hpc.readthedocs.io/en/stable/hpctestlib.html#hpctestlib.microbenchmarks.mpi.osu.osu_benchmark
        - need to control device_buffers variable, based on which OSU Microbenchmarks module is used
        - can be done via a parameter we define?
- we currently only specify whether there's a GPU in the config file
    - should be more fine-grained, cfr. https://github.com/EESSI/test-suite/issues/34
- virtual Slurm cluster in AWS
    - see https://github.com/EESSI/hackathons/tree/main/2022-12/citc
- WIP
    - [Lara] test PR #24 on Hortense
    - [Caspar] TensorFlow test
    - [Satish] OSU MB test
    - [Sam] tackle requested changes in PR #28
- TODO
    - [Kenneth] fix namespace stuff (issue #25) once PR #28 is merged
    - [Kenneth] set up GA workflow to run tests (dry run)
    - [Sam] add comments to GROMACS test to explain why each hook is being called