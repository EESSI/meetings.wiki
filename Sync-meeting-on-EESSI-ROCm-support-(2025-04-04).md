# AMD ROCm support in EESSI

## Meeting 2025-04-04

Attending: Bob, Pedro, Satish, Kenneth, Alan

### Notes

- overview of what's done + what needs to be done
    - Bob's easyconfigs for recent ROCm versions: https://github.com/bedroge/eb-rocm/tree/main
        - UCX-ROCm easyconfig works, but not tested yet
            - equivalent with UCX-CUDA that provides plugin to make UCX NVIDIA GPU-aware?
            - should be tested with OSU Microbenchmarks
            - see https://github.com/easybuilders/easybuild-easyconfigs/pull/19604
        - LLVM easyblock needs some work to have clean version of ROCm-LLVM
            - see `rocm_llvm.py` `eb-rocm` repo
        - flang components still missing in ROCm-LLVM
- open questions
    - overview of ROCm ecosystem
        - map of core of ROCm ecosystem + some commonly used libraries
            - focus on current situation (6.3.x), perhaps with outlook for what's coming soon (adoption of new `flang` frontend)
            - AOMP, AOCC, ROCm core (ROCm-LLVM) + math libraries
            - + relation to upstream LLVM in terms of features, support
        - separate for C++ applications & Fortran
        - incl. selected software applications & what they need (GROMACS, TensorFlow, PyTorch, LAMMPS, ...)
    - exposing AMD GPU drivers
        - similar script as we have for NVIDIA GPU drivers?
    - CPU+GPU combos
    - compatibility between ROCm version & GPU driver version
        - rule of thumb?
        - https://rocm.docs.amd.com/en/latest/compatibility/compatibility-matrix.html
    - specific EasyBuild toolchain for building for AMD GPUs?
- roadmap
    - [Alan - mid April] exposing AMD GPU drivers
        - enhance script to make it support exposing AMD GPU driver libraries (quick 'n dirty)
    - [Bob - by 11 April] ROCm-LLVM in EasyBuild (easyblock + easyconfig)
        - ignoring Flang frontend for now (what's `amd-flang`)
        - is ROCm-LLVM a runtime dependency for ROCm?
        - trouble with mixing of OpenMP runtimes? (input from Davide+Jan)
            - see also https://cpufun.substack.com/p/is-mixing-openmp-runtimes-safe
        - involve Åke+Jan into review process (+ Davide for custom easyblock)?
    - [Bob - by 18 April] ROCm + HIP easyconfigs (on top of ROCm-LLVM) in EasyBuild (easyblocks)
        - involve Åke+Jan into review process?
    - [Satish - April] testing on ETP @ SURF
        - easyconfig for https://github.com/ROCm/rocm-examples?
            - figure out what's doable/useful
    - [Bob - by 25 April] GROMACS + AdaptiveCpp (SYCL) on AMD GPUs
        - involve Åke+Jan into review process?
    - [Alan - mid May] look into specific compiler toolchain for ROCm
        - collab w/ Davide + Jan
    - [Bob - by mid May] GROMACS+LAMMPS+... on top of ROCm in EESSI environment
        - `LD_PRELOAD` for GPU drivers if required
        - for which AMD GPUs?
        - into `dev.eessi.io` and/or via `EESSI-extend`
        - [Pedro] dev.eessi.io setup
    - [Bob - by end May] software on top of ROCm into `software.eessi.io`
        - with toolchain 
    - [all - June] writing MultiXscale deliverable

