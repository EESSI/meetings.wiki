# 2026-06-12 version policy meeting
Attending: Pedro, Bob, Helena, Richard, Thomas, Kenneth, Alan, Lara

## Agenda

- Naming
- Frequency
- Deposition structure
	- Deposition per layer?
- GitHub tags and milestones


## Naming

- 2025.06rev1 - confusion with compat layer
- **rev0001** - this seems like the way to go
- datestamp - also confusion with compat layer
- Include software in the name? i.e. `software.eessi.io-rel00001`.
    - Enables `dev.eessi.io-rel00001`, ...

## Terminology

- generation?
- version: EESSI version
    - can't/shouldn't change what "version" means
- revision: specific meaning in CernVM-FS: every transaction/ingest
- tags/snapshots?
    - named revisions, not garbage collected
- release:
    - specific to a particular EESSI repository
        - separate releases for `
        eessi.io`, `dev.eessi.io` (if ever), ...
    - like `rel00001`
        - max. ~10-20 per year expected?
    - tag in `EESSI/*` GitHub repos
    - corresponds to a named snapshot in CernVM-FS
        - no garbage collection for these
            - although storage is perhaps less of an issue
        - limit for named snapshots?
            - why does CVMFS docs have recommendation to not have too many?
    - long-term releases (LTS)
        - export every N months (squashfs, container image, ...), for archiving, allows cleanup of non-LTS releases in CVMFS repo + no need to archive those
    - docs page for every release?
        - details on what's included, changelog compared to previous release
        - how to get access to it
            - initially: configure CVMFS client to use specific version
            - later: use squashfs/container image?
    - in practice, software.eessi.io provides a *rolling* release
        - will always be latest release + stuff on top...
    - get DOI for *every* ingestion (revision)?
    - how do people know which release they're using?
        - not all deployments of EESSI go through CVMFS
        - when exporting, revision used should be exposed somehow
    - (long-term) releases will be archived at some point
        - remove named snapshots in CVMFS repo(s)
        - only have those releases still available in some archive format (squashfs, container image)
        - implies large storage burden for long-term archival?
        - 4 quarterly releases => 1 long-term (yearly) release
- Documentation needs to cleary explain how to access and load the software
- Tooling to report to users "you are using revision X of EESSI, which is based on release Y - see https://eessi.io/docs/revisions-vs-releases" 

## Frequency

- **Start with quarterly releases**
- Yearly long-term releases (archives like squashfs exports)
    - Named CVMFS shapshots get cleaned out with any new long-term release
- First release -> 2026Q1 (refers to previous "ghost" release )
    - Earliest CVMFS automatically created snapshot is from 13th May
    - Can we recover an older revision (by number)?
- Lets make a named snapshot of the oldest we have right now

## DOI

- DOIs with sub-DOIs
    - only within a specific repo
    - DOI across repos would require a meta-repository, using Git submodules?
    - script to tag release in meta-repository which then cascades down to all repositories that are a Git submodule
    - Automatic GitHub integration for this

## Milestones

- may be useful to use in GitHub repos to communicate what will be included in next EESSI release
    - but requires babysitting/bookkeeping
    - can easily assign something to closed milestone
    - totally separate from DOIs/releases

## Deposition structure

- Do we need to separate each "layer" wrt DOI and citations, etc.
    - Probably we can refere to different layers even within the same revision.
- Meta repository
    - GitHub submodules

## Zenodo account

- who owns that?
- is there a concept of a group account in Zenodo?

## TODO:

- Named snapshot for last revision of May'26
- Make another one after two weeks (?)
- Make one end of June, and every last day of the month going forward
- initial EESSI release at end of June'26 with tagged commits/releases on GitHub
- work out how to make changelog between releases
- link GitHub repos with Zenodo account
- monthly releases to start with, to build out the tooling & automation, figure out problems, etc.

