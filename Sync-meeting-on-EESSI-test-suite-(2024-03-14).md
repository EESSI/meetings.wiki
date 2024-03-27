## Planning

- every 2 weeks on Thursday at 14:00 CE(S)T
- next meetings:
    - 28th March, 2024.
    - 18th April, 2024.
    - 2nd May, 2024

---
## Meeting (2024-03-14)
- Disable running CUDA-capable modules on CPU [#110](https://github.com/EESSI/test-suite/pull/110)
    - Merged
    - Now, for Snellius GPU config [here](https://github.com/EESSI/test-suite/blob/c8e917ca7ca5f2a290d60ae8d5cd75420ad2147f/config/surf_snellius.py#L102), it will NOT run OSU on host buffers. I don't think this is desired, I think we should have OSU _not_ use the hook... &rarr; (Satish)

- [This](https://github.com/EESSI/test-suite/pull/125) was merged, updates in CI configs with latest version of EESSI and some polishing in the scripts.
    - Found that, on the AWS cluster, the number of OSU iterations are too many (1000) should be changed to (20) and also reduce the warm-up iterations to 5 from 10. &rarr; (Satish)

- 0.2.0 is released!! Release notes &rarr; [here](https://github.com/EESSI/test-suite/releases/tag/v0.2.0)
- Create release notes for 0.2.0 (Lara) &rarr; &#x2611;
- Sam: Cleanup! :) &rarr; &#x2611;
- Add `ALWAYS_REQUEST_GPU` to `surf_snellius.py` config (Caspar) &rarr; &#x2611;
- Add CUDA-capable OSU to EESSI (Caspar) &rarr; &#x2611;
    - LMOD hook was required which caused some problems. 
- Add the `--report-file` option to daily runs on Vega / Karolina, or put it in the config file (?) (Caspar) &rarr; &#x2611;

### Next steps?
- Satish: OpenFOAM test
    - Example in the OpenFOAM demo is not part of OpenFOAM 11 anymore, but we could still copy it from an older version and ship it with the test suite
    - software-layer demo is also broken for this reason
    - Formatting has changed for Form dictionary in OpenFOAM 11 compared to previous versions
    - After formatting adaptations: getting segfaults for the software-layer demo (motorbike case)
    - 2 test cases at least, motorbike takes a bit long.
    - Lid driven cavity.
    - Split the test cases into many steps.
    - Test on the 2 forks of OpenFOAM.
    - Need to really check the starting scale for motorbike test.
    - Useful to have both fast and long tests.
- ESPResSo
    - Satish can help Xin out.
- PyTorch (Caspar)
    - Basic CNN -> pure PyTorch.
    - Torchvision for loading other standard models into PyTorch.
    - [Microsoft Super benchmarks](https://github.com/microsoft/superbenchmark/tree/main/superbench/benchmarks/model_benchmarks)?
- LAMMPS (Lara)
    - made a script for LJ and rhodo.
    - Create a PR for the job scripts and run scripts.
    
- Test json-export format from ReFrame &rarr; (Sam)
- CP2K (Sam)
- Create a "How to contribute to the test-suite?" in EESSI documentation.
    - Few examples, one with MPI.