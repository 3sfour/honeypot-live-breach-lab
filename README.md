# Honeypot Live Breach Lab

Final project for Cyber Defense. I'm building a Windows 11 VM in Azure with a MySQL database full of fake customer data, hooking it up to Defender for Endpoint and Sentinel, and writing detections while it's still clean. Then I weaken it on purpose (weak admin password, guest account on, firewall off, NSG open) and leave it on the internet until someone actually breaks in. After that it's detect, contain, clean up and write the incident report.

Everything logs to the `LAW-Cyber-Range` workspace. Outbound traffic from the tenant is locked down so if the box gets popped the attacker can't really do anything with it (C2, mining etc. gets blocked and logged).

## Setup

- **VM:** CORP-387-849, Windows 11 Pro 25H2, Standard D2als v6, East US 2
- **DB:** MySQL 8.0.45, `lnp_corp` schema (fake customers, orders, payments, credentials)
- **Logging:** MDE `Device*` tables + MySQL general log shipped to `MySQLAudit_CL` with a DCR
- **Detections:** Sentinel analytics rules for VM logons and MySQL logins

## Progress

- [x] Phase 1 - Build the VM (no inbound, onboarded to MDE, showing in DeviceInfo)
- [x] Phase 2 - Install MySQL, import dummy data, turn on general log, swap my.ini, restart service
  - [ ] note the log path for the DCR
  - [ ] backup of all databases (bonus)
- [ ] Phase 3 - DCR to send the MySQL log to Log Analytics
- [ ] Phase 4 - Write detections
- [ ] Phase 5 - Weaken and expose
- [ ] Phase 6 - Detect the breach
- [ ] Phase 7 - Analyze
- [ ] Phase 8 - Contain (isolate in Defender)
- [ ] Phase 9 - Eradicate and recover
- [ ] Phase 10 - Incident report

## Repo

- `queries/detections` - analytics rule queries
- `queries/hunting` - queries I use to watch the box
- `screenshots` - screenshots by phase (sensitive stuff blacked out)
- `notes/lab-log.md` - names, timestamps, timeline
- `report` - final incident report

Raw log exports and the Defender investigation packages aren't in the repo.
