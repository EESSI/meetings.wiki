## Planning

- every 2 weeks on Thursday at 14:00 CE(S)T
- next meetings:
    - Thu 18 June: Conflict for Caspar - can we reschedule? (Wed 17 @ 14:00?)

---

## Meeting (2026-06-04)

Attending: Aaron (first part of the meeting only), Lara, Sam, Caspar, Satish


**Discuss A. Nugent's issue**
Issue:
```
[33mWARNING: PROCESS BINDING ERROR: wrong number of processes: expected 2, found 0[0m
[33mWARNING: PROCESS BINDING ERROR: wrong number of nodes: expected 1, found 0[0m
```

His `rfm_job.err`:

```
srun: fatal: SLURM_MEM_PER_CPU, SLURM_MEM_PER_GPU, and SLURM_MEM_PER_NODE are mutually exclusive.
srun: fatal: SLURM_MEM_PER_CPU, SLURM_MEM_PER_GPU, and SLURM_MEM_PER_NODE are mutually exclusive.
tee: /dev/stderr: Permission denied
tee: /dev/stderr: Permission denied
PROCESS BINDING ERROR: wrong number of processes: expected 2, found 0
PROCESS BINDING ERROR: wrong number of nodes: expected 1, found 0
srun: fatal: SLURM_MEM_PER_CPU, SLURM_MEM_PER_GPU, and SLURM_MEM_PER_NODE are mutually exclusive.
PROCESS BINDING ERROR: wrong number of processes: expected 2, found 0
PROCESS BINDING ERROR: wrong number of nodes: expected 1, found 0
srun: fatal: SLURM_MEM_PER_CPU, SLURM_MEM_PER_GPU, and SLURM_MEM_PER_NODE are mutually exclusive.
```

Fundamental issue seems to be an error on running `srun`.

=> Turns out Aaron wrapped the reframe command in a batch job of it's own - including an `srun reframe ...`. This then inherits SLURM variables set by that parent job. When ReFrame then submits the test jobs, those conflict, leading to the error above.

**Merged**
- Migrated MetalWalls to EESSI_Mixin [#332](https://github.com/EESSI/test-suite/pull/332)
- Put a try-guard around this import for newer pythons [#334](https://github.com/EESSI/test-suite/pull/334)
    - Sam: Newest ReFrame 4.10.0 onwards only supports Python 3.10 and later (4.9.3 still supported Python 3.6, so quite a jump)
    - Caspar: had some EuroHPC systems that still that have Python 3.6 by default => Turns out those _do_ have newer python commands installed, they are just not the default.
    - Decided to drop 3.6 (and 3.7) support, see https://github.com/EESSI/test-suite/issues/340
- Update docstring for assign_tasks_per_compute_unit and add check [#336](https://github.com/EESSI/test-suite/pull/336) (solves [#330](https://github.com/EESSI/test-suite/issues/330))
- Fix hostname in get_process_binding.sh script [#338](https://github.com/EESSI/test-suite/pull/338) (fixes [#337](https://github.com/EESSI/test-suite/issues/337))


**Open**
- Remove setup.py pkg_resources dependency [#339](https://github.com/EESSI/test-suite/pull/339), unkown contributor?
    - Considering this is a very new GH account that suddenly has many PRs in many different repos, it feels like AI
    - TODO: Lara will follow up on this, poke it a bit.
- Support multiple EESSI versions through ReFrame environments [#326](https://github.com/EESSI/test-suite/pull/326)
    - There are some todo's listed by Sam, but we'll do those in a separate PR - this one has taken long enough
    - TODO Caspar: will run Sam's branch to do a final check if everything works. Then merge it into Caspar's feature branch.
    - TODO Sam: final check on the PR & merge in main
- Provide option to use EESSI modules instead of init script [#313](https://github.com/EESSI/test-suite/pull/313)
    - TODO Caspar: Check what the status is of this PR, if it's ready now... (seems like it should be, but might depend on #326 being merged first)

**Action items**



**Discussed**
Satish: working on trying to merge `eessi_mixing` class into internal test suite at SURF. 
    - Satish: we will use a submodule to pull in the EESSI testsuite. That way things stay in sync => Was able to get it in, but still need to test if the tests in the submodule can actually wrong
    - Satish: tried to run ML perf storage, but will also add IO500.
    
Sam: time for a new release? We have many new goodies => We'll wait for the multi-EESSI version support through ReFrame environments to be there

Sam: will do the release :)