## Meeting (2025-09-24)

Attending: Lara, Satish

- Merged PRs
    - Small typo correction in the hooks. [#283](https://github.com/EESSI/test-suite/pull/283)

- Open PRs.
- [lara] Testing OpenFoam tests 
        - OpenFOAM 64M test case [Ready for testing] [#281](https://github.com/EESSI/test-suite/pull/281)
        - 1M test case which should also become CI [Ready for review] [#278](https://github.com/EESSI/test-suite/pull/278)
            - Done and everything passed. Waiting to be merged.
    - [satish] Testing Offline tests
        - Add configuration file for MareNostrum5 [Offline nodes] [#277](https://github.com/EESSI/test-suite/pull/277)
        - Make sure TensorFlow also works on offline machines [#275](https://github.com/EESSI/test-suite/pull/275)
            - Can be tested on online systems as well. Still in my pipeline tasks.
- ReFrame let us know that we should adopt all the HPCtestlibs we want if we want to make them compatible with offline systems
    - Tests may need to be moved to our test-suite completely.
- [lara] Metalwalls test is not using the EESSI-Mixin class yet.
- [satish] Failures and missing data of OSU tests in surf.
    - Somehow `/scratch-shared` was not accessible to the jenkins user under which these tests are being run because of which the pipeline was failing.
    - Tests have started to run after last maintenance but need to find the reason why the above was happening in the first place since end of July.
- [satish] Move tests to the OpenFOAM [ORG version](https://openfoam.org/) .