## Planning

- every 2 weeks on Thursday at 14:00 CE(S)T
- next meetings:
    - Thu 10 September 2026 @ 14:00 - Sam, Lara, Satish


## Meeting (2026-09-10)
**Merged**

**Open**
- [#343](https://github.com/EESSI/test-suite/pull/343)
    - Lara: Still need to finetune it. 
- [#352](https://github.com/EESSI/test-suite/pull/352)
    - Satish: Will test it and merge it.
- [#354](https://github.com/EESSI/test-suite/pull/354)
    - Satish: Will take a look and merge it since it is an added functionality along with scorecard fix.
- [#353](https://github.com/EESSI/test-suite/pull/353)
    - Satish: Should change names of the folders and make it openfoam.org and openfoam.com .
        - This works, can push the commits to the PR.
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
- In talks with SURF Vis team, to publish the dashboard code and the documentation for the EESSI community to take over.