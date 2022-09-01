# Notes for 2022-09-01 meeting

* date & time: Thu 1 Sept 2022 - 14:00 CEST (12:00 UTC)
  * (every first Thursday of the month)
* venue: *(online, see mail for meeting link, or ask in Slack)*
* agenda:
  - Quick introduction by new people
  - EESSI-related meetings in last month
  - Progress update per EESSI layer (incl. bot for software layer)
  - 2021.12 version of pilot repository + outlook to next pilot version
  - AWS/Azure sponsorship update
  - Google Summer-of-Code project: Gentoo Prefix on RISC-V
  - Update on MultiXscale EU project proposal
  - Upcoming events: EESSI Community Meeting (Amsterdam, 14-16 Sept'22)
  - Q&A

### Slides

* https://github.com/EESSI/meetings/blob/main/meetings/EESSI_meeting_20220901.pdf

### Meeting notes

*(by Bob, Kenneth)*


#### Quick introduction by new people

* Bart Oldeman - McGill University, Digital Research Alliance Canada (ComputeCanada)
* Tore Larsen - Simula, Norway

#### EESSI-related meetings in last month

*(see slides)*

#### Progress update per EESSI layer

##### Filesystem layer

*(see slides)*

Some workarounds exist for the bug with in-place updates on CVMFS, e.g. using symlinks or marking files for direct I/O, but it looks like a proper fix is actively being worked on.

##### Compatibility layer

*(see slides)*

- Most of the security issues don't really seem to apply to EESSI, as everything is running in userspace. But still it would be good to keep up-to-date, and have the right procedures in place for quickly updating packages.

##### Software layer

- (Bart Oldeman) CUDA compat lib is installed in private ComputeCanada repository, and is used automatically when needed
    - quite similar to our approach where script downloads & installs compat lib when needed

##### Build-and-deploy bot

*(see slides)*

##### 2021.12 version of pilot repository + outlook to next pilot repository

*(see slides)*
* (Bob) Does archspec already support the Ampere Altra CPUs?
    * (Kenneth)  doesn't look like it, but we don't need it for building the stack (we can override it), and it can probably be added easily 

#### AWS/Azure sponsored credits

*(see slides)*

#### GSoC project on RISC-V support for Gentoo Prefix

*(see slides)*

#### MultiXscale EU project

*(see slides)*

#### EESSI Community Meeting

*(see slides)*

#### Q&A

*(see slides)*
