# Windows Command Line – Summary

## Overview
In this room, I learned how to use the **Windows Command Prompt** (`cmd.exe`), the default command-line interpreter in Windows.  
The focus was on using commands to view system information, troubleshoot the network, manage files and folders, and control running processes.

---

## Introduction

A **GUI** (graphical user interface) is usually easier to start with, while a **CLI** (command-line interface) takes time to learn but becomes faster and more efficient with practice.

Main advantages of a CLI:
- **Speed** – Repeating a check only requires running the same command again
- **Lower resource usage** – Suits older hardware and systems with limited memory, and can reduce cloud costs
- **Automation** – Repeated commands can be saved in a batch file or script
- **Remote management** – Servers, routers, and IoT devices can be managed over SSH, even on slow networks

---

## Basic System Information

| Command | Purpose |
|---|---|
| `ver` | Displays the Windows version |
| `systeminfo` | Displays detailed information about the OS, system, processor, and memory |
| `driverquery` | Displays the installed device drivers |
| `help` | Displays help information for a specific command |
| `cls` | Clears the screen |

The `set` command is used to display, create, modify, and delete environment variables—but only for the active CMD window. In other words, any change made using this command is temporary; it affects only the current CMD window and any programs launched from within it, and it disappears the moment the window is closed.
• When a new CMD window is opened, it does not start out empty. Windows automatically copies into it a list of persistent variables stored in the Registry (such as `PATH`, `USERNAME`, and `COMPUTERNAME`). Therefore, even if we haven't defined anything yourself, typing `set` will reveal this entire list, which has already been loaded into the window.
• Once the window is open, the `set` command allows you to add new "notes" to this temporary instance (for example, `set IP=192.168.1.50`—which can then be referenced using `%IP%`), or to temporarily modify the values ​​of variables inherited from Windows.
• The `set` command can also be used to check the currently defined `PATH`.

Environment Variables - They are name-value pairs used to pass settings and information to programs at runtime without changing their code

The `Path` variable contains a list of folders where Windows looks for programs (such as `ping.exe`) when we execute them by name.
When we type the name of a program or command into CMD (like `notepad` or `python`), the operating system needs to know where the file is located on the hard drive in order to run it.
Instead of scanning the entire disk every time, the system first checks the current folder the user is in, and then proceeds—in order—through all the folders listed in the `PATH` variable until it finds the appropriate file.

Usage Example

Suppose we have installed a security testing tool or a programming language (such as Nmap) in the folder `C:\Tools\Nmap`:
• Without adding the folder to `PATH`: If we open CMD from our home directory and type `nmap`, we will receive an error message stating that the command is not recognized. Consequently, we would be forced to type the full path every single time: `C:\Tools\Nmap\nmap.exe`.
• After adding the folder to `PATH`: We can open CMD from anywhere on the computer, simply type `nmap`, and the system will locate the file in the specified folder and execute it immediately.

### Viewing Long Output
Long output can be piped into `more` to view it one page at a time:

```shell-session
driverquery | more
```

- `Spacebar` moves to the next page
- `CTRL + C` exits

---

## Network Troubleshooting

### Network Configuration
- `ipconfig` – Displays the IP address, subnet mask, and default gateway

```text
C:\>ipconfig
Windows IP Configuration
Ethernet adapter Ethernet:
   Connection-specific DNS Suffix  . : eu-west-1.compute.internal
   Link-local IPv6 Address . . . . . : fe80::90df:4861:ba40:f2a8%4
   IPv4 Address. . . . . . . . . . . : 10.10.230.237
   Subnet Mask . . . . . . . . . . . : 255.255.0.0
   Default Gateway . . . . . . . . . : 10.10.0.1
 ```

**Explanation of the output:**
- **`Ethernet adapter Ethernet`** - An adapter (network adapter) is the component that connects the computer to the network. The first "Ethernet" refers to the connection type—a standard for data transmission within a local network, typically via a cable.
The second "Ethernet" is the name Windows has assigned to this adapter. In a virtual machine, the adapter is software rather than a physical card.
- **`Connection-specific DNS Suffix: eu-west-1.compute.internal`** - The "suffix" is a string that Windows can append to a short name; for example, if you search for `server1`, the system might attempt to resolve it as `server1.eu-west-1.compute.internal`.
This suffix belongs to AWS (Amazon Web Services), and `eu-west-1` indicates the region (in this case, Ireland).
- **`Link-local IPv6 Address: fe80::90df:4861:ba40:f2a8%4`** - IPv6 is the modern version of IP addressing, consisting of 128 bits. A "link-local" address begins with `fe80`;
it is generated automatically by the computer and functions only within the local network, as routers do not forward such addresses.
  - `::` represents a sequence of zeros.
  - `%4` denotes the network adapter's index number within Windows; it is not part of the address itself.
- **`IPv4 Address: 10.10.230.237`** - A 32-bit number used to identify the computer on the network. Any address starting with `10.` is private: it is used only within internal networks and cannot be reached directly from the internet.
- **`Subnet Mask: 255.255.0.0`** - This determines which part of the IP address identifies the network and which part identifies the computer. `255` denotes the network portion, while `0` denotes the computer portion:

| | Network | Computer |
|---|---|---|
| IP | `10.10` | `230.237` |
| Mask | `255.255` | `0.0` |

Therefore, any address starting with `10.10` belongs to the same network. The shorthand notation for this is `/16`, because the first 16 bits belong to the network.
This allows for 65,534 possible computer addresses (2¹⁶ minus 2: the network address itself and the broadcast address, which sends data to all computers on the network).
- **`Default Gateway: 10.10.0.1`** - The address of the router—the device that transfers data between networks. The computer sends any data destined for a location outside its own network to this address.

- `ipconfig /all` – Adds more details, such as the physical (MAC) address, DNS servers, and DHCP status

```text
C:\>ipconfig /all
Ethernet adapter Ethernet 3:
   Connection-specific DNS Suffix  . : eu-west-1.compute.internal
   Description . . . . . . . . . . . : Amazon Elastic Network Adapter
   Physical Address. . . . . . . . . : 02-B7-DF-1D-0D-99
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes
   Link-local IPv6 Address . . . . . : fe80::90df:4861:ba40:f2a8%4(Preferred) 
   IPv4 Address. . . . . . . . . . . : 10.10.230.237(Preferred) 
   Subnet Mask . . . . . . . . . . . : 255.255.0.0
   Lease Obtained. . . . . . . . . . : Wednesday, May 1, 2024 2:38:05 PM
   Lease Expires . . . . . . . . . . : Wednesday, May 1, 2024 4:08:07 PM
   Default Gateway . . . . . . . . . : 10.10.0.1
   DHCP Server . . . . . . . . . . . : 10.10.0.1
   DHCPv6 IAID . . . . . . . . . . . : 134353458
   DHCPv6 Client DUID. . . . . . . . : 00-01-00-01-27-E3-D1-2B-0E-F8-30-D0-72-3F
   DNS Servers . . . . . . . . . . . : 10.0.0.2
   NetBIOS over Tcpip. . . . . . . . : Enabled
```

**These are the lines that did not appear in the previous output:**

**The Adapter**
- **`Description: Amazon Elastic Network Adapter`** - The network adapter model. This is a virtual adapter provided by Amazon, indicating that this machine is running in the AWS cloud.
- **`Physical Address: 02-B7-DF-1D-0D-99`** - **MAC Address**: A 48-bit identifier for the network adapter, expressed in hexadecimal. Computers on the same local network use this to exchange information.
An IP address, by contrast, is used to reach a destination even across different networks.

**Obtaining the Address**
- **`DHCP Enabled: Yes`** - DHCP is a protocol through which a server automatically assigns network settings—such as an IP address, subnet mask, gateway, and DNS—to a computer. "Yes" indicates that these settings were not configured manually.
- **`Autoconfiguration Enabled: Yes`** - If no DHCP server responds, Windows will automatically assign itself an address beginning with `169.254`. This address functions only within the local network.
*If you encounter such an address while troubleshooting, it indicates that the computer failed to obtain an address from a DHCP server.*
- **`Lease Obtained` / `Lease Expires`** - The address is assigned for a limited duration. These fields show when the address was obtained and when it will expire—in this case, a period of about an hour and a half.
The computer will request an extension before the lease expires, typically halfway through the duration.
- **`DHCP Server: 10.10.0.1`** - The server that provided the configuration settings. In this case, it is the same address as the Default Gateway.
- **`(Preferred)`** - The address is valid and may be used for new connections.

**DHCPv6**
- DHCPv6 is the DHCP protocol for IPv6 addresses. These two identifiers are displayed even if no address was actually obtained from the server:
- **`DHCPv6 IAID`**: Identifies a specific network adapter within the computer.
- **`DHCPv6 Client DUID`**: Identifies the entire computer to the server.

**Names**
- **`DNS Servers: 10.0.0.2`** - The server the computer queries when it needs to resolve a name into an IP address. Since the address does not begin with `10.10`, it lies outside the local network; therefore, traffic directed to it passes through the Gateway.
- **`NetBIOS over TCP/IP: Enabled`** - NetBIOS is a legacy interface that allows Windows computers to locate one another by name and communicate within a local network. "Over TCP/IP" indicates that it operates on top of TCP/IP—the foundational protocols for modern networking.
- **Security Note:** An attacker on the local network could respond to a name resolution request, impersonating the legitimate host. This could trick the victim into sending authentication credentials (a password hash) to the attacker. Consequently, it is recommended to disable this feature when it is not required.

### Testing Connectivity
**`ping target_name`** sends ICMP packets to a target and waits for replies.  
It shows whether the target is reachable, how many packets were lost, and the round-trip time.

```text
C:\>ping example.com
Pinging example.com [93.184.215.14] with 32 bytes of data:
Reply from 93.184.215.14: bytes=32 time=78ms TTL=52
Reply from 93.184.215.14: bytes=32 time=78ms TTL=52
Reply from 93.184.215.14: bytes=32 time=78ms TTL=52
Reply from 93.184.215.14: bytes=32 time=78ms TTL=52
Ping statistics for 93.184.215.14:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 78ms, Maximum = 78ms, Average = 78ms
```

`ping` is a command that checks whether another computer on the network is responding, and how long it takes for the response to arrive.

The command sends messages using ICMP, a protocol designed for network diagnostics and error reporting. The message sent is called an "Echo Request," and the response is called an "Echo Reply."

**Explanation of the output:**
- **`Pinging example.com [93.184.215.14] with 32 bytes of data:`**
   - `[93.184.215.14]`: The IP address of `example.com`. The computer had to translate the domain name into an IP address before sending the request; this line confirms that the translation was successful.
   - `32 bytes of data`: The amount of data contained in each message. This is the default setting in Windows.
- **`Reply from 93.184.215.14: bytes=32 time=78ms TTL=52`**
   - `Reply from 93.184.215.14`: The address from which the response was received.
   - `bytes=32`: The response returned the same 32 bytes that were originally sent.
   - `time=78ms`: The round-trip time—the duration from sending the request to receiving the response—measured in milliseconds.
   - `TTL=52`: Stands for "Time To Live." This is a value set by the sender; each router along the path decrements this number by 1. If the value reaches 0, the message is discarded, preventing it from circulating on the network indefinitely. The 52 is what remains in the **reply** when it reaches you. A common starting value is 64; if that were the case here, the reply passed through 12 routers (64 minus 52).

**The next three `Reply` lines** - Windows sends 4 messages by default, resulting in 4 replies. The time is identical for all of them, indicating that the connection was stable during the test.

- **`Ping statistics for 93.184.215.14:`** - A header summarizing the test conducted against this address.
- **`Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)`** - A "packet" is a unit of data sent over a network.
- **`Approximate round trip times in milli-seconds:`** - A header for the following line: estimated round-trip times, measured in milliseconds.
- **`Minimum = 78ms, Maximum = 78ms, Average = 78ms`** - The shortest, longest, and average times. A large gap between the minimum and maximum values ​​indicates an unstable connection.

**Other possible results**

| Message | Meaning |
|---|---|
| `Request timed out` | No reply arrived within the allotted time. The destination might be offline, or a firewall (a component that filters network traffic) may be blocking ICMP. |
| `Destination host unreachable` | Your computer or an intermediate router could not find a path to the destination |
| `Ping request could not find host` | The name could not be resolved to an IP address: a DNS issue or an error in the name |

**Note:** The absence of a response to a `ping` does not prove that the server is down. Some servers block ICMP, even though their websites function normally.
        

**`tracert target_name`** (trace route) displays the routers on the way to the target. It relies on routers sending a notification when they drop a packet whose time-to-live (TTL) has reached zero. Routers that do not respond appear as `Request timed out`.

```text
C:\>tracert example.com
Tracing route to example.com [93.184.215.14]
over a maximum of 30 hops:
  1    59 ms    32 ms    42 ms  ec2-3-248-240-3.eu-west-1.compute.amazonaws.com [3.248.240.3]
  2     *        *        *     Request timed out.
  3     *        *        *     Request timed out.
  4     *        *        *     Request timed out.
  5     *        *        *     Request timed out.
  6     *        *        *     Request timed out.
  7     *        *        *     Request timed out.
  8     *        *        *     Request timed out.
  9    <1 ms    13 ms    <1 ms  100.100.2.56
 10    15 ms    11 ms    11 ms  ae-42.a03.londen12.uk.bb.gin.ntt.net [131.103.117.104]
 11    17 ms    11 ms    12 ms  ae-14.r20.londen12.uk.bb.gin.ntt.net [129.250.3.248]
 12    81 ms    80 ms    80 ms  ae-7.r20.nwrknj03.us.bb.gin.ntt.net [129.250.6.147]
 13    83 ms    83 ms    86 ms  ae-0.a02.nycmny17.us.bb.gin.ntt.net [129.250.3.9]
 14    79 ms    79 ms    96 ms  ce-0-3-0.a02.nycmny17.us.ce.gin.ntt.net [128.241.1.14]
 15    81 ms    86 ms    79 ms  ae-67.core1.nyd.edgecastcdn.net [152.195.68.135]
 16    78 ms    78 ms    78 ms  93.184.215.14
Trace complete.
```

**Explanation of the output:** \
**The Header**
- **`Tracing route to example.com [93.184.215.14]`**: The destination and its IP address.
- **`over a maximum of 30 hops`**: The command will check up to 30 hops (intermediate nodes). This is the default setting.

**Line Structure**
`1    59 ms    32 ms    42 ms  ec2-3-248-240-3... [3.248.240.3]`
   - `1`: The hop number.
   - The three time values: 3 messages are sent to each hop, and the round-trip time is measured for each one.
   - At the end: The router's name (if found in DNS) and its IP address.

**The Hops**
- **1:** An AWS router in Ireland (`eu-west-1`).
- **2–8, `* * * Request timed out`:** Each `*` represents a message for which no response was received within the allotted time. These routers forwarded the data (as evidenced by the fact that subsequent hops responded), but they are likely configured either not to send "Time Exceeded" messages or to have such messages blocked.
- **9, `100.100.2.56`:** An address from a range reserved for internal use by network providers (`100.64.0.0/10`); it is likely still within the AWS network. No name appears here because none was found in DNS.
- `<1 ms` means less than one-thousandth of a second. - **10–11, `londen12.uk`:** Routers in London belonging to NTT, a telecommunications company that operates an international network.
- **12, `nwrknj03.us`:** An NTT router in Newark, New Jersey. The time jumped from approximately 12ms to about 80ms due to the distance between the UK and the US.
- **13–14, `nycmny17.us`:** NTT routers in New York.
- **15, `edgecastcdn.net`:** An Edgecast router—part of a CDN (Content Delivery Network)—consisting of servers distributed globally that deliver website content from a location close to the user.
- **16, `93.184.215.14`:** The destination responded. 78ms—consistent with the `ping` result.

**Notes**
- **Hop 1 is slower than Hop 9:** Each hop is measured individually, and routers often assign low priority to generating these types of responses. Therefore, a high latency at a single hop does not necessarily indicate a malfunction.
- **The `ping` test showed 12 hops, while this trace shows 15 hops before the destination:** The `ping` calculation assumed an initial TTL of 64 and measured the **return** path. `tracert` displays the **outbound** (forward) path; these two paths can differ.
- If an `*` appears from a specific hop **all the way to the end**, it is possible that the communication is being blocked after the last responsive hop, or that a firewall is preventing the probe.
- If an `*` appears only in the middle—as seen here—it is generally not an indication of a fault.
        

### DNS Lookup
**`nslookup`** sends a query to a DNS server and displays the response: which IP address corresponds to a specific name.
- `nslookup example.com` – Uses the default DNS server
- `nslookup example.com 1.1.1.1` – Uses a specific DNS server, in this case `1.1.1.1`

```text
C:\>nslookup example.com
Server:  ip-10-0-0-2.eu-west-1.compute.internal
Address:  10.0.0.2
Non-authoritative answer:
Name:    example.com
Addresses:  2606:2800:21f:cb07:6820:80da:af6b:8b2c
          93.184.215.14

         
C:>nslookup example.com 1.1.1.1
Server:  one.one.one.one
Address:  1.1.1.1
Non-authoritative answer:
Name:    example.com
Addresses:  2606:2800:21f:cb07:6820:80da:af6b:8b2c
          93.184.215.14
```

**Explanation of the output:**

**The First Command: `nslookup example.com`**
- No specific server was designated for the query, so the system defaults to the DNS server configured on the computer.
- **`Server: ip-10-0-0-2.eu-west-1.compute.internal`**
The name of the DNS server that provided the response. This is an internal AWS server.
- **`Address: 10.0.0.2`**
The IP address of the DNS server.
- **`Non-authoritative answer:`**
Every domain has designated DNS servers that hold its official records; these are known as "authoritative" servers. In this case, the response came from a different server—one that retrieved the information from the authoritative source and typically stores a temporary copy (a cache) to enable faster future responses.
- **`Name: example.com`**
The domain name for which the response was received.
- **`Addresses:`**
The addresses associated with `example.com`:
- `2606:2800:21f:cb07:6820:80da:af6b:8b2c`: An IPv6 address. In DNS, this is stored as an **AAAA** record.
- `93.184.215.14`: An IPv4 address. This is stored as an **A** record.

**The Second Command: `nslookup example.com 1.1.1.1`**
- `1.1.1.1`: The specific DNS server to query, overriding the default server configured on the computer. This change applies only to this specific command. - **`Server: one.one.one.one`** and **`Address: 1.1.1.1`**
The name and address of the server that responded this time: a public DNS server operated by Cloudflare.

**Why query two servers?** \
Comparing the results helps determine whether the issue lies with your DNS server:

| Your Server | `1.1.1.1` | What this suggests |
|---|---|---|
| Responds | Responds with the same result | Name resolution is working correctly; the issue likely lies elsewhere |
| No response | Responds | The problem is with your DNS server |
| No response | No response | The name is incorrect, or there is a network issue |
| Responds | Responds with a different address | Could be an outdated record, or a website that returns different addresses based on location. <br> **Security note:** This could also indicate DNS Spoofing—a scenario where an attacker tricks a victim into receiving a fake address, redirecting them to the attacker's own website. |

### Connections and Ports
**`netstat`** displays a computer's network connections and open ports. A port is a number that indicates which software program on the computer the data is intended for.

| Option | Purpose |
|---|---|
| `-a` | Displays all established connections and listening ports |
| `-b` | Displays the program behind each connection or port. **Requires administrator privileges** |
| `-o` | Displays the process ID (PID) |
| `-n` | Displays addresses and ports as numbers, without resolving them into names |

```text
C:\>netstat -abon
Active Connections
  Proto  Local Address          Foreign Address        State           PID 
  TCP    0.0.0.0:22             0.0.0.0:0              LISTENING       2116
 [sshd.exe]
  TCP    0.0.0.0:135            0.0.0.0:0              LISTENING       820
  RpcSs 
 [svchost.exe]
[...]
  TCP    0.0.0.0:49669          0.0.0.0:0              LISTENING       2036
 [spoolsv.exe]
  TCP    0.0.0.0:49670          0.0.0.0:0              LISTENING       584 
 Can not obtain ownership information
  TCP    0.0.0.0:49686          0.0.0.0:0              LISTENING       592
 [lsass.exe]
  TCP    10.10.230.237:22       10.11.81.126:53486     ESTABLISHED     2116 
 [sshd.exe]
 [...]
 ```

**Explanation of the output:**

**The Columns**
- **`Proto`**: The protocol. TCP establishes a connection before transferring data and ensures that everything arrives.
- **`Local Address`**: The address and port on this computer.
- **`Foreign Address`**: The address and port on the other end.
- **`State`**: The connection state. `LISTENING` indicates that the software is waiting for connections, while `ESTABLISHED` indicates an active connection.
- **`PID`**: The Process ID.

In the `Local Address` column, the address `0.0.0.0` indicates that the software accepts connections via all of the computer's IPv4 addresses. In the `Foreign Address` column, `0.0.0.0:0` indicates that there is no remote party yet.

**The Rows**
- **Port 22, `[sshd.exe]`, PID 2116** - An SSH server—a protocol for remotely controlling a computer via a command line over an encrypted connection.
- **Port 135, `RpcSs`, `[svchost.exe]`, PID 820**
   - RPC (Remote Procedure Call) allows one program to trigger an action in another program, potentially on a different computer.
   - `RpcSs` is the Windows service that manages this.
   - `svchost.exe` is a process that runs Windows services; hence, the service name appears separately.

**`[...]`** - Rows omitted from the output.

- **Port 49669, `[spoolsv.exe]`, PID 2036** - Print Spooler—the service that manages the print queue.
- **Port 49670, `Can not obtain ownership information`, PID 584** - Windows could not identify the program. This occurs with protected system processes, even when running with administrator privileges.
**Port 49686, `[lsass.exe]`, PID 592** - The process responsible for authenticating users during Windows login. **Security note:** It stores authentication credentials in memory, making it a common target for attackers.

Ports 49669, 49670, and 49686 fall within the 49152–65535 range, from which Windows dynamically assigns ports; therefore, these numbers may change after a system restart.

**`10.10.230.237:22` ↔ `10.11.81.126:53486`, `ESTABLISHED`, PID 2116** - An active SSH connection: the computer at `10.11.81.126` is connected to port 22 on this machine. `53486` is a temporary (ephemeral) port selected on the connecting side.

**Security Usage**

This command helps identify suspicious activity. Look for:
- A port in the `LISTENING` state that you do not recognize.
- An `ESTABLISHED` connection to an unknown address.
- Software that is not supposed to communicate over the network.
         
---

## File and Disk Management

### Working With Directories

| Command | Purpose |
|---|---|
| `cd` | Displays the current drive and directory |
| `cd target_directory` | Moves into a directory |
| `cd ..` | Moves up one level |
| `cd \` | Moves to the root of the drive |
| `dir` | Lists the contents of the current directory |
| `dir /a` | Also displays hidden and system files |
| `dir /s` | Displays files in the current directory and all subdirectories |
| `tree` | Displays the directory structure visually |
| `mkdir directory_name` | Creates a directory |
| `rmdir directory_name` | Deletes a directory |

### Working With Files

| Command | Purpose |
|---|---|
| `type file.txt` | Displays the full contents of a text file |
| `more file.txt` | Displays a long text file one page at a time |
| `copy test.txt test2.txt` | Copies a file |
| `move test2.txt ..` | Moves a file, in this case one level up |
| `del file.txt` / `erase file.txt` | Deletes a file |

When viewing a file with `more`, `Spacebar` moves by one page and `Enter` moves by one line.

### Wildcards
The `*` character refers to multiple files at once. For example, this copies every `.md` file to `C:\Markdown`:

```shell-session
copy *.md C:\Markdown
```

### Practice

<img width="393" height="723" alt="Practice" src="https://github.com/user-attachments/assets/0a7ba06d-5772-43ea-a6db-fdd2aa874fb6" />

I used `cd`, `dir`, and `type` to navigate from the root of the C drive, locate a file, and read its contents.

---

## Task and Process Management

These commands provide functionality similar to Task Manager.

**`tasklist`** lists the running processes, including their name, PID, session, and memory usage.

The list can be filtered with `/FI`. For example, this displays only `sshd.exe` processes:

```shell-session
tasklist /FI "imagename eq sshd.exe"
```

- `imagename` – The name of the process
- `eq` – Equals

**`taskkill`** terminates a process using its PID:

```shell-session
taskkill /PID 4567
```

All available filters can be viewed with `tasklist /?`.

---

## Conclusion

### Additional Commands

1. `chkdsk`- checks a drive for errors and can also repair them. It requires administrator privileges.

**What it checks**
- **File system:** The structure Windows uses to keep track of which files are on the drive, their names, and where each one is stored. This record can become corrupted—for example, if the computer shuts down while data is being written.
- **Bad sectors:** A sector is a small storage unit on a drive. A "bad sector" is one that can no longer be reliably read from or written to. This check is performed only when the `/r` flag is used.

**How ​​to use it** \
Check only:

```
chkdsk C:
```

`chkdsk`: The command that checks the drive. \
`C:`: The drive being checked.

This displays any errors found but does not perform any repairs.

Repairing errors:

```
chkdsk C: /f
```

`/f`: Fixes errors in the file system.

Repairing errors and searching for bad sectors:

```
chkdsk C: /r
```

`/r`: Locates bad sectors and attempts to recover data from them. This includes all the functions of `/f` and can take several hours on a large drive.

**When to use it**
- Files fail to open, or you receive a message stating that they are corrupted.
- The computer has shut down unexpectedly.
- The computer is running very slowly or freezes when accessing files.

**How ​​does `chkdsk` repair a drive?**
`chkdsk` does not physically repair the drive. Instead, it repairs the **record** of the files and marks damaged areas so that they are no longer used.

NTFS, the standard Windows file system, contains a table called the **MFT**. Every file and folder has an entry in this table, detailing its name, size, and location on the drive. `chkdsk` compares these various records to identify any inconsistencies.

**What the `/f` flag repairs**

The check is performed in three stages:

1. **File records:** It verifies that every entry in the MFT is valid. If an entry is damaged beyond repair, it is deleted—which may result in the loss of the associated file.
2. **Folders:** It ensures that the contents listed within each folder match the MFT. 
- If a folder lists a file that has no corresponding MFT entry, the name is removed from the folder. 
- If an MFT entry exists for a file, but the file does not appear in any folder, `chkdsk` attempts to restore it to its proper location. If that is not possible, it saves the file into a folder named `found.000`.
3. **Permissions:** It checks the records that determine who is authorized to access each file.

It also corrects the records regarding free space—for example, by identifying areas marked as "occupied" even though no file is actually using them. 

**What `/r` Adds**

4. **Reads the areas where files are stored.**
5. **Reads the free space.**

When it encounters a sector that cannot be read:
- It recovers any data that is still readable and moves it to a healthy area.
- It marks the area as defective, so Windows will no longer store data there.
- Data that cannot be read is lost.

**What It Cannot Do**

- **Fix physical damage.** The sector remains defective; it is simply taken out of use. If an increasing number of defective sectors appear, you should back up your data and replace the drive.
- **Restore destroyed content.** The goal is to ensure the file system records are intact; consequently, a file might still appear after the repair, but it could be incomplete or fail to open.

2. `driverquery` displays a list of the drivers (device drivers) installed on the computer.

A **driver** is software that enables Windows to communicate with a hardware component, such as a graphics card, printer, or network adapter. Windows sends a general request—for example, "print"—and the driver translates it into instructions that the specific component understands. There are also drivers that are not related to hardware, such as those for antivirus software.

**Basic Usage**

```
`driverquery`
```

Example output:

```text
Module Name  Display Name           Driver Type   Link Date
============ ====================== ============= ======================
disk         Disk Driver            Kernel        5/12/2021 3:14:07 AM
Ntfs         Ntfs                   File System   8/3/2021 9:20:11 PM
```

**Explanation of the output:**
- **`Module Name`**: The short name of the driver.
- **`Display Name`**: The full name.
- **`Driver Type`**: The type. `Kernel` refers to a driver that runs in the kernel—the core part of Windows that has full access to hardware and memory. `File System` refers to a driver that handles the file system.
- **`Link Date`**: The date the driver file was built by the manufacturer (not the installation date). For some drivers, this date may be missing or appear illogical.

**Useful Parameters**

```
`driverquery /v`
```

`/v`: Displays more details, such as whether the driver is currently running and the location of its file.

```
`driverquery /si`
```

`/si`: Displays information regarding the digital signature. A signature makes it possible to verify who published the driver and to ensure that the file has not been altered since.

```text
DeviceName                     InfName       IsSigned Manufacturer
============================== ============= ======== =========================
Disk drive                     disk.inf      TRUE     (Standard disk drives)
Example USB Device             oem12.inf     FALSE    Example Company
```

**Explanation of the output:**
- `DeviceName`: The name of the device that the driver operates.
- `InfName`: The name of the INF file—a text file containing instructions that Windows uses to install the driver. A filename beginning with "oem" typically indicates a driver that was added to Windows after the initial installation, rather than one that came pre-installed.
- `IsSigned`: Indicates whether the driver has a digital signature. `TRUE` means it does, while `FALSE` means no signature was found.
- `Manufacturer`: The manufacturer.

**In the example:** The driver in the first row has a signature, whereas the driver in the second row does not. Therefore, it is worth investigating the second one: who is the manufacturer, and where was the driver installed from?
A `FALSE` value does not prove that the driver is malicious; rather, it means that—lacking a signature—it is impossible to verify who published it or to confirm that it has not been altered.

**When to use it**

- **Troubleshooting:** If a component is not working or the computer crashes (showing a "blue screen"), you can use this to check whether a driver is present, active, or outdated.
- **Security:** To search for unsigned or unrecognized drivers. A malicious driver operating at the kernel level can gain near-total control over the computer and remain hidden from antivirus software.

**This command only displays information. To update or remove a driver, use Device Manager.**

3. `sfc /scannow` checks the integrity of Windows system files and replaces any corrupted files with healthy copies. **It requires running CMD as an administrator.**

- `sfc`: Short for "System File Checker"—the tool used to verify system files.
- `/scannow`: Scans all protected system files and repairs them whenever possible.

**System files** are the files Windows requires to function. They can become corrupted due to sudden shutdowns, failed updates, disk errors, or malicious software.

**How ​​the repair process works**

1. Windows stores copies of system files in the `C:\Windows\WinSxS` folder.
2. The command verifies whether each file matches its original, correct version.
3. If a file has been altered or is missing, it is replaced using a copy from that folder.

The scan typically takes anywhere from a few minutes to half an hour. Do not close the window while the process is running.

**Possible Results**

| Message | Meaning |
|---|---|
| `did not find any integrity violations` | All files are intact. |
| `found corrupt files and successfully repaired them` | Corrupted files were found and repaired. It is recommended to restart your computer. |
| `found corrupt files but was unable to fix some of them` | Some files could not be repaired—likely because the backup copies are also corrupted. |
| `could not perform the requested operation` | The scan failed to execute. | You can try again in Safe Mode—a mode in which Windows loads using only the essential components. |

**If the repair was unsuccessful**

First, repair the system files themselves:

`DISM /Online /Cleanup-Image /RestoreHealth`

- `DISM`: A tool for maintaining the Windows installation.
- `/Online`: Operates on the currently running instance of Windows. This has **nothing** to do with the internet.
- `/Cleanup-Image`: Performs checks and repairs on the installation.
- `/RestoreHealth`: Identifies corrupted files and replaces them—typically by downloading fresh copies via Windows Update.

Afterward, run `sfc /scannow` again.

**Difference from `chkdsk`**

- `chkdsk` checks the **drive** (disk): it examines the file system (file records) and checks for bad sectors.
- `sfc` checks the **Windows system files themselves**. It does not repair other software or personal files.

If you suspect an issue with the disk, run `chkdsk` first; a damaged disk could re-corrupt files that have already been repaired.

| Command | Purpose |
|---|---|
| `shutdown /s` | Shuts down the computer |
| `shutdown /r` | Restarts the computer |
| `shutdown /a` | Aborts a scheduled shutdown or restart |

### Useful Techniques
- `command /?` – Displays the help page of most commands
- `echo Hello > hello.txt` – Creates a new file; if the file already exists, it deletes all its content and overwrites it.
- `echo World >> hello.txt` - Adds the new text on a new line at the end of the file, while preserving everything already written in it.
- **Opening a text editor (similar to gedit on Linux):** Type `notepad hello.txt` – this command will open Windows Notepad with the file, allowing you to edit it freely and save your changes.

---

## Key Takeaways
- The command line is fast, lightweight, and well suited to automation and remote management
- `ipconfig`, `ping`, `tracert`, and `nslookup` help locate the source of a network problem
- `netstat -abon` connects each open port to the program and PID behind it
- Files, directories, and processes can all be managed without a graphical interface
- `/?` and `more` make it easier to learn new commands and read long output
