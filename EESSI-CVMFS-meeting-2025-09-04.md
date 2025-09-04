# EESSI CVMFS Meeting

Attendees:
- Bob, Kenneth
- Dave Dykstra (FermiLab)
- Carl Vuosalo (CERN)
- Valentin Volkl (CERN)
- Georgios Christodoulis (CERN)

## Notes

- EESSI
	- Stratum-0 @ RUG
	- separate Stratum-1 "sync" server (which acts as Stratum-0)
	- public Stratum-1 mirror servers
- WLCG Stratum-1's
	- RAL
	- additional:
		- NIKHEF should be easy
		- North American ones: needs to go through OSG
			- Fermilab + Brookhaven + Univ. of Nebraska (also gateway "sync" server)
			- Michigan State could request that
		- could also cover South America/Australia/China
	- should make repository-specific configuration, so we can have a different list of Stratum 1s per repo
	- using eessi.science CNAMEs for all servers in the official config should be fine
	- garbage collection
- tool to check on CernVM-FS configuration?
	- chkconfig tool
	- interesting in EuroHPC context
		- list of mirror server, cache size, repository revision, etc.
- CDNs for EESSI
	- GeoIP is aware of CloudFlare / OpenHTC.io domain
		- CloudFlare inserts info in header on which domain/region stuff is coming in from
	- also done for computecanada.net (CloudFlare)
- monitoring of Stratum-1
	- via cvmfs-servermon
	- can add EESSI Stratum-1 servers to WLCG monitoring
		- sends emails to cmvfs-server-alarm mailing list, who then contact Stratum-1 admins
	- can leverage CVMFS_USE_CDN to pick a specific CDN (e.g. `CVMFS_USE_CDN=aws`)