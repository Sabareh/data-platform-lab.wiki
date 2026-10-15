# First worker VM: creation and installation preparation

Created 2026-10-14; updated 2026-10-15 (Africa/Nairobi). Commands run in Windows PowerShell as Administrator unless
labelled RHEL. VM creation below is historical: do not rerun it against the
existing worker.

## Verified state

`lab-worker-01` was created Off and has since booted installed RHEL 9.8. It has
Generation 2, two virtual CPUs and fixed
5120 MiB RAM. Secure Boot is On using MicrosoftUEFICertificateAuthority. Its
network adapter uses `reservoir-lab-switch`, and its new 40 GB dynamically
expanding disk is `C:\Users\USER\HyperV\data-platform-lab\lab-worker-01\os.vhdx`.
The creation and configuration results were supplied as terminal text.

Installer completion and installed-system login are confirmed. The network was
subsequently repaired, time synchronisation verified and registration completed.
The package update is in progress; completion and post-update reboot are not yet
verified. The worker has not joined Kubernetes. ISO ejection was instructed but
not separately evidenced. This is a fresh installation, not a control-plane clone.

## Capacity checks

Before creation, the host reported 31.67 GiB total RAM, 15.2 GiB free RAM and
172.1 GiB free on C:. The control-plane VM was Running with two CPUs and 3 GiB
assigned. Its DVD path was blank, and the lab switch was Internal.

![Host capacity before creating the worker](https://raw.githubusercontent.com/wiki/Sabareh/data-platform-lab/images/worker-host-capacity.png)

```powershell
Get-VM | Select-Object Name, State, ProcessorCount,
    @{Name='AssignedGiB';Expression={[math]::Round($_.MemoryAssigned / 1GB, 2)}}
Get-VMHost | Select-Object VirtualMachinePath, VirtualHardDiskPath
Get-VMDvdDrive -VMName "lab-control-01" | Format-List VMName, Path
Get-VMSwitch -Name "reservoir-lab-switch" | Select-Object Name, SwitchType
```

These checks establish available resources and the existing network. Free
memory and disk values are a snapshot, not a permanent reservation.

## Create and configure (completed)

```powershell
$workerName = "lab-worker-01"
$workerPath = "C:\Users\USER\HyperV\data-platform-lab\lab-worker-01"
$workerDisk = Join-Path $workerPath "os.vhdx"
if (Get-VM -Name $workerName -ErrorAction SilentlyContinue) {
    throw "Worker VM already exists. Inspect it before continuing."
}
if (Test-Path -LiteralPath $workerPath) {
    throw "Worker folder already exists. Inspect it before continuing."
}
New-Item -ItemType Directory -Path $workerPath -ErrorAction Stop
New-VM -Name $workerName -Generation 2 -MemoryStartupBytes 5GB `
    -Path $workerPath -NewVHDPath $workerDisk -NewVHDSizeBytes 40GB `
    -SwitchName "reservoir-lab-switch" -ErrorAction Stop
Set-VMMemory -VMName $workerName -DynamicMemoryEnabled $false -StartupBytes 5GB
Set-VMProcessor -VMName $workerName -Count 2
Set-VMFirmware -VMName $workerName -EnableSecureBoot On `
    -SecureBootTemplate "MicrosoftUEFICertificateAuthority"
Set-VM -Name $workerName -AutomaticStopAction ShutDown
```

Generation 2 provides UEFI firmware. Fixed memory avoids the earlier control-plane
Dynamic Memory issue. The virtual disk grows as data is written, up to 40 GB.
The certificate-authority template supports Linux bootloaders. ShutDown requests
a graceful guest shutdown when the host shuts down.

```powershell
Get-VM -Name $workerName | Select-Object Name, State, Generation, ProcessorCount
Get-VMMemory -VMName $workerName | Select-Object DynamicMemoryEnabled,
    @{Name='StartupMiB';Expression={$_.Startup / 1MB}}
Get-VMFirmware -VMName $workerName | Select-Object SecureBoot, SecureBootTemplate
Get-VMNetworkAdapter -VMName $workerName | Select-Object VMName, SwitchName
Get-VMHardDiskDrive -VMName $workerName | Format-List VMName, Path
```

Observed: Off, Generation 2, two CPUs, DynamicMemoryEnabled False, 5120 MiB,
Secure Boot On with the chosen template, correct switch and disk path.

## Locate ISO and boot installer (historical instructions)

The earlier control-plane installation used the verified RHEL 9.8 x86_64 DVD
ISO in Downloads. Confirm it still exists before attaching it:

```powershell
$workerName = "lab-worker-01"
$rhelIso = Join-Path $env:USERPROFILE "Downloads\rhel-9.8-x86_64-dvd.iso"
Test-Path -LiteralPath $rhelIso
Get-Item -LiteralPath $rhelIso -ErrorAction Stop | Select-Object FullName, Length
```

If missing, search Downloads and use the actual returned path:

```powershell
Get-ChildItem -LiteralPath "$env:USERPROFILE\Downloads" `
    -Filter "*rhel*.iso" -File -Recurse | Select-Object FullName
```

Once confirmed, attach the media and place DVD first in the boot order:

```powershell
$workerDvd = Get-VMDvdDrive -VMName $workerName
if ($workerDvd) {
    $workerDvd | Set-VMDvdDrive -Path $rhelIso -ErrorAction Stop
} else {
    Add-VMDvdDrive -VMName $workerName -Path $rhelIso -ErrorAction Stop
}
$workerDvd = Get-VMDvdDrive -VMName $workerName
Set-VMFirmware -VMName $workerName -FirstBootDevice $workerDvd -ErrorAction Stop
Get-VMDvdDrive -VMName $workerName | Format-List VMName, Path
(Get-VMFirmware -VMName $workerName).BootOrder |
    Format-Table BootType, Description -AutoSize
vmconnect.exe localhost $workerName
```

In Virtual Machine Connection, click Start, respond to the DVD boot prompt if
shown, and select Install Red Hat Enterprise Linux 9.8. Choose English (United
States) and continue to Installation Summary. The user subsequently confirmed reaching Installation Summary and completing
installation. The following sections record first boot and network repair.

## First boot and connectivity repair

The installed worker reported hostname lab-worker-01, RHEL 9.8, about 4.5 GiB
usable RAM and 4 GiB swap. `sudo whoami` returned root. SSH access was reported
working, but subsequent console diagnostics showed that Ethernet had lost its
IPv4 configuration. The exact cause of that transition is not established.

![Worker first boot and administrator access](https://raw.githubusercontent.com/wiki/Sabareh/data-platform-lab/images/worker-first-boot.png)

The corrected `ip -4 route` command returned no routes. `eth0` was UP without an
IP address, and `nmcli connection show --active` listed only loopback. DNS
servers were present in resolv.conf but unreachable without working networking.
This was more than a DNS configuration problem.

![No active Ethernet profile or IPv4 route](https://raw.githubusercontent.com/wiki/Sabareh/data-platform-lab/images/worker-network-profile-inactive.png)

The following commands created or reused a dedicated profile in the worker's
Hyper-V console. Existing profiles were preserved:

```bash
if ! nmcli connection show "lab-worker-eth0" >/dev/null 2>&1; then
  sudo nmcli connection add type ethernet \
    con-name "lab-worker-eth0" ifname eth0 \
    connection.autoconnect no
fi
sudo nmcli connection modify "lab-worker-eth0" \
  connection.interface-name eth0 \
  connection.autoconnect yes \
  connection.autoconnect-priority 100 \
  ipv4.method manual \
  ipv4.addresses "192.168.200.11/24" \
  ipv4.gateway "192.168.200.1" \
  ipv4.dns "1.1.1.1 8.8.8.8" \
  ipv4.ignore-auto-dns yes \
  ipv4.never-default no
sudo nmcli connection up "lab-worker-eth0"
ip -br address
ip -4 route
nmcli connection show --active
ping -c 3 -W 2 192.168.200.1
getent ahostsv4 www.redhat.com
curl -I --connect-timeout 10 --max-time 30 https://www.redhat.com
```

The profile activated on eth0, the gateway replied, DNS resolved the hostname,
and HTTPS returned HTTP/2 301. Earlier curl errors omitted the numeric argument
after `--max-time`; the final command corrected that. The success screenshot
contains HTTP cookies and is excluded from public images. Autoconnect is configured,
but persistence after a further reboot has not yet been retested.

## Time synchronisation and registration

Chrony selected a time source, reported Leap status Normal, and timedatectl
reported System clock synchronized yes with NTP active in Africa/Nairobi.
An earlier `501 Not authorised` likely resulted from running the mutating
`chronyc online` command without sudo. The correct form is shown below; no
additional retry was needed once synchronisation was confirmed.

```bash
sudo systemctl enable --now chronyd
sudo chronyc online
chronyc sources -v
chronyc tracking
timedatectl
hostnamectl --static
sudo subscription-manager register
```

Enter Red Hat account credentials interactively. The first registration attempt
reported invalid credentials; the second succeeded for lab-worker-01. The
registration screenshots contain a system ID and account identifier and are not
published. No passwords or registration IDs are recorded here.

## Package update (in progress)

These batches were provided after registration. The user subsequently reported
that the worker was updating. Detailed repository and transaction completion
output has not yet been supplied:

```bash
sudo subscription-manager refresh
sudo subscription-manager repos \
  --enable=rhel-9-for-x86_64-baseos-rpms \
  --enable=rhel-9-for-x86_64-appstream-rpms
sudo dnf repolist --enabled
sudo dnf makecache --refresh
sudo dnf upgrade --refresh
```

Refresh retrieves account information; BaseOS and AppStream supply system and
application packages. makecache checks metadata access, while upgrade installs
available package updates after confirmation.

Only after DNF finishes successfully, reboot and verify:

```bash
sudo reboot
```

Reconnect from Windows with `ssh sabare@192.168.200.11`, then run:

```bash
hostnamectl --static
uname -r
ip -br address
ip -4 route
free -h
swapon --show
timedatectl
```

Next: verify the updated kernel and persistent networking, disable swap
persistently, prepare kernel networking and install the compatible Kubernetes
runtime and tools. None of those worker preparation steps or cluster join is
claimed complete yet.
