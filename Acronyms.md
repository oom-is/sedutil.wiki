Acronym or Term | Breakout                   | Notes
----------------|----------------------------|--------------
ACE | Access Control Element | Term in the TCG Opal specification.  As an example, some defined ACEs are "ACE_Anybody", "ACE_Admins" and more complex ones such as "ACE_TPerInfo_Set_ProgrammaticResetEnable".
ATA | AT Attachment | ATA, or more properly PATA (Parallel ATA), is an older disk connectivity standard derived from the even older Western Digital IDE (Individual Drive Electronics) interface.  PATA and IDE have basically zero overlap with SEDutil so they won't be discussed further; they're only here to make the acronyms list complete.
BIOS | Basic Input/Output System | The way that "computers (really PCs) always used to boot".  Not a formal standard, and usually defined by behavior as in "most relatively modern BIOS variants still have backward compatibility to the original IBM PC".  Being replaced gradually by UEFI.
CSM | Compatibility Support Module | Allows UEFI-based systems to boot BIOS-style disks, peripherals, etc.  Sometimes referred to as "Legacy Boot".
EFI | Extensible Firmware Interface
NMVe | Non Volatile Memory Express | An interface standard that allows very high speed connections for compatible peripherals (specifically SSDs) to the PCIe bus in modern PCs, for potentially much higher throughput than SATA-III.  NVMe in PCIe 4.0 systems could reach maximum speeds of 8Gbps with 4 PCIe lanes in use (PCIe 4.0 x4).
PCIe | Peripheral Component Interconnect Express | Primary motherboard/system bus in most recent PCs.
SAS | Serial Attached SCSI | Specification commonly used in server/datacenter hard disks, as an evolution of the SCSI specification to provide higher throughput.  SAS 3 is described as a "12 Gbps bus" but actual maximum throughput is much lower for individual disks.
SATA | Serial ATA | Specification for common modern desktop hard drives, building on the older ATA (actually Parallel ATA) specification and providing higher throughput.  SATA III is described as a "6 Gbps bus" but actual rough maximum throughput in most current systems is ~600Mbps for a single peripheral (hard disk).
SCSI | Small Computer Systems Interface | One of the more common hard disk/peripheral communication channels in the 1980s and 1990s.  Used not only for hard disks but also printers, scanners, and other peripherals across UNIX-based and minicomputer systems, while the average 'desktop' PC relied on Parallel ATA or conventional RS-232 Serial or [xxx] Parallel ports.
SED | Self Encrypting Disk | A disk with some sort of built-in firmware/hardware to allow standalone encryption (as opposed to full- or partial-disk encryption in software.)  All TCG OPAL compliant disks are SEDs, but not all SEDs are TCG OPAL compliant.
SSC | Security Subsystem Class | Opal is an example of an SSC that has been standardized by the TCG.
SSD | Solid State Disk
TCG | Trusted Computing Group | A standards organization that produced the TPM and OPAL specifications.
TPer | Trusted Peripheral | Term in the TCG Opal specification.  Essentially, the OPAL-compliant "thing" (firmware+chipset) that provides Opal functionality and an interface between the host PC and a "Storage Device" (usually a hard disk, either magnetic or solid state)
TPM | Trusted Platform Module
UEFI | Unified Extensible Firmware Interface