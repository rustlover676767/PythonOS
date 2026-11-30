# Python OS (v1.0)

A custom-built minimal Linux distribution with a pure-Python PID 1 init system, interactive shell, Limine UEFI bootloader, persistent `ext4` filesystem, and custom package manager (`pypkg`).

## How to Run

### 1. Extract the Disk Image
Download the `.img.zst` file from the **Releases** tab on the right, then decompress it:
```bash
unzstd distro-v1.x.img.zst -o distro.img
```

### 2. Boot in QEMU
```bash
qemu-system-x86_64 -M q35 -enable-kvm -cpu host -m 1G \
  -vga std \
  -nic user,model=virtio-net-pci \
  -bios /usr/share/edk2/x64/OVMF.4m.fd \
  -drive file=distro.img,format=raw
```
*(Note: On Ubuntu/Debian/Fedora, replace `/usr/share/edk2/x64/OVMF.4m.fd` with `/usr/share/OVMF/OVMF_CODE.fd` or `/usr/share/edk2/ovmf/OVMF_CODE.fd`.)*

### 3. Using `pypkg` (Optional)
To install packages (`hello`, `tux`) inside the OS:
1. Run `python3 -m http.server 8000` inside the `repo/` folder on your host machine.
2. Inside the Python OS shell, run `pypkg search` and `pypkg install tux`.
### (NOTE): 
PyPkg on version 1.1 actually doesn't require the server anymore!!! just run net in the machine and then the pypkg commands.
