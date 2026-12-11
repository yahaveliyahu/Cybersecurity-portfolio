# Sysmon – Summary

## Overview
In this room, I learned how to use **Sysmon (System Monitor)** to monitor Windows endpoints and hunt for malicious activity.
I learned how Sysmon works, how its configuration files decide what gets logged, and how to filter the logs with **Event Viewer** and **PowerShell (`Get-WinEvent` + XPath)**.

I then used these skills to hunt real attack techniques in event logs: **Metasploit**, **Mimikatz**, **RATs and C2 beacons**, **persistence**, and **evasion techniques** (Alternate Data Streams and process injection).
The room ended with four practical investigations, where I traced attacks from a malicious USB device all the way to an **Empire C2** server.

The main idea of the room: attackers can change how their tools *look*, but not what they *do*. Sysmon lets a defender detect the **behaviour**.

---

## Introduction
Sysmon is a free tool from the **Microsoft Sysinternals** suite. Sysinternals is a collection of Windows tools for monitoring and troubleshooting, such as Process Explorer, Process Monitor, Autoruns, TCPView, PsExec, Strings, and Sysmon.

Sysmon is similar to the regular **Windows Event Logs**, but it records much more detail and gives granular control over what is logged.

---

## Sysmon Overview

### What Sysmon Is
Sysmon is a **Windows service** plus a **device driver**. Once installed, it stays active across reboots and writes detailed events to the Windows Event Log, such as process creation, network connections, file creation, and registry changes.

In a real organisation, Sysmon events are usually forwarded to a **SIEM** (for example Splunk, Microsoft Sentinel, or Elastic), which collects logs from all machines and lets analysts search them and create alerts. In this room, I viewed the events directly on the endpoint.

Sysmon events are stored in:
```
Applications and Services Logs/Microsoft/Windows/Sysmon/Operational
```

### The Configuration File
Sysmon needs an **XML configuration file** that tells it which events to log and which to ignore.
The same `Sysmon.exe` binary behaves very differently depending on the config file.

Two well-known public configs were used in the room:
- **SwiftOnSecurity sysmon-config** – the most popular baseline config. It is built mainly on **exclude** rules (log almost everything, filter out known noise) and is full of comments that explain each rule.
- **ION-Storm sysmon-config** – a **fork** (an independent copy that was developed further) of the SwiftOnSecurity config. It uses many **include** rules to hunt for specific attack techniques (a more "proactive" approach).

### Include vs Exclude
| | **Exclude** | **Include** |
|---|---|---|
| Default | Log everything | Log nothing |
| Rule meaning | Drop what matches | Keep only what matches |
| Advantage | Hard to miss new or unknown attacks | Less noise, every event is interesting |
| Disadvantage | More noise and higher SIEM cost | Anything not predicted is never logged |

Both approaches can miss attacks: with **exclude** an attack may be buried in noise, and with **include** it may never be recorded. Many organisations combine them, for example exclude for process creation and include for high-volume events such as network connections.

### Anatomy of a Rule (Event ID 1 example)
```xml
<RuleGroup name="" groupRelation="or">
    <ProcessCreate onmatch="exclude">
        <CommandLine condition="is">C:\Windows\system32\svchost.exe -k appmodel -p -s camsvc</CommandLine>
    </ProcessCreate>
</RuleGroup>
```
- **`RuleGroup`** – a wrapper for a group of conditions.
- **`groupRelation`** – how the conditions inside are combined: `or` (one condition is enough) or `and` (all conditions must match). This matters when there are several conditions on **different fields**. Two conditions on the **same field** (for example two `DestinationPort` values) must use `or`, because one event has only one value in that field.
- **The event tag** (`ProcessCreate`, `NetworkConnect`, ...) – every tag maps to a fixed Event ID defined by Sysmon itself (for example `NetworkConnect` = Event ID 3). The full mapping can be printed with `Sysmon.exe -s`, which prints the schema.
- **`onmatch`** – `include` keeps what matches, `exclude` drops what matches.
- **`condition`** – how to compare: `is` (exact match), `contains`, `begin with`, `end with`, and `image`. The condition `image` compares only the **file name at the end of the path** (for example `lsass.exe` matches `C:\Windows\System32\lsass.exe`).
- **`name`** – a label that is copied into the **`RuleName`** field of the logged event (for example `name="Alert,Metasploit"` or a MITRE ATT&CK ID such as `T1484`). It helps analysts and the SIEM understand why the event was logged, but it does **not** affect the matching.

**Include and exclude together:** when both exist for the same Event ID, an event is logged only if it **matches the include AND does not match the exclude**. The exclude always wins, and the order in which the rules are written in the file does not matter.

### The Event IDs Covered in This Task

**Event ID 1 – Process Creation** (`ProcessCreate`)

```xml
	<ProcessCreate onmatch="exclude">
	 	<CommandLine condition="is">C:\Windows\system32\svchost.exe -k appmodel -p -s camsvc</CommandLine>
```

Logs every new process with its `Image` (the executable path) and `CommandLine` (Where the commands and parameters are recorded).
Used to find known malicious tools and **Masquerading** (malware named like a legitimate process, for example `scvhost.exe` instead of `svchost.exe`).
The example rule excludes one specific, legitimate `svchost.exe` instance: `svchost` (Service Host) runs Windows services, `-k appmodel` is the service group, `-p` enables process mitigation policies, and `-s camsvc` runs only the Capability Access Manager service (the service that controls app access to the camera and microphone).
Note: the course says this rule excludes `svchost.exe`, but it only excludes **this exact command line**. Every other `svchost.exe` instance is still logged. A specific exclude is safer, because a broad one could hide malware that pretends to be `svchost.exe`.

**Event ID 3 – Network Connection** (`NetworkConnect`)

```xml
<NetworkConnect onmatch="include">
	 	<Image condition="image">nmap.exe</Image>
	 	<DestinationPort name="Alert,Metasploit" condition="is">4444</DestinationPort>
```

Logs connections created by processes on the machine: `Image`, source and destination IP, ports, hostname, and `Initiated` (who started the connection).
The example rule includes connections made by **`nmap.exe`** (a network scanner used for reconnaissance) **or** to destination port **4444** (the default Metasploit listener port).
Corrections to the course text: the rule does not detect "files transmitted over open ports" or "open ports". It logs **connections created by nmap.exe** and **connections whose destination port is 4444**.
Weakness: renaming `nmap.exe` or choosing a different port (for example 443) bypasses the rule.

**Event ID 7 – Image Loaded** (`ImageLoad`)

```xml
<ImageLoad onmatch="include">
	 	<ImageLoaded condition="contains">\Temp\</ImageLoaded>
```

Logs every DLL loaded by a process. A **DLL** is a library of code that programs load at runtime, and the code runs inside the process that loaded it.
It helps detect:
- **DLL Injection** – forcing another process to load a malicious DLL.
- **DLL Hijacking** – placing a malicious DLL with the name of a legitimate one in a folder that Windows searches first (the **DLL Search Order**). A related variant is **DLL Side-Loading**.

This event creates a **very high system load**, because every process loads dozens of DLLs, so it is used with focused include rules. The example logs DLLs loaded from a path containing `\Temp\`, because legitimate programs rarely load DLLs from Temp folders, and any user can write there.
Useful fields: `Signed` and `Signature` (whether the DLL has a valid **digital signature** and who signed it).

**Event ID 8 – CreateRemoteThread** (`CreateRemoteThread`)

```xml
<CreateRemoteThread onmatch="include">
	 	<StartAddress name="Alert,Cobalt Strike" condition="end with">0B80</StartAddress>
	 	<SourceImage condition="contains">\</SourceImage>
```

Logs a process creating a **thread inside another process**. This is a classic **Process Injection** method: the malicious code then runs disguised as a legitimate process.
Fields: `SourceImage` (the injector), `TargetImage` (the victim), `StartAddress`, `StartModule`, `StartFunction`.
- The rule `StartAddress end with 0B80` detects the default **Cobalt Strike Beacon**. **ASLR** (Address Space Layout Randomization) randomises only the base address, and base addresses are always "round", so the code offset keeps the last digits of the address constant.

**Event ID 11 – File Created** (`FileCreate`)

```xml
<FileCreate onmatch="include">
	 	<TargetFilename name="Alert,Ransomware" condition="contains">HELP_TO_SAVE_FILES</TargetFilename>
```

Logs files that are created or overwritten (`TargetFilename`, `Image`).
The example detects **ransomware**: ransomware encrypts files and leaves a **ransom note** with a fixed name (here `HELP_TO_SAVE_FILES`) in every folder it encrypted. The alert cannot save the encrypted machine, but it allows the SOC to **isolate** it before the ransomware spreads to other machines and network shares.
I also learned other ransomware signs: deletion of **Shadow Copies** (`vssadmin delete shadows /all /quiet`, visible in Event ID 1), mass file renaming with new extensions, and ransomware types (crypto, locker, double extortion, RaaS, and wipers disguised as ransomware).
Note: "signatures" in the course text here means known patterns such as file names, not digital signatures.

**Event ID 12 / 13 / 14 – Registry Event** (`RegistryEvent`)

```xml
<RegistryEvent onmatch="include">
	 	<TargetObject name="T1484" condition="contains">Windows\System\Scripts</TargetObject>
```

One config tag covers three Event IDs: **12** = create or delete a key or value, **13** = set a value, **14** = rename. The `EventType` field (`CreateKey`, `DeleteKey`, `SetValue`, `RenameKey`) can be used to target only one of them.
Fields: `TargetObject` (the full registry path), `Details` (the data written, in Event ID 13), and `Image`.
The **Registry** is the Windows settings database. `HKLM` holds machine-wide settings and `HKCU` holds settings of the current user. A **hive** is a part of the Registry stored as a file on disk, for example `SAM`, `SYSTEM`, `SOFTWARE`, `SECURITY`, and `NTUSER.DAT`.
Malicious uses: **persistence** (for example `Run` keys) and **credential abuse** (for example setting `WDigest\UseLogonCredential = 1`, which makes Windows keep plaintext passwords in LSASS memory).
The example rule (`Windows\System\Scripts`, tagged **T1484 – Domain Policy Modification**) detects changes to **Group Policy scripts**, which run automatically at startup, shutdown, logon, and logoff, possibly on every machine in the domain.
Note: the Registry has **keys**, not directories, and the script files themselves are on disk. The Registry only stores which script runs.

**Event ID 15 – FileCreateStreamHash** (`FileCreateStreamHash`)

```xml
<FileCreateStreamHash onmatch="include">
	 	<TargetFilename condition="end with">.hta</TargetFilename>
```
  
Logs the creation of an **Alternate Data Stream (ADS)** and records a **hash** of the content (explained in detail in the Detecting Evasion Techniques task).
In the example, `end with .hta` matches files ending with `.hta`. **HTA** (HTML Application) is an HTML file that runs as a program through `mshta.exe`, **without a sandbox**, with the user's full permissions, which makes it a common phishing payload.

**Event ID 22 – DNS Event** (`DnsQuery`)

```xml
<DnsQuery onmatch="exclude">
	 	<QueryName condition="end with">.microsoft.com</QueryName>
```

Logs every DNS query (`QueryName`, `QueryResults`, `Image`). Unlike DNS server logs, Sysmon shows **which process** made the query.
Because it is very noisy, the common approach is **exclude**: remove trusted domains, then look for anomalies. The example excludes names that end with `.microsoft.com`. The leading dot prevents a bypass such as `evilmicrosoft.com`.
DNS anomalies to look for:
- **DGA** – random-looking domain names generated by an algorithm.
- **DNS Tunneling** – data hidden inside very long subdomains.
- **Beaconing** – repeated queries at regular intervals.

Limitations: every exclude is a **blind spot**, and queries that bypass the Windows DNS client (for example **DNS over HTTPS**) are not logged.

---

## Sysmon Event ID Reference Table

| Event ID | Config tag | What it logs | Key fields | What to hunt for | Volume / typical approach |
|---|---|---|---|---|---|
| 1 | `ProcessCreate` | Process creation | `Image`, `CommandLine`, `ParentImage`, `ParentCommandLine`, `User`, `Hashes`, `ProcessGuid`, `ParentProcessGuid` | Programs running from Temp/Downloads, masquerading, LOLBins (`mshta`, `rundll32` with no parameters), `powershell -enc`, `vssadmin delete shadows` | Medium–high / exclude | 
| 3 | `NetworkConnect` | Network connection | `Image`, `Protocol`, `Initiated`, `SourceIp`, `DestinationIp`, `DestinationHostname`, `DestinationPort` | Reverse shells and C2 (port 4444, back connect ports), processes that should not use the network (Notepad, mshta) | Very high / include |
| 5 | `ProcessTerminate` | Process terminated | `Image`, `ProcessGuid`, `ProcessId` | How long a process ran, processes that exit right after a suspicious action | High / include or off |
| 6 | `DriverLoad` | Driver loaded into the kernel | `ImageLoaded`, `Hashes`, `Signed`, `Signature`, `SignatureStatus` | Unsigned or badly signed drivers, rootkits | Low / exclude |
| 7 | `ImageLoad` | DLL loaded by a process | `Image`, `ImageLoaded`, `Hashes`, `Signed`, `Signature` | DLL injection, DLL hijacking, DLLs from Temp, unsigned DLLs | Very high, heavy system load / include |
| 8 | `CreateRemoteThread` | Thread created inside another process | `SourceImage`, `TargetImage`, `NewThreadId`, `StartAddress`, `StartModule`, `StartFunction` | Process injection: empty `StartModule`, "round" address, address ending in `0B80` (Cobalt Strike) | Low / exclude |
| 9 | `RawAccessRead` | Raw disk read, bypassing the file system | `Image`, `Device` | Copying locked files (SAM, `NTDS.dit`) | Low / exclude |
| 10 | `ProcessAccess` | Process opened access to another process | `SourceImage`, `TargetImage`, `GrantedAccess`, `CallTrace` | Credential dumping (access to `lsass.exe`, `GrantedAccess` such as `0x1010`), `UNKNOWN` in CallTrace | Very high / include |
| 11 | `FileCreate` | File created or overwritten | `Image`, `TargetFilename`, `CreationUtcTime` | Ransom notes, files in the Startup folder, executables in Temp, LSASS dump files | High / include |
| 12 | `RegistryEvent` | Registry key or value created or deleted | `EventType`, `Image`, `TargetObject` | Persistence keys being created | Very high / include |
| 13 | `RegistryEvent` | Registry value set | `EventType`, `Image`, `TargetObject`, `Details` | Values in `Run` keys, WDigest enabled, Group Policy scripts | Very high / include |
| 14 | `RegistryEvent` | Registry key or value renamed | `EventType`, `Image`, `TargetObject`, `NewName` | Hiding changes by renaming | Low / include |
| 15 | `FileCreateStreamHash` | Alternate Data Stream created | `Image`, `TargetFilename`, `Hash`, `Contents` | Hidden ADS (stream name other than `Zone.Identifier`), downloads (Mark of the Web) | Medium / include |
| 17 | `PipeEvent` | Named pipe created | `Image`, `PipeName` | Known pipe names of attack tools (e.g. Cobalt Strike) | Medium / include |
| 18 | `PipeEvent` | Named pipe connected | `Image`, `PipeName` | Lateral movement over pipes (e.g. PsExec) | Medium / include |
| 19 | `WmiEvent` | WMI filter (a condition) | `Operation`, `User`, `Name`, `Query` | WMI persistence: "when something happens..." | Low / all events |
| 20 | `WmiEvent` | WMI consumer (an action) | `Operation`, `User`, `Name`, `Type`, `Destination` | "...run the malware" | Low / all events |
| 21 | `WmiEvent` | WMI binding (filter linked to consumer) | `Operation`, `User`, `Consumer`, `Filter` | Completing a WMI persistence mechanism | Low / all events |
| 22 | `DnsQuery` | DNS query | `Image`, `QueryName`, `QueryStatus`, `QueryResults` | DGA, DNS tunneling, beaconing, C2 domains | Very high / exclude |
| 255 | none | Internal Sysmon error | `ID`, `Description` | Sysmon not working properly, events possibly missing | Very low / always logged |

**Terms from the table:**
- **Volume** shows how many events appear on a normal machine, which usually decides between include and exclude.
- **Rootkit** – malware installed as a kernel driver that hides processes, files, and connections.
- **Named Pipe** – a named channel for communication between processes, locally or across the network.
- **WMI** (Windows Management Instrumentation) – a built-in management system that can define "when X happens, do Y". Filter = the condition, Consumer = the action, Binding = the link between them.
- **Shredding** – overwriting a file before deleting it, so it cannot be recovered.
- **255** cannot be filtered, because they concern Sysmon itself.

---

## Installing and Preparing Sysmon
Sysmon can be downloaded as a single binary, as part of the full **Sysinternals Suite**, or with the PowerShell command `Download-SysInternalsTools C:\Sysinternals`.

Installation (from an **Administrator** prompt):
```
Sysmon.exe -accepteula -i ..\Configurations\swift.xml
```
- `-accepteula` – accepts the End User License Agreement automatically (useful for silent installation on many machines).
- `-i` – install, using the config file that follows.
- `..\Configurations\swift.xml` – a **relative path**: `..` goes up one folder, to the SwiftOnSecurity config.

What the output showed:
- **Schema version** – the config was written for schema 4.10, and the installed Sysmon supports 4.40. Older schemas are accepted, but a newer schema than the binary supports would fail.
- **Configuration file validated** – the XML is valid.
- **Sysmon installed / SysmonDrv installed** – Sysmon has two parts: **SysmonDrv**, a driver that runs in the **kernel** and collects events at the lowest level, and the **Sysmon service**, which filters events according to the config and writes them to the Event Log.

---

## Cutting out the Noise

### Sysmon "Best Practices"
- **Exclude > Include** – prioritise excluding known noise, so crucial events are not missed.
- **The CLI gives more control** – `Get-WinEvent` and `wevtutil.exe` allow more granular filtering than the GUI.

### Filtering in Event Viewer
- Open a saved log: **Action → Open Saved Log...** (`.evtx` is the Windows event log file format).
- Filter: **Filter Current Log...**, mainly by Event ID. Several IDs can be separated by commas (for example `12,13`).
- The **Date and Time** column shows **local time**. The **UTC** time appears only in the **Details** tab (`UtcTime` field). UTC is the global reference time, which SOC teams use to build one timeline from machines in different time zones.
- **Friendly View** shows the fields as a tree, and **XML View** shows the raw XML.

### Filtering with PowerShell and XPath
Every event is stored as XML:
```
Event
├── System
│   └── EventID = 3
└── EventData
    ├── Data (Name="Image")
    └── Data (Name="DestinationPort") = 4444
```
**XPath** navigates this structure like a folder path:
- Filter by Event ID: `*/System/EventID=<ID>`
- Filter by field name: `*/EventData/Data[@Name="<Name>"]`
- Filter by data: `*/EventData/Data=<Data>`

In XPath, `*` means any element, `/` means "go inside", `[ ]` is a condition, and `@` marks an attribute.

```powershell
Get-WinEvent -Path <Path to Log> -FilterXPath '*/System/EventID=3 and */EventData/Data[@Name="DestinationPort"] and */EventData/Data=4444'
```
- `Get-WinEvent` – a PowerShell cmdlet that reads Windows event logs.
- `-Path` – reads a saved log file instead of the live log.
- `-FilterXPath` – returns only events that match the query.

**An important detail I learned:** in this query, the second and third conditions are **not linked**. The second only checks that a `DestinationPort` field exists, and the third matches **any** field equal to 4444 (for example `SourcePort`). The precise form is:
```
*/EventData/Data[@Name="DestinationPort"]=4444
```

Useful additions:
- `| Format-List` – shows every field without truncation (the `Message` column is cut with `...` in the table view).
- `-Oldest` – returns events from oldest to newest (the default is newest first).
- `| Measure-Object` – counts the results. The other output rows (`Average`, `Sum`, `Maximum`, `Minimum`) stay empty unless `-Property` and the matching switches are used.

<img width="937" height="182" alt="Measure Object" src="https://github.com/user-attachments/assets/f03b0d20-e4c9-4432-8c63-fc3749e0e8cc" />

---

## Hunting Metasploit
**Metasploit** is an exploitation framework for penetration testing and red teams.
- **Exploit** – code that abuses a vulnerability.
- **Payload** – the code that runs after the exploit succeeds.
- **Meterpreter** – Metasploit's advanced payload. It runs **in memory**, uses **encrypted** communication, and offers commands such as `sysinfo`, `getuid`, `hashdump`, `screenshot`, `upload`/`download`, and `migrate` (moving into another process through injection).
- **MSFVenom** – the Metasploit tool that generates standalone payload files.

"Connect back" means a **Reverse Shell**: the victim connects **out** to the attacker's **listener**, because firewalls usually block incoming connections but allow outgoing ones.

Hunting rule (modified ION-Storm config):
```xml
<NetworkConnect onmatch="include">
    <DestinationPort condition="is">4444</DestinationPort>
    <DestinationPort condition="is">5555</DestinationPort>
</NetworkConnect>
```
Port **4444** is the Metasploit default, and **5555** is a common alternative (it is also the default port of Android ADB (It is a Google command-line tool that allows you to communicate with an Android device from your computer), so it can appear legitimately).

The same method also applies to **RATs** (Remote Access Trojans) and **C2 beacons**:
- A **beacon** is malware that wakes up periodically and asks the C2 server for commands.
- **Jitter** is randomness added to the interval, so the pattern is harder to detect.

---

## Detecting Mimikatz
**LSASS** (`lsass.exe`, in `C:\Windows\System32\`) handles authentication on Windows. Because of **SSO** (Single Sign-On), it keeps credential material **in memory**: NTLM hashes, Kerberos tickets, and sometimes plaintext passwords (when WDigest is enabled). This includes the credentials of administrators who logged on to the machine.
- **SAM** – the hive on disk with the hashes of **local** users.
- **NTDS.dit** – the file on the Domain Controller with the hashes of **all domain users**.

**Mimikatz** is an open-source tool that extracts credentials from LSASS and SAM, and supports Pass-the-Hash, Pass-the-Ticket, and Golden Ticket attacks. It needs **administrator rights** (for example `privilege::debug` followed by `sekurlsa::logonpasswords`). In MITRE ATT&CK, LSASS credential dumping is **T1003.001**, and Mimikatz itself is software **S0002**.

Antivirus knows Mimikatz well, but attackers bypass signatures with:
- **Obfuscation** – changing how the code looks without changing what it does (string splitting, Base64 encoding, packers, recompiling the open-source code).
- **Droppers** – innocent-looking programs that carry a hidden payload and "drop" it onto the machine. A **downloader** is similar but fetches the payload from the internet.

### Detection Rules
- Simple: `FileCreate` with `TargetFileName contains mimikatz` (easy to bypass by renaming the file).
- Behaviour-based: **Event ID 10 – ProcessAccess**, which logs a process opening a **handle** to another process:
```xml
<ProcessAccess onmatch="exclude">
    <SourceImage condition="image">svchost.exe</SourceImage>
</ProcessAccess>
<ProcessAccess onmatch="include">
    <TargetImage condition="image">lsass.exe</TargetImage>
</ProcessAccess>
```
The include keeps every access **to** `lsass.exe` (it checks `TargetImage`). The exclude drops accesses made **by** `svchost.exe` (it checks `SourceImage`), because svchost accesses LSASS constantly as part of normal Windows work.
**Weakness:** `condition="image"` checks only the file name, so a fake `svchost.exe` running from Downloads would also be excluded. An exclude with the **full path** (`condition="is"`) closes this gap.

### The Mimikatz Event 
<img width="954" height="417" alt="Detecting Mimikatz" src="https://github.com/user-attachments/assets/db856062-40cf-48a7-8212-7db50445d2b1" />

- `SourceImage`: The process that requested access. In this case: C:\Users\THM-Threat\Downloads\mimikatz.exe. Both the name (Mimikatz, with no attempt at disguise) and the location (the Downloads folder, rather than an installation directory like Program Files) are red flags. 
- `TargetImage`: The process that was accessed. In this case: C:\Windows\system32\lsass.exe—the legitimate LSASS, located in its proper path. This is the process that holds user authentication credentials in memory.
- `GrantedAccess` (0x1010): What exactly did Mimikatz request?
Background: In Windows, a process cannot simply access another process. It must first request access, specifying the actions it intends to perform. If Windows grants the request, the process receives a "handle"—essentially an "entry pass" to the target process—which permits only the authorized actions.
GrantedAccess shows which permissions were granted to that handle.

**Why 0x1010?** Every permission in Windows has a fixed numerical value. When requesting multiple permissions together, the values ​​are added up. The number is expressed in hexadecimal. 

```
  0x1000   PROCESS_QUERY_LIMITED_INFORMATION   ←  Obtain basic information about the process (for example, its name and start time)
+ 0x0010   PROCESS_VM_READ                     ←  Read the memory of the process (the dangerous one: this is how Mimikatz reads LSASS)
  ------
  0x1010                                       ←  Both permissions together: a known Mimikatz pattern
```

- `CallTrace` (How the request was created): the chain of function calls that led to the request.
The format: Each entry is structured as follows: file+offset—for example, `mimikatz.exe+bcbda`:
The file: The EXE or DLL containing the function.
The offset: The distance from the beginning of the file in memory—that is, the location of the function within the file.
Here it clearly shows `mimikatz.exe`. An `UNKNOWN` entry would mean code running from memory with no file behind it, which is a strong sign of injected code.
- `SourceProcessGUID` Why a PID Isn't Enough:\
A PID (Process ID) is a number assigned by Windows to a running process. The issue is that when a process terminates, Windows recycles the number and assigns it to a different process. In a log spanning several hours, the same PID might appear for multiple, distinct processes.\
A GUID (Globally Unique Identifier) ​​is an identifier assigned by Sysmon to each process; it is guaranteed to be unique and never repeats.
Use Case: Linking events associated with the same process. For example, you can look up the GUID for Mimikatz within Event ID 1 (where it appears in the `ProcessGuid` field) to determine when it was executed, who launched it (`ParentImage`), and the command line used.

Detection with PowerShell:
```powershell
Get-WinEvent -Path <Path to Log> -FilterXPath '*/System/EventID=10 and */EventData/Data[@Name="TargetImage"] and */EventData/Data="C:\Windows\system32\lsass.exe"'
```
The command searches the process access event log (Event ID 10) for entries containing the path to LSASS. Here are the differences compared to the Sysmon rule:
|  | Sysmon Configuration Rule | PowerShell Command |
|---|---|---|
| When | During event collection | On an already recorded log |
| What does he determine? | Determines what gets written to the log | Determines what to display from the existing log |
| svchost | There is an exclude that filters it out | There is no filtering, so svchost accesses will also be returned |
| Comparison | `condition="image"`: Filename only (`lsass.exe`) | Full path (`C:\Windows\system32\lsass.exe`) |

In other words: if the Sysmon rule did not record an event, the command will not find it, because it does not exist in the log.

Defenses Against Credential Extraction from LSASS
1. LSA Protection - A setting that runs LSASS as a "Protected Process Light" (PPL). A protected process is one whose memory cannot be read—even by software with administrative privileges—unless that software is signed and approved by Microsoft. Consequently, if Mimikatz attempts to request `PROCESS_VM_READ` access, the request will be denied.
2. Credential Guard - A mechanism that moves sensitive authentication credentials out of LSASS and into an isolated virtual environment—essentially a "separate, miniature computer" running within the host machine, which the standard operating system cannot access (Virtualization-Based Security). Even if an attacker manages to read the memory of LSASS, the hashes simply are not there.
3. Disabling WDigest - When WDigest is enabled (`UseLogonCredential = 1`), Windows stores passwords in plaintext within the LSASS memory. When it is disabled, Mimikatz will, at most, find hashes rather than the actual passwords.

---

## Hunting Malware
**RATs** (Remote Access Trojans) give the attacker full remote control: running commands, transferring files, taking screenshots, and keylogging. Examples from the room: **Xeexe** and **Quasar**; other well-known examples are njRAT and DarkComet.

Legitimate remote administration tools such as **TeamViewer** and **AnyDesk** do similar things technically and are also abused (for example in tech support scams), because they are signed and connect to trusted vendor servers.

### Hypothesis-Based Hunting
Threat hunting is proactive searching that assumes the network is already breached (**Assume Breach**). **Hypothesis-based hunting** starts from a specific, testable guess about attacker behaviour, for example "an attacker is dumping (Copy the entire memory of something out, to a file or to the screen) LSASS". The process:
1. Form the hypothesis.
2. Define what it would look like in the logs.
3. Search.
4. Analyse the results.
5. Conclude (confirmed or refuted).
6. Turn the findings into a permanent detection rule.

Other hunting approaches: **IOC-based** (searching for known hashes, IPs, and domains) and **data-driven / anomaly-based** (searching the data for outliers).

### Back Connect Ports
The **Malware Back Connect Ports** spreadsheet lists destination ports that malware uses to connect back to the attacker. Its columns:
- `Level` – high, medium, or low suspicion.
- `False Positive Condition` – legitimate uses of the port.
- `Positive Condition` – the malware known to use it.
- Links to **Hybrid Analysis** (an online sandbox) and **SpeedGuide** (a port database).

Examples: 4444 = Metasploit, 1604 = DarkComet RAT (but also the Citrix ICA Browser), 1034 = various trojans (but also the old ActiveSync).

ION-Storm rule:
```xml
<NetworkConnect onmatch="include">
    <DestinationPort condition="is">1034</DestinationPort>
    <DestinationPort condition="is">1604</DestinationPort>
</NetworkConnect>
<NetworkConnect onmatch="exclude">
    <Image condition="image">OneDrive.exe</Image>
</NetworkConnect>
```
This logs connections to ports 1034 and 1604, except those made by a process named `OneDrive.exe`. Like the svchost rule, a fake `OneDrive.exe` would also be excluded.

**Port 53 warning:** the ION-Storm config excludes port **53** (DNS) to reduce noise. Attackers use port 53 exactly because firewalls allow it, so a reverse shell on port 53 would not appear in Event ID 3 (excluded) or in Event ID 22 (it is not a real DNS query). Never use a config blindly.

### The RAT Event
<img width="535" height="495" alt="Hunting Malware" src="https://github.com/user-attachments/assets/b776ebe0-52ac-4f71-add2-bf90b81622f1" />

`bigbadrat.exe` ran from `Downloads` as `THM\THM-Threat` on **`THM-SOC-DC01.thm.soc`**. The name suggests a **Domain Controller**, the server that runs Active Directory and holds `NTDS.dit`, which is the most sensitive server in a domain.

The RAT made an **outgoing** TCP connection (`Initiated: true`) from `10.10.98.207` to `10.13.4.34` on port **8080**. The destination hostname `ip-10-13-4-34.eu-west-1.compute.internal` is an internal AWS name.

Port 8080 is a common legitimate port that is **not** in the spreadsheet, which is a good example of why port-based rules can be bypassed and why exclusions must be chosen carefully.

Other fields I learned:
- **`SourcePort`** is a random **ephemeral port** chosen by Windows for the outgoing connection, so it is not important in an investigation.
- `10.x.x.x` is a **private IP** range.

The PowerShell search for port 8080 returned five connections about **every 4 seconds** (4:44:20 → 4:44:35), which is a **beaconing** pattern.

---

## Hunting Persistence
**Persistence** means keeping access to a machine after a reboot.

### Startup Folder (Event ID 11)
```xml
<FileCreate onmatch="include">
    <TargetFilename name="T1023" condition="contains">\Start Menu</TargetFilename>
    <TargetFilename name="T1165" condition="contains">\Startup\</TargetFilename>
</FileCreate>
```
- Everything in the **Startup** folder (`...\Start Menu\Programs\Startup\`) runs automatically when the user logs on. The per-user folder needs no admin rights.
- The **Start Menu** holds `.lnk` shortcuts, which attackers can modify to run malware before the real program (**Shortcut Modification**).
- The Startup folder is inside the Start Menu, so files in Startup match **both** conditions.
- `T1023` and `T1165` are **old MITRE ATT&CK IDs**. T1023 (Shortcut Modification) is now **T1547.009**. T1165 was a **macOS** technique ("Startup Items", now T1037.005), so it is a mislabel here. The correct ID for the Windows Startup folder is **T1547.001** (formerly T1060). The `name` attribute is only a label, so the rule still works, but the label can mislead an analyst.

### Registry Run Keys (Event IDs 12/13/14)

#### Background: What a Run Key Is
When a user logs on, Windows reads the **Run keys** in the Registry and starts every program listed in them.
Each **value** in a Run key is one program: the value **name** is only a label, and the value **data** is the path to the program.
This makes Run keys a classic **persistence** technique: malware listed there starts again after every reboot and logon.

| Key | Runs for | Who can write to it |
|---|---|---|
| `HKCU\Software\Microsoft\Windows\CurrentVersion\Run` | Only the current user | The user, without admin rights |
| `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run` | Every user who logs on | Administrators only |

#### The Detection Rule (SwiftOnSecurity)
```xml
<RegistryEvent onmatch="include">
    <TargetObject name="T1060,RunKey" condition="contains">CurrentVersion\Run</TargetObject>
    <TargetObject name="T1484" condition="contains">Group Policy\Scripts</TargetObject>
    <TargetObject name="T1060" condition="contains">CurrentVersion\Windows\Run</TargetObject>
</RegistryEvent>
```
- **Condition 1** - `CurrentVersion\Run`
	- What it says: Record any changes to the Registry whose path contains the text CurrentVersion\Run. Tagged `T1060,RunKey`.
	- What it captures: The Run keys, the most classic place for Persistence. Each entry in these keys is a program that runs automatically when a user logs in.
Important point: Because of contains, the condition also captures **`RunOnce`**, because CurrentVersion\RunOnce contains the text CurrentVersion\Run. RunOnce is a similar key, but a value in it runs once on the next login and is then deleted. Installers use it to complete an installation after a restart, and attackers can use it to re-add themselves each time.

- **Condition 2** - `Group Policy\Scripts`
	- What it says: Record any Registry changes whose path contains the text Group Policy\Scripts, and label it as T1484.
	- What it captures: Changes to Group Policy Script Settings: Scripts that run automatically when the computer starts up or shuts down, and when a user logs on or off. An attacker who changes these settings causes their script to run at those times.
T1484 is the MITRE ATT&CK identifier for Domain Policy Modification, a domain-level policy change.

- **Condition 3** - `CurrentVersion\Windows\Run`
	- What it says: Record any changes to the Registry whose path contains the text CurrentVersion\Windows\Run, and label it as T1060.
	- What it captures: The Run value in the old key:
```
HKCU\Software\Microsoft\Windows NT\CurrentVersion\Windows
```
Software whose path is written in this value automatically runs when the user logs in. It's an old, less well-known location, so attackers use it to hide.
T1060 is the old MITRE ATT&CK identifier for Registry Run Keys (now T1547.001).
The third condition is necessary because the first condition looks for the sequence CurrentVersion\Run, and here there is Windows in the middle (CurrentVersion\Windows\Run), so the first condition will not capture it.

- All conditions use `contains`, because only the **middle** of the path is constant. In Sysmon logs, user keys often appear as `HKU\<SID>\...` (a **SID** is the unique ID of a user), so the beginning of the path changes from user to user.

<img width="694" height="260" alt="T1060,RunKey" src="https://github.com/user-attachments/assets/feea0c79-9740-443b-9ae4-56acc881708a" />

| field | What does this mean? |
|---|---|
| RuleName | **Which condition** actually caught the event: The first condition |
| EventType | **Writing a value** to the Registry. That is, this is **Event ID 13** |
| UtcTime | When did the change occur, in UTC? |
| ProcessGuid / ProcessId | The identifiers of the **process** that performed the change |
| Image | **The process that wrote the entry: Registry Editor**, the Windows graphical tool for editing the Registry. In other words, someone **edited the Registry manually** |
| TargetObject | Where was the entry written? |
| Details | What is written in the entry: The software that will run |

- Image = **Who made the change**.
- TargetObject = **Where** the change was made.
- Details = **What was written**.

<img width="949" height="176" alt="registry editor" src="https://github.com/user-attachments/assets/5e48946d-688c-4de7-98ba-fbb433d42c8d" />

According to what you can see in the event and the images, this is what the attacker did:

A. Placed the malware in the system folder.

He copied malicious.exe to the C:\Windows\System32 folder, the folder where hundreds of Windows files are located. A file there looks "part of the system" and does not arouse suspicion. Writing to this folder requires administrator privileges, meaning the attacker already had high privileges.

B. Opened Registry Editor.

This is what the Image field says: C:\Windows\regedit.exe: The process that made the change is Registry Editor, Windows' graphical tool for editing the Registry. That is, the change was made manually, with the mouse. (A real attacker would usually do this in a command or script, such as reg.exe or PowerShell, and then the Image would be different)

C. Created a new value in the Run key of the entire computer.
He navigated to HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Run, and created a new value:

Name: Persistence
Type: REG_EXPAND_SZ
Data: %windir%\system32\malicious.exe

Why HKLM and not HKCU: Because HKLM runs for every user who logs on, including administrators. This gives the attacker greater control.

Why %windir% and not C:\Windows? \
The % signs on either side tell Windows: "This isn't ordinary text; it's a variable name. Replace it with its value." \
Why not just write C:\Windows? \
Because Windows isn't always installed in C:\Windows. It could be installed, for example, on the D: drive. A fixed path like C:\Windows\... wouldn't work on such a computer, whereas %windir% works on any computer—because every computer replaces it with its own specific folder.

Why the REG_EXPAND_SZ type: There are several types of text data in the Registry:

REG_SZ: Plain text. What is written is what is received, including the % as text.
REG_EXPAND_SZ: Text that Windows "expands" when it reads it: it replaces any environment variables like %windir% with their actual value.

For the path %windir%\... to work, the value must be REG_EXPAND_SZ.

The result: From now on, whenever any user logs on to the computer, Windows will read the key, see the Persistence value, and run C:\Windows\System32\malicious.exe.

---

## Detecting Evasion Techniques
Evasion techniques include Alternate Data Streams, injection, masquerading, packing and compression, recompiling, obfuscation, and anti-reversing. This task focused on **ADS** and **injection** (MITRE **T1564.004** and **T1055**).

### Alternate Data Streams (Event ID 15)
In **NTFS**, a file can have more than one data stream: the main, unnamed stream (`$DATA`), plus **named streams** (`file:stream`).

ADS exists for compatibility with Mac resource forks, and as a way to attach information to a file without changing its content. Its legitimate use is **`Zone.Identifier`**, the **Mark of the Web**: browsers add it to downloaded files, which makes Windows show warnings and makes Office open the file in Protected View.

<img width="652" height="377" alt="Listing Data Streams (ADS)" src="https://github.com/user-attachments/assets/32dcaba0-712b-4c35-ac23-1206e545e359" />

Attackers use ADS because streams are **not visible** in File Explorer and are **not counted** in the displayed file size.

The `dir /r` output from the room shows this clearly:
- `not_malicious.exe:malware:$DATA` (15 bytes) – a **suspicious** hidden stream.
- `sysmon-config-master.zip:Zone.Identifier:$DATA` (154 bytes) – a **legitimate** Mark of the Web.
- `Wireshark-4.4.9-x64.exe` – no Mark of the Web at all, which shows that a missing MotW does not prove a file did not come from the internet.
- The total of **87,727,455 bytes** is exactly the sum of the three main files, which proves the stream sizes are not counted.

```xml
<FileCreateStreamHash onmatch="include">
<TargetFilename condition="contains">Downloads</TargetFilename>
<TargetFilename condition="contains">Temp\7z</TargetFilename>
<TargetFilename condition="end with">.hta</TargetFilename>
<TargetFilename condition="end with">.bat</TargetFilename>
```

- `Condition 1 - contains Downloads`
	- ​​What it says: Record ADS creation if the TargetFilename contains the word Downloads
	- What it captures:
		- **Almost every download** to the Downloads folder, because every downloaded file receives a Zone.Identifier stream. This records every downloaded file, along with its **hash**, which can be checked in VirusTotal (a service for checking files, URLs, domains, and IP addresses to see if they are malicious).
		- **Hidden stream** created on a file in the Downloads folder.
Note: Without slashes (\Downloads\), the condition matches any path where the word appears, for example a folder called OldDownloads. This adds a bit of noise, but in the include it doesn't hide anything.

- `Condition 2 - contains Temp\7z`
	- ​​What it says: Record the creation of an ADS if the TargetFilename contains the text Temp\7z.
   	- What it captures: Files opened from an archive in 7-Zip. When you open a file directly from an archive, the software first extracts it to a temporary folder—located within the Temp directory—whose name begins with "7z". For example: `C:\Users\Yahav\AppData\Local\Temp\7zO8A3F21C\invoice.exe`.	Attackers frequently send malware inside archives to bypass email attachment filtering. If 7-Zip is configured to propagate the "Mark of the Web" from the archive to the extracted files, a `Zone.Identifier` is created, and the condition catches them.

- `Condition 3 - end with .hta`
	- ​​What it says: Record the creation of an ADS if the TargetFilename ends with .hta
	- What it captures: When `TargetFilename` ends with the stream name—that is, when the stream itself ends in `.hta` (an HTA file hidden within an ADS):
`C:\Users\Yahav\Documents\report.txt:evil.hta`
As a reminder, an HTA is a file that resembles HTML but executes as an application via `mshta.exe`, without a sandbox.

- `Condition 4 - end with .bat`
	- ​​What it says: Register the creation of an ADS if the TargetFilename ends with .bat
	- What it captures: The same logic as in Condition 3, but using a Batch file (.bat)—a script of CMD commands that execute sequentially. In other words, a Batch script hidden within an ADS, for example: `notes.txt:run.bat`.

<img width="824" height="359" alt="detection Evasion Techniques" src="https://github.com/user-attachments/assets/5085211e-92fc-4ac1-ab5c-94a401e20780" />

`Image: C:\Windows\system32\WindowsPowerShell\v1.0\PowerShell_ISE.exe` \
The process that created the ADS. \
PowerShell ISE is a graphical application for writing and executing PowerShell scripts. It is built into Windows. \
The "v1.0" in the path is a legacy name; all versions of Windows PowerShell are located in this folder. \
The first suspicious sign: In a standard download, the ADS (`Zone.Identifier`) is created by the browser—for example, `chrome.exe` or `msedge.exe`. In this case, it was created by PowerShell, meaning someone intentionally executed a command that generated it.

`TargetFilename: C:\Users\THM-Analyst\Downloads\not_malicious.exe:malware` \
The file and the created stream, using the syntax `file:stream_name`: C:\Users\THM-Analyst\Downloads\not_malicious.exe : malware
- The visible file: `not_malicious.exe`—a name intended to be reassuring. This is what appears in File Explorer.
- The hidden stream: `malware`. It is not visible in File Explorer, and its size is not included in the file's reported size. It can only be seen using tools such as `dir /r`.
The second suspicious indicator: In a standard download, the stream is always named `Zone.Identifier`. In this case, however, there is a stream with a different name—one chosen by someone.

`Contents: you-found-me!` \
The actual content of the stream. Sysmon records the content only for small text-based streams—a common example being `Zone.Identifier`, which might indicate, for instance, the URL from which the file was downloaded. In a real-world attack, this could contain malicious code. If the content is large or binary, Sysmon does not display it; only the hash is provided.

### Remote Threads and Process Injection (Event ID 8)
**Process Injection** means running malicious code **inside a legitimate process**. Attackers do it to hide, to use that process's permissions, to access its memory (for example **Man-in-the-Browser** attacks against browsers), and to survive if the original process closes. Types include:
- **DLL Injection**.
- **CreateRemoteThread injection**.
- **Process Hollowing** – the target is started in a **suspended** state (created but not yet running), its code is replaced, and then it is resumed.
- **Reflective PE Injection** – a **PE** file (the format of `.exe` and `.dll`) is loaded **from memory** by the attacker's own loader instead of the Windows loader. There is no file on disk, no registered module, and no Event ID 7.

SwiftOnSecurity rule:
```xml
<CreateRemoteThread onmatch="exclude">
    <SourceImage condition="is">C:\Windows\system32\svchost.exe</SourceImage>
    <TargetImage condition="is">C:\Program Files (x86)\Google\Chrome\Application\chrome.exe</TargetImage>
</CreateRemoteThread>
```
- **Good:** it uses `is` with full paths, so a fake `svchost.exe` from another folder is **not** excluded.
- **Problem:** with `or`, it excludes **every injection into Chrome from any process**, which is a blind spot for Man-in-the-Browser malware such as the banking trojan Dridex. To exclude only "svchost → Chrome", `groupRelation="and"` would be needed.
- `Program Files (x86)` is the folder for **32-bit** programs on 64-bit Windows, while newer 64-bit Chrome installs to `Program Files`. Confusingly, `System32` holds 64-bit files and `SysWOW64` holds 32-bit files.)

<img width="638" height="356" alt="detection Evasion Techniques2" src="https://github.com/user-attachments/assets/1ee81acc-abf7-44e8-a61e-21d8ef05cdca" />

This is Event ID 8 (CreateRemoteThread). The event shows PowerShell creating a thread within Notepad—a Process Injection attack, where malicious code runs inside a legitimate process.

**The Injector (Source): The process that created the thread** \
`SourceProcessGuid: {365abb72-0c16-...}` \
The **unique identifier** of the injecting process. It is used to locate its **Event ID 1**, in order to determine **who initiated** it and with **what command line**.

`SourceImage: C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe` \
The process that created the thread: PowerShell. \
Attackers frequently use PowerShell because it is present on every computer and capable of performing almost any task, including injecting code into other processes. Legitimate tools that attackers exploit are known as LOLBins (Living off the Land Binaries). \
The suspicious indicator: There is no legitimate reason for PowerShell to create a thread within Notepad.

**Target: The process in which the thread was created** \
`TargetProcessGuid: {365abb72-1256-...}` \
The unique identifier of the process into which the injection occurred.

`TargetImage: C:\Windows\System32\notepad.exe` \
The victim: the real Notepad—and that is precisely the point: the malicious code will run disguised as a legitimate process. Notepad is ideal for attackers because it is present on every computer, is signed by Microsoft, and no one views it with suspicion.

**The three fields that reveal the injection:**
1. `StartAddress: 0x00560000` \
   **The memory address** from which the new thread starts running. The address **ends in 0000**, meaning it is "round". Windows gives blocks of memory that always start with a circular address, so this is probably the **beginning of a block of memory just allocated**. In other words: someone **allocated memory** in Notepad, **wrote code there**, then created a thread that starts running **exactly from the beginning of the block**. Such code is called **Shellcode**: a piece of raw machine code that is injected and runs directly from memory.
3. `StartModule: Empty` \
   The file (EXE or DLL) containing the starting address. In a normal process, any executing code originates from a **file loaded from the disk**, for example, `notepad.exe` or `kernel32.dll` and the filename would appear here. This field is empty, meaning **there is no file** associated with the address: **the code exists solely in memory**. This is the strongest indicator of injected code, similar to the "UNKNOWN" entry found in the CallTrace for Event ID 10.
5. `StartFunction: Empty` \
   **Function name** at the starting address. This is also empty, for the same reason: there is no file, and therefore no function with a name.

A thread itself is not malicious, because it is just a unit of execution. What is suspicious is **another process** creating a thread inside Notepad to run **foreign code**.

Detection with PowerShell needs only the Event ID, because the config already does the heavy lifting:
```powershell
Get-WinEvent -Path <Path to Log> -FilterXPath '*/System/EventID=8'
```

---

## Practical Investigations

### Investigation 1 – "ugh, BILL THAT'S THE WRONG USB!"
A malicious file was dropped onto a host by a USB device. The log had **11 events** (IDs 1, 3, 5, 9, 13).

| Question | Answer | How I found it |
|---|---|---|
| What is the full registry key of the USB device calling svchost.exe? | `HKLM\System\CurrentControlSet\Enum\WpdBusEnumRoot\UMB\2&37c186b&0&STORAGE#VOLUME#_??_USBSTOR#DISK&VEN_SANDISK&PROD_U3_CRUZER_MICRO&REV_8.01#4054910EF19005B3&0#\FriendlyName` | • A registry key is only found in Registry events, so I looked at the **Event ID 13** events. <br>• In the matching event, `EventType` = `SetValue` and `Image` = `C:\Windows\system32\svchost.exe`. <br>• The answer is the value of **`TargetObject`** (the full registry path). It contains `USBSTOR` and the device details (`VEN_SANDISK`, `PROD_U3_CRUZER_MICRO`) |
| What is the device name when being called by RawAccessRead? | `\Device\HarddiskVolume3` | • RawAccessRead is Event ID 9, so I filtered by 9. <br>• In the event, Image = C:\Windows\System32\svchost.exe (UtcTime 2018-03-06 06:57:51.054). <br>• The answer is the value of the Device field. |
| What is the first exe the process executes? | `rundll32.exe` | The answer is below|

How I found it:
- Running an exe is a process creation, so I filtered by Event ID 1. This returned 3 events, which I sorted by Date and Time.
- For each event I checked Image, CommandLine, ParentImage, and ParentCommandLine:

| Time | Image | CommandLine | ParentImage |
|---|---|---|---|
| 6:57:48 | C:\Windows\System32\WUDFHost.exe | "C:\Windows\system32\WUDFHost.exe" -HostGUID:{...} ... | C:\Windows\System32\svchost.exe (-k LocalSystemNetworkRestricted) |
| 6:57:51 | C:\Windows\System32\rundll32.exe | rundll32.exe | C:\Windows\explorer.exe |
| 6:57:51 | C:\Windows\System32\calc.exe | calc.exe | C:\Windows\System32\rundll32.exe |

- From the parent-child links (ParentImage), the events form two separate branches:
```
svchost.exe  →  WUDFHost.exe
explorer.exe  →  rundll32.exe  →  calc.exe
```
- WUDFHost.exe is in a separate branch: it was started by svchost.exe, and it did not start any of the other processes.
- rundll32.exe is the first exe in the second chain. It was started with **no parameters**, and it then started calc.exe.
- calc.exe must come after rundll32.exe, because rundll32.exe is its parent.
- The log also shows an **Event ID 5** (Process Terminated) for ProcessId 4024, the same ProcessId as rundll32.exe.

### Investigation 2 – "This isn't an HTML file?"
A file disguised as HTML executed code and evaded antivirus. The log had only Event IDs 1 and 3.

| Question | Answer | How I found it |
|---|---|---|
| What is the full path of the payload? | `C:\Users\IEUser\AppData\Local\Microsoft\Windows\Temporary Internet Files\Content.IE5\S97WTYG7\update.hta` | • I looked at the Event ID 1 event of mshta.exe. <br>• Its CommandLine contains two paths: <br> "C:\Windows\System32\mshta.exe" <br> "C:\Users\IEUser\...\S97WTYG7\update.hta" <br>• The first path is the program that ran (the same as Image). The second path is the file it was asked to run, which is the payload.|
| What is the full path of the file the payload masked itself as? | `C:\Users\IEUser\Downloads\update.html` | • There was no Event ID 11, so I checked the ParentCommandLine of the same mshta.exe event: <br> "C:\Program Files\Internet Explorer\iexplore.exe" C:\Users\IEUser\Downloads\update.html <br>• The first path is the parent program (Internet Explorer). The second path is the file it opened: the HTML file that the payload masked itself as. <br>• The chain: iexplore.exe opened update.html → mshta.exe ran update.hta.|
| What signed binary executed the payload? | `C:\Windows\System32\mshta.exe` | In the same Event ID 1 event, the program that ran the payload is the Image field. |
| What is the IP of the adversary? | `10.0.2.18` | Event ID 3, `Initiated: true`, so the attacker is the **destination** (`DestinationIp`) |
| What back connect port is used? | `4443` | I looked at the Event ID 3 (network connection) event and saw that: the 'Initiated' value is 'true', which means that the infected machine (IEWIN7) started the connection, so the adversary is the destination. Therefore, the adversary's IP is DestinationIp, and the back connect port is DestinationPort. |

### Investigation 3.1 – "Where's the bouncer when you need him"
The adversary set up persistence on endpoints while moving through the network.

| Question | Answer | How I found it |
|---|---|---|
| What is the IP of the suspected adversary? | `172.30.1.253` | • An IP address is only found in network events, so I looked at the Event ID 3 (network connection) events. <br>• The source side of the connection is the affected endpoint (SourceHostname = DESKTOP-O153T4R.localdomain), so the adversary is on the other side: the destination. <br>• The answer is the value of DestinationIp. |
| What is the hostname of the affected endpoint? | `DESKTOP-O153T4R` | • In the same Event ID 3 event, the affected endpoint is in SourceHostname: DESKTOP-O153T4R.localdomain. <br>• This is the full name (FQDN: hostname + domain). The question asks only for the hostname, which is the first part, before the first dot: DESKTOP-O153T4R. |
| What is the hostname of the C2 server connecting to the endpoint? | `empirec2` | • In the same Event ID 3 event, the C2 server is the other side of the connection, the destination. <br>• The answer is the value of DestinationHostname. |
| Where in the registry was the payload stored? | `HKLM\SOFTWARE\Microsoft\Network\debug` | • A registry location is only found in Registry events, so I filtered by Event ID 13 (registry value set). There were two events, both at 2/12/2018 9:15:57 AM, both with Image = powershell.exe: ***See table below*** <br>• Details shows the data that was written to the registry. In Event 1, Details holds a long encoded string (Base64): the payload itself, not a readable command. <br>• So the place where the payload was stored is the TargetObject of Event 1. <br>• The PowerShell command in Event 2 confirms this: it reads the payload from exactly this location (gp HKLM:Software\Microsoft\Network debug reads the debug value). |
| What PowerShell launch code was used to launch the payload? | `"C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -c "$x=$((gp HKLM:Software\Microsoft\Network debug).debug);start -Win Hidden -A \"-enc $x\" powershell";exit;` | • The launch code is found in Event 2 in the table from the previous question: the answer is the value of its Details field. <br>• Unlike Event 1, its Details is a readable PowerShell command, not encoded data. <br>• The command reads the payload from the location found in the previous question (gp HKLM:Software\Microsoft\Network debug), and then runs it in a new hidden PowerShell (start -Win Hidden -A "-enc $x" powershell). This is what makes it the code that launches the payload. |

The table for the question: `Where in the registry was the payload stored?`
|  | TargetObject | Details |
|---|---|---|
| Event 1 | HKLM\SOFTWARE\Microsoft\Network\debug | SQBGACgAJABQAFMAVgBlAFIAUwBJAE8ATgBUAEEAYgBMAGUA... (a long encoded string) |
| Event 2 | HKLM\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\sethc.exe\Debugger | A readable PowerShell command |

- **Breaking down the launch code** (`"C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -c "$x=$((gp HKLM:Software\Microsoft\Network debug).debug);start -Win Hidden -A \"-enc $x\" powershell";exit;`):
	- ​​What it says: Read the hidden code from the Registry, and execute it in a new, hidden PowerShell instance.
 	- `"C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe"`: The software being run is PowerShell, from its correct path. The path is enclosed in quotation marks.
  	- `-c`: Command shortcut: "Run the commands inside the quotation marks that follow me." There are two commands being executed, separated by a semicolon (;).
  	- Command 1: Reading the payload from the Registry - `$x=$((gp HKLM:Software\Microsoft\Network debug).debug)`:
  		- `gp`: Short form of Get-ItemProperty: a command that reads values ​​from the Registry
  	 	- `HKLM:Software\Microsoft\Network`: The key being read from. HKLM: is PowerShell's way of accessing HKEY_LOCAL_MACHINE, as if it were a drive like C:
  	  	- `debug`: The name of the entry being read from the key
  	  	- `( ... ).debug`: The command returns a "package" of information. `.debug` extracts only the `debug` value from it—that is, the encoded code (SQBGACg...)
  	  	- `$( ... )`: Calculates the contents and returns the result
  	  	- `$x=`: Stores the result in a variable named $x \
	**So, command 1 says:** "Read the data for the 'debug' value from the key HKLM\SOFTWARE\Microsoft\Network, and store it in $x." Now, $x contains the obfuscated code.
	- Command 2: Executing the payload: `start -Win Hidden -A \"-enc $x\" powershell`
 		- `start`: Short for Start-Process: a command that launches a new process
   		- `-Win Hidden`: Short for -WindowStyle Hidden: run it without a window, so the user doesn't see anything.
     	- `-A`: Short for ArgumentList: The parameters passed to the new process
      	- `\"-enc $x\"`: The parameter itself: -enc ("the code is Base64-encoded; decode and execute it"), followed by $x—the code from the Registry.
      	- `powershell`: Which process to launch: Launch a new PowerShell process (so that the malicious code continues to run separately in the background—without a window and without the user noticing). \
    **So, command 2 says:** Launch a new, hidden PowerShell instance, and have it execute the encoded code from $x.
	- `exit`: It closes the first PowerShell instance. Having fulfilled its role (reading and executing), the malicious code continues to run within a second, hidden PowerShell instance. This ensures that no open window or unnecessary process remains.

- `SQBGACgAJABQAFMAVgBlAFIAUwBJAE8ATgBUAEEAYgBMAGUA...`
	- **What was found:** In the Registry, within the `Details` field, there was a long, unreadable sequence. This is the malicious code itself, albeit disguised.
	- **The disguise is Base64:** The attacker converted the PowerShell code into a sequence of letters, numbers, `+` signs, and `/` characters. This is not encryption protected by a password; anyone familiar with the method can convert it back—much like Morse code. The disguise is intended solely to hide the code from human eyes and simple searches. The `-enc` parameter instructs PowerShell to decode the content and execute it.
	- **How ​​to identify it as PowerShell:** The sequence contains many instances of the letter "A." This occurs because Windows inserts a "blank space" after every character in the code; during the Base64 conversion, each of these blank spaces becomes an "A."
	- **The beginning reveals the first character:** `SQB` indicates that the code starts with "I," while `JAB` indicates that it begins with "$." These are common "fingerprints." The sequence under investigation begins with `SQB`. 5. **What lies beneath the obfuscation:** The code begins with `IF($PSVeRSIONTAbLe...`, which is a check for the version of PowerShell installed on the machine. The casing (uppercase and lowercase letters) is intentionally randomized. This makes no difference to PowerShell, but a security tool searching for the exact string `PSVersionTable` would fail to find it.
	- **Connection to Empire:** The Empire launcher code begins with this exact check. This aligns with the fact that the machine connected to an `empirec2` server.
 
### Investigation 3.2

| Question | Answer | How I found it |
|---|---|---|
| What is the IP of the adversary? | `172.168.103.188` | • I looked at the Event ID 3 (network connection) events: <br>• Initiated: true, so the adversary is the DestinationIp. |
| What is the full path of the payload location? | `c:\users\q\AppData:blah.txt` | • The payload has to be run by some command, and that command must point to where the payload is stored. Commands and their parameters appear in the CommandLine of process creation events, so I filtered by Event ID 1. <br>• I found the event of schtasks.exe (Description: Task Scheduler Configuration Tool, User: DESKTOP-O153T4R\q, CurrentDirectory: C:\Users\q\). Its CommandLine defines a task that runs a hidden PowerShell. <br>• The payload location is at the end of this CommandLine, right after more <: <br> cmd /c 'more < <br> c:\users\q\AppData:blah.txt' <br>• more < reads the content of a file, so the path after it is the place the command reads the payload from: the payload location. <br>• The colon after the folder name AppData shows that the payload is stored in an Alternate Data Stream named blah.txt, attached to the AppData folder. |
| What was the full command used to create the scheduled task? | `"C:\WINDOWS\system32\schtasks.exe" /Create /F /SC DAILY /ST 09:00 /TN Updater /TR "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe -NonI -W hidden -c \"IEX ([Text.Encoding]::UNICODE.GetString([Convert]::FromBase64String($(cmd /c ''more < c:\users\q\AppData:blah.txt'''))))\""` | • This is the same Event ID 1 event of schtasks.exe from the previous question. <br>• schtasks.exe is the Windows tool that creates scheduled tasks, and the `/Create` parameter in its command line means "create a task". So this event is the creation of the task. <br>• The full command used to create the task is the value of its `CommandLine` field. |
| What process was accessed by schtasks.exe that would be considered suspicious behavior? | `lsass.exe` | • "Accessed" points to Event ID 10 (Process Access). <br>• In the event where SourceImage = schtasks.exe, the answer is the TargetImage. |

- **Peeling the command layer by layer:** `"C:\WINDOWS\system32\schtasks.exe" /Create /F /SC DAILY /ST 09:00 /TN Updater /TR "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe -NonI -W hidden -c \"IEX ([Text.Encoding]::UNICODE.GetString([Convert]::FromBase64String($(cmd /c ''more < c:\users\q\AppData:blah.txt'''))))\""`
- ​​What it says: Create a scheduled task named "Updater" that runs daily at 09:00, launching a hidden PowerShell instance that reads obfuscated code from an ADS (Alternate Data Stream), decodes it, and executes it.
- The command consists of two parts:
  	- Part 1: Defining the Task - `"C:\WINDOWS\system32\schtasks.exe" /Create /F /SC DAILY /ST 09:00 /TN Updater /TR`:
  		- `"C:\WINDOWS\system32\schtasks.exe"`: The software: schtasks.exe, a Windows tool for creating and managing Scheduled Tasks (commands that Windows runs automatically at a set time).
  	 	- `/Create`: Create a new task
  	  	- `/F`: Force: Create it even if a task with the same name already exists (overwrite it without asking)
  	  	- `/SC DAILY`: Schedule: The frequency is every day.
  	  	- `/ST 09:00`: Start Time: At 09:00
  	  	- `/TN Updater`: Task Name: The task is named "Updater"—a name chosen to make it appear like an innocuous update.
  	  	- `/TR "..."`: Task Run: The command that the task will execute. Everything inside the quotation marks.
  **So, Part 1 says:** Create a task named Updater that runs every day at 09:00 and executes the following command.
	- Part 2: The command that the task runs (/TR) - `powershell.exe -NonI -W hidden -c \"IEX ( ... )\"`
 		- `C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe`: The software: PowerShell
   		- `-NonI`: Short for -NonInteractive: PowerShell will not pause to ask the user questions, but will instead run to completion on its own.
     	- `-W hidden`: Short for -WindowStyle Hidden: no window, so the user doesn't see anything
      	- `-c`: Command shorthand: "Run the code that follows me"
      	**The code within PowerShell**: `"IEX ([Text.Encoding]::UNICODE.GetString([Convert]::FromBase64String($(cmd /c ''more < c:\users\q\AppData:blah.txt'''))))`
	  	- Here there are **four layers** one inside the other. They are read **from the inside out**, because this is the order in which the computer runs them:
		- Layer 1 (innermost): Reading the content from the ADS: `$(cmd /c 'more < c:\users\q\AppData:blah.txt')`
  			- `cmd`: Launches the standard Windows command line
     		- `/c`: Run the command that follows me, and then close.
     		- `more`: A command that extracts text content
     		- `<`: Take the input from the file on the right.
     		- `c:\users\q\AppData:blah.txt`: The ADS: a hidden stream named `blah.txt`, attached to the `AppData` folder. The payload is stored here, encoded in Base64.
         		- An **Event ID 10** showed `schtasks.exe` accessing `lsass.exe`. A task-scheduling tool has no legitimate reason to access the credential process, which points to injected code doing credential access.
     		- `$( ... )`: Returns what the command outputted—that is, the content of the ADS.
		**So, Layer 1 says:** "Read what is written in the hidden stream" → A Base64-encoded text is received.
		- Layer 2 - Base64 Decoding: `[Convert]::FromBase64String( ... )` \
    	Decodes the Base64 text back into bytes: the original data, before the obfuscation.
		- Layer 3 - Converting Bytes into Text: `[Text.Encoding]::UNICODE.GetString( ... )` \
    	Converts the bytes back into plain text, using UTF-16LE (the format in which Windows stores text). Now, the PowerShell code is readable.
		- Layer 4 (outermost): Code execution: `IEX ( ... )` \
    	IEX is short for Invoke-Expression—a command that takes text and executes it as code. In this case, it executes the decoded code, i.e., the payload.
 
Why did the attacker set it up this way?
- Persistence: The task runs daily, ensuring the payload continues to execute even after a restart.
- Concealment via ADS: The payload is stored in an Alternate Data Stream (ADS) attached to a folder, making it invisible in File Explorer.
- Obfuscation via Base64: Even if someone discovers the stream, they will only see gibberish.
- Hidden window (-W hidden) and no prompts (-NonI): The user sees nothing.
- Innocuous name (Updater): The task appears as a standard update within the Windows Task Scheduler.

### Investigation 4 – "Mom look! I built a botnet!"
Scenario: the adversary may have set up C2 communications on some endpoints.

| Question | Answer | How I found it |
|---|---|---|
| What is the IP of the adversary? | `172.30.1.253` | • An IP address is only found in network events, and this log had only Event ID 3 events (no Event ID 1), so I compared the Event ID 3 events by their fields. <br>• Initiated: true means the endpoint (DESKTOP-O153T4R) started the connection, so the adversary is the destination. <br>• The answer is the value of DestinationIp. |
| What port is the adversary operating on? | `80` | • In the same Event ID 3 event, the adversary is the destination of the connection (Initiated: true). <br>• The port the adversary is operating on is the port the connection goes to on its side: the value of DestinationPort. <br>• SourcePort (49867) is the port on the endpoint's side, so it is not the answer. |
| What C2 is the adversary utilizing? | **Empire** | • In the same Event ID 3 event, the name of the adversary's server is in DestinationHostname: empirec2. <br>• The name is built from two parts: empire + c2 ("the C2 server of Empire"). The question asks for the C2 itself, so the answer is the tool name: Empire. <br>• The destination IP (172.30.1.253) and hostname (empirec2) are the same as in Investigation 3.1, and the source is the same endpoint (DESKTOP-O153T4R). |

### How I Approached the Questions
- **Match the question to the event type:** a registry key → Event ID 12/13, a raw disk read → Event ID 9, an executed exe → Event ID 1, an IP or port → Event ID 3, a process being accessed → Event ID 10.
- **Match the question to the field:** a program that ran → Image, a file passed to a program → CommandLine, the program that started it → ParentImage / ParentCommandLine, a registry location → TargetObject, data written to the registry → Details.
- **In a command line, the first path is the program and the rest are its parameters.** A payload file passed to a program appears as a parameter.
- **In network events, check Initiated first.** If it is true, the endpoint started the connection, so the adversary is the destination (DestinationIp, DestinationPort, DestinationHostname).
- **Use parent-child links (ParentImage) to build the process chain** and separate unrelated events.
- **When an event type is missing from the log, look for the same information in other fields**, for example ParentCommandLine in Investigation 2 and the CommandLine of schtasks.exe in Investigation 3.2.

---

## Key Takeaways
- Sysmon adds detailed, behaviour-level visibility to Windows logging, and **the config file decides what is seen**.
- **Include** reduces noise but misses anything unexpected. **Exclude** catches more but is noisy. Every exclude is a **blind spot**, so exclusions should be as specific as possible (full paths, not only file names).
- Never use a public config blindly (for example port 53 in ION-Storm, `or` instead of `and`, outdated MITRE labels).
- Attackers change how tools **look** (renaming, obfuscation, droppers, LOLBins, fileless storage in the Registry or ADS), but not what they **do**. Behaviour such as LSASS access, remote threads, and outgoing connections still leaves traces.
- `CommandLine` and `ParentImage` are some of the richest fields in an investigation: parameters reveal payload paths, and parent-child links reveal the attack chain.
- In network events, `Initiated` tells who started the connection and therefore which side is the attacker. The `SourcePort` of an outgoing connection is random.
- A missing event does not mean a missing action. The same information can often be found in another event's fields.
- To find where a payload is stored, find the command that loads it.
