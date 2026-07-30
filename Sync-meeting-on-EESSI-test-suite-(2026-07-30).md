## Meeting (2026-07-30)

Attending: Lara, Sam, Caspar

**Merged**
- [#347](https://github.com/EESSI/test-suite/pull/347) Bump fallback version
- [#346](https://github.com/EESSI/test-suite/pull/346) Release notes for V1.0.0
- [#345](https://github.com/EESSI/test-suite/pull/345) Only load ReFrame programming env in find_modules if it is not yet in module cache
    - Optimization that shaved off 10s from a 45 second run

**Open**
- [#343](https://github.com/EESSI/test-suite/pull/343)
    - Lara: still need to update (remove decomissioned partitions, add new environments)

**Discussion**
- Lara: will try to write a blog post, but if I don't have time in next 2 weeks, lets re-evaluate
    - Sam: we can first write up in HackMD and just contribute all together
        - https://hackmd.io/@casparvl/BJ0Nx6_HGx
    - Caspar: provide some overview of the state of things - I guess we want to explain why we are now release a 1.0.0. I.e. supported tests, ease of implementing new tests with EESSI_Mixin, EESSI environments, + other things ?

- Satish: still working on OpenFOAM tests, taking longer than expected. Produced mesh seems to be a bit of a mess
- Satish: Planned a sprint this month, _one_ of the things we want to do is to try porting tests

**Issues**
- [#344](https://github.com/EESSI/test-suite/issues/344)
    - Caspar: test instantiation takes a long time, and we instantiate a lot of tests. We could try to reduce the amount of instantiated tests, e.g. by somehow decreasing the amount of scales we generate for in some clever way (or filtering htem out very early if a `-t 1_node` is passed for example)
    - Sam: we should talk to the devs abuot this. We can't be the first that hit this
    - Caspar: maybe our EESSI_Mixin class causes a fair amount of instantiation time for each instance?
    - We could nest the CI tests in a deeper folder so you can us that as a search directory - ignoring all the other tests

**Action items**

- Sam: Add a config for sofia 
- Sam: Update the documentation - e.g. ReFrame envs are not reflected yet
