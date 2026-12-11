# TryHackMe – Sysmon

This folder contains my personal notes and documentation from the **Sysmon** room on TryHackMe.

The room teaches how to use **Sysmon (System Monitor)**, a Microsoft Sysinternals tool, to monitor Windows endpoints, filter event logs, and hunt for malicious activity such as Metasploit, Mimikatz, RATs, persistence, and evasion techniques.

---

## 🛡️ Topics Covered

- What Sysmon is and how it works (a Windows service and a kernel driver)
- Sysmon configuration files:
  - Rule structure (`RuleGroup`, `groupRelation`, `onmatch`, conditions, `name`/`RuleName`)
  - Include vs Exclude approaches
  - The SwiftOnSecurity and ION-Storm configs
- Key Sysmon Event IDs:
  - Process Creation (1), Network Connection (3), Image Loaded (7), CreateRemoteThread (8)
  - RawAccessRead (9), Process Access (10), File Created (11)
  - Registry Events (12/13/14), FileCreateStreamHash (15), DNS Query (22)
- Installing Sysmon with a configuration file
- Filtering events with **Event Viewer** and with **PowerShell** (`Get-WinEvent` + XPath queries)
- Threat hunting with Sysmon:
  - Hunting Metasploit and reverse shells
  - Detecting Mimikatz and LSASS credential dumping
  - Hunting RATs, C2 beacons, and malware back connect ports
  - Hunting persistence (Startup folder and Registry Run keys)
  - Detecting evasion techniques (Alternate Data Streams and process injection)
- Practical investigations:
  - A malicious USB device
  - A payload disguised as an HTML file
  - Fileless persistence (Registry and Alternate Data Streams, Scheduled Tasks)
  - C2 communication with an Empire server

---

## 📂 Contents

- **summary.md** – A detailed summary of the concepts learned, the Sysmon rules and events from each task, the practical investigations, and a reference table of all Sysmon Event IDs.
- **screenshots/** – Supporting screenshots from the room's event logs, including Event Viewer details, PowerShell output, and the Registry Editor (no flags or sensitive data included).

---

## 🎯 Purpose

This documentation is part of my **cybersecurity learning portfolio** and demonstrates:
- Understanding of endpoint monitoring and Windows event logging
- Ability to read, filter, and analyse Sysmon events
- Hands-on threat hunting and log-based investigation skills
- Progress toward Blue Team / SOC-oriented roles

---

## 🔗 Related Rooms
- Windows Event Logs
