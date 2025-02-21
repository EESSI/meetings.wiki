# AMD ROCm support in EESSI

## Meeting 2025-02-21

Attending: Bob, Kenneth, Pedro, Satish

### Current status

- Old versions available in easyconfigs repo
	- Clang-AOMP: https://github.com/easybuilders/easybuild-easyconfigs/tree/develop/easybuild/easyconfigs/c/Clang-AOMP
	- ROCm (which bundles most of the required components): https://github.com/easybuilders/easybuild-easyconfigs/blob/develop/easybuild/easyconfigs/r/ROCm/ROCm-4.5.0-GCCcore-11.2.0.eb
- PRs for version 5.6.0
	- ROCm 5.6.0: https://github.com/easybuilders/easybuild-easyconfigs/pull/19591
	- Clang-AOMP: https://github.com/easybuilders/easybuild-easyconfigs/pull/18277
	- GROMACS: https://github.com/easybuilders/easybuild-easyconfigs/pull/19604
- Bumped the 5.6.0 versions to 6.3.2, taking into account changes (certain components were split off to or merged into other projects)
	- https://github.com/bedroge/eb-rocm
- Quick attempt at building GROMACS 2024.4:
	- https://github.com/bedroge/eb-rocm/tree/main/gromacs
	- Especially the Easyblock requires some changes:
		- Enable SYCL
		- Disable double precision for SYCL builds
		- Set the right target etc.
		- Already done in https://github.com/easybuilders/easybuild-easyblocks/pull/3077?

### Questions

- Do we use the AMD LLVM fork?
	- [Debian](https://github.com/ROCm/HIP/issues/2449) and [Gentoo](https://bugs.gentoo.org/851702) use vanilla LLVM
	- [Spack](https://github.com/spack/spack/blob/develop/var/spack/repos/builtin/packages/llvm-amdgpu/package.py) and [Guix](https://gitlab.inria.fr/guix-hpc/guix-hpc/-/blob/master/amd/packages/rocm-origin.scm?ref_type=heads) use AMD's fork
	- If we do, how do we name it?
		- Clang-AOMP seems to refer to the dev compiler (AOMP)
		- ROCm-LLVM / rocm-llvm? (https://rocm.docs.amd.com/projects/llvm-project/en/latest/index.html and https://rocm.docs.amd.com/projects/HIP/en/latest/install/build.html)
		- Spack uses llvm-amdgpu

### Notes

- We could keep both AOMP and ROCm LLVM
    - Current versions / PRs seem to be ROCm LLVM, not AOMP
    - Don't focus on AOMP right now
- Rename easyconfigs to ROCm-LLVM
- Copy the clang_aomp.py to rocm_llvm.py and clean it up
- For now, we stick to the AMD fork


### Next steps
- Clean up and finalize/stabilize the easyconfigs/easyblock
	- [BD] Bump them to 6.3.3?
	- Try on different machines
	    - [SK] Surf: MI210, Intel 8360Y (Skylake)
	    - [BD] RUG: MI100 + MI210, AMD EPYC 7542 (zen2)
	    - LUMI: MI250x
	        - Dev project for MultiXscale
	        - No GPU allocation?
	        - Check with Alan, should we open a separate dev project?
	    - Azure: Radeon PRO V710
	    - Access to MI300A possible at [GENCI](https://www.genci.fr/en/news/adastra-new-amd-mi300a-based-partition-ranked-3-green500-already-serving-ai-and-hpc-workloads)
	- [BD] Open EB PRs
	    - Upload test reports from different machines
    - Mention the PRs in the #amd channel on the EB Slack
	- Make sure this gets merged
- Set up a dev project in dev.eessi.io
	- `/cvmfs/dev.eessi.io/rocm` ?
	- Allows for easier testing on different machines
	- Needs a dedicated bot instance on the Azure cluster
       - x86_64/amd/zen2, x86_64/amd/zen4, aarch64/neoverse_n1
- Start building some software on top of the ROCm stack
	- See https://gitlab.com/eessi/support/-/issues/71#note_2355852134
	- [SK] OSU Micro Benchmarks
	- [SK] ROCm-examples: https://github.com/ROCm/rocm-examples
	- [BD] LAMMPS
	- [BD] GROMACS
	- Walberla
	- TensorFlow
	- OpenFOAM
	- PyTorch
- Follow-up meeting
	- Check progress
	- Discuss details about supporting different targets 
	- April 4th 13:00
