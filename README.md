# game-of-life-basic-os
GOLBOS is an operating system made for low-end hardware with 32bit CPUs. 
Required specs:
32-bit x86 (i686 / Pentium Pro+) or 64-bit x86_64 CPU in Legacy/CSM mode
16 MB RAM 
Multiboot-compliant bootloader (GRUB2) / Legacy BIOS or CSM
VGA Text Mode (80×25) for CLI shell (tty)
Storage: None (runs 100% in RAM from LiveCD ISO)
Input: PS/2 Keyboard (IRQ1)
PCI UHCI (USB 1.1) host controller + FAT16/FAT32 flash drive
Recommended specs:
x86_64 CPU with hardware virtualization (Intel VT-x / AMD-V / KVM)
64 MB – 128 MB RAM
GRUB2 (via ISO LiveCD or install to MBR disk)
Bochs/QEMU VBE Linear Framebuffer (640×480×32 truecolor) (-vga std) for wm desktop
32 MB+ ATA/IDE disk (/dev/sda) for save persistence & install bootable HDD
Input: PS/2 Keyboard + PS/2 Mouse (IRQ12) or USB HID Tablet (UHCI)
USB Packages (optional): QEMU piix3-usb-uhci + usb-storage (or BIOS USB legacy emulation on bare metal)
