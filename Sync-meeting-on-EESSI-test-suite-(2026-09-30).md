## Planning

- every 2 weeks on Thursday at 14:00 CE(S)T
- next meetings:
    - Thu 5 November 2026 @ 15:30 - 16:30 Sam, Lara, Satish, Caspar



## Meeting (2026-09-30)
**Merged**
- [#354](https://github.com/EESSI/test-suite/pull/354/changes)
    - Sam: Improves the environment setting for the ReFrame tests which was done earlier at the partition level in the config files.
- [#355](https://github.com/EESSI/test-suite/pull/355)
    - Satish: Merged and the Espresso test works now with updated class names.
- [#343](https://github.com/EESSI/test-suite/pull/343/changes)
    - Lara: Uses environments in Hortense. 

**Open**
- [#357](https://github.com/EESSI/test-suite/pull/357)
    - Caspar: Shall test it.
    - We need to patch the version of ReFrame installed in EESSI with [this] (https://github.com/reframe-hpc/reframe/pull/3725/changes) PR.
- [#356](https://github.com/EESSI/test-suite/pull/356)
    - Lara and Sam: Need to test this on sofia.
- [#352](https://github.com/EESSI/test-suite/pull/352)
    - Satish: Will test it and merge it.
- [#353](https://github.com/EESSI/test-suite/pull/353)
    - Check if the `org` version can derive from the `com` version.
        - This was a bit more difficult, can be done in a follow-up PR.
    - Lara: Will test this on Hortense.

**Discussions**
- ReFrame regression: [#3723](https://github.com/reframe-hpc/reframe/issues/3723)
    - Sam: Will create a PR refusing ReFrame versions 4.10.1, 4.10.2 and 4.10.3 and also test 4.10.0 to check if the bug presents itself there.
- Blog post regarding the v1 test-suite release:
    - Link to collect ideas: https://hackmd.io/@casparvl/BJ0Nx6_HGx
    - TODO: Satish - Initiated using AI but need to refine it.
        - Will post the raw text in the above link including human updates.
    - Sam - Make a list of all Tests, features and let a good LLM do its magic.
    - Materials to refer:
        - EuroHPC reports and deliverables.
        - EESSI happy hour materials. - Youtube recordings.
    - Dashboard.
- We need documentation on the dashboard source code.
    - Satish: Talked to Paul/CaspEr (Vis team lead from SURF), he needs a few weeks to clean up the code and publish it.
    - We need some documentation from Maxim regarding the Elastic search maintenance.
- In talks with SURF Vis team, to publish the dashboard code and the documentation for the EESSI community to take over.