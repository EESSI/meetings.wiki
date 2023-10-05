## Notes for CernVM-FS coordination meeting 2023-10-02

https://indico.cern.ch/category/5485

(attended by Kenneth)

- packaging problem
    - cvmfs-server package depends on init-scripts package (which is deprecated)
        - related: `/etc/init.d` needs to be removed (which can not be done on live systems of course), and then reinstall `chkconfig`
        - cvmfs-server actually only needs chkconfig
        - see also https://access.redhat.com/solutions/6969215
        - only really needed on EL6, so probably OK to remove (?)
- upcoming patch release (2.11.1), probably this week
    - incl. fix for packaging issue
    - and anything that is ready in time
- probably another patch release later to deal with unresponsive CVMFS clients
    - see issues:
        - https://github.com/cvmfs/cvmfs/issues/3378
        - https://github.com/cvmfs/cvmfs/issues/3383
        - https://github.com/cvmfs/cvmfs/issues/3402
    - progress on setting up test environment to trigger overload
    - no HTTP requirement outside of Fermilab is causing some trouble there
        - there is already an exception for CernVM-FS Stratum-1 servers, asking for another one
        - could also go via HTTPS instead
    - alternative setup with "extrad" servers which is actually closer to configuration for which report was made
    - will hopefully allow to reproduce the problem, and allow to enable additional debug setup
    - may also be related to authentication (although it also popped up at RAL without auth)
    - current hypothesis is that it's overloading origin server
- progress on /opt campaign
    - identified which sites are still using /opt
        - wosg squid monitoring machine can check which IP addresses are trying to access /opt
        - ~15-20 sites
- is reboot of client is required to recover from hangs?
    - depends on what type of "hang"
    - if trying to accessing the repo returns an error, then should be possible to kill CVMFS `cvmfs_config killall` without having to reboot
        - `cvmfs_config reload <repo>` or `wipecache` could be tried first, before `killall`
        - or just kill `cvmfs` process using `kill` command
    - would be useful to run `cvmfs_config bugreport` first, which creates tarbal that can be used to report a bug
- some discussion on large repos looking for a new home (?)
    - not in cms.cern.ch since it's too much data
- next meeting: Mon 13 Nov'23