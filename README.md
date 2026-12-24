# Azure Honeypot and Microsoft Sentinel Lab

I built a deliberately exposed Windows VM in Azure, sent its security logs to Microsoft Sentinel, and used KQL to find real brute-force attempts against it. I also built a map of where the attempts came from.

![Attack map](screenshots/01-attack-map.png)

## What I built

* A Windows VM (Standard D2s v5, Central India) with the firewall off and RDP open on purpose. Nothing real was stored on it.
* A Log Analytics workspace with Microsoft Sentinel on top of it.
* A data connection so the VM's Windows security events reached the workspace.
* KQL queries to find failed logons (Event ID 4625).
* A geoip watchlist and a workbook that plots attack sources on a map.

## Architecture

```
Internet scanners -> Windows VM (GOVT-NET) -> Log Analytics workspace -> Microsoft Sentinel -> KQL + watchlist + attack map
```

More detail is in [architecture.md](architecture.md).

![Resources](screenshots/08-resource-group-contents.png)
![VM](screenshots/09-virtual-machine.png)
![Virtual network](screenshots/10-virtual-network.png)
![Workspaces](screenshots/11-log-analytics-workspaces.png)
![Sentinel](screenshots/12-sentinel-enabled.png)

## Results

Security events started reaching the workspace:

![Events flowing](screenshots/07-security-events-flowing.png)

I filtered for failed logons (Event ID 4625):

```
SecurityEvent
| where EventID == "4625"
| project TimeGenerated, Account, Task, Activity, IpAddress
```

![Failed logons](screenshots/02-failed-logins-kql.png)

On 24 Dec 2026 (UTC), one IP, 14.153.225.59, tried the built-in Administrator account roughly every 2.5 seconds. That regular rhythm is consistent with automated password guessing, not a person.

I looked the IP up on AbuseIPDB. It's listed under China Telecom in Shenzhen with a low abuse-confidence score and one report.

![IP lookup](screenshots/03-attacker-ip-lookup.png)

### The attack map

I uploaded a geoip watchlist and joined it to the failed logons.

![Watchlist](screenshots/04-geoip-watchlist.png)
![Watchlist query](screenshots/05-watchlist-query.png)

```
let GeoIPDB_FULL = _GetWatchlist("geoip");
let WindowsEvents = SecurityEvent;
WindowsEvents
| where EventID == 4625
| order by TimeGenerated desc
| evaluate ipv4_lookup(GeoIPDB_FULL, IpAddress, network)
| summarize FailureCount = count() by IpAddress, latitude, longitude, cityname, countryname
| project FailureCount, AttackerIp = IpAddress, latitude, longitude, city = cityname, country = countryname, friendly_location = strcat(cityname, " (", countryname, ")");
```

![Map query](screenshots/06-attack-map-query.png)

The map showed 450 failed logons attributed to Hanoi (Vietnam) and 6 to Goleta (United States).

**Something I noticed:** AbuseIPDB places the top IP in Shenzhen, China, but my map put the large cluster in Hanoi. The watchlist is a summarized list of IP ranges, so its locations are approximate. I would not trust one geolocation source on its own.

## Things that went wrong

* Sentinel wasn't available in South India. A workspace's region can't be changed, so I created a new workspace in Central India.
* Some pages in the Defender portal kept showing the workspace list instead of the page I wanted, which slowed down the data connection step.
* I learned that a stopped VM can still cost money unless it's "Stopped (deallocated)".

## Limitations

* One VM, and the traffic came from opportunistic internet scanners.
* Geolocation is approximate.
* I haven't built an alert rule or incident response yet.

## Next steps

* Create an analytics rule that alerts on many failed logons from one IP in a short window.
* Try blocking the attacking IP in the network security group.
* Try Microsoft's Sentinel Training Lab.

## Safety and cleanup

The VM had its firewall off on purpose, held nothing real, and used a unique password. When I finished, I deleted the whole resource group.

