## Meeting (2024-10-31)

Attending: Lara, Sam, Satish, Caspar

- Merged PRs 
    - MetalWalls [#164]https://github.com/EESSI/test-suite/pull/164)
    - Accept any hostname for Snellius in config, since we have single-system config files anyway [#198](https://github.com/EESSI/test-suite/pull/198), [#197](https://github.com/EESSI/test-suite/pull/198)
    - Automatic versioning with `setuptools_scm` [#185](https://github.com/EESSI/test-suite/pull/185)

- Discussed issues:
    - [#196](https://github.com/EESSI/test-suite/issues/196) on collecting more information in ReFrame variables so that it is clear which module exactly got tested (local stack vs EESSI stack for example) from the run reports
    - [#197](https://github.com/EESSI/test-suite/issues/197) on trying to make performance more reproducible with the `--switches` argument on SLURM