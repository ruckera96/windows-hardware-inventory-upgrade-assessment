# Windows Hardware Diagnostics & Upgrade Assessment

**Author:** Anthony Rucker  
**Platform:** Windows PowerShell 5.1  
**Status:** Hardware inventory completed; upgrade research and post-installation testing pending.

## Overview

I used PowerShell to identify the hardware in my Lenovo laptop and assess its upgrade potential. My objective is to improve storage capacity and multitasking for programming, IT labs, and light creative workloads without replacing the entire computer.

## Hardware baseline

| Component | Observed result |
| --- | --- |
| Computer | Lenovo IdeaPad FLEX-14IWL, machine type 81SQ |
| CPU | Intel Pentium Gold 5405U, 2.30 GHz |
| CPU cores / logical processors | 2 / 4 |
| Physical disk | RPFTJ128PDD2EWX |
| Disk size | 128,034,708,480 bytes (128 GB, approximately 119.24 GiB) |
| Reported disk interface | SCSI (generic WMI label, not proof of physical SSD protocol) |
| Reported memory | 4,294,967,296 bytes (4 GiB), 2133 MHz |
| Memory location | ChannelB-DIMM0 |
| SKU field | Blank |

## Commands executed

All four queries are read-only. Run them individually in Windows PowerShell.

### 1. Identify the computer

```powershell
Get-CimInstance Win32_ComputerSystemProduct | Select-Object Name, Version, SKUNumber
```

Returns the machine type, model name and SKU if supplied.

### 2. Identify the CPU

```powershell
Get-CimInstance Win32_Processor | Select-Object Name, NumberOfCores, NumberOfLogicalProcessors
```

Returns the CPU name and physical/logical processor counts.

### 3. Identify the installed disk

```powershell
Get-CimInstance Win32_DiskDrive | Select-Object Model, Size, InterfaceType
```

Returns the disk model, capacity (bytes), and reported interface.

### 4. Identify reported RAM

```powershell
Get-CimInstance Win32_PhysicalMemory | Select-Object DeviceLocator, Capacity, Speed
```

Returns reported memory location, capacity (bytes), and speed.

## Evidence

![PowerShell hardware inventory showing the computer, processor, disk and memory results](screenshots/hardware-inventory.PNG)

This screenshot records the actual baseline output. It contains no visible serial number, username, account, network address, or credentials. Hardware model names are retained for reproducibility.

## Upgrade assessment

- Storage: investigate a compatible 1 TB M.2 NVMe SSD. Confirm existing drive protocol, supported length (2242 or 2280), mounting point, clearance, and machine configuration before buying.
- Memory: investigate an 8 GB DDR4-2400 260-pin, 1.2 V SO-DIMM. Verify whether the 4 GB is soldered, the available socket, and the supported total. The Pentium 5405U supports DDR4-2133; faster rated RAM may downclock.
- CPU and GPU: not practical upgrades on this laptop; remain the main performance constraints.
- Expected outcome: more file capacity and less memory pressure, not guaranteed higher gaming frame rates or suitability for heavy music production.

## Additional Hardware Diagnostics

```powershell
Get-CimInstance Win32_VideoController | Select-Object Name, DriverVersion
Get-Partition -DriveLetter C | Get-Disk | Select-Object Number, FriendlyName, BusType, Size
Get-Volume -DriveLetter C | Select-Object DriveLetter, FileSystem, Size, SizeRemaining
Get-CimInstance Win32_PhysicalMemory | Select-Object DeviceLocator, Capacity, Speed, ConfiguredClockSpeed
```

1. Confirm the specific Lenovo configuration and available mounting points using its maintenance documentation.
2. Back up data and save any BitLocker recovery key securely, not in this repository.
3. Plan Windows migration/reinstallation before replacing the system SSD. Shut down, disconnect AC and follow the maintenance manual for battery disconnection and ESD safety.
4. If compatible parts are installed, repeat the baseline commands and compare results. Record the parts, capacity, free space, memory and stability; add genuine post-upgrade screenshots.

## Skills demonstrated

Windows PowerShell | CIM/WMI | hardware inventory | capacity interpretation | system diagnostics | compatibility research | technical documentation

The optional script in `scripts/Get-HardwareInventory.ps1` packages the four inventory queries into a reusable workflow. It has not been run on the pictured laptop; the screenshot shows the manually executed commands.

## References

- [Lenovo Support](https://pcsupport.lenovo.com/) — search for IdeaPad Flex-14IWL (81SQ) and its hardware maintenance manual.
- [Microsoft Learn: Get-CimInstance](https://learn.microsoft.com/en-us/powershell/module/cimcmdlets/get-ciminstance)
- [Intel Product Specifications](https://www.intel.com/content/www/us/en/ark.html) — search for Pentium Gold 5405U
