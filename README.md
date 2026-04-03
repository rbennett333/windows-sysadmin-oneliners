# Windows Sysadmin One-Liners

A personal collection of Windows command-line sequences I've built up over 10+ years of sysadmin, helpdesk, and network engineering work. These are the commands I actually reach for — chained together with `&&` so you can kick them off and come back when they're done.

All commands should be run in **Command Prompt as Administrator** unless otherwise noted.

---

## Categories

- [System File Repair](#system-file-repair)
- [Network — DNS & IP Reset](#network--dns--ip-reset)
- [Network — Diagnostics](#network--diagnostics)
- [Windows Update](#windows-update)
- [System Info & Health](#system-info--health)
- [User & Account Management](#user--account-management)
- [Remote Management](#remote-management)
- [Cleanup](#cleanup)

---

## System File Repair

The go-to sequence for any Windows machine that's misbehaving. I run the full chain first and let it finish unattended.

```cmd
DISM /Online /Cleanup-Image /RestoreHealth && sfc /scannow && chkdsk C: /f /r /x
```

**What it does:**
1. `DISM /RestoreHealth` — repairs the Windows image itself (pulls from Windows Update if needed)
2. `sfc /scannow` — scans and repairs corrupted system files using the now-healthy image
3. `chkdsk /f /r /x` — checks and repairs disk errors at the filesystem level

> Run DISM before SFC — if the image is corrupt, SFC will just restore bad files from it.

---

## Network — DNS & IP Reset

The full network reset. Covers 90% of "internet is broken" calls.

```cmd
ipconfig /flushdns && netsh winsock reset && netsh int ip reset && ipconfig /release && ipconfig /renew
```

**What it does:**
1. Flushes the local DNS cache
2. Resets the Winsock catalog (fixes socket-level issues, often caused by malware or bad installs)
3. Resets the TCP/IP stack
4. Releases and renews the DHCP lease

For stubborn NIC issues, disable/re-enable the adapter by name:

```cmd
netsh interface set interface "Ethernet" disable && timeout /t 3 && netsh interface set interface "Ethernet" enable
```

---

## Network — Diagnostics

```cmd
netstat -ano                    :: Active connections + PID (great for spotting rogue processes)
arp -a                          :: ARP cache — maps IPs to MACs on local network
tracert 8.8.8.8                 :: Trace route to Google, find where packets drop
nslookup google.com             :: Quick DNS resolution test
route print                     :: Full routing table
```

---

## Windows Update

Fix stuck or broken Windows Update by wiping the SoftwareDistribution folder and restarting the service:

```cmd
net stop wuauserv && net stop bits && rd /s /q C:\Windows\SoftwareDistribution && net start wuauserv && net start bits
```

**Why this works:** The SoftwareDistribution folder stores downloaded update files. When it gets corrupted, updates hang indefinitely. Deleting it forces Windows to re-download clean update metadata.

---

## System Info & Health

```cmd
:: Full system info dump
systeminfo > "%UserProfile%\Desktop\sysinfo.txt"

:: All installed programs with versions
wmic product get name,version > "%UserProfile%\Desktop\installed_programs.txt"

:: Disk space on all drives
wmic logicaldisk get name,size,freespace

:: Battery health report (laptops)
powercfg /batteryreport /output "%UserProfile%\Desktop\battery_report.html"
```

---

## User & Account Management

```cmd
net user                                        :: List all local users
net localgroup                                  :: List all local groups
net user USERNAME PASSWORD /add                 :: Create new local user
net localgroup administrators USERNAME /add     :: Add user to local admins
net user USERNAME /active:no                    :: Disable an account
```

---

## Remote Management

```cmd
:: Enable RDP
reg add "HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server" /v fDenyTSConnections /t REG_DWORD /d 0 /f

:: Test RDP connectivity to a remote host
powershell -Command "Test-NetConnection -ComputerName HOSTNAME -Port 3389"

:: Enable WinRM for remote PowerShell
winrm quickconfig
```

---

## Cleanup

```cmd
:: Clear system and user temp files
del /s /f /q C:\Windows\Temp\*.* && del /s /f /q %temp%\*.*

:: Flush DNS + clear Edge and Chrome cache
ipconfig /flushdns && del /s /f /q "%LocalAppData%\Microsoft\Edge\User Data\Default\Cache\*.*" && del /s /f /q "%LocalAppData%\Google\Chrome\User Data\Default\Cache\*.*"
```

---

## Background

I'm a Systems Administrator and Network Engineer with 10+ years of experience across MSPs, financial services, healthcare, and construction. These are the commands I've actually used in production environments — not copied from a tutorial.

More scripts coming as I add to this repo.

---

## License

MIT — use freely, no attribution required.
