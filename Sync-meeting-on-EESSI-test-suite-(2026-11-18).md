## Meeting (2026-11-18)
Attending: Lara, Satish, Caspar, Sam

**Merged**
- OpenFOAM [#353](https://github.com/EESSI/test-suite/pull/353)
- Several PRs related to BSC HCA (RISC-V cluster) config
- Some changes to run_reframe.sh to make it more verbose, and allow more flexibility in checking / choosing which module command is used

**Open**

- Some changes to run_reframe.sh to make it more verbose, and allow more flexibility in checking / choosing which module command is used [WIP]

**Issues**
- Thread binding issue causes multiple threads to be bound to the same core for numpy on the RISCV cluster https://github.com/EESSI/test-suite/issues/368
    - Lara: we have this problem with lots of python codes, we always unset thread binding for those
    - Caspar: true, I've also seen this happen for TensorFlow
    - Maybe it's a Python - BLAS thing. It seems that BLAS calls being done from python in general suffer from this issue

**Discussions**
- 