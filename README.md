# game-of-life-basic-os

**GOLBOS** is a lightweight, self-hosted 32-bit x86 operating system written from scratch in C and x86 Assembly. It boots directly into a fast interactive shell (`tty`) with an in-memory/persistent filesystem (`LiveFS`), a `.zip` package manager (`pkg`) with SHA-256 verification, USB Mass-Storage & HID support (`UHCI`), and an XFWM-style `640×480×32` graphical desktop (`wm`).

---

## System Requirements

| Component | Minimum (Required) | Recommended |
| :--- | :--- | :--- |
| **CPU** | 32-bit x86 (`i686` / Pentium Pro+) | x86_64 with KVM (`Intel VT-x` / `AMD-V`) |
| **Memory (RAM)** | 16 MB | 64 MB – 128 MB |
| **Bootloader / BIOS** | Multiboot (GRUB2) / Legacy BIOS or CSM | GRUB2 LiveCD ISO or MBR HDD install |
| **Graphics** | `80×25` VGA Text Mode (CLI mode) | Bochs/QEMU VBE LFB (`640×480×32`, `-vga std`) |
| **Storage** | None (runs 100% in RAM) | 32 MB+ ATA/IDE disk (`/dev/sda`) |
| **Input** | PS/2 Keyboard (`IRQ1`) | PS/2 Keyboard + Mouse (`IRQ12`) or USB Tablet |
| **USB** | PCI UHCI (`USB 1.1`) + FAT16/FAT32 stick | QEMU `piix3-usb-uhci` + `usb-storage` |

---

## Building & Running from Source

### Prerequisites (Arch Linux / Ubuntu / Debian)
* `gcc` (with 32-bit multilib support: `lib32-gcc-libs` / `gcc-multilib`)
* `binutils` (`as`, `ld`, `objcopy`)
* `grub`, `xorriso`, `mtools`
* `python3`, `dosfstools` (`mkfs.fat`)
* `qemu-system-i386`

### Build & Launch in QEMU
```bash
make clean && make run
```
This builds:
1. `golbos.bin` — 32-bit Multiboot kernel binary.
2. `calc.zip` & `snake.zip` — Stored-mode (`ZIP_STORED`) application packages.
3. `usb.img` — 4 MB FAT16 virtual USB flash drive image.
4. `sda.img` — 32 MB virtual hard disk for `save` snapshots and `install`.
5. `golbos-full.iso` — Bootable GRUB2 LiveCD containing the OS and full `/src` tree.

---

## CLI Shell Commands (`golbos>`)

| Command | Description |
| :--- | :--- |
| `wm` / `desktop` | Launch the `640×480×32` XFWM-style graphical desktop |
| `help` | Display built-in shell commands |
| `sysinfo` | Show CPU vendor/model, RAM usage, uptime, disk status, and kernel SHA-256 |
| `ls [path]` | List files and directories (default: `/`) |
| `mkdir <path>` | Create a directory in `LiveFS` |
| `cat <path>` | Print contents of a file |
| `textedit <path>` | Open the full-screen text editor (`Esc` to save & exit) |
| `gameoflife` | Launch Conway's Game of Life (`Space`: pause, `C`: clear, `R`: randomize, `Q`: quit) |
| `usb` | Scan attached PCI UHCI USB Mass-Storage drive and import `.zip`/`.jpg` files to `/usb/` |
| `pkg install <zip>` | Verify SHA-256 and install a `.zip` package (e.g., `pkg install calc.zip` or `/usb/demo.zip`) |
| `pkg list` | List installed applications in `/bin` |
| `golinit enable <pkg>` | Configure an installed app to auto-run on boot |
| `golinit disable <pkg>` | Remove an app from boot auto-start |
| `golinit status <pkg>` | Check boot auto-start status for an app |
| `save` | Persist current `LiveFS` files and installed packages to `/dev/sda` |
| `install` | Partition `/dev/sda`, install GRUB2 + `golbos.bin`, and make the disk bootable |
| `clear` | Clear the terminal screen |
| `poweroff` | Shut down the machine via ACPI |

---

## Graphical Desktop (`wm`) & Preinstalled Apps

Launch the desktop from the CLI by typing **`wm`** or **`desktop`**.

### Window Controls & Taskbar
* **Titlebar Buttons**: Minimize (`_`), Maximize/Fullscreen (`+`), and Close (`x`).
* **Move & Resize**: Drag any titlebar to move; drag the bottom-right corner grip to resize.
* **Bottom Panel**: Includes the **`GOLBOS`** Applications Menu, window task buttons (click to focus or unminimize), and live uptime counter.
* **Exit Desktop**: Press **`Esc`** or click **`GOLBOS` -> `Exit to TTY`**.

### Preinstalled Desktop Applications
* **Terminal**: Full shell inside a movable/resizable window (`sysinfo`, `ls`, `pkg install`, `usb`, `save`, `view /usb/photo.jpg`, `poweroff`).
* **Calculator**: Mouse- and keyboard-driven arithmetic calculator (`0–9`, `+`, `-`, `*`, `/`, `=`, `C`).
* **Settings**: Switch between **Ocean**, **Teal**, and **Grid** wallpapers, inspect cached hardware specs & kernel SHA-256, or click **Save State** / **Power Off**.
* **golFiles**: Visual file browser for `/`, `/repo`, `/usb`, `/pkg`, `/bin`, and `/docs`. Click a `.zip` to install it or a `.jpg` to open it in **JpegViewer**.
* **golPaint**: Pixel drawing canvas with 8 color swatches and **Clear**.
* **golMinesweeper**: `10×10` Minesweeper (`Left-Click`: dig, `Right-Click`: flag `F`, `New Game`).
* **Snake**: Graphical Snake game (`WASD` to steer, live score, `Restart`).
* **JpegViewer**: Baseline JPEG decoder (`SOF0`/`DHT`/`DQT`/`IDCT`) that loads `.jpg` images from `/usb/photo.jpg` or `/docs/photo.jpg`.

---

## Creating Custom `.zip` Packages

GOLBOS loads flat 32-bit x86 binaries linked at `0x200000` inside uncompressed (`STORE` / `zip -0`) `.zip` archives:

```c
#include "app_api.h"

__attribute__((section(".text.entry")))
int _start(const golbos_api_t* api, const char* args) {
    api->print("Hello from custom GOLBOS app!\n");
    return 0;
}
```

Compile and package it:
```bash
gcc -m32 -c myapp.c -o myapp.o -std=gnu99 -ffreestanding -fno-pie -fno-stack-protector -O2 -mno-sse -mno-sse2 -mno-mmx
ld -m elf_i386 -T app_ld.ld -o myapp.elf myapp.o
objcopy -O binary myapp.elf app.bin
zip -0 myapp.zip app.bin
```
Copy `myapp.zip` onto a FAT16/FAT32 USB drive (`usb.img`), run **`usb`**, then **`pkg install /usb/myapp.zip`**, and run **`myapp`**.
