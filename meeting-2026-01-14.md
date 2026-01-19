Attendees:
- Caspar & Aayush (SURF)
- Jan (JSC)
- Bob (RUG)
- Kenneth (HPC-UGent)

notes:
- Aayush will be working on adding AMD GPU support to EESSI as part of
his Masters thesis
  - timeline
  - finish thesis by June
  - finish experimentation by April/May
    - target applications?
      - GROMACS
    - performance comparison between other way of installing ROCm software
      - maybe vs AMD GPU containers?
      - https://rocm.blogs.amd.com/software-tools-optimization/amd-container-toolkit/README.html
- current status
  - overview in EESSI docs for ROCm 6.4.1: https://www.eessi.io/docs/site_specific_config/rocm
  - blog posts:
    - May'25: https://www.eessi.io/docs/blog/#mapping-the-amd-rocm-ecosystem
    - June'25: https://www.eessi.io/docs/blog/#building-rocm-support-in-eessi
    - Aug'25: https://www.eessi.io/docs/blog/#rocm-integration-progress-core-components-ready-for-easybuild-release
  - ROCm 7.0 includes new Fortran frontend
    - current ROCm version is 7.1.1, 7.2.0 coming soon
      - ROCm 7.1 is based on LLVM 20.x
      - ROCm 7.2 is based on LLVM 22.x
  - relevant PRs:
    - ROCm-LLVM 19.0.0: https://github.com/easybuilders/easybuild-easyconfigs/pull/23304
      - blocked by https://github.com/easybuilders/easybuild-easyblocks/pull/3823
      - blocked by https://github.com/easybuilders/easybuild-easyblocks/pull/4037
- access to AMD GPUs
  - 1 model at SURF (MI210)
  - @ RUG
    - single node (MI100 + MI210)
  - @ JSC
    - 2 nodes in JURECA
    - MI250X (same gfx as MI210)
    - same as in LUMI
  - @ LUMI
    - via SURF may be possible
  - @ Azure
    - see https://www.eessi.io/docs/site_specific_config/rocm/#AMD-GPUs-in-Azure
- recent changes in ROCm
  - working for most AMD GPUs, even consumer like Radeon (even when not
supported officially)
  - full ROCm test suite may not work on consumer GPUs, so AMD is
careful with claiming support
- supporting AMD GPUs in EESSI
  - all ROCm components are open source, no effort needed to expose AMD
GPU drivers to EESSI (as is needed for NVIDIA)
  - rocm-smi (now amd-smi) is a user space package (as opposed to
nvidia-smi which is part of NVIDIA GPUs)
  - rocm-info tool
- work done by INUITS
  - was targetting ROCm validation suite
(https://github.com/ROCm/ROCmValidationSuite)
    - great starting point
    - see also https://www.eessi.io/docs/site_specific_config/rocm
- work done by Jan
  - still missing ML libraries + perf. tools (roc-profiler-SDK requires
Bazel...)
  - AMD GPU-specific configuration options for EasyBuild (incl. in v5.1.0)
                - see https://github.com/easybuilders/easybuild-framework/pull/4860
  - build GCCcore with support for OpenMP offloading to AMD GPUs
  - ROCm v6.4.1 was a nightmare to figure out
  - recently (ROCm 7.0) some packages started providing an option to
specify a path where other other ROCm components are installed
  - hibBLASmt is known to be a huge memory hog
  - no PRs yet on top of ROCm-LLVM for the stuff that Jan got working
    - mostly due to a lack of a ROCm-LLVM toolchain
    - ROCm-LLVM is only used a dependency
    - easyconfigs available in
https://github.com/Thyre/easybuild-custom/tree/support-passing-amdgcn/easybuild/easyconfigs
  - separate generic easyblock to make installation of ROCm components easier
    - https://github.com/easybuilders/easybuild-easyblocks/pull/3861
    - building in 3 diff. environments
    - container, laptop, JSC Rocky Linux system
      - some problems (for example in container) were never really figured out
        - theoretically installing ROCm component with pure LLVM should also work, but hasn't been tried
- AMD's TheRock
  - https://github.com/ROCm/TheRock
  - we have contacts on AMD who work on this: JP Lehr, Laura Promberger
(ex-CernVM-FS team)
  - also George Markomanolis
  - see also the answers he provided in https://gitlab.com/eessi/support/-/issues/71
    - upcoming talk at FOSDEM'26 on this
      - https://fosdem.org/2026/schedule/event/VHJYP8-rocm-on-the-rocks/
  - allows building whole of ROCm through CMake from a single repo, with a whole bunch of options
    - unclear if it allows controlling the path where stuff is installed
    - we should look into this, see if we can/should use it in EasyBuild/EESSI
    - ROCm 7.9/7.10 are the ones built with TheRock
      - see https://github.com/ROCm/TheRock/tags
      - seems like AMD will only support this way of installing it in the future, so we may eventually *have* to use it
- Pedro has done some work on setting up bot for AMD GPU/ROCm builds
- work done by Kurt Lust & co for LUMI
  - some of it is available through https://github.com/Lumi-supercomputer
- AMD GPU targets to support in EESSI?
  - would have to be limited to ~5 to be feasible (cfr. NVIDIA GPU support matrix)
  - should be feasible (GFX9/11/12)
    - `gfx90a` + `gfx942` would be sufficient for HPC systems
    - CDNA in HPC systems (don't support hardware viz.)
    - RDNA for consumer-first/gaming GPUs + Radeon Pro (viz, but also compute)
      - see also https://www.eessi.io/docs/site_specific_config/rocm/#GFX-Codes
      - "fat" binaries are possible (supporting multiple AMD GPU targets)
        - maybe not possible for all libraries
- next steps
  - getting ROCm-LLVM easyconfig PRs merged
    - PR open for `Bundle` easyblock blocking this
    - can already be tested on top of EESSI 2025.06 using `--from-pr` and `--include-easyblocks-from-pr`
      - should work...
  - figure out way forward w.r.t. toolchain aspect
    - define ROCm-LLVM toolchain in EasyBuild framework
    - feasible now thanks to work done for LLVM-based toolchains in EasyBuild v5.2.0
      - `--include-toolchains` feature of EasyBuild is useful for testing additional toolchains before including them in EasyBuild framework
  - stick to ROCm 6.4 for now
    - lots of work already done
    - LUMI is still using ROCm 6.1 currently, they're moving to ROCm 6.3 soon...
- sync via `#amd-rocm` channel in EESSI Slack

- next sync meeting
        - Mon 16 Feb 10:00-11:00 CET