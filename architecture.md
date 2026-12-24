# Architecture

| Component | Name | Notes |
|---|---|---|
| Resource group | ms_sentinel_lab | holds everything, so cleanup is one delete |
| Virtual network | vnet_soc | Central India |
| Virtual machine | GOVT-NET | Windows, Standard D2s v5 (2 vCPU, 8 GiB) |
| Network security group | GOVT-NET-nsg | inbound rule opened to any, on purpose |
| Log Analytics workspace | law-sentinel-lab1 | Central India, Sentinel enabled |
| Watchlist | geoip | IP ranges with latitude, longitude, city, country |
| Workbook | attack map | plots failed logons by location |

## Data flow

1. Internet scanners find the VM and try to log in over RDP.
2. Windows records failed logons as Event ID 4625.
3. A data connection sends those events to the Log Analytics workspace.
4. Sentinel and KQL search the events.
5. A watchlist adds locations, and a workbook draws the map.

## Decisions

* **Central India:** Sentinel wasn't supported in South India, so the workspace had to move.
* **One resource group:** deleting it at the end removes every billable resource.