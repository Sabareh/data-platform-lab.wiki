# First worker VM: creation and installation preparation

Recorded 2026-10-14. Commands run in Windows PowerShell as Administrator unless
labelled RHEL. VM creation below is historical: do not rerun it against the
existing worker.

## Verified state

`lab-worker-01` exists and is Off, with Generation 2, two virtual CPUs and fixed
5120 MiB RAM. Secure Boot is On using MicrosoftUEFICertificateAuthority. Its
network adapter uses `reservoir-lab-switch`, and its new 40 GB dynamically
expanding disk is `C:\Users\USER\HyperV\data-platform-lab\lab-worker-01\os.vhdx`.
The creation and configuration results were supplied as terminal text.

ISO attachment, installer boot, worker OS installation, worker IP assignment
and joining Kubernetes have **not yet been confirmed**. The existing
control-plane VM is not being cloned.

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

## Locate ISO and boot installer (pending)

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
States) and continue to Installation Summary. These steps were proposed, not
reported completed. Configure a unique worker hostname and address next.
