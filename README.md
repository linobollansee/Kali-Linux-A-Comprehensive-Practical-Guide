# Kali Linux: A Comprehensive Practical Guide

> **Audience:** Beginners through intermediate Linux users who want to
> learn Kali Linux for cybersecurity, penetration testing, digital
> forensics, and security research.\
> **Scope:** This guide explains the operating system, setup, Linux
> fundamentals, networking, common security tools, safe lab workflows,
> reporting, troubleshooting, and further study.\
> **Safety and authorization:** Use security tools only on systems you
> own or have explicit permission to assess. A tool being included in
> Kali does not make every use of it lawful or ethical. Never test
> public systems, other people's accounts, workplace networks, or shared
> infrastructure without written authorization and a clearly defined
> scope.

------------------------------------------------------------------------

## Table of contents

1.  [What Kali Linux is](#1-what-kali-linux-is)
2.  [What Kali is not](#2-what-kali-is-not)
3.  [Kali's relationship to Debian and
    Linux](#3-kalis-relationship-to-debian-and-linux)
4.  [Choosing an installation
    method](#4-choosing-an-installation-method)
5.  [Installing Kali safely](#5-installing-kali-safely)
6.  [First boot and initial
    configuration](#6-first-boot-and-initial-configuration)
7.  [The Linux command line](#7-the-linux-command-line)
8.  [Files, directories, and
    permissions](#8-files-directories-and-permissions)
9.  [Users, groups, and privilege
    management](#9-users-groups-and-privilege-management)
10. [Packages and software
    management](#10-packages-and-software-management)
11. [Processes, services, and system
    administration](#11-processes-services-and-system-administration)
12. [Networking fundamentals](#12-networking-fundamentals)
13. [Wireless networking concepts](#13-wireless-networking-concepts)
14. [Kali's tool ecosystem](#14-kalis-tool-ecosystem)
15. [Reconnaissance and asset
    discovery](#15-reconnaissance-and-asset-discovery)
16. [Scanning and service
    enumeration](#16-scanning-and-service-enumeration)
17. [Web application security
    testing](#17-web-application-security-testing)
18. [Password security and authentication
    testing](#18-password-security-and-authentication-testing)
19. [Packet analysis](#19-packet-analysis)
20. [Digital forensics and incident
    response](#20-digital-forensics-and-incident-response)
21. [Reverse engineering and malware
    analysis](#21-reverse-engineering-and-malware-analysis)
22. [Scripting and automation](#22-scripting-and-automation)
23. [Virtual machines, containers, and lab
    design](#23-virtual-machines-containers-and-lab-design)
24. [A repeatable penetration-testing
    workflow](#24-a-repeatable-penetration-testing-workflow)
25. [Documentation and reporting](#25-documentation-and-reporting)
26. [Troubleshooting](#26-troubleshooting)
27. [Security, privacy, and operational
    safety](#27-security-privacy-and-operational-safety)
28. [Learning roadmap and practice
    projects](#28-learning-roadmap-and-practice-projects)
29. [Glossary](#29-glossary)
30. [Command quick reference](#30-command-quick-reference)
31. [Official resources](#31-official-resources)

------------------------------------------------------------------------

## 1. What Kali Linux is

**Kali Linux** is a Debian-derived Linux distribution maintained by
**Offensive Security**. It is designed for professional penetration
testing, security auditing, digital forensics, reverse engineering, and
related information-security work.

Kali combines a conventional Linux operating system with a curated
collection of security tools, desktop environments, documentation, and
configuration choices intended to support security workflows.

Typical users include:

-   Penetration testers assessing systems under contract.
-   Security engineers validating defenses.
-   Digital-forensics practitioners examining evidence.
-   Incident responders investigating suspicious activity.
-   Students learning networking, operating systems, and security.
-   Capture-the-Flag (CTF) participants working in intentionally
    vulnerable environments.
-   Developers testing the security of applications they build.

Kali is available for several architectures and deployment styles.
Common choices include an installer image for a physical computer, a
virtual-machine image, a live image, and images for selected
single-board computers and cloud platforms. Availability and exact
instructions vary by release and platform.

### Why use a purpose-built distribution?

A normal Linux distribution can run many of the same tools. Kali's value
is convenience and integration:

-   Security tools are packaged and organized for a security-focused
    workflow.
-   The system has extensive documentation and a large learning
    community.
-   Official images are available for common lab and assessment
    environments.
-   It is easy to create a disposable virtual machine and restore a
    snapshot.
-   Tool categories make it easier to discover related utilities.

Kali is not magic. Knowing the tool names is much less important than
understanding operating systems, TCP/IP, DNS, HTTP, authentication,
cryptography, and the systems being tested.

## 2. What Kali is not

Kali is not:

-   A shortcut to becoming a security professional.
-   A guarantee that a test is legal or authorized.
-   A system that makes a user anonymous or untraceable.
-   A replacement for learning Linux and networking.
-   A general-purpose desktop distribution optimized for every everyday
    task.
-   A guarantee that every included tool is safe to run on every
    network.
-   A substitute for backups, change control, evidence handling, or
    professional judgment.

Many tools can disrupt services, lock accounts, alter data, or trigger
security monitoring. Some are designed to generate large volumes of
traffic. Understand the effects of a command before running it.

## 3. Kali's relationship to Debian and Linux

Linux is the kernel: the core component that manages hardware, memory,
processes, devices, and system calls. A Linux distribution combines the
kernel with system libraries, utilities, a package manager,
applications, and a release process.

Kali is based on Debian. It uses Debian-style package management and
many familiar Linux conventions.

Important concepts:

-   **Kernel:** The core of the operating system.
-   **Distribution (distro):** A packaged operating-system environment.
-   **Shell:** A command interpreter, commonly Bash or Zsh.
-   **Terminal emulator:** A graphical application that displays a shell
    session.
-   **Package:** A software unit installed and tracked by the package
    manager.
-   **Repository:** A signed collection of packages.
-   **Desktop environment:** The graphical workspace, such as Xfce.
-   **Root:** The system administrator account, with broad privileges.
-   **Filesystem:** The hierarchy through which files and devices are
    accessed.

Useful system-identification commands:

``` bash
cat /etc/os-release
uname -a
uname -r
hostnamectl
whoami
id
pwd
```

`/etc/os-release` describes the distribution. `uname` reports kernel
information. `id` shows the current user's identity and groups.

## 4. Choosing an installation method

Choose the deployment style based on your goals and risk tolerance.

### Virtual machine (best starting point for most learners)

A virtual machine (VM) runs Kali as a guest operating system inside a
host operating system.

Advantages:

-   Snapshots let you return to a known state.
-   The guest can be isolated from the host and local network.
-   You can create separate machines for Kali and intentionally
    vulnerable targets.
-   It avoids repartitioning your main computer.
-   You can experiment without making Kali your everyday operating
    system.

Disadvantages:

-   Performance depends on available RAM, CPU, and storage.
-   Wireless hardware access may be limited or require a compatible USB
    adapter.
-   VM networking can be confusing at first.

Common virtualization platforms include VirtualBox, VMware products, and
Hyper-V. Follow the current vendor and Kali documentation for supported
versions and settings.

### Live USB

A live USB boots Kali without installing it to the computer's internal
drive. Persistence can be configured on supported setups to retain
selected changes.

Advantages:

-   Useful for portable work and hardware compatibility checks.
-   Can avoid changing the internal disk.
-   Useful for forensic workflows when carefully configured.

Disadvantages:

-   Performance may be limited by USB storage.
-   Changes may not persist unless configured.
-   Accidentally mounting or writing to internal disks can alter
    evidence or data.

### Full installation

A full installation places Kali on a computer's storage.

Advantages:

-   Direct hardware access.
-   No virtualization overhead.
-   Persistent configuration and storage.

Disadvantages:

-   Partitioning mistakes can destroy data.
-   Dual-boot configuration adds complexity.
-   A dedicated security workstation needs careful maintenance.

Back up important data before changing partitions or installing an
operating system.

### Cloud and hosted environments

Cloud images can be useful for remote labs and controlled testing. They
are not automatically isolated: cloud networks, public IP addresses,
provider terms, and shared services all matter. Confirm the provider's
acceptable-use rules and configure network access deliberately.

## 5. Installing Kali safely

### Download from the official source

Start at the official Kali website:

-   Downloads: <https://www.kali.org/get-kali/>
-   Installation documentation:
    <https://www.kali.org/docs/installation/>

Avoid unofficial repackaged images. A tampered installer can compromise
the entire machine.

### Verify the download

Kali publishes checksums and verification information for official
images. Verify the downloaded image using the method documented for that
release.

A typical Linux checksum check looks like:

``` bash
sha256sum kali-linux-*.iso
```

Compare the resulting digest with the official value obtained through a
trusted channel. A matching checksum helps detect corruption or
substitution; it does not by itself prove that the source website or
your entire download chain was trustworthy.

### Basic VM planning

A reasonable learning VM depends on the host and the workload. A
lightweight desktop and basic command-line exercises need less memory
than multiple simultaneous tools, browsers, and analysis applications.

Plan for:

-   Enough RAM for both host and guest.
-   Adequate free disk space for the VM, updates, tools, and snapshots.
-   A supported virtual CPU configuration.
-   A network mode appropriate to the lab.
-   A snapshot before major changes.

Do not blindly allocate all host resources to the guest.

### Network modes

-   **NAT:** The VM typically reaches the internet through the host's
    network translation. Inbound reachability is restricted unless
    configured.
-   **Bridged:** The VM appears as a separate device on the local
    network. This increases exposure and should be used only when
    intended.
-   **Host-only:** The VM communicates with the host and possibly other
    host-only guests, without ordinary external network access.
-   **Internal network:** Guests on the same virtual internal network
    can communicate, while the host may not participate.

For a beginner lab, an isolated internal or host-only network is usually
safer than bridging vulnerable target machines onto a home or workplace
LAN.

## 6. First boot and initial configuration

After installation:

1.  Log in using the account you created during setup.
2.  Confirm the system release and kernel.
3.  Check date, time, keyboard layout, display, and network
    configuration.
4.  Update packages using the official Kali repository configuration.
5.  Install only the tools you need.
6.  Create a snapshot or backup before substantial experiments.

Useful checks:

``` bash
whoami
id
cat /etc/os-release
uname -r
ip address
ip route
timedatectl
df -h
free -h
```

### Update Kali

Kali is a rolling distribution: packages are updated continuously rather
than only through occasional fixed major releases. Read update notices
and use the supported package manager workflow.

A common update sequence is:

``` bash
sudo apt update
sudo apt full-upgrade
```

-   `apt update` refreshes local package indexes.
-   `apt full-upgrade` upgrades installed packages and may install or
    remove packages to resolve dependencies.

Review the proposed changes before confirming. Do not interrupt a
package upgrade unless necessary. If a release-specific instruction
differs, follow the current official Kali documentation.

Remove downloaded package files if disk space is needed:

``` bash
sudo apt clean
sudo apt autoremove
```

Review the removal list before accepting it.

### Time and time zones

Correct time is important for TLS, logs, event correlation, and forensic
timelines.

``` bash
timedatectl
```

Use the desktop settings or `timedatectl` according to your environment.
Do not change timestamps on evidence files during forensic work.

## 7. The Linux command line

The shell is one of the most important tools to learn. Commands usually
follow this pattern:

``` text
command [options] [arguments]
```

Examples:

``` bash
pwd
ls -lah
date
echo "Hello, Kali"
```

### Getting help

``` bash
man ls
ls --help
apropos network
whatis chmod
```

-   `man` opens a manual page.
-   `--help` often prints a concise usage summary.
-   `apropos` searches manual-page descriptions.
-   `whatis` gives a short description when a manual database entry
    exists.

Manual pages commonly use sections. For example, `man 5 passwd` opens
the manual for the passwd file format rather than the `passwd` command.

### Paths

-   `/` is the filesystem root.
-   `/home/username` is a user's home directory.
-   `~` expands to the current user's home directory.
-   `.` means the current directory.
-   `..` means the parent directory.
-   An absolute path begins with `/`.
-   A relative path is interpreted from the current directory.

``` bash
pwd
cd /etc
cd ..
cd ~
```

### Listing and inspecting files

``` bash
ls
ls -la
file example.bin
stat example.txt
du -sh .
df -h
```

`ls -la` includes hidden entries. Hidden filenames usually begin with a
dot. `file` identifies a file based on its contents and metadata, not
just its extension.

### Reading text

``` bash
cat /etc/os-release
less /var/log/syslog
head -n 20 example.txt
tail -n 50 example.txt
tail -f application.log
```

`less` is useful for large files. Press `q` to quit. `tail -f` follows a
growing log.

### Searching

``` bash
grep "error" application.log
grep -in "failed" application.log
grep -R "Listen" /etc/apache2/
find ~/Documents -type f -name "*.txt"
```

-   `grep` searches text.
-   `find` searches directory trees.
-   `-i` ignores case.
-   `-n` displays line numbers.
-   `-R` recursively searches directories.

### Creating, copying, moving, and deleting

``` bash
mkdir notes
mkdir -p labs/network/week1
touch notes/todo.txt
cp notes/todo.txt notes/todo-backup.txt
mv notes/todo-backup.txt notes/archive.txt
rm notes/archive.txt
rmdir empty-directory
```

Be careful with `rm`. It normally does not move files to a graphical
trash bin. Recursive deletion can remove large directory trees.

Avoid copying commands from untrusted sources, especially commands
involving `sudo`, `rm`, shell substitutions, pipes, or downloaded
scripts.

### Redirection and pipes

``` bash
command > output.txt
command >> output.txt
command 2> errors.txt
command > all-output.txt 2>&1
command_a | command_b
```

-   `>` replaces a file's contents.
-   `>>` appends.
-   `2>` redirects standard error.
-   `|` sends one command's standard output to another command's
    standard input.

Example:

``` bash
ip address | less
```

### Quoting and special characters

The shell interprets spaces, wildcards, variables, and special
characters. Quote paths containing spaces:

``` bash
cd "My Lab Files"
```

Single quotes generally preserve literal characters. Double quotes still
allow variable expansion:

``` bash
name="Kali learner"
echo "$name"
echo '$name'
```

### Variables and environment

``` bash
echo "$HOME"
echo "$PATH"
env
printenv
```

`PATH` is the list of directories searched for executable commands.
Avoid adding untrusted or writable directories to a privileged user's
`PATH`.

### Command history

``` bash
history
```

History may contain sensitive values if secrets were typed directly into
commands. Avoid putting passwords, tokens, or private keys in
command-line arguments. Use safer prompts, secret stores, or protected
files where appropriate.

## 8. Files, directories, and permissions

Linux represents files, directories, devices, and many system interfaces
through a filesystem hierarchy.

Common directories:

  -----------------------------------------------------------------------
  Directory                           Purpose
  ----------------------------------- -----------------------------------
  `/`                                 Filesystem root

  `/home`                             User home directories

  `/root`                             Root user's home

  `/etc`                              System configuration

  `/var`                              Variable data such as logs and
                                      caches

  `/var/log`                          Log files

  `/tmp`                              Temporary files

  `/usr`                              Most user-space programs and shared
                                      resources

  `/bin`, `/sbin`                     Essential commands; often merged
                                      into `/usr` on modern systems

  `/opt`                              Optional third-party software

  `/dev`                              Device interfaces

  `/proc`                             Process and kernel information

  `/sys`                              Kernel and device information

  `/mnt`, `/media`                    Common mount points
  -----------------------------------------------------------------------

### Permission model

Traditional Unix permissions define access for:

-   Owner (`u`)
-   Group (`g`)
-   Others (`o`)

Each class can have read (`r`), write (`w`), and execute (`x`)
permissions.

For a regular file: - Read means reading contents. - Write means
changing contents. - Execute means running it as a program, subject to
other requirements.

For a directory: - Read means listing entries. - Write means creating,
deleting, or renaming entries, subject to permissions and sticky-bit
rules. - Execute means traversing/searching the directory.

Inspect permissions:

``` bash
ls -l
```

Example:

``` text
-rwxr-xr-- 1 alice developers 1200 Jan 1 10:00 script.sh
```

Change permissions:

``` bash
chmod u+x script.sh
chmod 640 private.txt
```

The numeric values are sums of read=4, write=2, execute=1. Thus `640`
means owner read/write, group read, and no permissions for others.

Change ownership:

``` bash
sudo chown alice:developers private.txt
```

Use the least permissive access that supports the task. Avoid using
`chmod -R 777` as a generic fix; it can expose or damage the security of
a system.

### Links

-   A hard link is another directory entry for the same underlying file
    data.
-   A symbolic link points to a path.

``` bash
ln original.txt hardlink.txt
ln -s original.txt symlink.txt
```

A symbolic link can become broken if its target is moved or removed.

## 9. Users, groups, and privilege management

Linux uses user and group identities to control access.

``` bash
whoami
id
groups
getent passwd
getent group
```

Create and manage accounts only when you understand the consequences:

``` bash
sudo adduser student
sudo passwd student
sudo usermod -aG groupname student
```

The `-a` option matters with `usermod -G`: without append mode, existing
supplementary group memberships may be replaced.

### Root and sudo

The root account has broad system privileges. `sudo` runs a permitted
command with elevated privileges:

``` bash
sudo apt update
sudo systemctl status ssh
```

Good habits:

-   Use a normal account for everyday work.
-   Elevate only the command that needs it.
-   Read commands before running them.
-   Do not run random scripts as root.
-   Do not share administrator credentials.
-   Keep `sudo` configuration restrictive.

Check sudo permissions:

``` bash
sudo -l
```

## 10. Packages and software management

Kali uses APT and Debian package formats.

Search for packages:

``` bash
apt search wireshark
apt show wireshark
```

Install or remove software:

``` bash
sudo apt install package-name
sudo apt remove package-name
sudo apt purge package-name
```

`remove` normally leaves package configuration behind; `purge` removes
package configuration files managed by the package system. Neither
guarantees removal of every user-created file.

Inspect installed packages:

``` bash
dpkg -l
dpkg -L package-name
dpkg -S /path/to/file
```

### Kali metapackages

Kali provides metapackages that install curated sets of tools. These are
convenient, but installing every available toolset is usually
unnecessary and can consume substantial disk space.

Choose a focused toolset based on your work and consult the official
metapackage documentation:

<https://www.kali.org/docs/general-use/metapackages/>

### Repository hygiene

Use official Kali repositories for a Kali installation. Mixing
repositories from unrelated Debian or Ubuntu releases can create
dependency conflicts and break the system. Do not add a repository
merely because a forum post says it contains a newer package.

## 11. Processes, services, and system administration

A process is a running program with a process ID (PID).

``` bash
ps aux
top
pgrep firefox
```

Stop a process gracefully:

``` bash
kill PID
```

Use stronger signals only when needed. `kill -9` prevents a process from
handling a graceful shutdown and should not be the first choice.

### Services and systemd

Many Linux services are managed by systemd.

``` bash
systemctl status NetworkManager
systemctl list-units --type=service
```

Common actions:

``` bash
sudo systemctl start service-name
sudo systemctl stop service-name
sudo systemctl restart service-name
sudo systemctl enable service-name
sudo systemctl disable service-name
```

-   `start` and `stop` affect the current session.
-   `enable` configures startup at boot.
-   `disable` removes that startup configuration.

Do not enable network-facing services unless you need them.

### Logs

``` bash
journalctl
journalctl -b
journalctl -u NetworkManager
journalctl -p warning
```

Logs can contain usernames, IP addresses, tokens, file paths, and other
sensitive information. Protect them when sharing diagnostic output.

### Storage and mounts

``` bash
lsblk
blkid
df -h
du -sh ~/Downloads
mount
```

Mounting a filesystem gives access to its contents. Before formatting,
partitioning, or mounting evidence media, confirm the device identity
and whether write protection is required. A mistaken device name can
destroy data.

## 12. Networking fundamentals

Security testing requires a solid understanding of networking.

### IP addresses

An IP address identifies a network interface within an IP network.

-   IPv4 uses 32-bit addresses, often written as four decimal octets,
    such as `192.0.2.10`.
-   IPv6 uses 128-bit addresses, usually written in hexadecimal groups.
-   Private IPv4 ranges commonly include `10.0.0.0/8`, `172.16.0.0/12`,
    and `192.168.0.0/16`.
-   Loopback addresses refer to the local machine: commonly `127.0.0.1`
    for IPv4 and `::1` for IPv6.

The `192.0.2.0/24`, `198.51.100.0/24`, and `203.0.113.0/24` ranges are
reserved for documentation examples.

### Subnets and CIDR

CIDR notation expresses a network prefix, such as `192.168.1.0/24`. The
prefix length indicates how many leading bits identify the network. A
`/24` IPv4 network has 256 total addresses, though network and broadcast
conventions affect usable host addresses on traditional subnets.

Learn binary arithmetic and subnetting rather than relying only on
online calculators.

### Ports and protocols

A port identifies an application endpoint on a host. TCP and UDP are
transport protocols.

Common ports include:

  -----------------------------------------------------------------------
                                      Port Common use
  ---------------------------------------- ------------------------------
                                 20/21 TCP FTP data/control in
                                           traditional active/passive
                                           arrangements

                                    22 TCP SSH

                                    25 TCP SMTP

                                53 TCP/UDP DNS

                                 67/68 UDP DHCP

                                    80 TCP HTTP

                                   110 TCP POP3

                                   123 UDP NTP

                                   143 TCP IMAP

                                   443 TCP HTTPS

                                   445 TCP SMB

                                   587 TCP Mail submission

                                   993 TCP IMAPS

                                  3306 TCP MySQL

                                  3389 TCP RDP

                                  5432 TCP PostgreSQL

                                  8080 TCP Common alternate HTTP service
  -----------------------------------------------------------------------

A port number alone does not prove which service is running. Services
can use nonstandard ports, and a port can be filtered, forwarded, or
proxied.

### DNS

DNS translates names to records such as IP addresses.

``` bash
dig example.com
dig A example.com
dig AAAA example.com
dig MX example.com
dig NS example.com
```

Use domains you own or are authorized to investigate for active testing.
DNS data can be cached and may differ by resolver or location.

### Useful network commands

``` bash
ip address
ip route
ip neigh
ss -tulpen
ping -c 4 127.0.0.1
tracepath example.com
curl -I https://example.com
```

`ping` uses ICMP and may be blocked even when a host is reachable. A
failed ping is not proof that a system is offline.

### TCP connection basics

TCP commonly uses a three-way handshake:

1.  Client sends SYN.
2.  Server responds with SYN-ACK.
3.  Client responds with ACK.

Firewalls and network devices can allow, reject, or silently drop
traffic. Understanding these behaviors helps interpret scan results.

### HTTP and HTTPS

HTTP is an application protocol used by web applications. HTTPS is HTTP
protected by TLS.

Important concepts:

-   Request methods such as GET, POST, PUT, PATCH, and DELETE.
-   Status codes such as 200, 301, 400, 401, 403, 404, and 500.
-   Headers such as Host, Cookie, Authorization, and Content-Type.
-   Cookies and session management.
-   TLS certificates, hostnames, trust chains, and expiration.
-   Same-origin policy and browser security controls.

## 13. Wireless networking concepts

Wireless security work requires understanding radio hardware, channels,
authentication, encryption, and regulatory requirements.

Key concepts:

-   **SSID:** The network name advertised by an access point.
-   **BSSID:** The MAC address identifying a particular access-point
    radio.
-   **Channel:** A portion of the radio spectrum used for communication.
-   **WPA2/WPA3:** Wi-Fi security protocols.
-   **802.1X:** Port-based network access control often used with
    enterprise authentication.
-   **Monitor mode:** A wireless interface mode used to observe 802.11
    frames, where supported.
-   **Managed mode:** The ordinary client mode used to connect to a
    Wi-Fi network.

Not every built-in laptop Wi-Fi chipset supports monitor mode or packet
injection. USB adapters vary in chipset, driver support, and kernel
compatibility.

Only assess wireless networks that you own or are explicitly authorized
to test. Do not capture other people's communications or attempt to
access networks without permission. Follow local radio regulations and
the rules of the network owner.

## 14. Kali's tool ecosystem

Kali groups tools by task. The precise selection changes over time as
packages are added, updated, or removed.

A few broad categories:

  -----------------------------------------------------------------------
  Area                    Purpose                 Examples
  ----------------------- ----------------------- -----------------------
  Information gathering   Understand exposed      Nmap, DNS utilities
                          assets and services     

  Vulnerability analysis  Identify potential      OpenVAS/Greenbone
                          weaknesses              components where
                                                  available

  Web testing             Inspect web requests    Burp Suite, OWASP ZAP
                          and application         
                          behavior                

  Password auditing       Evaluate password       John the Ripper,
                          strength and            Hashcat
                          authentication controls 

  Wireless testing        Assess authorized Wi-Fi Aircrack-ng suite
                          configurations          

  Packet analysis         Inspect network traffic Wireshark, tshark

  Exploitation frameworks Validate specific       Metasploit Framework
                          vulnerabilities in      
                          controlled scopes       

  Digital forensics       Examine disk images and Autopsy, Sleuth Kit
                          evidence                

  Reverse engineering     Inspect program         Ghidra, radare2
                          behavior and binaries   

  Fuzzing                 Test software           AFL++ and other fuzzers
                          robustness with         
                          unexpected inputs       

  Privacy and             Support protected       Depends on the specific
  communications          communications and      task
                          research                
  -----------------------------------------------------------------------

Tool names are examples, not endorsements of every use. Confirm package
availability and current documentation before relying on a particular
tool.

### Discover installed tools

``` bash
which nmap
command -v wireshark
apt show nmap
dpkg -l | grep -i nmap
```

The Kali menu and official tool pages can help identify tools. A command
may have a different name from its package.

## 15. Reconnaissance and asset discovery

Reconnaissance is the process of understanding the assets and
information relevant to an assessment.

A responsible workflow begins with scope:

-   Which domains, IP ranges, applications, and devices are in scope?
-   Which activities are allowed?
-   What time windows apply?
-   Are denial-of-service tests prohibited?
-   Who is the emergency contact?
-   How should sensitive data be handled?
-   What evidence and reporting format are expected?

### Passive versus active reconnaissance

-   **Passive reconnaissance** uses information gathered without
    directly probing the target systems, such as public documentation or
    publicly available DNS records.
-   **Active reconnaissance** sends requests or probes to systems and
    can be logged or disruptive.

Passive does not automatically mean risk-free or unrestricted. Public
information may still be sensitive, and terms of service and privacy
laws still apply.

### A safe local discovery exercise

On your own Kali VM, inspect local interfaces and routes:

``` bash
ip address
ip route
ip neigh
```

You can also inspect a lab service you control:

``` bash
curl -I http://127.0.0.1
```

This keeps the exercise local and avoids probing third-party systems.

### Keep a scope record

Record the authorized target identifiers exactly. Do not broaden a scope
from one host to an entire subnet without written approval. A domain can
resolve to third-party infrastructure, a CDN, or shared hosting; verify
ownership and authorization before testing.

## 16. Scanning and service enumeration

Scanning attempts to determine which hosts, ports, and services are
reachable. Enumeration gathers more detail about those services.

**Nmap** is a widely used network discovery and security auditing tool.

For learning, keep scans confined to your own machine or an isolated
lab. Start with a loopback check:

``` bash
nmap 127.0.0.1
```

Read the manual:

``` bash
man nmap
nmap --help
```

Understand these concepts before using advanced scan options:

-   Host discovery.
-   TCP connect scanning versus other scan techniques.
-   UDP scanning and its limitations.
-   Port states such as open, closed, and filtered.
-   Service/version detection.
-   OS fingerprinting and its uncertainty.
-   Timing, retries, and network impact.
-   Output formats and evidence preservation.

A scan result is an observation, not an absolute truth. Firewalls,
proxies, rate limits, NAT, packet loss, and service configuration can
affect results.

### Enumeration questions

For an authorized service, ask:

-   What service appears to be listening?
-   Is the detected version reliable?
-   Is the service expected to be exposed?
-   Is authentication required?
-   Is encryption enabled?
-   Are default or weak configurations present?
-   Is the service supported and patched?
-   Does the service reveal unnecessary information?

Do not assume that a detected version string proves a vulnerability.
Validate findings carefully and avoid destructive proof-of-concept
activity.

## 17. Web application security testing

Web applications combine browsers, servers, APIs, databases, identity
systems, and third-party components. Testing should be systematic and
non-destructive.

### Important areas

-   Authentication and account recovery.
-   Session management and cookie attributes.
-   Access control and authorization.
-   Input validation and output encoding.
-   Injection risks.
-   Cross-site scripting (XSS).
-   Cross-site request forgery (CSRF).
-   Server-side request forgery (SSRF).
-   File upload and download handling.
-   Security headers and TLS configuration.
-   Business logic and workflow abuse.
-   API authorization and data exposure.
-   Error handling and information disclosure.

### Useful tools

-   **Burp Suite:** An intercepting proxy and web security testing
    platform.
-   **OWASP ZAP:** An open-source web application security testing
    proxy.
-   **curl:** A command-line HTTP client.
-   **Browser developer tools:** Inspect requests, responses, cookies,
    storage, and scripts.
-   **Postman or similar API clients:** Help exercise documented APIs.

### A safe local web exercise

If you run a web service on your own machine, inspect its response
headers:

``` bash
curl -I http://127.0.0.1:8000
```

For a local test page, you can start a simple Python HTTP server from a
directory containing files you are comfortable exposing:

``` bash
python3 -m http.server 8000 --bind 127.0.0.1
```

Then visit `http://127.0.0.1:8000` in your browser. Stop the server with
Ctrl+C. Binding to `127.0.0.1` keeps it on the local machine; do not
remove that restriction unless you deliberately want network access and
understand the exposure.

### OWASP guidance

The OWASP Top 10 is a useful awareness document, not a complete testing
methodology. Learn the OWASP Web Security Testing Guide and API Security
Top 10 as well:

-   <https://owasp.org/www-project-top-ten/>
-   <https://owasp.org/www-project-web-security-testing-guide/>
-   <https://owasp.org/www-project-api-security/>

## 18. Password security and authentication testing

Password auditing evaluates whether authentication controls resist
guessing, reuse, theft, and offline cracking.

Learn the difference between:

-   **Password:** A secret used to authenticate.
-   **Hash:** A one-way digest of data; password storage should use a
    password-hashing scheme rather than a fast general-purpose hash.
-   **Salt:** A unique random value added to each password before
    hashing.
-   **Key stretching:** Deliberately increases the cost of password
    guessing.
-   **MFA:** Uses more than one factor, such as a password plus a
    security key.
-   **Rate limiting:** Restricts repeated authentication attempts.
-   **Credential stuffing:** Reuses credentials leaked from other
    services.
-   **Phishing:** Tricks a user into revealing credentials or approving
    access.

Modern password storage commonly uses purpose-built schemes such as
Argon2id, scrypt, bcrypt, or PBKDF2 with appropriate parameters. The
right choice depends on platform and security requirements.

### Password-audit tools

-   **John the Ripper** supports password hash auditing in authorized
    contexts.
-   **Hashcat** performs password recovery and auditing using supported
    hash formats and hardware.

Use these tools only with password material you are authorized to
assess, such as a purpose-built training sample or an approved audit
dataset. Do not attempt to crack someone else's credentials or access
accounts without permission.

### Defensive recommendations

-   Use unique passwords for every service.
-   Prefer a reputable password manager.
-   Enable phishing-resistant MFA where available.
-   Use long passphrases or generated passwords.
-   Monitor for credential reuse and exposed secrets.
-   Store passwords using a modern password-hashing algorithm with
    unique salts.
-   Apply rate limits and anomaly detection.
-   Protect recovery flows and session tokens.

## 19. Packet analysis

Packet analysis examines network traffic to understand communications,
troubleshoot systems, and investigate incidents.

**Wireshark** provides a graphical packet analyzer. **tshark** offers
command-line capture and analysis capabilities.

Important concepts:

-   Capture filter: Limits what is collected during capture.
-   Display filter: Limits what is shown after packets are captured.
-   Protocol dissection: Interprets packet fields.
-   TCP stream: A reconstructed conversation.
-   DNS query/response: Name-resolution exchange.
-   TLS handshake: Negotiation of a protected session.
-   Metadata: Information about communications, even when payloads are
    encrypted.

A safe local exercise is to capture traffic generated by your own local
test application. Use Wireshark's loopback interface if supported by
your platform and inspect traffic to `127.0.0.1`.

Be aware that packet captures can contain passwords, session cookies,
personal information, internal hostnames, and confidential payloads.
Collect only what is necessary, store it securely, and sanitize it
before sharing.

### Useful command-line checks

``` bash
ss -tulpen
ip route
```

These show local sockets and routes without requiring packet capture.

## 20. Digital forensics and incident response

Digital forensics is the disciplined acquisition, preservation,
examination, and reporting of digital evidence. Incident response
focuses on detecting, containing, eradicating, and recovering from
security incidents.

### Core principles

-   Preserve evidence and document every action.
-   Work from verified copies when possible.
-   Minimize changes to original media.
-   Record timestamps and time zones.
-   Calculate cryptographic hashes for evidence integrity.
-   Maintain chain-of-custody records.
-   Separate observations from interpretations.
-   Protect sensitive data and limit access.
-   Use validated tools and document versions.

### Hashing a file

``` bash
sha256sum evidence-copy.img
```

Record the hash, file size, acquisition method, date/time, operator, and
storage location. A hash can help show that a file has not changed since
the hash was calculated; it does not prove that the file was authentic
before acquisition.

### Disk and filesystem analysis

Tools such as The Sleuth Kit and Autopsy can help examine disk images,
filesystem structures, deleted-file remnants, and timelines. Use them on
images you are authorized to analyze.

Do not mount original evidence read-write. Follow forensic procedures
for write blockers, image verification, and evidence handling. A live
system may change simply by being powered on or accessed.

### Incident response lifecycle

A common high-level process is:

1.  Preparation.
2.  Detection and analysis.
3.  Containment.
4.  Eradication.
5.  Recovery.
6.  Post-incident lessons learned.

Containment decisions can destroy volatile evidence or interrupt
business operations. Coordinate with incident leadership and preserve
evidence before making changes where feasible.

## 21. Reverse engineering and malware analysis

Reverse engineering examines software to understand how it works, often
without source code. Malware analysis studies malicious software to
understand its behavior and impact.

### Static analysis

Static analysis examines a file without executing it.

Useful initial checks:

``` bash
file sample.bin
sha256sum sample.bin
strings -a sample.bin | less
```

These commands provide basic clues, not a complete verdict. Strings can
be absent, misleading, or deliberately obfuscated.

Other analysis may include:

-   File headers and executable formats.
-   Imported functions and symbols.
-   Sections and metadata.
-   Disassembly and decompilation.
-   Embedded resources.
-   Digital signatures.
-   Dependencies.

### Dynamic analysis

Dynamic analysis observes behavior during execution. Malware should only
be analyzed in a deliberately isolated, disposable environment with no
access to production systems, personal files, credentials, or
unrestricted networks.

Do not run unknown samples on your everyday computer or a VM that shares
sensitive folders, clipboard contents, credentials, or host devices.
Snapshots alone do not guarantee containment.

### Common tools

Ghidra and radare2 support reverse engineering. Debuggers and
system-monitoring utilities help observe program behavior. Tool choice
depends on the file format and operating system.

For beginners, start with benign open-source programs and small sample
binaries built for learning.

## 22. Scripting and automation

Automation makes repeatable work faster and reduces manual mistakes, but
scripts can also multiply mistakes quickly. Test scripts on sample data
and use safe defaults.

### Bash basics

A simple script:

``` bash
#!/usr/bin/env bash
set -euo pipefail

printf 'Hello from Kali\n'
```

Save it as `hello.sh`, then:

``` bash
chmod +x hello.sh
./hello.sh
```

The options mean:

-   `-e`: Exit when a command fails in many common cases.
-   `-u`: Treat unset variables as errors.
-   `-o pipefail`: Make a pipeline fail if a command within it fails.

These settings are helpful but do not make a script automatically safe.
Bash has subtle error-handling behavior; test important scripts
carefully.

### Variables and loops

``` bash
#!/usr/bin/env bash
set -euo pipefail

for item in alpha beta gamma; do
  printf '%s\n' "$item"
done
```

Quote variables to avoid unexpected word splitting and wildcard
expansion.

### Python

Python is useful for parsing data, automating reports, and interacting
with APIs.

``` python
from pathlib import Path

log_path = Path("sample.log")

if log_path.exists():
    for line_number, line in enumerate(
        log_path.read_text(errors="replace").splitlines(), start=1
    ):
        if "error" in line.lower():
            print(f"{line_number}: {line}")
```

This example reads a local sample log and prints lines containing the
word `error`.

### Version control

Use Git to track scripts, notes, and configuration:

``` bash
git init
git status
git add script.py
git commit -m "Add first analysis script"
```

Never commit passwords, API keys, private keys, tokens, customer data,
or unredacted evidence. Use `.gitignore` and secret-scanning tools, but
remember that removing a secret from the latest commit may not remove it
from repository history.

## 23. Virtual machines, containers, and lab design

A good lab is intentionally designed to prevent accidental impact on
real systems.

### Example learning lab

-   VM 1: Kali workstation.
-   VM 2: A deliberately vulnerable training target.
-   Network: Internal virtual network with no route to the public
    internet unless required.
-   Snapshots: Clean snapshot before each exercise.
-   Shared folders: Disabled unless needed.
-   Clipboard and drag-and-drop: Disabled when testing untrusted
    software.
-   Credentials: Unique lab-only credentials.
-   Notes: Record the goal, scope, commands, results, and cleanup.

Use intentionally vulnerable training platforms only in their documented
lab configuration. Never expose them to the public internet or a shared
home/work network.

### Containers

Containers share the host kernel and are not the same security boundary
as a fully separate VM. They are useful for repeatable application
environments, but a container with privileged access, host mounts, or a
Docker socket can have substantial host access.

Do not treat a container as a safe place to execute malware or untrusted
code without additional isolation.

### Snapshots and backups

A snapshot is useful for reverting a VM, but it is not a substitute for
an independent backup. Keep important notes and evidence outside
disposable VMs, with appropriate protection.

## 24. A repeatable penetration-testing workflow

A professional assessment should be planned, authorized, bounded, and
documented. A generic workflow is:

### Phase 1: Authorization and planning

-   Obtain written authorization.
-   Define targets and exclusions.
-   Define allowed and prohibited techniques.
-   Agree on test windows and emergency contacts.
-   Establish data-handling and retention rules.
-   Agree on reporting and retesting.

### Phase 2: Discovery

-   Confirm the scope.
-   Identify relevant assets.
-   Understand the application's intended function.
-   Gather only information needed for the assessment.
-   Record sources and timestamps.

### Phase 3: Enumeration

-   Identify exposed services and application entry points.
-   Determine authentication boundaries.
-   Map roles, workflows, and trust relationships.
-   Record uncertainty and limitations.

### Phase 4: Vulnerability validation

-   Form a testable hypothesis.
-   Use the least intrusive validation method.
-   Avoid accessing or retaining unnecessary personal data.
-   Do not alter or destroy production data.
-   Stop if unexpected impact occurs.

### Phase 5: Risk analysis

Consider:

-   Likelihood.
-   Impact.
-   Exploit prerequisites.
-   Exposure.
-   Affected assets and users.
-   Existing compensating controls.
-   Business context.

### Phase 6: Reporting

Provide evidence, impact, affected assets, reproduction details
appropriate to the audience, and practical remediation guidance.

### Phase 7: Retesting and closure

Verify fixes within the authorized scope, document residual risk, remove
test accounts or artifacts where agreed, and close out access.

A penetration test is not a contest to run the largest number of tools.
The goal is reliable evidence that helps an owner reduce risk.

## 25. Documentation and reporting

Good notes are essential. Record:

-   Date and time, including time zone.
-   Operator and machine used.
-   Authorized scope.
-   Tool name and version.
-   Relevant configuration.
-   Exact commands or test steps.
-   Observed output.
-   Screenshots or evidence references.
-   Any errors or limitations.
-   Whether a result was independently validated.

### Finding template

For each finding, document:

1.  **Title:** Short and specific.
2.  **Severity:** Explain the rating method.
3.  **Affected asset:** Identify the system or component.
4.  **Summary:** What is wrong?
5.  **Evidence:** What supports the finding?
6.  **Impact:** What could happen?
7.  **Reproduction:** Safe, scoped steps.
8.  **Remediation:** Concrete corrective action.
9.  **References:** Relevant standards or vendor guidance.
10. **Retest result:** Fixed, partially fixed, or unresolved.

Do not include real passwords, live session tokens, private keys, or
unnecessary personal data in a report. Redact evidence before sharing
it.

## 26. Troubleshooting

### APT reports dependency or repository problems

-   Confirm the system uses the official Kali repositories.
-   Check network connectivity and system time.
-   Read the complete APT error before trying fixes.
-   Do not mix repositories from unrelated distributions.
-   Avoid deleting package databases or forcing package operations
    without understanding the issue.

Useful diagnostics:

``` bash
cat /etc/apt/sources.list
apt policy
sudo apt update
```

The actual repository configuration may also include files under
`/etc/apt/sources.list.d/`.

### No network connectivity

``` bash
ip address
ip route
resolvectl status
ping -c 3 127.0.0.1
```

Check the VM's virtual network mode, adapter state, DHCP, DNS, and host
connectivity. A successful loopback ping only proves the local network
stack responds; it does not prove internet access.

### A command is not found

``` bash
command -v command-name
apt search package-name
apt show package-name
```

The package name and executable name may differ. Check the tool's
official documentation.

### Permission denied

``` bash
id
ls -l path
namei -l path
```

Check ownership and each directory's traversal permissions. Do not
reflexively use `sudo` or `chmod 777`.

### A service will not start

``` bash
systemctl status service-name
journalctl -u service-name -b
```

Read the error message, inspect configuration syntax, and confirm the
service is installed. Avoid exposing a service to the network merely to
make a local test work.

### Display or VM integration issues

Update the VM platform and guest integration tools according to their
official instructions. Check display settings and allocated video
memory. Avoid downloading random guest drivers or scripts.

### Wireless adapter not detected

Check the USB device passthrough, kernel driver, firmware, chipset
support, and regulatory configuration. A device advertised as compatible
may not support every mode or kernel version.

## 27. Security, privacy, and operational safety

Kali is a powerful environment. Treat it as a security workstation.

### Protect the workstation

-   Keep the system updated.
-   Use a non-root account.
-   Use disk encryption where appropriate.
-   Use strong authentication.
-   Lock the screen when unattended.
-   Restrict remote access.
-   Remove unnecessary services.
-   Back up important work.
-   Verify software sources.
-   Keep sensitive assessment data encrypted and access-controlled.

### Protect credentials

Do not store secrets in shell history, screenshots, public repositories,
unencrypted notes, or command-line arguments. Use a password manager and
approved secret-management tools.

### Understand network exposure

A bridged VM, an enabled SSH server, a web server bound to all
interfaces, or a vulnerable target can be reachable by other devices.
Check listening services:

``` bash
ss -tulpen
```

Pay attention to bind addresses: - `127.0.0.1` usually means local-only
IPv4 access. - `0.0.0.0` means all IPv4 interfaces. - `::` commonly
means all IPv6 interfaces.

Firewall behavior and dual-stack configuration can change actual
reachability.

### Legal and ethical practice

Laws differ by jurisdiction. Unauthorized access, interception,
disruption, data extraction, and credential attacks can carry serious
legal consequences. Written permission should define the systems,
techniques, dates, and limits. If you are unsure whether an action is
authorized, do not perform it until you have clarified the scope.

## 28. Learning roadmap and practice projects

A strong learning plan builds fundamentals before advanced tools.

### Stage 1: Linux fundamentals

Learn:

-   Shell navigation and text processing.
-   Filesystems and permissions.
-   Users, groups, and sudo.
-   Processes, services, and logs.
-   Package management.
-   Basic Bash scripting.

Practice projects:

-   Create a structured lab-notes directory.
-   Write a script that summarizes a sample log file.
-   Create a normal user and inspect group membership.
-   Configure a local service and inspect its logs.

### Stage 2: Networking

Learn:

-   IPv4 and IPv6.
-   Subnetting and routing.
-   TCP, UDP, and ICMP.
-   DNS and DHCP.
-   HTTP and TLS.
-   Firewalls and NAT.

Practice projects:

-   Draw your isolated lab network.
-   Inspect your own VM's IP configuration.
-   Capture traffic from a local test application.
-   Explain a DNS lookup and a TCP handshake.

### Stage 3: Security fundamentals

Learn:

-   Authentication and authorization.
-   Least privilege.
-   Cryptographic hashes and encryption.
-   Secure configuration and patch management.
-   Common web vulnerabilities.
-   Logging, monitoring, and incident response.

Practice projects:

-   Review the security headers of a local test application.
-   Configure SSH securely on a lab VM.
-   Compare file hashes before and after a controlled edit.
-   Write a short threat model for a toy application.

### Stage 4: Assessment methodology

Learn:

-   Scope and rules of engagement.
-   Asset inventory.
-   Safe enumeration.
-   Vulnerability validation.
-   Risk rating.
-   Technical writing and remediation.

Practice projects:

-   Assess an intentionally vulnerable training VM in an isolated
    network.
-   Write a report with evidence and remediation.
-   Retest a deliberately introduced configuration issue after fixing
    it.

### Stage 5: Specialization

Choose one or two areas:

-   Web application security.
-   Network security.
-   Cloud security.
-   Wireless security.
-   Digital forensics.
-   Incident response.
-   Reverse engineering.
-   Secure software development.
-   Identity and access management.

Do not try to master every Kali tool at once. Depth in fundamentals and
methodology is more valuable than memorizing command switches.

### Safe practice platforms

Use platforms that explicitly provide legal training environments, such
as:

-   <https://overthewire.org/wargames/>
-   <https://tryhackme.com/>
-   <https://www.hackthebox.com/>
-   <https://picoctf.org/>
-   <https://portswigger.net/web-security>
-   <https://owasp.org/www-project-juice-shop/>

Always follow each platform's rules and keep exercises within its
designated environment.

## 29. Glossary

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  ACL                                 Access Control List; more detailed
                                      permissions than basic
                                      owner/group/other mode bits

  API                                 Application Programming Interface

  Asset                               A system, service, account,
                                      dataset, or other item of value

  Authentication                      Verifying an identity

  Authorization                       Deciding what an identity may do

  Bash                                A widely used Unix shell

  BSSID                               Basic Service Set Identifier for a
                                      Wi-Fi access point

  CIDR                                Classless Inter-Domain Routing
                                      notation for network prefixes

  CLI                                 Command-Line Interface

  CVE                                 Common Vulnerabilities and
                                      Exposures identifier

  CVSS                                Common Vulnerability Scoring System

  DNS                                 Domain Name System

  Exploit                             A method or code that takes
                                      advantage of a vulnerability

  Firewall                            A control that permits or blocks
                                      network traffic

  FQDN                                Fully Qualified Domain Name

  Hash                                Fixed-length digest generated from
                                      data

  HTTP                                Hypertext Transfer Protocol

  HTTPS                               HTTP protected by TLS

  IDS                                 Intrusion Detection System

  IOC                                 Indicator of Compromise

  IP                                  Internet Protocol

  Kernel                              Core of an operating system

  MFA                                 Multi-Factor Authentication

  NAT                                 Network Address Translation

  OSINT                               Open-Source Intelligence

  Packet                              A unit of network-layer data

  PID                                 Process Identifier

  Port                                Transport-layer endpoint number

  Privilege escalation                Gaining greater permissions than
                                      initially held

  Proxy                               An intermediary that forwards
                                      requests

  Reconnaissance                      Information gathering before or
                                      during an assessment

  Repository                          A package collection maintained for
                                      installation and updates

  Root                                The Unix superuser

  Scope                               The explicitly authorized
                                      boundaries of an assessment

  SIEM                                Security Information and Event
                                      Management

  SSH                                 Secure Shell

  Subnet                              A logically defined IP network
                                      segment

  TLS                                 Transport Layer Security

  VM                                  Virtual Machine

  VPN                                 Virtual Private Network

  Vulnerability                       A weakness that could affect
                                      security

  WAF                                 Web Application Firewall

  XSS                                 Cross-Site Scripting
  -----------------------------------------------------------------------

## 30. Command quick reference

These commands are intended as a memory aid. Read the relevant manual
page before using unfamiliar options.

### System information

``` bash
cat /etc/os-release
uname -a
hostnamectl
whoami
id
uptime
```

### Files and directories

``` bash
pwd
ls -lah
cd /path
mkdir -p directory
cp source destination
mv source destination
file filename
stat filename
find . -type f -name "*.txt"
```

### Text processing

``` bash
cat file
less file
head -n 20 file
tail -n 20 file
grep -in "pattern" file
sort file
uniq -c
wc -l file
```

### Permissions

``` bash
ls -l
chmod 640 file
chmod u+x script.sh
chown user:group file
umask
```

### Packages

``` bash
sudo apt update
apt search package
apt show package
sudo apt install package
sudo apt remove package
dpkg -l
```

### Processes and services

``` bash
ps aux
top
pgrep process-name
systemctl status service
journalctl -u service
```

### Network

``` bash
ip address
ip route
ip neigh
ss -tulpen
dig example.com
curl -I https://example.com
```

### Integrity and evidence

``` bash
sha256sum file
sha512sum file
file evidence.img
stat evidence.img
```

### Help

``` bash
man command
command --help
apropos keyword
```

## 31. Official resources

Use primary documentation when commands, package names, supported
hardware, or installation procedures may have changed.

### Kali Linux

-   Main site: <https://www.kali.org/>
-   Get Kali: <https://www.kali.org/get-kali/>
-   Documentation: <https://www.kali.org/docs/>
-   Kali tools: <https://www.kali.org/tools/>
-   Kali forums: <https://forums.kali.org/>
-   Kali metapackages:
    <https://www.kali.org/docs/general-use/metapackages/>

### Linux and Debian

-   Debian documentation: <https://www.debian.org/doc/>
-   Debian Administrator's Handbook: <https://debian-handbook.info/>
-   The Linux man-pages project: <https://www.kernel.org/doc/man-pages/>
-   GNU Bash manual: <https://www.gnu.org/software/bash/manual/>

### Security standards and learning

-   OWASP: <https://owasp.org/>
-   NIST Cybersecurity Framework: <https://www.nist.gov/cyberframework>
-   NIST Computer Security Resource Center: <https://csrc.nist.gov/>
-   MITRE ATT&CK: <https://attack.mitre.org/>
-   CVE Program: <https://www.cve.org/>
-   FIRST CVSS: <https://www.first.org/cvss/>

------------------------------------------------------------------------

## Final advice

Learn Linux and networking before trying to master security tools. Work
in isolated labs, verify what commands do, keep notes, and make small
reversible changes. Treat every scan or test as an action with a defined
scope and potential impact. The most valuable security skill is not
running a tool: it is interpreting evidence accurately, communicating
risk clearly, and helping the system owner make things safer.
