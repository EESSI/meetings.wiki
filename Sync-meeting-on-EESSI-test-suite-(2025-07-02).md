## Planning

- every 2 weeks on Thursday at 14:00 CE(S)T
- next meetings:
    - 17th of July 2025: Lara, Satish, Caspar should be there, Sam is on holiday
    - 31st of July 2025: Lara, Sam, Satish, Caspar should all be there

---

## Meeting (2025-07-02)

Attending: Caspar, Kenneth, Sam, Satish

- Open PRs
    - OpenBLAS https://github.com/EESSI/test-suite/pull/268
        - Tried dry-run, but not creating test instances

- Issues
    - full modulepath is printed to stderr, whereas ReFrame tries to read it from stdout. Thus, it ends up as 'None' in the report_files
    - LMOD_REDIRECT can be set to no or yes, changing the behaviour of where LMOD prints. This was different between EESSI and local modulestack at UGent. Thus, for local modules, they were seeing the modulepath
    - Fix: let's do a redirect `2>&1` in the `eessi_mixin` class for the `module --location show` command. => Lara will implement a fix
    - Satish: there's an uncaught if-elif still in the API docs PR. https://github.com/EESSI/docs/blob/67457e1d08ccca72979cf7c03202f8c7f73a2991/docs/generate_eessi_testsuite_api_docs.py#L37
        - Satish will make a fix for this

- Done:
    - Docs PR for API documentation is merged! Live on e.g. https://www.eessi.io/docs/testsuite_api/eessi/testsuite/eessi_mixin/ 
    - OpenFOAM lid driven cavity was merged [#243](https://github.com/EESSI/test-suite/pull/243)
    - OpenFOAM added to list of available tests https://www.eessi.io/docs/test-suite/available-tests/
    
- TODO
    - Create a follow-up PR for creating a standard function that sets a minimum core count in the EESSI mixin class.
        - Use a standard phrase for the test skip.
        - Tests currently using this kind of functionality are: CP2K, OSU and OpenFOAM.
    - API docs: ready for re-review
    - Satish will explore Stream
    - Sam: find time to write a BLAS test :)
        - Working on the BLIS test, that's provided through the BLIS sources
        - Very poor performance on zen5 (specifically), spent time trying to figure that out
        - No support for autodetecting zen5, so had to override to zen3

- Other business:
    - Caspar: working on deliverable for MultiXscale "Portable test suite for shared software stack"

- Discussion
    - Austrian system (Musica?), looking to adopt EESSI as basis for their software stack. One of their support staff (Siegel, Moritz) also very interested in EESSI test suite. Tried to write a test, but that was too difficult. Did manage to get the test suite running.
    - Sam: we have some Zen5 nodes in local cluster. New Belgian Tier1 will also be Zen5
        - Caspar: might be nice to put a build bot on your local cluster, so you can build an optimized stack for the Tier1 before it comes in
        - But, fallback to zen4 also works - though we (Satish) have seen some issues with zen3 stack on zen4 systems.