# PRTG 26.3.122 Download for Windows — Free 100 Sensors

![version](https://img.shields.io/badge/version-26.3.122-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20%7C%20Server-0078D4) ![installer](https://img.shields.io/badge/installer-Windows_MSI-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Introduction

PRTG watches a network through sensors. Each sensor is one check against one target — ping, an SNMP OID, a WMI class, an HTTP request, a SQL query, a port — and the free edition ships 100 of them without an expiry date. The core server runs as a Windows service, keeps configuration in a local object store and serves its web console on 8080, with HTTPS on 8443. Remote Probes connect back to the core on TCP 23560 and can sit in another subnet or behind a firewall, which is how branch sites get monitored without a VPN tunnel per device. Auto-discovery walks IP ranges, SNMP credentials and Active Directory groups, then proposes sensors for whatever answers.

<p align="center">
  <a href="https://www.paessler.com/prtg/download">
    <img src="https://img.shields.io/badge/DOWNLOAD-PRTG-1B5E9B?style=for-the-badge&logo=windows&logoColor=white" alt="Download PRTG">
  </a>
</p>

| | |
|---|---|
| **Version** | 26.3.122 |
| **Package** | installer from the download page |
| **Architecture** | x64 / x86 |
| **Platform** | Windows 10, Windows 11, Windows Server 2016+ |
| **License** | Freemium (100 sensors free) |

## Download

| Package | Link |
|---|---|
| **PRTG** | [Download](https://www.paessler.com/prtg/download) |

The link opens the download page, where the current build sits at the top. Checksums are published with every build in this repository's releases tab.

## Works with

- Windows 11 and Windows 10 (core and probe)
- Windows Server 2016 / 2019 / 2022 / 2025
- SNMP v1, v2c and v3 devices, including switches and printers
- WMI and performance counters on domain-joined Windows hosts
- IPv4 and IPv6 targets on routed and NATed links
- NetFlow, sFlow and IPFIX exporters on a configurable UDP listener

## SHA-256 checksum

The installer is code-signed, and the download page states the current build. After saving the file, hash it before you run it:

```powershell
Get-FileHash -Algorithm SHA256 <path-to-installer>
```

The installer is large, so a mismatch usually means a cut connection. Re-download before running it.

## Install

1. Run the installer as a local administrator. It sets up two services: the core server and a local probe.
2. Choose the core server role, or a remote probe when this machine will only collect.
3. Accept or change the web ports, set the administrator password, then let the services start.
4. Open the web console and run auto-discovery against one subnet.
5. Review the proposed sensors and add them — a careless "add all" can burn the 100-sensor budget on one switch.

## Key Features

- 100 free sensors, each a ping, SNMP, WMI, HTTP, SQL, port or script check
- Remote Probes that collect from other subnets over TCP 23560
- Auto-discovery across IP ranges, SNMP credentials and AD groups
- Web console on 8080 and 8443 with maps, dashboards and PDF reports
- Alerting by email, SMS, push, webhook and script, with escalation and dependencies
- Sensor pause windows and maintenance schedules

## Compatibility

The core is Windows-only and wants a full desktop or server installation with a local administrator; there is no Linux core. It runs on Windows 10 and 11 for a lab, but a server edition is the sane host for anything long-lived — the service is designed to run for months and to survive reboots. The machine needs enough disk for the monitoring data store, and a database server can be attached instead of the default file store when history has to scale.

Reaching monitored devices needs the protocols open in the right direction. SNMP requires UDP 161 outbound to the device and UDP 162 inbound when traps are received. WMI needs TCP 135 plus the dynamic RPC range, which is why WMI sensors fail across a firewall far more often than ping sensors do. Syslog arrives on UDP 514, and flow exporters push to whichever UDP port the flow sensor was given. Probes talk to the core on 23560, and a probe that cannot open that socket shows as disconnected no matter how healthy the LAN is.

The 100-sensor allowance counts every check, including the ones auto-discovery adds by itself. A 48-port switch with SNMP Traffic per port is 48 sensors before any server is touched, which is the single most common way people hit the ceiling in a day.

## Troubleshooting

**A remote probe shows as disconnected.** — TCP 23560 is blocked, the probe service is stopped, or NAT rewrites the address the core expects. Check the probe's own log on the remote machine first.

**WMI sensors return "Access denied".** — The probe's account lacks DCOM permissions on the target, or the dynamic RPC ports are closed. Test with `wbemtest` from the probe host.

**SNMP sensors time out on a device that answers ping.** — Wrong community string, an ACL on the device, or SNMP disabled on the management interface. Verify with a walk from the same host.

**"Sensor paused" with no error.** — A schedule, dependency or maintenance window holds it. Check the sensor's settings and its parent device.

**The web console will not load after installation.** — The core service failed to start, or 8080 is taken. Check the service state and the port, then read the core log.

**CPU stays pinned after adding a site.** — Too many sensors on one probe, or a discovery run scanning a wide range. Split collection across probes and narrow the range.

## Alternatives

- **Zabbix** — open source, agent-based or agentless, with a Linux server and a steeper setup.
- **Nagios Core** — plugin-driven checks and a long tradition of custom scripts.
- **Checkmk** — agent plus auto-discovery, strong on server fleets.
- **LibreNMS** — SNMP-first network monitoring for switches and routers.
- **Netdata** — per-second metrics with a light footprint, weaker on long-term reporting.

## FAQ

**Is PRTG free?** — The free edition covers 100 sensors with no time limit. Above that a licence is required.

**Does it run on Linux?** — The core is Windows-only. Linux hosts are monitored as targets, not used as the server.

**Can it monitor without installing an agent?** — Yes. SNMP, WMI, HTTP and ping cover most devices; a small agent exists for deeper Windows and Linux metrics.

**What does a sensor count as?** — One check against one target. A switch with per-port traffic sensors uses one sensor per port.

**Can it send alerts to a chat tool?** — Through webhooks and script notifications, yes.

**Does it need a database server?** — No. It ships with a local store; a full database is optional for larger histories.

## Disclaimer

The download link, version data and checksum reference are gathered here for offline installation and archival. Product names and trademarks belong to their respective owners. No affiliation or endorsement is implied.
