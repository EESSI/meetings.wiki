## Meeting (2025-03-13)

Attending: Satish, Caspar, Lara, Sam

- Merged PRs
    - Fix exact_memory attribute [#245](https://github.com/EESSI/test-suite/pull/245)
    - Prefix mixin method names to avoid accidental overrides [#246](https://github.com/EESSI/test-suite/pull/246)
    - Use CI constant (instead of 'CI' as string) [#247](https://github.com/EESSI/test-suite/pull/247)
    - Ported ESPResSo to EESSI_Mixin [#248](https://github.com/EESSI/test-suite/pull/248)
    - Update example_settings.py config file [#254](https://github.com/EESSI/test-suite/pull/254)
    - Simplify `executable_opts` with new variable `user_executable_opts` [#249](https://github.com/EESSI/test-suite/pull/249)

- Open PRs
    - OpenFOAM lid driven cavity [#243](https://github.com/EESSI/test-suite/pull/243) (Caspar: I've converted to draft)
        - Has some issue 
    - Resolve failing to submit to hortense GPU partition [#250](https://github.com/EESSI/test-suite/pull/250)

- TODO
    - API docs: Caspar will implement the changes himself => still todo
    - Satish will explore Stream => Focussed on OpenFOAM first, based on the one from the ExaFOAM project

- Discussion
    - New release: 0.5.2. We should include the bug fix from #245 in a release, as it fixes a number of tests that were completely broken
        - @Lara: how important is it that #250 makes it into this for you? => not a blocker for the release
    - Caspar will present at EUM'25 on [EESSI test suite](https://easybuild.io/eum25/#eessi-test-suite) (Th 27 Mar 2025, 13:50-14:10)
        - Prepared slides: 6 slides general intro, then 11 slides to create config (step-by-step), then 1 summary slide