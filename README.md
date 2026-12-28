## Hey there 👋## Hey there 👋

# My name is Eliza

I'm a **Cybersecurity Analyst** focused on incident response, building SIEMs, detection engineering, threat intelligence, threat hunting, vulnerability management, and digital forensics. I'm also a licensed Private Investigator in Tennessee where my technical background does a lot of the heavy lifting, especially in the OSINT realm 🧙‍♀️.

I work across IT and OT environments and outside of work I run a home SOC lab where I build, test and tune detections end to end.

- 🔭 I'm currently working on a home SOC lab: Wazuh, Velociraptor, MISP for threat intelligence, DFIR-IRIS for case management, Action1 for automated patching, and developing open source tools for Private Investigators
- 🧪 I'm currently building an isolated **malware detonation range** to practice incident response on real samples and publish the write-ups and detections
- 🌱 I'm currently learning offensive tactics, so I can test my detections against the real thing
- 🚨 I'm currently writing up full incident response reports from exercises I've led as technical lead
- 💬 Ask me about incident response, tuning alerts without creating blind spots, threat hunting, or digital forensics
- 📫 How to reach me: [LinkedIn](https://www.linkedin.com/in/eliza-belcher/)


---

## Home SOC lab series

Write-ups from my lab, with the identifying details removed. Each one covers what I built, how I tested it, and what I'd take into a production SOC.

| Write-up | What it covers |
| --- | --- |
| [Wazuh Alert Tuning: Method and Case Studies](https://github.com/eliza-commit5/Wazuh-Alert-Tuning-Method-and-Case-Studies/blob/main/README.md) | Cutting alert noise without creating blind spots: an evidence-first tuning method, six real investigations, and why total alert volume is the wrong metric |
| DFIR-IRIS Case Management Workflow | High-severity Wazuh alerts now route into a case management platform through a custom integration with evidence from live response attached to every verdict |
| Action1 Automated Patch Management | OS and third-party updates pushed to every Windows, Mac, and Linux endpoint on a daily update ring, with results checked against Wazuh vulnerability detection |
| [MISP Threat Intelligence Pipeline](https://github.com/eliza-commit5/MISP-Threat-Intelligence-Pipeline) | Public threat feeds matched against live DNS lookups, network connections and file hashes in Wazuh, with MISP context added before the alert reaches my phone. Microsoft Defender detections follow the same path |
| [Incident Response Case Reports - Technical Lead](https://github.com/eliza-commit5/Incident-Response-Case-Reports/blob/main/README.md) | Full IR reports from exercises I led as technical lead: timelines, scope, decision logs, root cause, ATT&CK mapping and lessons learned, including what I missed. Fictional organizations and data |

**Lab stack:** Wazuh (SIEM/XDR) · Sysmon · Microsoft Defender · Velociraptor (live response and hunting) · MISP (threat intelligence) · DFIR-IRIS (case management) · deception tokens · Docker on Ubuntu Server

How the lab fits together so far

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#1f4e79", "primaryTextColor": "#ffffff", "primaryBorderColor": "#6cb6ff", "lineColor": "#4a90d9", "clusterBkg": "#13263a", "clusterBorder": "#3b6ea5", "titleColor": "#cfe6ff", "edgeLabelBackground": "#13263a", "textColor": "#cfe6ff"}, "flowchart": {"curve": "step"}}}%%
flowchart LR
    TOKENS["Deception tokens<br/>fake keys, files and<br/>command traps"]
    ACTION1["Action1 (cloud)<br/>OS + third-party<br/>patching"]
    FEEDS["Public threat feeds<br/>bad IPs, domains<br/>and file hashes"]
    CANARY["Canary alerts<br/>sent off-box"]

    subgraph WIN["Windows endpoints (4)"]
        A1AGENT["Action1 agent"]
        VCLIENT["Velociraptor client"]
        SYSMON["Sysmon, Defender +<br/>Wazuh agent"]
    end

    subgraph CTI["Threat intel server (Ubuntu, Docker)"]
        MISP["MISP<br/>indicators and context"]
    end

    subgraph SIEM["SIEM server (Ubuntu, Docker)"]
        VSERVER["Velociraptor server<br/>live response and hunts"]
        WAZUH["Wazuh manager<br/>detections, tuning,<br/>intel matching,<br/>vulnerability management"]
        HEART["Heartbeat<br/>checks Wazuh<br/>every 5 min"]
    end

    subgraph CASE["Case management server (Ubuntu, Docker)"]
        IRIS["DFIR-IRIS<br/>alert queue and cases"]
    end

    DISCORD["Discord<br/>level 10+,<br/>pushed to phone"]
    HEALTH["Health check service<br/>alerts if Wazuh<br/>goes quiet"]

    TOKENS -->|direct| CANARY
    ACTION1 -->|patching| A1AGENT
    FEEDS -->|daily| MISP
    VCLIENT <-->|live response| VSERVER
    SYSMON -->|logs| WAZUH
    MISP <-->|intel| WAZUH
    VSERVER -.->|evidence| IRIS
    WAZUH -->|level 12+| IRIS
    WAZUH -->|level 10+| DISCORD
    HEART --> HEALTH
```

---
### From a bad indicator to an alert on my phone

1. **Collect:** MISP pulls public threat feeds every day. Four times a day, a script copies recent bad IPs, domains and file hashes into Wazuh and filters out known-good services.
2. **Detect:** A PC looks up a domain, connects out, runs a program or downloads a file. Sysmon records it and the Wazuh agent sends it to the SIEM.
3. **Match:** Wazuh checks the domain, IP or file hash against the list. A match on its own is only recorded, not alerted.
4. **Enrich:** A custom integration asks MISP what the indicator is and which report it came from.
5. **Alert:** Wazuh raises a high-severity alert with that context, pushes it to my phone through Discord, and opens it in DFIR-IRIS for triage.

---

## 🚧 Cyber DFIR Range (under construction)

An isolated, single-box enterprise range for detonating real malware and working the full incident response lifecycle: detection, scoping, timeline, containment, root cause. A free 96 GB rack server let it grow into a **self-contained, agent-vs-agent purple-team range** — offensive AI agents attack the lab, an in-range SIEM alerts in real time, and an air-gapped local-model SOC agent triages what it sees (read-only; I approve every step). Everything runs on local models, so nothing leaves the box. Every run becomes a public write-up with ATT&CK mapping, defanged IOCs, and Sigma / KQL / SPL detections.

**Repo:** [Cyber-DFIR-Range-Under-Construction](https://github.com/eliza-commit5/Cyber-DFIR-Range-Under-Construction) · **Status:** Phase 0 (hardware secured — Dell R720xd, 96 GB — architecture redesign in progress)

**Range stack:** Proxmox VE · GOAD-Light (AD) · Windows Server 2022 Core · Windows 10 LTSC · REMnux + INetSim · Security Onion (Suricata · Zeek · Elastic) · Sysmon · Velociraptor · offensive AI agents (red) + local-model SOC agent (blue) — fully air-gapped, no internet after setup

Range architecture

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#1f4e79", "primaryTextColor": "#ffffff", "primaryBorderColor": "#6cb6ff", "lineColor": "#4a90d9", "clusterBkg": "#13263a", "clusterBorder": "#3b6ea5", "titleColor": "#cfe6ff", "edgeLabelBackground": "#13263a", "textColor": "#cfe6ff"}, "flowchart": {"curve": "step"}}}%%
flowchart LR
    DESK["Analyst desktop<br/>Proxmox UI + offline analysis"]

    subgraph HOST["Proxmox VE host · Dell R720xd · 96 GB"]
        MGMT["vmbr0 · management only"]
        subgraph LAB["vmbr1 · isolated lab · no uplink"]
            GW["GW01 · REMnux<br/>INetSim fake internet"]
            DC["DC01 · Server 2022 Core<br/>AD DS + DNS · range.lab"]
            SRV["SRV02 · member server<br/>GOAD-Light"]
            WS["WS01 · Windows 10<br/>Sysmon · detonation target"]
            RED["Offensive AI agents<br/>local model · red team"]
            SO["Security Onion<br/>Suricata · Zeek · Elastic<br/>in-range SIEM + Cases"]
            AGENT["SOC agent (blue)<br/>local model · read-only"]
        end
        EVD[("Evidence disk<br/>Velociraptor collection")]
    end

    DESK -->|"HTTPS :8006"| MGMT
    WS -->|"Kerberos / LDAP / DNS"| DC
    SRV --> DC
    WS -->|"HTTP/S + C2 attempts"| GW
    DC -->|"DNS forwarder"| GW
    WS -.->|"Elastic Agent + Sysmon"| SO
    DC -.->|"Elastic Agent + Sysmon"| SO
    RED ==>|"attacks"| WS
    RED ==>|"attacks"| DC
    SO -.->|"alerts"| AGENT
    WS -.->|"post-detonation"| EVD
    EVD -.->|"read-only export"| DESK
    LAB --x|"no route / no internet"| DESK
```
Detonation + detection workflow

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#1f4e79", "primaryTextColor": "#ffffff", "primaryBorderColor": "#6cb6ff", "lineColor": "#4a90d9", "clusterBkg": "#13263a", "clusterBorder": "#3b6ea5", "titleColor": "#cfe6ff", "edgeLabelBackground": "#13263a", "textColor": "#cfe6ff"}, "flowchart": {"curve": "step"}}}%%
flowchart LR
    A["Clean snapshot"] --> B["Start capture<br/>Security Onion + PCAP"]
    B --> C["Detonate as<br/>domain user"]
    C --> D["Watch live alerts<br/>in Security Onion"]
    D --> E["Collect evidence"]
    E --> F["Roll back<br/>all VMs"]
    F --> G["Agent drafts triage<br/>+ detections (offline)"]
    G --> H["Investigate +<br/>validate"]
    H --> I["Write-up +<br/>detections"]
```
---

## Detection engineering and threat hunting

- **Detections:** Splunk SPL and Microsoft Defender KQL hunting queries, plus custom Wazuh rules mapped to Sysmon events
- **YARA:** rules written from public reporting on APT35
- **Hunts:** NTLM credential leakage through Windows Search, plus other hypothesis-driven hunts
- **Threat intelligence:** sector-focused CTI briefings and a MISP pipeline that matches public threat feeds against live endpoint activity

## Digital forensics

- Disk and file-system analysis: MBR/VBR parsing, deleted file recovery, timestamp analysis
- BitLocker recovery key carving
- Case analysis with Forensic Explorer

---

## Certifications

CFCE (IACIS) · eCTHP · CySA+ · Security+ · eJPT

*Currently working on:* CISSP

**Education:** B.S. Cybersecurity · A.S. Cyber Defense

## Tools

Wazuh · MISP · DFIR-IRIS · Action1 · Splunk · Microsoft Defender XDR · Velociraptor · Sysmon · Security Onion · Suricata · Zeek · Darktrace · Rapid7 InsightIDR · KQL · SPL · Sigma · YARA · Wireshark · Forensic Explorer · Proxmox · REMnux · Docker · Linux

# My name is Eliza

I'm a **Cybersecurity Analyst** focused on incident response, building SIEMs, detection engineering, threat intelligence, threat hunting, vulnerability management, and digital forensics. I'm also a licensed Private Investigator in Tennessee where my technical background does a lot of the heavy lifting, especially in the OSINT realm 🧙‍♀️.

I work across IT and OT environments and outside of work I run a home SOC lab where I build, test and tune detections end to end.

- 🔭 I'm currently working on a home SOC lab: Wazuh, Velociraptor, MISP for threat intelligence, DFIR-IRIS for case management, Action1 for automated patching, and developing open source tools for Private Investigators
- 🧪 I'm currently building an isolated **malware detonation range** to practice incident response on real samples and publish the write-ups and detections
- 🌱 I'm currently learning offensive tactics, so I can test my detections against the real thing
- 🚨 I'm currently writing up full incident response reports from exercises I've led as technical lead
- 💬 Ask me about incident response, tuning alerts without creating blind spots, threat hunting, or digital forensics
- 📫 How to reach me: [LinkedIn](https://www.linkedin.com/in/eliza-belcher/)


---

## Home SOC lab series

Write-ups from my lab, with the identifying details removed. Each one covers what I built, how I tested it, and what I'd take into a production SOC.

| Write-up | What it covers |
| --- | --- |
| [Wazuh Alert Tuning: Method and Case Studies](https://github.com/eliza-commit5/Wazuh-Alert-Tuning-Method-and-Case-Studies/blob/main/README.md) | Cutting alert noise without creating blind spots: an evidence-first tuning method, six real investigations, and why total alert volume is the wrong metric |
| DFIR-IRIS Case Management Workflow | High-severity Wazuh alerts now route into a case management platform through a custom integration with evidence from live response attached to every verdict |
| Action1 Automated Patch Management | OS and third-party updates pushed to every Windows, Mac, and Linux endpoint on a daily update ring, with results checked against Wazuh vulnerability detection |
| [MISP Threat Intelligence Pipeline](https://github.com/eliza-commit5/MISP-Threat-Intelligence-Pipeline) | Public threat feeds matched against live DNS lookups, network connections and file hashes in Wazuh, with MISP context added before the alert reaches my phone. Microsoft Defender detections follow the same path |
| [Incident Response Case Reports - Technical Lead](https://github.com/eliza-commit5/Incident-Response-Case-Reports/blob/main/README.md) | Full IR reports from exercises I led as technical lead: timelines, scope, decision logs, root cause, ATT&CK mapping and lessons learned, including what I missed. Fictional organizations and data |

**Lab stack:** Wazuh (SIEM/XDR) · Sysmon · Microsoft Defender · Velociraptor (live response and hunting) · MISP (threat intelligence) · DFIR-IRIS (case management) · deception tokens · Docker on Ubuntu Server

How the lab fits together so far

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#1f4e79", "primaryTextColor": "#ffffff", "primaryBorderColor": "#6cb6ff", "lineColor": "#4a90d9", "clusterBkg": "#13263a", "clusterBorder": "#3b6ea5", "titleColor": "#cfe6ff", "edgeLabelBackground": "#13263a", "textColor": "#cfe6ff"}, "flowchart": {"curve": "step"}}}%%
flowchart LR
    TOKENS["Deception tokens<br/>fake keys, files and<br/>command traps"]
    ACTION1["Action1 (cloud)<br/>OS + third-party<br/>patching"]
    FEEDS["Public threat feeds<br/>bad IPs, domains<br/>and file hashes"]
    CANARY["Canary alerts<br/>sent off-box"]

    subgraph WIN["Windows endpoints (4)"]
        A1AGENT["Action1 agent"]
        VCLIENT["Velociraptor client"]
        SYSMON["Sysmon, Defender +<br/>Wazuh agent"]
    end

    subgraph CTI["Threat intel server (Ubuntu, Docker)"]
        MISP["MISP<br/>indicators and context"]
    end

    subgraph SIEM["SIEM server (Ubuntu, Docker)"]
        VSERVER["Velociraptor server<br/>live response and hunts"]
        WAZUH["Wazuh manager<br/>detections, tuning,<br/>intel matching,<br/>vulnerability management"]
        HEART["Heartbeat<br/>checks Wazuh<br/>every 5 min"]
    end

    subgraph CASE["Case management server (Ubuntu, Docker)"]
        IRIS["DFIR-IRIS<br/>alert queue and cases"]
    end

    DISCORD["Discord<br/>level 10+,<br/>pushed to phone"]
    HEALTH["Health check service<br/>alerts if Wazuh<br/>goes quiet"]

    TOKENS -->|direct| CANARY
    ACTION1 -->|patching| A1AGENT
    FEEDS -->|daily| MISP
    VCLIENT <-->|live response| VSERVER
    SYSMON -->|logs| WAZUH
    MISP <-->|intel| WAZUH
    VSERVER -.->|evidence| IRIS
    WAZUH -->|level 12+| IRIS
    WAZUH -->|level 10+| DISCORD
    HEART --> HEALTH
```

---
### From a bad indicator to an alert on my phone

1. **Collect:** MISP pulls public threat feeds every day. Four times a day, a script copies recent bad IPs, domains and file hashes into Wazuh and filters out known-good services.
2. **Detect:** A PC looks up a domain, connects out, runs a program or downloads a file. Sysmon records it and the Wazuh agent sends it to the SIEM.
3. **Match:** Wazuh checks the domain, IP or file hash against the list. A match on its own is only recorded, not alerted.
4. **Enrich:** A custom integration asks MISP what the indicator is and which report it came from.
5. **Alert:** Wazuh raises a high-severity alert with that context, pushes it to my phone through Discord, and opens it in DFIR-IRIS for triage.

---

## 🚧 Cyber DFIR Range (under construction)

An isolated, single-box enterprise range for detonating real malware and working the full incident response lifecycle: detection, scoping, timeline, containment, root cause. A free 96 GB rack server let it grow into a **self-contained agentic SOC** — an in-range SIEM alerts on the detonation in real time, and an air-gapped local-model agent triages what it sees (read-only; I approve every step). Every detonation becomes a public write-up with ATT&CK mapping, defanged IOCs, and Sigma / KQL / SPL detections.

**Repo:** [Cyber-DFIR-Range-Under-Construction](https://github.com/eliza-commit5/Cyber-DFIR-Range-Under-Construction) · **Status:** Phase 0 (hardware secured — Dell R720xd, 96 GB — architecture redesign in progress)

**Range stack:** Proxmox VE · GOAD-Light (AD) · Windows Server 2022 Core · Windows 10 LTSC · REMnux + INetSim · Security Onion (Suricata · Zeek · Elastic) · Sysmon · Velociraptor · local-model SOC agent — fully air-gapped, no internet after setup

Range architecture

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#1f4e79", "primaryTextColor": "#ffffff", "primaryBorderColor": "#6cb6ff", "lineColor": "#4a90d9", "clusterBkg": "#13263a", "clusterBorder": "#3b6ea5", "titleColor": "#cfe6ff", "edgeLabelBackground": "#13263a", "textColor": "#cfe6ff"}, "flowchart": {"curve": "step"}}}%%
flowchart LR
    DESK["Analyst desktop<br/>Proxmox UI + offline analysis"]

    subgraph HOST["Proxmox VE host · Dell R720xd · 96 GB"]
        MGMT["vmbr0 · management only"]
        subgraph LAB["vmbr1 · isolated lab · no uplink"]
            GW["GW01 · REMnux<br/>INetSim fake internet"]
            DC["DC01 · Server 2022 Core<br/>AD DS + DNS · range.lab"]
            SRV["SRV02 · member server<br/>GOAD-Light"]
            WS["WS01 · Windows 10<br/>Sysmon · detonation target"]
            SO["Security Onion<br/>Suricata · Zeek · Elastic<br/>in-range SIEM + Cases"]
            AGENT["SOC agent<br/>local model · read-only"]
        end
        EVD[("Evidence disk<br/>Velociraptor collection")]
    end

    DESK -->|"HTTPS :8006"| MGMT
    WS -->|"Kerberos / LDAP / DNS"| DC
    SRV --> DC
    WS -->|"HTTP/S + C2 attempts"| GW
    DC -->|"DNS forwarder"| GW
    WS -.->|"Elastic Agent + Sysmon"| SO
    DC -.->|"Elastic Agent + Sysmon"| SO
    SO -.->|"alerts"| AGENT
    WS -.->|"post-detonation"| EVD
    EVD -.->|"read-only export"| DESK
    LAB --x|"no route / no internet"| DESK
```
Detonation + detection workflow

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#1f4e79", "primaryTextColor": "#ffffff", "primaryBorderColor": "#6cb6ff", "lineColor": "#4a90d9", "clusterBkg": "#13263a", "clusterBorder": "#3b6ea5", "titleColor": "#cfe6ff", "edgeLabelBackground": "#13263a", "textColor": "#cfe6ff"}, "flowchart": {"curve": "step"}}}%%
flowchart LR
    A["Clean snapshot"] --> B["Start capture<br/>Security Onion + PCAP"]
    B --> C["Detonate as<br/>domain user"]
    C --> D["Watch live alerts<br/>in Security Onion"]
    D --> E["Collect evidence"]
    E --> F["Roll back<br/>all VMs"]
    F --> G["Agent drafts triage<br/>+ detections (offline)"]
    G --> H["Investigate +<br/>validate"]
    H --> I["Write-up +<br/>detections"]
```
---

## Detection engineering and threat hunting

- **Detections:** Splunk SPL and Microsoft Defender KQL hunting queries, plus custom Wazuh rules mapped to Sysmon events
- **YARA:** rules written from public reporting on APT35
- **Hunts:** NTLM credential leakage through Windows Search, plus other hypothesis-driven hunts
- **Threat intelligence:** sector-focused CTI briefings and a MISP pipeline that matches public threat feeds against live endpoint activity

## Digital forensics

- Disk and file-system analysis: MBR/VBR parsing, deleted file recovery, timestamp analysis
- BitLocker recovery key carving
- Case analysis with Forensic Explorer

---

## Certifications

CFCE (IACIS) · eCTHP · CySA+ · Security+ · eJPT

*Currently working on:* CISSP

**Education:** B.S. Cybersecurity · A.S. Cyber Defense

## Tools

Wazuh · MISP · DFIR-IRIS · Action1 · Splunk · Microsoft Defender XDR · Velociraptor · Sysmon · Security Onion · Suricata · Zeek · Darktrace · Rapid7 InsightIDR · KQL · SPL · Sigma · YARA · Wireshark · Forensic Explorer · Proxmox · REMnux · Docker · Linux
