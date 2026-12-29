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

**`tracert target_name`** (trace route) displays the routers on the way to the target.  
It relies on routers sending a notification when they drop a packet whose time-to-live (TTL) has reached zero. Routers that do not respond appear as `Request timed out`.

### DNS Lookup
**`nslookup`** finds the IP address of a host or domain:
- `nslookup example.com` – Uses the default DNS server
- `nslookup example.com 1.1.1.1` – Uses a specific DNS server, in this case `1.1.1.1`

### Connections and Ports
**`netstat`** displays current network connections. Without options, it shows established connections only.

| Option | Purpose |
|---|---|
| `-a` | Displays all established connections and listening ports |
| `-b` | Displays the program behind each connection or port |
| `-o` | Displays the process ID (PID) |
| `-n` | Displays addresses and ports as numbers |

The options can be combined as `netstat -abon`. In the room's example, this showed that `sshd.exe` was listening on port 22 (SSH), along with its PID.

---

## Task 4: File and Disk Management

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
I used `cd`, `dir`, and `type` to navigate from the root of the C drive, locate a file, and read its contents.

---

## Task 5: Task and Process Management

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

## Task 6: Conclusion

### Additional Commands

| Command | Purpose |
|---|---|
| `chkdsk` | Checks the file system and disk volumes for errors and bad sectors |
| `driverquery` | Displays the installed device drivers |
| `sfc /scannow` | Scans system files for corruption and repairs them if possible |
| `shutdown /s` | Shuts down the computer |
| `shutdown /r` | Restarts the computer |
| `shutdown /a` | Aborts a scheduled shutdown or restart |

### Useful Techniques
- `command /?` – Displays the help page of most commands
- `more file.txt` – Displays a text file page by page
- `some_command | more` – Displays long command output page by page
- `echo Hello > hello.txt` – Creates a small text file, which can be read with `type hello.txt`

---

## Key Takeaways
- The command line is fast, lightweight, and well suited to automation and remote management
- `ipconfig`, `ping`, `tracert`, and `nslookup` help locate the source of a network problem
- `netstat -abon` connects each open port to the program and PID behind it
- Files, directories, and processes can all be managed without a graphical interface
- `/?` and `more` make it easier to learn new commands and read long output
