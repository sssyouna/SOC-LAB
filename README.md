# High-Availability SOC Homelab & Detection Engineering

An end-to-end defensive security laboratory combining a redundant pfSense gateway, Suricata and Zeek network visibility, Windows endpoint telemetry, Wazuh SIEM operations, custom detection engineering, and controlled external reconnaissance.

**Author:** Younass Ibn Abdeslam  
**Project period:** October-November 2026  
**Environment:** Local laboratory across two physical hosts and VirtualBox  
**Status:** Implemented and validated; clearly identified limitations remain documented

## Project Highlights

- Built a two-node pfSense high-availability gateway with CARP and pfsync.
- Validated shared LAN gateway reachability and complementary Master/Backup roles.
- Forwarded firewall telemetry and implemented custom Wazuh decoders and rules.
- Integrated Suricata IDS signatures with structured Wazuh alerting.
- Integrated Zeek connection, DNS, TLS, and HTTP metadata through syslog-ng.
- Monitored Windows endpoints with Wazuh Agent and Microsoft Sysmon.
- Developed, tested, indexed, and visualized custom network detections.
- Tested controlled HTTP and external reconnaissance traffic from an isolated lab network.

## Technology Stack

| Area | Technologies |
|---|---|
| Virtualization | Oracle VirtualBox |
| Network / HA | pfSense CE, CARP, pfsync, XMLRPC configuration synchronization |
| Network detection | Suricata IDS, Zeek Network Security Monitor |
| SIEM | Wazuh Manager, Wazuh Indexer, Wazuh Dashboard |
| Log transport | syslog-ng, Filebeat |
| Endpoint | Windows endpoint, Wazuh Agent, Microsoft Sysmon |
| Controlled testing | Kali Linux, Python HTTP test service |
| Detection engineering | Custom Wazuh decoders, custom rules, indexer ingest pipeline |

## General Architecture

![Physical and virtual network architecture](assets/architecture/physical-and-virtual-network.png)

The lab separates the physical test host, virtualized pfSense pair, Windows endpoint, Kali test client, and Wazuh platform. A shared LAN CARP VIP provides the common gateway for monitored endpoints, while dedicated synchronization and test networks support HA and controlled traffic.

Additional architecture views:

- [Zeek network monitoring](assets/architecture/zeek-network-monitoring.png)
- [High-availability control plane](assets/architecture/high-availability-control-plane.png)
- [HTTP traffic and NAT](assets/architecture/http-traffic-and-nat.png)
- [External reconnaissance visibility](assets/architecture/external-reconnaissance.png)
- [Alert indexing and schema normalization](assets/architecture/alert-indexing.png)

## Network High Availability

The final HA baseline uses:

- LAN CARP VIP: `10.200.200.1`
- Master and Backup firewall roles
- pfsync-compatible nodes
- XMLRPC configuration synchronization
- Windows endpoint gateway: `10.200.200.1`

The reports record complementary CARP roles, state creator IDs on both nodes, XMLRPC alias deletion synchronization, and pfsync compatibility at MTU 1500. These observations validate HA configuration; they do not claim tested uninterrupted TCP session survival.

## Security Monitoring and Log Flow

```text
Windows endpoint / Sysmon
        |
        v
Wazuh Agent --------------------+
                                |
pfSense LAN/IDS                 v
Suricata / Zeek --> syslog-ng -> Wazuh Manager -> Wazuh Indexer -> Wazuh Dashboard
                                      |
                                      +-> custom decoders and rules
```

Security telemetry follows three principal paths:

1. **Endpoint:** Windows events and Sysmon channels reach Wazuh through the Wazuh Agent.
2. **Firewall:** native pfSense syslog and filterlog events reach the Wazuh manager for decoding.
3. **Network:** Suricata EVE alerts and Zeek structured metadata are forwarded to Wazuh.

## Detection Engineering

Representative verified detections include:

| Detection | Evidence |
|---|---|
| pfSense custom firewall rule | Wazuh rule `100114`, validated through live logtest and native forwarding |
| Suricata Nmap-style detection | Suricata SID `2009358`, mapped to Wazuh rule `100121` at level 12 |
| Zeek HTTP 404 detection | Wazuh rule `100131` at level 8 |
| Zeek index normalization | Conditional `data.id` to `data.zeek_connection` rename |

The implementation report distinguishes raw sensor output from successful SIEM decoding, indexing, search, and dashboard visibility. A later index mapping conflict was resolved with a conditional ingest-pipeline field rename.

## Selected Evidence

### Wazuh Visualization

![Wazuh dashboard evidence](assets/screenshots/wazuh-dashboard.jpg)

### Suricata Detection

![Suricata detection evidence](assets/screenshots/suricata-detection.jpg)

### Zeek Detection

![Zeek detection evidence](assets/screenshots/zeek-detection.jpg)

### CARP Validation

![CARP and HA validation evidence](assets/screenshots/carp-validation.jpg)

## Technical Reports

- [Implementation report](docs/SOC_Homelab_Implementation_Report.pdf) - architecture, deployment, detection engineering, and final validation
- [Troubleshooting report](docs/SOC_Homelab_Troubleshooting_Report.pdf) - incident chronology, corrective actions, and evidence-backed recovery

Both reports are A4 PDFs. The implementation report contains 180 pages and the troubleshooting report contains 180 pages.

## Evidence and Validation

The implementation report identifies:

- 311 dated local-lab evidence figures.
- 10/10 successful LAN VIP ping baseline with zero loss.
- Wazuh endpoint test alerts and local Sysmon evidence.
- Live Suricata alert forwarding and search visibility.
- Live Zeek HTTP detection with rule `100131`, level 8.
- 36 local Zeek HTTP alerts and 18 independently indexed hits in separate observations.
- A 31-processor index simulation that passed after schema normalization.
- Complementary CARP roles and state creator ID checks.

The reports preserve unsuccessful intermediate checks and separate them from final validated states.

## Engineering Challenges

The troubleshooting report documents 21 incident/control records, including:

- Wazuh Manager recovery after custom rule failures.
- Dashboard token and API readiness failures.
- Windows agent event visibility and clock drift.
- Sysmon channel subscription failures.
- pfSense XML and UDP syslog intake issues.
- Static-field decoder errors and intermittent forwarding.
- Suricata forwarding and native syslog severity mapping.
- Missing Zeek source and program-name selectors.
- Zeek HTTP index mapping conflicts.
- Backup-node HTTP-source configuration parity.

The diagnostic method was to verify checkpoints separately: event generation, local sensor capture, forwarding, decoder/rule matching, indexing, and search visibility.

## Limitations

The following items are documented as not fully proven:

- Stateful TCP continuity across a live CARP failover is not measured.
- Redundant WAN publication and failover are not proven.
- The lab is not presented as a production SOC deployment.
- Historical rejected alerts are not replayed.
- CARP failover behavior was operator-tested rather than demonstrated with a continuous-traffic measurement.
- Private lab addressing is limited to controlled documentation; public-facing infrastructure is not required for this project.

## Skills Demonstrated

- SOC engineering and SIEM operations
- Network security architecture
- High-availability firewall administration
- IDS/NSM integration
- Endpoint telemetry engineering
- Detection rule and decoder development
- Log parsing and ingest pipeline normalization
- Troubleshooting across distributed components
- Evidence capture and technical reporting
- Controlled security testing

## Repository Contents

```text
SOC-LAB/
├── README.md
├── docs/
│   ├── SOC_Homelab_Implementation_Report.pdf
│   └── SOC_Homelab_Troubleshooting_Report.pdf
└── assets/
    ├── architecture/
    └── screenshots/
```
