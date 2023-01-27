Currently, there's mainly one issues that's extremely annoying for me in daily use: Suspend/Sleep/Modern Standby, whatever you wanna call it.

NOW, one of these issues will occur if I suspend on Pop!_OS
1. Nothing response to the keyboard, power button, then I have to force turn off and reboot, losing the current files/program.
2. It sleeps normally, but it can turn itself back on and continue doing something, causing the machine to over-heating, which is extremely dangerous in my backpack.
3. Normally resume back to work, usually happens within a few minutes.

## What could cause this issue

Config or settings, can be fixed
* bootloader setting
* custom dsdt mod
* BIOS setting changes

Hardware/Drivers/Kernel, Can't be fixed
* no S3 implemented by Legion, like the case in Xiaoxin Pro 13 Hackintosh [no S3 sleep](https://github.com/daliansky/XiaoXinPro-13-hackintosh#%E4%B8%8D%E6%AD%A3%E5%B8%B8%E5%B7%A5%E4%BD%9C)

## Checking if `Suspend` works 

Obviously it's possible to do so by just suspend and observe

But to check if it's working in a systematic way.

```shell
# kernelstub manages system's EFI
# sudo might be needed

# check current settings
kernelstub -p
```

```shell
sudo dmesg | grep 'S3\|suspend'
# [    0.241466] ACPI: PM: (supports S0 S3 S4 S5)

sudo dmesg | grep "ACPI: (supports"
# nothing

cat /sys/power/mem_sleep
# s2idle [deep]
```


## Flashing BIOS **BE CAREFUL!!!**

Not sure if this model can boot into BIOS with advanced settings like [esno/yoga-bios-unlock: unlock the advanced menu of Lenovo Yoga Slim 7 BIOS](https://github.com/esno/yoga-bios-unlock) or [LENOVO LEGION 7I ADVANCED BIOS. INTEL CPU UNDERVOLT OVERCLOCK - YouTube](https://www.youtube.com/watch?v=ecn_sKNeiKc)

Some other similar tricks but none works:

[联想拯救者r7000p2021款bios官方gpu显卡超频教程！简单的获取性能提升！_哔哩哔哩_bilibili](https://www.bilibili.com/video/BV1Jp4y1t7Xr/)

[y7000p如何开启bios隐藏选项_拯救者笔记本-联想社区](https://mclub.lenovo.com.cn/thread-7807972-1-1.html)



## Trying the ACPI overwriting method: FAILED

Follow: [Ideapad 14ARE05 S3 sleep fix : linuxhardware](https://www.reddit.com/r/linuxhardware/comments/i28nm5/ideapad_14are05_s3_sleep_fix/)

First of the pop os location in `/boot/` is different and I followed another guide: [S3 sleep fix on Pop OS systemd-boot Help : pop_os](https://www.reddit.com/r/pop_os/comments/olog6q/s3_sleep_fix_on_pop_os_systemdboot_help/)

No luck so I revert all the setting.

**Update** on 2022-07-20: For some reasons, it seems to work just fine after 1 night, losing 2% of battery.

```log
^[[D[sudo] password for wyq977: 
Sorry, try again.
[sudo] password for wyq977: 
kernelstub.Config    : INFO     Looking for configuration...
kernelstub           : INFO     System information: 

    OS:..................Pop!_OS 22.04
    Root partition:....../dev/nvme0n1p3
    Root FS UUID:........9d5809ed-6953-4e8a-9a53-4aba823ced1f
    ESP Path:............/boot/efi
    ESP Partition:......./dev/nvme0n1p1
    ESP Partition #:.....1
    NVRAM entry #:.......-1
    Boot Variable #:.....0000
    Kernel Boot Options:.quiet loglevel=0 splash systemd.show_status=false mem_sleep_default=deep
    Kernel Image Path:.../boot/vmlinuz-5.18.10-76051810-generic
    Initrd Image Path:.../boot/initrd.img-5.18.10-76051810-generic
    Force-overwrite:.....False

kernelstub           : INFO     Configuration details: 

   ESP Location:................../boot/efi
   Management Mode:...............True
   Install Loader configuration:..True
   Configuration version:.........3
```

ACPI from dmesg
```log
sudo dmesg | grep 'ACPI' 

[    0.000000] BIOS-e820: [mem 0x0000000009f00000-0x0000000009f0efff] ACPI NVS
[    0.000000] BIOS-e820: [mem 0x00000000cdf7f000-0x00000000cef7efff] ACPI NVS
[    0.000000] BIOS-e820: [mem 0x00000000cef7f000-0x00000000ceffefff] ACPI data
[    0.000000] reserve setup_data: [mem 0x0000000009f00000-0x0000000009f0efff] ACPI NVS
[    0.000000] reserve setup_data: [mem 0x00000000cdf7f000-0x00000000cef7efff] ACPI NVS
[    0.000000] reserve setup_data: [mem 0x00000000cef7f000-0x00000000ceffefff] ACPI data
[    0.000000] efi: ACPI=0xceffe000 ACPI 2.0=0xceffe014 TPMFinalLog=0xcef3f000 SMBIOS=0xcc70a000 SMBIOS 3.0=0xcc708000 MEMATTR=0xb6642018 ESRT=0xb66c2d18 RNG=0xcc705d18 TPMEventLog=0xb663e018 
[    0.005031] ACPI: Early table checksum verification disabled
[    0.005035] ACPI: RSDP 0x00000000CEFFE014 000024 (v02 LENOVO)
[    0.005037] ACPI: XSDT 0x00000000CEFC0188 00014C (v01 LENOVO CB-01    00000001      01000013)
[    0.005042] ACPI: FACP 0x00000000CEFE9000 00010C (v05 LENOVO CB-01    00000001      01000013)
[    0.005046] ACPI: DSDT 0x00000000CEFD2000 010473 (v01 LENOVO CB-01    00000001      01000013)
[    0.005048] ACPI: FACS 0x00000000CEEB5000 000040
[    0.005049] ACPI: UEFI 0x00000000CEF7E000 000236 (v01 LENOVO CB-01    00000001 ACPI 00040000)
[    0.005051] ACPI: SSDT 0x00000000CEFFC000 000CA9 (v01 LENOVO CB-01    00000001 INTL 20130117)
[    0.005053] ACPI: SSDT 0x00000000CEFF4000 007229 (v02 LENOVO CB-01    00000001 MSFT 04000000)
[    0.005054] ACPI: IVRS 0x00000000CEFF3000 0001A4 (v02 LENOVO CB-01    00000001 AMD  00000000)
[    0.005056] ACPI: SSDT 0x00000000CEFEF000 003A21 (v01 LENOVO CB-01    00000001 INTL 20130117)
[    0.005058] ACPI: SSDT 0x00000000CEFEE000 000472 (v02 LENOVO CB-01    00000001 INTL 20130117)
[    0.005059] ACPI: TPM2 0x00000000CEFED000 00004C (v04 LENOVO CB-01    00000001      01000013)
[    0.005061] ACPI: MSDM 0x00000000CEFEC000 000055 (v03 LENOVO CB-01    00000001 ACPI 00040000)
[    0.005062] ACPI: ASF! 0x00000000CEFEB000 0000A5 (v32 LENOVO CB-01    00000001      01000013)
[    0.005064] ACPI: BOOT 0x00000000CEFEA000 000028 (v01 LENOVO CB-01    00000001      01000013)
[    0.005066] ACPI: HPET 0x00000000CEFE8000 000038 (v01 LENOVO CB-01    00000001      01000013)
[    0.005067] ACPI: APIC 0x00000000CEFE7000 000138 (v03 LENOVO CB-01    00000001      01000013)
[    0.005069] ACPI: MCFG 0x00000000CEFE6000 00003C (v01 LENOVO CB-01    00000001      01000013)
[    0.005071] ACPI: SLIC 0x00000000CEFE5000 000176 (v01 LENOVO CB-01    00000001      01000013)
[    0.005072] ACPI: WDAT 0x00000000CEFE4000 00017C (v01 LENOVO CB-01    00000001      01000013)
[    0.005074] ACPI: WDRT 0x00000000CEFE3000 000047 (v01 LENOVO CB-01    00000001      01000013)
[    0.005075] ACPI: SSDT 0x00000000CEFD1000 000080 (v01 LENOVO CB-01    00000001      01000013)
[    0.005077] ACPI: SSDT 0x00000000CEFCF000 001E5F (v01 LENOVO CB-01    00000001 INTL 20130117)
[    0.005079] ACPI: VFCT 0x00000000CEFC1000 00D884 (v01 LENOVO CB-01    00000001 AMD  31504F47)
[    0.005080] ACPI: SSDT 0x00000000CEFFD000 00005C (v02 LENOVO CB-01    00000001 INTL 20160527)
[    0.005082] ACPI: SSDT 0x00000000CEFBF000 00005C (v02 LENOVO CB-01    00000001 INTL 20160527)
[    0.005084] ACPI: SSDT 0x00000000CEFBE000 0000F8 (v01 LENOVO CB-01    00000001 INTL 20130117)
[    0.005085] ACPI: SSDT 0x00000000CEFB8000 005354 (v02 LENOVO CB-01    00000001 AMD  00000001)
[    0.005087] ACPI: CRAT 0x00000000CEFB7000 000EE8 (v01 LENOVO CB-01    00000001 AMD  00000001)
[    0.005088] ACPI: CDIT 0x00000000CEFB6000 000029 (v01 LENOVO CB-01    00000001 AMD  00000001)
[    0.005090] ACPI: SSDT 0x00000000CEFB5000 000139 (v01 LENOVO CB-01    00000001 INTL 20130117)
[    0.005092] ACPI: SSDT 0x00000000CEFB4000 00028D (v01 LENOVO CB-01    00000001 INTL 20130117)
[    0.005093] ACPI: SSDT 0x00000000CEFB3000 000D53 (v01 LENOVO CB-01    00000001 INTL 20130117)
[    0.005095] ACPI: SSDT 0x00000000CEFB1000 0010A5 (v01 LENOVO CB-01    00000001 INTL 20130117)
[    0.005096] ACPI: SSDT 0x00000000CEFB0000 00022A (v01 LENOVO CB-01    00000001 INTL 20130117)
[    0.005098] ACPI: SSDT 0x00000000CEFAC000 0034A4 (v01 LENOVO CB-01    00000001 INTL 20130117)
[    0.005100] ACPI: FPDT 0x00000000CEFAB000 000044 (v01 LENOVO CB-01    00000001      01000013)
[    0.005101] ACPI: BGRT 0x00000000CEFAA000 000038 (v01 LENOVO CB-01    00000001 ACPI 00040000)
[    0.005103] ACPI: WSMT 0x00000000CEFA9000 000028 (v01 LENOVO CB-01    00000001 ACPI 00040000)
[    0.005105] ACPI: SSDT 0x00000000CEFA8000 00007D (v01 LENOVO CB-01    00000001 INTL 20130117)
[    0.005106] ACPI: SSDT 0x00000000CEFA7000 000517 (v01 LENOVO CB-01    00000001 INTL 20130117)
[    0.005107] ACPI: Reserving FACP table memory at [mem 0xcefe9000-0xcefe910b]
[    0.005109] ACPI: Reserving DSDT table memory at [mem 0xcefd2000-0xcefe2472]
[    0.005109] ACPI: Reserving FACS table memory at [mem 0xceeb5000-0xceeb503f]
[    0.005110] ACPI: Reserving UEFI table memory at [mem 0xcef7e000-0xcef7e235]
[    0.005110] ACPI: Reserving SSDT table memory at [mem 0xceffc000-0xceffcca8]
[    0.005111] ACPI: Reserving SSDT table memory at [mem 0xceff4000-0xceffb228]
[    0.005111] ACPI: Reserving IVRS table memory at [mem 0xceff3000-0xceff31a3]
[    0.005112] ACPI: Reserving SSDT table memory at [mem 0xcefef000-0xceff2a20]
[    0.005112] ACPI: Reserving SSDT table memory at [mem 0xcefee000-0xcefee471]
[    0.005113] ACPI: Reserving TPM2 table memory at [mem 0xcefed000-0xcefed04b]
[    0.005113] ACPI: Reserving MSDM table memory at [mem 0xcefec000-0xcefec054]
[    0.005114] ACPI: Reserving ASF! table memory at [mem 0xcefeb000-0xcefeb0a4]
[    0.005115] ACPI: Reserving BOOT table memory at [mem 0xcefea000-0xcefea027]
[    0.005115] ACPI: Reserving HPET table memory at [mem 0xcefe8000-0xcefe8037]
[    0.005116] ACPI: Reserving APIC table memory at [mem 0xcefe7000-0xcefe7137]
[    0.005116] ACPI: Reserving MCFG table memory at [mem 0xcefe6000-0xcefe603b]
[    0.005117] ACPI: Reserving SLIC table memory at [mem 0xcefe5000-0xcefe5175]
[    0.005117] ACPI: Reserving WDAT table memory at [mem 0xcefe4000-0xcefe417b]
[    0.005118] ACPI: Reserving WDRT table memory at [mem 0xcefe3000-0xcefe3046]
[    0.005118] ACPI: Reserving SSDT table memory at [mem 0xcefd1000-0xcefd107f]
[    0.005119] ACPI: Reserving SSDT table memory at [mem 0xcefcf000-0xcefd0e5e]
[    0.005120] ACPI: Reserving VFCT table memory at [mem 0xcefc1000-0xcefce883]
[    0.005120] ACPI: Reserving SSDT table memory at [mem 0xceffd000-0xceffd05b]
[    0.005121] ACPI: Reserving SSDT table memory at [mem 0xcefbf000-0xcefbf05b]
[    0.005121] ACPI: Reserving SSDT table memory at [mem 0xcefbe000-0xcefbe0f7]
[    0.005122] ACPI: Reserving SSDT table memory at [mem 0xcefb8000-0xcefbd353]
[    0.005122] ACPI: Reserving CRAT table memory at [mem 0xcefb7000-0xcefb7ee7]
[    0.005123] ACPI: Reserving CDIT table memory at [mem 0xcefb6000-0xcefb6028]
[    0.005123] ACPI: Reserving SSDT table memory at [mem 0xcefb5000-0xcefb5138]
[    0.005124] ACPI: Reserving SSDT table memory at [mem 0xcefb4000-0xcefb428c]
[    0.005125] ACPI: Reserving SSDT table memory at [mem 0xcefb3000-0xcefb3d52]
[    0.005125] ACPI: Reserving SSDT table memory at [mem 0xcefb1000-0xcefb20a4]
[    0.005126] ACPI: Reserving SSDT table memory at [mem 0xcefb0000-0xcefb0229]
[    0.005126] ACPI: Reserving SSDT table memory at [mem 0xcefac000-0xcefaf4a3]
[    0.005127] ACPI: Reserving FPDT table memory at [mem 0xcefab000-0xcefab043]
[    0.005128] ACPI: Reserving BGRT table memory at [mem 0xcefaa000-0xcefaa037]
[    0.005128] ACPI: Reserving WSMT table memory at [mem 0xcefa9000-0xcefa9027]
[    0.005129] ACPI: Reserving SSDT table memory at [mem 0xcefa8000-0xcefa807c]
[    0.005129] ACPI: Reserving SSDT table memory at [mem 0xcefa7000-0xcefa7516]
[    0.026596] ACPI: PM-Timer IO Port: 0x408
[    0.026603] ACPI: LAPIC_NMI (acpi_id[0x00] high edge lint[0x1])
[    0.026604] ACPI: LAPIC_NMI (acpi_id[0x01] high edge lint[0x1])
[    0.026605] ACPI: LAPIC_NMI (acpi_id[0x02] high edge lint[0x1])
[    0.026605] ACPI: LAPIC_NMI (acpi_id[0x03] high edge lint[0x1])
[    0.026606] ACPI: LAPIC_NMI (acpi_id[0x04] high edge lint[0x1])
[    0.026606] ACPI: LAPIC_NMI (acpi_id[0x05] high edge lint[0x1])
[    0.026607] ACPI: LAPIC_NMI (acpi_id[0x06] high edge lint[0x1])
[    0.026607] ACPI: LAPIC_NMI (acpi_id[0x07] high edge lint[0x1])
[    0.026607] ACPI: LAPIC_NMI (acpi_id[0x08] high edge lint[0x1])
[    0.026608] ACPI: LAPIC_NMI (acpi_id[0x09] high edge lint[0x1])
[    0.026608] ACPI: LAPIC_NMI (acpi_id[0x0a] high edge lint[0x1])
[    0.026609] ACPI: LAPIC_NMI (acpi_id[0x0b] high edge lint[0x1])
[    0.026609] ACPI: LAPIC_NMI (acpi_id[0x0c] high edge lint[0x1])
[    0.026609] ACPI: LAPIC_NMI (acpi_id[0x0d] high edge lint[0x1])
[    0.026610] ACPI: LAPIC_NMI (acpi_id[0x0e] high edge lint[0x1])
[    0.026610] ACPI: LAPIC_NMI (acpi_id[0x0f] high edge lint[0x1])
[    0.026629] ACPI: INT_SRC_OVR (bus 0 bus_irq 0 global_irq 2 dfl dfl)
[    0.026630] ACPI: INT_SRC_OVR (bus 0 bus_irq 9 global_irq 9 low level)
[    0.026632] ACPI: Using ACPI (MADT) for SMP configuration information
[    0.026633] ACPI: HPET id: 0x10228210 base: 0xfed00000
[    0.069674] ACPI: Core revision 20211217
[    0.214474] ACPI: PM: Registering ACPI NVS region [mem 0x09f00000-0x09f0efff] (61440 bytes)
[    0.214474] ACPI: PM: Registering ACPI NVS region [mem 0xcdf7f000-0xcef7efff] (16777216 bytes)
[    0.217990] acpiphp: ACPI Hot Plug PCI Controller Driver version: 0.5
[    0.218806] ACPI: Added _OSI(Module Device)
[    0.218806] ACPI: Added _OSI(Processor Device)
[    0.218806] ACPI: Added _OSI(3.0 _SCP Extensions)
[    0.218806] ACPI: Added _OSI(Processor Aggregator Device)
[    0.218806] ACPI: Added _OSI(Linux-Dell-Video)
[    0.218806] ACPI: Added _OSI(Linux-Lenovo-NV-HDMI-Audio)
[    0.218806] ACPI: Added _OSI(Linux-HPI-Hybrid-Graphics)
[    0.231574] ACPI BIOS Error (bug): Could not resolve symbol [\_SB.PCI0.PB2], AE_NOT_FOUND (20211217/dswload2-162)
[    0.231578] ACPI Error: AE_NOT_FOUND, During name lookup/catalog (20211217/psobject-220)
[    0.231580] ACPI: Skipping parse of AML opcode: Scope (0x0010)
[    0.232460] ACPI: 18 ACPI AML tables successfully acquired and loaded
[    0.233824] ACPI: [Firmware Bug]: BIOS _OSI(Linux) query ignored
[    0.235373] ACPI: EC: EC started
[    0.235374] ACPI: EC: interrupt blocked
[    0.240589] ACPI: EC: EC_CMD/EC_SC=0x66, EC_DATA=0x62
[    0.240590] ACPI: \_SB_.PCI0.LPC0.EC0_: Boot DSDT EC used to handle transactions
[    0.240591] ACPI: Interpreter enabled
[    0.240602] ACPI: PM: (supports S0 S3 S4 S5)
[    0.240603] ACPI: Using IOAPIC for interrupt routing
[    0.240729] PCI: Using host bridge windows from ACPI; if necessary, use "pci=nocrs" and report a bug
[    0.241100] ACPI: Enabled 5 GPEs in block 00 to 1F
[    0.241775] ACPI: PM: Power Resource [PG00]
[    0.268453] ACPI: PCI Root Bridge [PCI0] (domain 0000 [bus 00-ff])
[    0.273411] ACPI: PCI: Interrupt link LNKA configured for IRQ 0
[    0.273412] ACPI: PCI: Interrupt link LNKA disabled
[    0.273464] ACPI: PCI: Interrupt link LNKB configured for IRQ 0
[    0.273465] ACPI: PCI: Interrupt link LNKB disabled
[    0.273504] ACPI: PCI: Interrupt link LNKC configured for IRQ 0
[    0.273505] ACPI: PCI: Interrupt link LNKC disabled
[    0.273556] ACPI: PCI: Interrupt link LNKD configured for IRQ 0
[    0.273556] ACPI: PCI: Interrupt link LNKD disabled
[    0.273602] ACPI: PCI: Interrupt link LNKE configured for IRQ 0
[    0.273603] ACPI: PCI: Interrupt link LNKE disabled
[    0.273640] ACPI: PCI: Interrupt link LNKF configured for IRQ 0
[    0.273640] ACPI: PCI: Interrupt link LNKF disabled
[    0.273677] ACPI: PCI: Interrupt link LNKG configured for IRQ 0
[    0.273678] ACPI: PCI: Interrupt link LNKG disabled
[    0.273715] ACPI: PCI: Interrupt link LNKH configured for IRQ 0
[    0.273715] ACPI: PCI: Interrupt link LNKH disabled
[    0.276032] ACPI: EC: interrupt unblocked
[    0.276033] ACPI: EC: event unblocked
[    0.276037] ACPI: EC: EC_CMD/EC_SC=0x66, EC_DATA=0x62
[    0.276038] ACPI: EC: GPE=0x3
[    0.276039] ACPI: \_SB_.PCI0.LPC0.EC0_: Boot DSDT EC initialization complete
[    0.276040] ACPI: \_SB_.PCI0.LPC0.EC0_: EC: Used to handle transactions and events
[    0.276074] ACPI: bus type USB registered
[    0.282546] PCI: Using ACPI for IRQ routing
[    0.291854] pnp: PnP ACPI init
[    0.292929] pnp: PnP ACPI: found 5 devices
[    0.709062] ACPI: AC: AC Adapter [ADP0] (off-line)
[    0.709111] ACPI: button: Power Button [PWRB]
[    0.709142] ACPI: button: Lid Switch [LID0]
[    0.709189] ACPI: button: Power Button [PWRF]
[    0.709278] ACPI: \_SB_.PLTF.C000: Found 3 idle states
[    0.709404] ACPI: \_SB_.PLTF.C001: Found 3 idle states
[    0.709498] ACPI: \_SB_.PLTF.C002: Found 3 idle states
[    0.709583] ACPI: \_SB_.PLTF.C003: Found 3 idle states
[    0.709746] ACPI: \_SB_.PLTF.C004: Found 3 idle states
[    0.709880] ACPI: \_SB_.PLTF.C005: Found 3 idle states
[    0.710023] ACPI: \_SB_.PLTF.C006: Found 3 idle states
[    0.710161] ACPI: \_SB_.PLTF.C007: Found 3 idle states
[    0.710318] ACPI: \_SB_.PLTF.C008: Found 3 idle states
[    0.710435] ACPI: \_SB_.PLTF.C009: Found 3 idle states
[    0.710559] ACPI: \_SB_.PLTF.C00A: Found 3 idle states
[    0.710675] ACPI: \_SB_.PLTF.C00B: Found 3 idle states
[    0.710797] ACPI: \_SB_.PLTF.C00C: Found 3 idle states
[    0.710883] ACPI: \_SB_.PLTF.C00D: Found 3 idle states
[    0.711025] ACPI: \_SB_.PLTF.C00E: Found 3 idle states
[    0.711157] ACPI: \_SB_.PLTF.C00F: Found 3 idle states
[    0.818736] ACPI: battery: Slot [BAT0] (battery present)
[    0.991156] ACPI: video: Video Device [VGA] (multi-head: yes  rom: no  post: no)
[    1.000932] ACPI: bus type drm_connector registered
[    4.577462] ACPI Warning: \_SB.PCI0.GPP0.PEGP._DSM: Argument #4 type mismatch - Found [Buffer], ACPI requires [Package] (20211217/nsarguments-61)
[    4.578020] ACPI Warning: \_SB.NPCF._DSM: Argument #4 type mismatch - Found [Buffer], ACPI requires [Package] (20211217/nsarguments-61)
[    5.355075] ACPI: \: failed to evaluate _DSM (0x1001)
[    5.355078] ACPI: \: failed to evaluate _DSM (0x1001)
[    5.355080] ACPI: \: failed to evaluate _DSM (0x1001)
[    5.355081] ACPI: \: failed to evaluate _DSM (0x1001)
[    5.355083] ACPI: \: failed to evaluate _DSM (0x1001)
[    5.355084] ACPI: \: failed to evaluate _DSM (0x1001)
[    5.355085] ACPI: \: failed to evaluate _DSM (0x1001)
[   92.803585] ACPI: EC: interrupt blocked
[   93.002413] ACPI: PM: Preparing to enter system sleep state S3
[   93.003083] ACPI: EC: event blocked
[   93.003084] ACPI: EC: EC stopped
[   93.003086] ACPI: PM: Saving platform NVS memory
[   93.051420] ACPI: PM: Low-level resume complete
[   93.051420] ACPI: EC: EC started
[   93.051420] ACPI: PM: Restoring platform NVS memory
[   93.052274] ACPI: \_SB_.PLTF.C001: Found 3 idle states
[   93.052935] ACPI: \_SB_.PLTF.C002: Found 3 idle states
[   93.053477] ACPI: \_SB_.PLTF.C003: Found 3 idle states
[   93.054424] ACPI: \_SB_.PLTF.C004: Found 3 idle states
[   93.055028] ACPI: \_SB_.PLTF.C005: Found 3 idle states
[   93.055683] ACPI: \_SB_.PLTF.C006: Found 3 idle states
[   93.056340] ACPI: \_SB_.PLTF.C007: Found 3 idle states
[   93.057048] ACPI: \_SB_.PLTF.C008: Found 3 idle states
[   93.057758] ACPI: \_SB_.PLTF.C009: Found 3 idle states
[   93.058528] ACPI: \_SB_.PLTF.C00A: Found 3 idle states
[   93.059336] ACPI: \_SB_.PLTF.C00B: Found 3 idle states
[   93.060177] ACPI: \_SB_.PLTF.C00C: Found 3 idle states
[   93.061020] ACPI: \_SB_.PLTF.C00D: Found 3 idle states
[   93.061915] ACPI: \_SB_.PLTF.C00E: Found 3 idle states
[   93.062839] ACPI: \_SB_.PLTF.C00F: Found 3 idle states
[   93.064953] ACPI: PM: Waking up from system sleep state S3
[   93.065518] ACPI: EC: interrupt unblocked
[   93.247275] ACPI: EC: event unblocked
[   95.979856] ACPI: \: failed to evaluate _DSM (0x1001)
[   95.979875] ACPI: \: failed to evaluate _DSM (0x1001)
[   95.979879] ACPI: \: failed to evaluate _DSM (0x1001)
[   95.979881] ACPI: \: failed to evaluate _DSM (0x1001)
[   95.979883] ACPI: \: failed to evaluate _DSM (0x1001)
[   95.979885] ACPI: \: failed to evaluate _DSM (0x1001)
[   95.979887] ACPI: \: failed to evaluate _DSM (0x1001)
[  115.696165] ACPI: EC: interrupt blocked
[  115.894306] ACPI: PM: Preparing to enter system sleep state S3
[  115.894973] ACPI: EC: event blocked
[  115.894975] ACPI: EC: EC stopped
[  115.894976] ACPI: PM: Saving platform NVS memory
[  115.935148] ACPI: PM: Low-level resume complete
[  115.935148] ACPI: EC: EC started
[  115.935148] ACPI: PM: Restoring platform NVS memory
[  115.936144] ACPI: \_SB_.PLTF.C001: Found 3 idle states
[  115.936947] ACPI: \_SB_.PLTF.C002: Found 3 idle states
[  115.937518] ACPI: \_SB_.PLTF.C003: Found 3 idle states
[  115.938644] ACPI: \_SB_.PLTF.C004: Found 3 idle states
[  115.939274] ACPI: \_SB_.PLTF.C005: Found 3 idle states
[  115.939948] ACPI: \_SB_.PLTF.C006: Found 3 idle states
[  115.940610] ACPI: \_SB_.PLTF.C007: Found 3 idle states
[  115.941339] ACPI: \_SB_.PLTF.C008: Found 3 idle states
[  115.942086] ACPI: \_SB_.PLTF.C009: Found 3 idle states
[  115.942846] ACPI: \_SB_.PLTF.C00A: Found 3 idle states
[  115.943660] ACPI: \_SB_.PLTF.C00B: Found 3 idle states
[  115.944534] ACPI: \_SB_.PLTF.C00C: Found 3 idle states
[  115.945396] ACPI: \_SB_.PLTF.C00D: Found 3 idle states
[  115.946349] ACPI: \_SB_.PLTF.C00E: Found 3 idle states
[  115.947311] ACPI: \_SB_.PLTF.C00F: Found 3 idle states
[  115.949426] ACPI: PM: Waking up from system sleep state S3
[  115.950005] ACPI: EC: interrupt unblocked
[  116.127512] ACPI: EC: event unblocked
[  118.853524] ACPI: \: failed to evaluate _DSM (0x1001)
[  118.853538] ACPI: \: failed to evaluate _DSM (0x1001)
[  118.853542] ACPI: \: failed to evaluate _DSM (0x1001)
[  118.853545] ACPI: \: failed to evaluate _DSM (0x1001)
[  118.853547] ACPI: \: failed to evaluate _DSM (0x1001)
[  118.853549] ACPI: \: failed to evaluate _DSM (0x1001)
[  118.853551] ACPI: \: failed to evaluate _DSM (0x1001)
[  362.528133] ACPI: EC: interrupt blocked
[  362.726301] ACPI: PM: Preparing to enter system sleep state S3
[  362.727123] ACPI: EC: event blocked
[  362.727126] ACPI: EC: EC stopped
[  362.727128] ACPI: PM: Saving platform NVS memory
[  362.769086] ACPI: PM: Low-level resume complete
[  362.769086] ACPI: EC: EC started
[  362.769086] ACPI: PM: Restoring platform NVS memory
[  362.771319] ACPI: \_SB_.PLTF.C001: Found 3 idle states
[  362.771921] ACPI: \_SB_.PLTF.C002: Found 3 idle states
[  362.772471] ACPI: \_SB_.PLTF.C003: Found 3 idle states
[  362.773434] ACPI: \_SB_.PLTF.C004: Found 3 idle states
[  362.774048] ACPI: \_SB_.PLTF.C005: Found 3 idle states
[  362.774706] ACPI: \_SB_.PLTF.C006: Found 3 idle states
[  362.775378] ACPI: \_SB_.PLTF.C007: Found 3 idle states
[  362.776087] ACPI: \_SB_.PLTF.C008: Found 3 idle states
[  362.776803] ACPI: \_SB_.PLTF.C009: Found 3 idle states
[  362.777559] ACPI: \_SB_.PLTF.C00A: Found 3 idle states
[  362.778403] ACPI: \_SB_.PLTF.C00B: Found 3 idle states
[  362.779238] ACPI: \_SB_.PLTF.C00C: Found 3 idle states
[  362.780128] ACPI: \_SB_.PLTF.C00D: Found 3 idle states
[  362.781052] ACPI: \_SB_.PLTF.C00E: Found 3 idle states
[  362.782022] ACPI: \_SB_.PLTF.C00F: Found 3 idle states
[  362.784130] ACPI: PM: Waking up from system sleep state S3
[  362.784695] ACPI: EC: interrupt unblocked
[  362.963518] ACPI: EC: event unblocked
[  366.802089] ACPI: \: failed to evaluate _DSM (0x1001)
[  366.802095] ACPI: \: failed to evaluate _DSM (0x1001)
[  366.802096] ACPI: \: failed to evaluate _DSM (0x1001)
[  366.802097] ACPI: \: failed to evaluate _DSM (0x1001)
[  366.802098] ACPI: \: failed to evaluate _DSM (0x1001)
[  366.802099] ACPI: \: failed to evaluate _DSM (0x1001)
[  366.802099] ACPI: \: failed to evaluate _DSM (0x1001)
```

## Ref

[Laptop wont wake from sleep - power button does nothing to wake · Issue #449 · pop-os/pop](https://github.com/pop-os/pop/issues/449)

[[REQUEST] Lenovo Legion 5 15ACH6H - 82JU00D5AU - ADVANCED BIOS UNLOCK - BIOS/UEFI Modding / BIOS Modding Requests - Win-Raid Forum](https://winraid.level1techs.com/t/request-lenovo-legion-5-15ach6h-82ju00d5au-advanced-bios-unlock/37813)

[[REQUEST] Unlock advanced menu on 2021 Lenovo Legion 5 PRO AMD - BIOS/UEFI Modding / BIOS Modding Requests - Win-Raid Forum](https://winraid.level1techs.com/t/request-unlock-advanced-menu-on-2021-lenovo-legion-5-pro-amd/37000)

[New-Legion-5-15ACH6H-Bios-34WW-and-36WW-UNABLE-TO-UNDERVOLT - English Community - LENOVO COMMUNITY](https://forums.lenovo.com/t5/Gaming-Laptops/New-Legion-5-15ACH6H-Bios-34WW-and-36WW-UNABLE-TO-UNDERVOLT/m-p/5082872)

[S3 deep sleep not working : linuxhardware](https://www.reddit.com/r/linuxhardware/comments/ng166t/s3_deep_sleep_not_working/)


## Log

bootloader change:

```log
Before

kernelstub.Config    : INFO     Looking for configuration...
kernelstub           : INFO     System information: 

    OS:..................Pop!_OS 22.04
    Root partition:....../dev/nvme0n1p3
    Root FS UUID:........9d5809ed-6953-4e8a-9a53-4aba823ced1f
    ESP Path:............/boot/efi
    ESP Partition:......./dev/nvme0n1p1
    ESP Partition #:.....1
    NVRAM entry #:.......-1
    Boot Variable #:.....0000
    Kernel Boot Options:.quiet loglevel=0 systemd.show_status=false splash
    Kernel Image Path:.../boot/vmlinuz-5.17.15-76051715-generic
    Initrd Image Path:.../boot/initrd.img-5.17.15-76051715-generic
    Force-overwrite:.....False

kernelstub           : INFO     Configuration details: 

   ESP Location:................../boot/efi
   Management Mode:...............True
   Install Loader configuration:..True
   Configuration version:.........3


After

(base) wyq977@mylegion5:~$ sudo kernelstub -p
kernelstub.Config    : INFO     Looking for configuration...
kernelstub           : INFO     System information: 

    OS:..................Pop!_OS 22.04
    Root partition:....../dev/nvme0n1p3
    Root FS UUID:........9d5809ed-6953-4e8a-9a53-4aba823ced1f
    ESP Path:............/boot/efi
    ESP Partition:......./dev/nvme0n1p1
    ESP Partition #:.....1
    NVRAM entry #:.......-1
    Boot Variable #:.....0000
    Kernel Boot Options:.quiet loglevel=0 systemd.show_status=false splash mem_sleep_default=deep
    Kernel Image Path:.../boot/vmlinuz-5.17.15-76051715-generic
    Initrd Image Path:.../boot/initrd.img-5.17.15-76051715-generic
    Force-overwrite:.....False

kernelstub           : INFO     Configuration details: 

   ESP Location:................../boot/efi
   Management Mode:...............True
   Install Loader configuration:..True
   Configuration version:.........3
```