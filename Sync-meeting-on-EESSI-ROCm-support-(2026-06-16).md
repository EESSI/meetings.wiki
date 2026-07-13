## 20260616

- Caspar & Aayush (SURF)
- Kenneth (HPC-UGent)
- Bob (RUG)

### Current status:
- ROCm-LLVM is ingested in EESSI
- add HIP to EESSI
     - see https://github.com/EESSI/software-layer/pull/1499
     - test build failed because toolchain is not supported in EESSI 2025.06
         - needs update in software-layer-script (hooks)
             - `EESSI_SUPPORTED_TOP_LEVEL_TOOLCHAINS` in `eb_hooks.py`
- Aayush' Master thesis defense coming up on Mon 29 June

TODO:
- (Aayush) update supported toolchains in EasyBuild hooks
- (Kenneth) grant Aayush access to AWS build cluster + build permissions
- (Aayush) draft PR for GROMACS w/ SYCL
     - requires `rompi` , `rfoss` => separate PR
     - RCCL
         - OpenMPI + OSU
             -
https://github.com/easybuilders/easybuild-easyconfigs/pull/25902
                 - to review: Kenneth (this week), Caspar (next week), Jan?
                 - can already be tested in EESSI software-layer draft
PR (using `from-commit`)
             - `rompi`
                 - `rfoss`
- EasyBuild PRs to tackle
     - easyblocks
         - (Kenneth)
https://github.com/easybuilders/easybuild-easyblocks/pull/4132
     - easyconfigs
         -
https://github.com/easybuilders/easybuild-easyconfigs/pulls/zerefwayne
         - GPU-aware OpenMPI
             - `rfoss/2025a`
                 - GROMACS w/ HIP
                 - GROMACS w/ SYCL
         - BabelStream (not important for now)
- reference data for performance GROMACS on AMD GPUs
     - contact GROMACS developers for feedback
         - see also https://dl.acm.org/doi/10.1145/3725789.3725797
     - need for MPICH-based ROCm toolchain w/ MPI injection on LUMI
(Slingshot)
     - performance on an IB + AMD GPU system
         - (Kenneth) ask Chris Edsall for access to Zenith @ UCambridge
(IB? Ethernet? GROMACS installation?)
- blog post(s)
     - OSU performance on AMD GPUs, see
https://eessi.io/docs/blog/2026/05/11/EESSI-on-Cray-Slingshot-part2
     - GROMACS on AMD GPUs
- EESSI 2026.x
     - anything required that would help for AMD GPU support?
         - override support? injection of AMD GPU driver libraries?
             - is AMD driver only a kernel module?
                 - equivalent to `libcuda.so`
                 - => ask AMD people in EESSI Slack?
         - variant symlink for `lib/amd`
             - adding that later would imply rebuilding in glibc
