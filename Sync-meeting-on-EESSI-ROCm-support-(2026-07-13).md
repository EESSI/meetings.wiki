# AMDGPU in EESSI meeting (2026-07-13)

## Attendees

- Jan Reuter (JSC)
- Caspar van Leeuwen (SURF)
- Aayush Joglekar (SURF)

## Topics

### EESSI

- Not much has changed since the last meeting
- Waiting for further review by Caspar
- Change in EESSI: If new modules are installed, they are automatically tagged as a `gpu` installation if their toolchain is based on ROCm-LLVM
    - Should have happened for `rocm-compilers` already?

### ROCm 7.x / TheRock progress

- ROCm 7.2.0 progress hasn't changed over the PRs mentioned below
- Trying out TheRock tarball seems to work fine (testing latest release), which allows us to _try_ TheRock similar to PyTorch wheel variant
    - But not suitable for EESSI, as we'd heavily rely on `LD_LIBRARY_PATH` and `LIBRARY_PATH`
    - Could still be a stop-gap solution until we have fully figured out how to build TheRock easily
- Source build of TheRock needs:
    - A custom EasyBlock to determine components to build
    - At least a compiler config file _during_ compiler build to pick up correct GCC
    - **Jan**: No further progress there, probably not before end of month

### Other topics

- JURECA-DC MI200 nodes
    - Worthwhile to check performance, especially as the two nodes are connected via Infiniband (see [documentation](https://apps.fz-juelich.de/jsc/hps/jureca/evaluation-platform-overview.html#mi200-nodes ))
- Re-check if EESSI can be mounted there, and if others can get access to this experimental system

### List of open PRs

#### EasyBuild

##### ROCm 6.4.1

- [`Fix rocm-core version from 6.4.0 => 6.4.1`](https://github.com/easybuilders/easybuild-easyconfigs/pull/26407)
    - Reports the ROCm-LLVM version, mistakenly used ROCm 6.4.0 instead of 6.4.1
    - **Caspar** Test build will be done after the meeting
- [`Add CXI enabled OpenMPI 5.0.7`](https://github.com/easybuilders/easybuild-easyconfigs/pull/26369)
    - This is not a generic solution, won't work on non-CXI systems
    - Have one EasyConfig and comment Cray-specific options and EasyConfigs, so that the "more generic" option is available as an example
    - Needs some more attention, e.g. inconsistent libfabric version
    - Slingshot version might impact if the software can built (tested with Slingshot 11)
    - This PR could be entirely dropped if non-Cray version is not desired
- [`Add GPU-aware MPI easyconfigs for ROCm`](https://github.com/easybuilders/easybuild-easyconfigs/pull/25902)
    - Should be sufficient for Infiniband
    - Focus on this PR, as this is the more generic route for most people
    - Might not provide the best performance on all systems, but still _work_ on most system
    - Add comments to OpenMPI for Slingshot specific variant, so that people can adapt this easily
    - Add CXI-specific libfabric, but with versionsuffix, so that we can point people to it
    - **Aayush** will look into this next
- [`Add rfoss/2025a easyconfigs`](https://github.com/easybuilders/easybuild-easyconfigs/pull/25848)
- [`Add GROMACS-2025.1-rfoss-2025a.eb`](https://github.com/easybuilders/easybuild-easyconfigs/pull/25637)
- [`Add GROMACS-2025.1-rfoss-2025a-SYCL.eb`](https://github.com/easybuilders/easybuild-easyconfigs/pull/25871)
- [`fix OpenMPI and UCX easyblocks w.r.t. ROCm support`](https://github.com/easybuilders/easybuild-easyblocks/pull/4173)

##### ROCm 7.x

- [`{tools}[GCCcore/14.3.0] ROCm-LLVM v22.0.0 w/ ROCm 7.2.0`](https://github.com/easybuilders/easybuild-easyconfigs/pull/25467)
- [`{tools}[rocm-compilers/22.0.0-ROCm-7.2.0] HIP v7.2.0, rocm-cmake v0.14.0, rocm-compilers v22.0.0 w/ ROCm 7.2.0`](https://github.com/easybuilders/easybuild-easyconfigs/pull/25504)
    - Needs [`build Mesa in OpenGL 2025.09 with static LLVM to drop LLVM to build dependency`](https://github.com/easybuilders/easybuild-easyconfigs/pull/26267)
    - Would solve HIP bringing in LLVM as a dependency, causing broken builds later on due to library name clashing
- [`update LLVM easyblock to support LLVM 22`](https://github.com/easybuilders/easybuild-easyblocks/pull/4078)

#### EESSI

- [`{2025.06}[GCCcore/14.2.0] CPU-only dependencies for HIP and RCCL`](https://github.com/EESSI/software-layer/pull/1527)
    - Build worked on most machines, did hang on Deucalion for some reason
        - **Caspar** will try again
    - Trying to debug this further, maybe split into multiple PRs and omit failing / hanging EasyConfig on A64FX for now
    - Needs rebuild of `rocm-core` due to EasyConfig PR above
        - Add `--from-commit`, since not in a release anymore
- [`{2025.06}[rocm-compilers/19.0.0-ROCm-6.4.1] HIP-6.4.1, RCCL-2.22.3`](https://github.com/EESSI/software-layer/pull/1526)
    - This should then provide all base dependencies for AMD-GPU aware MPI (edited)