## Planning

- every 2 weeks on Thursday at 14:00 CE(S)T
- next meetings:
    - 13 March 2025: Sam, Lara, Satish, Caspar should be ok
    - 27 March 2025: EUM, reschedule => Moved to 2nd April 2025, 16-17
    - 24th April 2025: Sam, Lara, Satish is on vacation. Might move this as well

---

## Meeting (2025-02-26)

Attending: ...

- Merged PRs
    - use readonly_files #220
    - use mixin class for OSU #222
    - Hortense config use autodetection #225
    - Use sparse checkout configs #226
    - Bugfix: failing mktemp in CI #227
    - fix always_request_gpus attribute #229
    - Update release instructions #230
    - Release 0.5.0 #231
    - Update release instructions again #232 #233 #235

- Open PRs
    - OpenFOAM lid driven cavity #243 (for the OpenFOAM.com version)

- TODO
    - API docs: Caspar will implement the changes himself => still todo
    - Satish will explore Stream => Focussed on OpenFOAM first, based on the one from the ExaFOAM project
    - To get more adoption we should probably present the test suite on the EB user meeting, and promote it also as something that can test local module stacks
        - We are with Sam, Lara and Caspar who can help out
        - Time slot is 20 mins
        - 5 minute talk, then 15 minutes to try and write a config _on their own system
        - Caspar will ask Kenneth if we can prep participants beforehand with a few lines of instruction (e.g. reserve 1 or 2 CPU nodes, if you can, have flat modules available somewhere, and have _one_ of the modules from the EESSI test suite available)

- Issues
    - Lara had several issues, reported on issue tracker for test-suite
        - Caspar will check for GROMACS on Snellis if they fail
        - Suggestion for #242: could be SLURM environments that get set _somewhere_, Lara will dump them and check.


 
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