# EESSI sync meeting on software testing (2023-02-09)

## Attending

- Caspar, Sam, Satish, Kenneth

## Notes

- Sam's PR for GROMACS should be reviewed/tested by others
    - See https://github.com/EESSI/test-suite/pull/11
    - Sam has tested this @ VUB systems with ReFrame 3.12
- should also be tested
    - @ SURF - Snellius/Lisa (Caspar-Satish)
    - @ HPC-UGent Tier-2 GPU + Tier-1 Hortense (Kenneth)
    - in EESSI - Kenneth (Kenneth)
    - with ReFrame 4.x
- which ReFrame version is required?
    - min. req for features is ReFrame v3.11
- GPU count is currently hardcoded in site_configuration
    - should be made configurable (in follow-up PR)
    - can we make it auto-detect # GPUs?
    - ReFrame can auto-detect core count
- we should (eventually) provide a config file for localhost
    - 1 GPU, auto-detect cores
- do we need more functionality in ReFrame?
    - auto-detect of GPUs? (ask Vasileios)
    - support for fixtures?
- additional tests
    - https://github.com/EESSI/eessi-demo
        - OpenFOAM
        - TensorFlow
        - Bioconductor
    - OSU-Micro-Benchmarks