# Notes for 2022-06-02 meeting

* date & time: Thu 2 June 2022 - 14:00 CET (12:00 UTC)
  * (every first Thursday of the month)
* venue: *(online, see mail for meeting link, or ask in Slack)*
* agenda:
   - Quick introduction by new people
   - EESSI-related meetings in last month
   - Progress update per EESSI layer (incl. bot for software layer)
   - 2021.12 version of pilot repository (+ next pilot version?)
   - AWS/Azure sponsorship update + OCRE funding opportunity
   - Google Summer-of-Code project: Gentoo Prefix on RISC-V
   - Past & upcoming events
   - Q&A

### Slides

* available at https://github.com/EESSI/meetings/blob/main/meetings/EESSI_meeting_20220602.pdf

### Meeting notes

*(by Kenneth)*


#### Quick introduction by new people

* Dan Jonsson
* Atharva Amritkar
* Jan van Haarst
* Thomas Hayward-Sneider

#### EESSI-related meetings in last month

- Azure sync call
  - another hackathon soon?
  - first week of July? August?


#### Progress update per EESSI layer

##### Filesystem layer

*(see slides)*

##### Compatibility layer

*(see slides)*

* w.r.t. lack of recent GSLA report, feedback from Guilherme:
  - can review bugzilla for security issues
  - `emerge --pretend` to check for package updates, then see if any security related stuff is involved

##### Software layer

*(see slides)*

* CUDA support: open PR
  - CUDA samples should be installed in software layer?
    - or included with CUDA on EasyBuild side
  - call for testing on Ubuntu, CentOS, Arm systems, ...
  - `add_nvidia_gpu_support.sh` is starting point
  - would be useful to have a small README file added

##### 2021.12 version of pilot repository

*(see slides)*

- next pilot version
  - (Caspar) also requires changes to easystack support in EasyBuild
    - mainly so options can be specified per installation as well

#### Q&A

- ...