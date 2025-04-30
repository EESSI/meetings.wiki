## Meeting (2025-04-02)

Attending: Satish, Caspar, Lara, Sam

- Merged PRs
    - No longer overwrite `executable_opts`, instead use `user_executable_opts`[249](https://github.com/EESSI/test-suite/pull/249)
    - Update to `settings_example.py` [#254](https://github.com/EESSI/test-suite/pull/254)
    - Release notes v0.5.2 [#256](https://github.com/EESSI/test-suite/pull/256)
    - Use namedtuples instead of constants (and update configs accordingly) [#258](https://github.com/EESSI/test-suite/pull/258)
    - Release notes v0.6.0 [#260](https://github.com/EESSI/test-suite/pull/260)

- Open PRs
    - OpenFOAM lid driven cavity [#243](https://github.com/EESSI/test-suite/pull/243) (Caspar: I've converted to draft)
        - Solution with Fixtures wasn't working out, because e.g. overwriting the module_name with the module_name from the fixture was done in a function that essentially is executed 'too late'.
        - Note that fixtures _can_ still be used with EESSI_mixin, but it must then be only the dependent test that inherits from EESSI_mixin
        - Solution for OpenFOAM will be to read the launcher, and use that same launcher in the `prerun_cmds`
    - Resolve failing to submit to hortense GPU partition [#250](https://github.com/EESSI/test-suite/pull/250)
        - Lara will test her own PR to make sure no more changes are needed, and ping Sam for review

TODO
    - API docs: Caspar will implement the changes himself => still todo
    - Satish will explore Stream => Focussed on OpenFOAM first, based on the one from the ExaFOAM project
    - Satish will make a PR on the short term to docs to update the list of tests and instructions to run it. Long term, we want this info to be in the API docs, so we want to put this in the docstring of the test class

- Discussion
    - Presentation at EUM25 went reasonably well. Though time was a bit short and _some_ participants where just doing there own work (which piled up after 3 days of EUM), I've heard from a handfull of people that they tried running it, and most got things working.
        - One feedback I got is that the `settings_example.py` doesn't set `'export SLURM_EXPORT_ENV=ALL'` in the `prepare_cmds`. We should probably add that as _most_ systems run SLURM and they need this (for some reason, the Snellius config doesn't have it, but stuff still gets exported - I wasn't able to figure out why, it shouldn't work. Maybe some prologue sets it...)