# My notes

## What I learned

* **Log Analytics workspace:** stores logs and lets me search them with KQL.
* **Sentinel:** sits on top of the workspace and adds alerts, incidents and investigation tools.
* **Event ID 4625:** a failed Windows logon.
* **Network security group:** the cloud firewall around a VM. I opened it on purpose, which is why the VM got attacked.
* **KQL pieces I used:** `where` filters rows, `project` picks columns, `summarize count() by` counts by a value, `_GetWatchlist` loads a watchlist, `ipv4_lookup` matches an IP to a range.

## Mistakes and fixes

* Wrong region for Sentinel, so I made a new workspace in Central India.
* Defender portal pages sometimes returned to the workspace list.

## Still to learn

* Writing an analytics rule.
* Why the map and AbuseIPDB disagreed.