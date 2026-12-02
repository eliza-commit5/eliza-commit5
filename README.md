## Hey there 👋

# My name is Eliza

I'm a **Cybersecurity Analyst** focused on building SIEMs, detection engineering, threat intelligence, threat hunting, vulnerability management, and digital forensics. I'm also a licensed Private Investigator in Tennessee where my technical background does a lot of the heavy lifting, especially in the OSINT realm 🧙‍♀️.

I work across IT and OT environments and outside of work I run a home SOC lab where I build, test and tune detections end to end. From raw Sysmon telemetry, to an alert on my phone, to an investigation with evidence and a written verdict.

- 🔭 I'm currently working on a home SOC lab: Wazuh, Velociraptor, DFIR-IRIS for case management, Action1 for automated patching, and developing open source tools for Private Investigators
- 🧪 I'm currently building an isolated **malware detonation range** to practice incident response on real samples and publish the write-ups and detections
- 🌱 I'm currently learning offensive basics (eJPT), so I can test my detections against the real thing
- 💬 Ask me about tuning alerts without creating blind spots, threat hunting, or digital forensics
- 📫 How to reach me: [LinkedIn](https://www.linkedin.com/in/eliza-belcher/)


---

## Home SOC lab series

Write-ups from my lab, with the identifying details removed. Each one covers what I built, how I tested it, and what I'd take into a production SOC.

| Write-up | What it covers |
| --- | --- |
| [Wazuh Alert Tuning: Method and Case Studies](https://github.com/eliza-commit5/Wazuh-Alert-Tuning-Method-and-Case-Studies/blob/main/README.md) | Cutting alert noise without creating blind spots: an evidence-first tuning method, six real investigations, and why total alert volume is the wrong metric |
| DFIR-IRIS Case Management Workflow | High-severity Wazuh alerts now route into a case management platform through a custom integration with evidence from live response attached to every verdict |
| Action1 Automated Patch Management | OS and third-party updates pushed to every Windows, Mac, and Linux endpoint on a daily update ring, with results checked against Wazuh vulnerability detection |

**Lab stack:** Wazuh (SIEM/XDR) · Sysmon · Velociraptor (live response and hunting) · DFIR-IRIS (case management) · deception tokens · Docker on Ubuntu Server

How the lab fits together so far

```mermaid
flowchart LR
    subgraph EP["Windows endpoints (4)"]
        S["Sysmon + Wazuh agent"]
        VC["Velociraptor client"]
        A1["Action1 agent"]
    end
    subgraph SIEM["SIEM server (Ubuntu, Docker)"]
        W["Wazuh manager<br/>detections, tuning,<br/>vulnerability management"]
        V["Velociraptor server<br/>live response and hunts"]
        H["Heartbeat<br/>checks Wazuh every 5 min"]
    end
    subgraph CM["Case management server (Ubuntu, Docker)"]
        I["DFIR-IRIS<br/>alert queue and cases"]
    end
    P["Action1 (cloud)<br/>OS + third-party patching"]
    D["Discord<br/>level 10+, pushed to phone"]
    HC["Health check service<br/>alerts if Wazuh goes quiet"]
    T["Deception tokens<br/>fake keys, files and command traps"]
    CA["Canary alerts<br/>sent off-box"]

    S -->|logs| W
    VC <-->|live response| V
    W -->|level 10+| D
    W -->|level 12+| I
    V -.->|evidence| I
    H --> HC
    T -->|direct, off-box| CA
    P -->|daily patching| A1
```

---

## 🚧 Cyber DFIR Range (under construction)

An isolated, single-box enterprise range for detonating real malware and working the full incident response lifecycle: detection, scoping, timeline, containment, root cause. Every detonation becomes a public write-up with ATT&CK mapping, defanged IOCs, and Sigma / KQL / SPL detections.

**Repo:** [Cyber-DFIR-Range-Under-Construction](https://github.com/eliza-commit5/Cyber-DFIR-Range-Under-Construction) · **Status:** Phase 0 (hardware & architecture prep)

**Range stack:** Proxmox VE · Windows Server 2022 Core (AD DS) · Windows 10 LTSC · REMnux + INetSim · Sysmon · Velociraptor offline collection

Range architecture

```mermaid
flowchart LR
    DESK["Analyst desktop<br/>Proxmox UI + offline analysis"]

    subgraph HOST["Proxmox VE host"]
        MGMT["vmbr0 · management only"]
        subgraph LAB["vmbr1 · isolated lab · no uplink"]
            GW["GW01 · REMnux<br/>INetSim fake internet"]
            DC["DC01 · Server 2022 Core<br/>AD DS + DNS · range.lab"]
            WS["WS01 · Windows 10<br/>Sysmon · detonation target"]
        end
        EVD[("Evidence disk<br/>Velociraptor collection")]
        CAP["Host packet capture<br/>on vmbr1"]
    end

    DESK -->|"HTTPS :8006"| MGMT
    WS -->|"Kerberos / LDAP / DNS"| DC
    WS -->|"HTTP/S + C2 attempts"| GW
    DC -->|"DNS forwarder"| GW
    WS -.->|"post-detonation"| EVD
    LAB -.-> CAP
    EVD -.->|"read-only export"| DESK
    CAP -.->|"PCAP"| DESK
    LAB --x|"no route"| DESK
```

Detonation workflow

```mermaid
flowchart LR
    A["Clean snapshot"] --> B["Start capture"]
    B --> C["Detonate as<br/>domain user"]
    C --> D["Collect evidence"]
    D --> E["Shut down +<br/>extract via host"]
    E --> F["Roll back<br/>all VMs"]
    F --> G["Investigate"]
    G --> H["Write-up +<br/>detections"]
```

---

## Detection engineering and threat hunting

- **Detections:** Splunk SPL and Microsoft Defender KQL hunting queries
- **YARA:** rules written from public reporting on APT35
- **Hunts:** NTLM credential leakage through Windows Search, plus other hypothesis-driven hunts
- **Threat intelligence:** sector-focused CTI briefings

## Digital forensics

- Disk and file-system analysis: MBR/VBR parsing, deleted file recovery, timestamp analysis
- BitLocker recovery key carving
- Case analysis with Forensic Explorer

---

## Certifications

CFCE (IACIS) · eCTHP · CySA+ · Security+

*Currently working on:* eJPT

**Education:** B.S. Cybersecurity · A.S. Cyber Defense

## Tools

Wazuh · DFIR-IRIS · Action1 · Splunk · Microsoft Defender XDR · Velociraptor · Sysmon · Darktrace · Rapid7 InsightIDR · KQL · SPL · YARA · Wireshark · Forensic Explorer · Proxmox · REMnux · Docker · Linux
