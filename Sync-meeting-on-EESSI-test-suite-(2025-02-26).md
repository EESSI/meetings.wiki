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
    - Add support for setting the exact required memory [#214](https://github.com/EESSI/test-suite/pull/214)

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
        - Caspar will check for GROMACS on Snellius if they fail
        - Suggestion for #242: could be SLURM environments that get set _somewhere_, Lara will dump them and check.
 
- TODO
    - API docs: Caspar will implement the changes himself
    - Satish will explore Stream
    - To get more adoption we should probably present the test suite on the EB user meeting, and promote it also as something that can test local module stacks
