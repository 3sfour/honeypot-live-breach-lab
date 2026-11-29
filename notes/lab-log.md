# Lab Log

| | |
|---|---|
| VM name | CORP-387-849 |
| Region / size | East US 2 / Standard D2als v6 |
| OS | Windows 11 Pro 25H2 |
| MySQL | 8.0.45 |
| VM logon rule | |
| MySQL logon rule | |
| Exposed at (UTC) | |
| First breach (UTC) | |
| Time to breach | |
| Isolated at (UTC) | |

## Timeline

**2026-11-29**
- VM deployed, no public inbound, connected through Bastion
- Onboarded to MDE, shows up in DeviceInfo / DeviceProcessEvents
- Installed VC++ redist and MySQL, imported lnp_corp (first import dropped the connection, reran it)
- Turned on general log, replaced my.ini, restarted MySQL80, checked the log file

## Findings

-
