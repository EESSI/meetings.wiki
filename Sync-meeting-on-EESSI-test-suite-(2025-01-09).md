## Meeting (2025-01-09)

Attending: Sam, Satish, Caspar

- Merged PRs
    - General config and `run_reframe.sh` for local and EESSI stack [#200](https://github.com/EESSI/test-suite/pull/200)
    - Avoid cloning the full history in the CI runs [#218](https://github.com/EESSI/test-suite/pull/218)
    - Change hortense config to pass access options in the submission command [#223](https://github.com/EESSI/test-suite/pull/223) (does this contain a typo: `shed_access_in_submit` should be `sched_access_in_submit`? Did this PR _work_?)
    - use mixin class for PyTorch [#213](https://github.com/EESSI/test-suite/pull/213)
    - use mixin class for QuantumESPRESSO [#212](https://github.com/EESSI/test-suite/pull/212)
    - use mixin class for TensorFlow [#221](https://github.com/EESSI/test-suite/pull/221)

- Open PRs
    - Use readonly_files, enforced by `eessi_mixin` [#220](https://github.com/EESSI/test-suite/pull/220)
        - Needs review => Caspar will look at it
    - use mixin class for OSU [#222](https://github.com/EESSI/test-suite/pull/222)
        - Caspar: will check the memory usage on our system, see if that falls within the 1 GB we set now
        - If you have a 4-GPU node, it doesn't run the 1_2_node case even though that would make sense. Sam will make the current filtering function specific to the child class, so that for the GPU class we can include _all_ singlenode SCALES, as we don't know until after setup how many GPUs those correspond to. Then we `skip_if` anything that doesn't have exactly two GPUs (except the full node case, we keep that because an exclusive allocation gives some guarantees on performance).
    - Add support for setting the exact required memory [#214](https://github.com/EESSI/test-suite/pull/214)
        - Needs review

- TODO
    - Caspar: follow up on how to be more flexible with config versions, see discussion 2024-12-11
    - API docs: Caspar will implement the changes himself
    - Satish will explore Stream
    - To get more adoption we should probably present the test suite on the EB user meeting, and promote it also as something that can test local module stacks
    - New release (`eessi_mixin` isn't even in a release yet!)

- Discussion
    - Satish: update on OpenFOAM. Working on a regular SLURM job script now. Everything ran, looked fine (tolerances looked fine etc), but when I visualized the results with Paraview it looks like a checkerboard pattern, which is nonsense. Need to dig into this further. Will make a PR with what I have now, and fix things later. Use case is taken for ExaFOAM project, but they define a different OpenFOAM version - that might be the cause, even though that shouldn't happen.