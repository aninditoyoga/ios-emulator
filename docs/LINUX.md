# Linux (Ubuntu) build and run

This page documents the native Linux path for iOSEmu. Native Windows is still
the primary development target; the Linux flow is used for headless QEMU
validation and research. Both paths use the same kernel patches, firmware
extraction and root filesystem; only the host tooling differs.

Verified host matrix at the time of writing:

| Component | Version |
| --- | --- |
| OS | Ubuntu 26.04 LTS x86_64 |
| QEMU | 10.2.1 (`qemu-system-aarch64`) |
| Clang / LLVM | 21 |
| Python | 3.14 (3.10+ should work) |
| Accelerator | TCG only (no `/dev/kvm` in a nested VM) |

Under TCG the guest is slow: expect roughly 10-20 minutes from QEMU start to the
SpringBoard lock screen with 4 vCPUs / 4 GiB RAM. Results depend on host load.

## 1. Host packages

```bash
sudo apt update
sudo apt install -y \
  qemu-system-arm qemu-utils \
  clang lld llvm cmake ninja-build pkg-config build-essential \
  python3 python3-venv python3-pip \
  libfuse3-dev libbz2-dev zlib1g-dev libattr1-dev \
  hfsprogs rsync curl unzip
```

Notes:

- On Ubuntu the ARM64 system emulator is shipped by `qemu-system-arm`; it
  provides `qemu-system-aarch64` and `qemu-img`.
- `llvm-nm` is required by the runner and by the GUI for kernel symbol checks.
- `hfsprogs` provides `mkfs.hfsplus` and `fsck.hfsplus`.
- For the desktop GUI add `libegl1` (Qt 6 links `libEGL.so.1`). A headless server
  image usually does not ship it.
- `apfs-fuse` is **not** packaged in current Ubuntu releases; build it from
  source (section 5).

Optional KVM check:

```bash
sudo apt install -y cpu-checker
kvm-ok     # or: test -e /dev/kvm && echo KVM available
```

If `/dev/kvm` is missing (common inside virtual machines without nested
virtualization), everything still works through TCG, only slower.

## 2. Python environment

```bash
cd ~/ios-emulator
python3 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python emulator.py doctor
```

`doctor` should report the QEMU binary, the `cortex-a76` CPU model, Clang,
`llvm-nm`, the kernel path and free disk space.

## 3. Firmware

```bash
.venv/bin/python emulator.py download --version 16.7.16
.venv/bin/python emulator.py inspect
.venv/bin/python emulator.py extract
.venv/bin/python emulator.py device-tree
.venv/bin/python emulator.py probe-root
```

Outputs land in `data/firmware/` and `data/extracted/<build>/`. Firmware is
never committed to the repository.

## 4. Kernel

The supported way to build XNU is the `xnu` GitHub Actions workflow
(`.github/workflows/xnu.yml`) on a macOS runner. Linux cannot build this kernel
locally because the Apple SDK/toolchain is required.

1. Run the **xnu** workflow with `macos_version=13.5`, `kernel_config=DEVELOPMENT`,
   `machine_config=SWEET`.
2. Download the `xnu-kernel` artifact.
3. Unpack it so the kernel is at `xnu/out/kernel.development.sweet`, then check:

```bash
cd xnu/out
sha256sum -c SHA256SUMS
```

The workflow pins `runs-on: macos-15-intel`. GitHub retired the macOS 14
runners on 2026-11-02, and the Intel macOS 15 image keeps the x86_64 build host
used by the pinned `darwin-xnu-build` scripts. `macos_version=13.5` selects the
XNU source, not the runner OS; the resulting kernel is still ARM64. The build
selects the oldest installed Xcode. Runner changes can still alter the SDK,
`iig`, and generated IORPC headers, so validate a rebuilt kernel before use.
GitHub plans to retire Intel macOS runners after the macOS 15 image, so this
pin is temporary.

The `xnu-kernel` artifact from workflow run `47034096266` (SHA-256
`4957a7a1cbb92f0b53d5fe5f54ddf56cf664407ff0533297146c1b3215720a8c`) booted to
SpringBoard and reached the lock and Home screens on Ubuntu with QEMU TCG.
Runner or SDK changes produce a new binary, so re-run this validation before
replacing a known-good kernel.

## 5. APFS tool

Build `apfs-fuse` (needed to read the APFS firmware images):

```bash
git clone https://github.com/sgan81/apfs-fuse.git ~/src/apfs-fuse
cd ~/src/apfs-fuse
git checkout 66b86bd          # pinned revision used for validation
cmake -B build \
  -DCMAKE_CXX_FLAGS="-include cstdint" \
  -DCMAKE_POLICY_VERSION_MINIMUM=3.5
cmake --build build -j"$(nproc)"
install -m 0755 build/apfs-fuse ~/.local/bin/
```

The extra flags are needed with newer GCC/CMake: `<cstdint>` is no longer
transitively included, and old CMake minimum-version policies are rejected.
Make sure `~/.local/bin` is in `PATH`.

## 6. Root filesystem (native, no helper VM)

`emulator.py prepare-root` builds the disk through a temporary QEMU helper VM,
which is the Windows path. On Linux build the case-sensitive HFSX image
directly:

```bash
sudo tools/mkiosroot.sh \
  data/extracted/20H392/os-partition.apfs \
  data/extracted/20H392/<SystemOS>.dmg \
  data/extracted/20H392/<AppOS>.dmg \
  data/root/ios-root.img 16G
```

Replace the two `.dmg` placeholders with the cryptex images listed by
`emulator.py inspect` / `status` for your firmware build. Then apply the boot
tweaks:

```bash
sudo mount -t hfsplus -o loop,rw,force data/root/ios-root.img /mnt/iosroot
sudo tools/sweet-root-tweaks.py /mnt/iosroot
sudo umount /mnt/iosroot
sudo fsck.hfsplus -f -y data/root/ios-root.img
```

`mkiosroot.sh` refuses to overwrite an existing output image; delete or rename
it first if you want a clean rebuild.

## 7. Boot from the CLI

```bash
.venv/bin/python emulator.py run \
  --disk-image data/root/ios-root.img \
  --kernel xnu/out/kernel.development.sweet \
  --cpus 4 --memory-mib 4096 --secs 1200
```

- 4 vCPUs / 4096 MiB is the recommended configuration for real-iOS boots; the
  default (2048 MiB, fewer CPUs) is slower and less reliable under TCG.
- Each run creates a fresh qcow2 overlay in `data/runs/<timestamp>/`; the base
  image is never modified. `summary.json`, `serial.txt` and `fb.png` are written
  there.
- `fb.png` is the decoded **text console**, not the GUI. For a visual check use
  the GUI (next section).

## 8. Live GUI

On a machine with a desktop session:

```bash
.venv/bin/python emulator.py gui
```

Settings are stored in `data/gui/settings.json` (RAM, CPU count, FPS, renderer).
The GUI keeps guest changes in `data/gui/ios-session.qcow2` and writes logs to
`data/gui/runs/<timestamp>/`.

### Headless host (VNC)

Qt ships a VNC platform plugin, so the real GUI can run without X/Wayland:

```bash
export QT_QPA_PLATFORM="vnc:size=1200x1000:port=5900"
.venv/bin/python emulator.py gui
```

Then connect from your workstation through an SSH tunnel (the plugin has no
authentication, so do not expose the port directly):

```bash
ssh -N -L 5900:127.0.0.1:5900 <user>@<host>
# VNC viewer -> 127.0.0.1:5900
```

If Qt fails with `libEGL.so.1: cannot open shared object file`, install
`libegl1` or point `LD_LIBRARY_PATH` at a local copy of that library.

The VNC plugin supports a single client and basic pointer/keyboard input. Click
is a touch, drag is a swipe. GUI shortcuts: `F1` Home/unlock, `F6` hardware
Home, `F2` power, `Ctrl+S` screenshot, `F11` fullscreen.

Captured lock-screen and Home-screen examples from this headless path are in
[screenshots and evidence](SCREENSHOTS.md).

## 9. Troubleshooting

- **`fsck.hfsplus -f -n` exits 8 on a Linux-created journaled image.** This is a
  known hfsprogs artifact ("volume header needs minor repair"); the same image
  passes `fsck.hfsplus -f -y` and the kernel mounts it. Non-journaled images do
  not show it.
- **Boot stalls on the Apple logo with `com.apple.datamigrator` re-executing.**
  Data migration is waiting on the per-host migration preference. Create
  `private/var/mobile/Library/Preferences/ByHost/com.apple.migration.<UUID>.plist`
  (owner/mode matching the other files in that directory) containing
  `LastSystemVersion` for the build, then boot again.
- **`bluetoothd` / `fairplayd.H2` restart in a loop.** Expected on this virtual
  hardware (no baseband/Wi-Fi/SEP); SpringBoard still runs. Look for
  `exec SpringBoard` and `SWEET FB: swap` in the serial log.
- **GUI shows the boot console instead of the iOS UI.** The GUI path needs the
  `/sweet-pc-input` device-tree node and `sweetfb_noconsole=1`; `emulator.py gui`
  adds both automatically. Raw `qemu-sweet.py` runs without them only show the
  text console.
- **Very slow boot or timeouts.** Confirm KVM is unavailable and lower the GUI
  FPS (`data/gui/settings.json`), or run the CLI boot instead and inspect frames.
- **Disk space.** The root image is 16 GiB sparse and each run overlay grows
  with guest writes. Keep at least ~20 GiB free.

## 10. Bring-up findings from Linux validation

These are the host/guest adjustments that were required to get from a clean
root image to a visible SpringBoard UI. They are recorded here because they are
easy to rediscover the hard way.

### Per-host migration preference

`datamigrator` decides whether first-boot data migration is still needed by
reading `LastSystemVersion` from the per-host preference domain:

```text
/private/var/mobile/Library/Preferences/ByHost/com.apple.migration.<UUID>.plist
```

If the file is missing, migration can re-execute on every boot and SpringBoard
waits behind it, which looks like a permanent Apple-logo stall. Add a plist
containing the current build (`LastSystemVersion` = `20H392` for iOS 16.7.16)
with the same ownership/mode as the other files in `ByHost` (typically
`501:501`, mode `0600`; the directory is `0755`).

`<UUID>` must match the guest's `IOPlatformUUID`. On this port it is derived
from the synthetic ADT values `/chosen/unique-chip-id` and `/chosen/chip-id`,
so it is stable across boots. The prepared Linux root image already contains
this file; when rebuilding a root from scratch, verify it is present before
blaming TCG for a boot stall.

### Little-endian `VID1` frame metadata

The guest publishes display metadata at `0x9e000000 + 0x20` as eight 32-bit
words. The first word is the magic `0x56494431` (`"VID1"` when read as text).
ARM64 stores that word little-endian, so the bytes in guest memory are:

```text
31 44 49 56  ->  "1DIV"
```

A host check that compares the raw bytes with `b"VID1"` will never match, and
the GUI then treats the guest as having no new frame (console or blank display).
Read the word with little-endian unpacking instead:

```python
import struct

fields = struct.unpack("<8I", qtest.read(0x9e000000 + 0x20, 32))
if fields[0] == 0x56494431:  # same value as b"1DIV" in memory
    _, sequence, counter, copy_us, width, height, stride, _ = fields
```

The remaining fields are sequence, frame counter, copy time, width, height,
stride and a reserved word. The pixel buffer itself is at `0x9c000000`
(1080x2400, BGRA, stride 4320). This is why a raw `qemu -display` window cannot
show the guest: the panel is ordinary guest RAM, not a QEMU display device.

### TCG boot is not deterministic

TCG is a dynamic translator, not a cycle-accurate CPU model. With four emulated
vCPUs, timing, interrupt delivery and scheduling vary between runs; a boot can
stop at the Apple logo even when the same image booted before. First boot is
the worst case because data migration and first-run services add work and
repeated I/O.

The reliable workaround is to reuse a **matured overlay**: a qcow2 overlay that
has already completed first boot and reached SpringBoard. The GUI keeps that
state in `data/gui/ios-session.qcow2`; reusing it skips repeated migration and
preserves the guest's initialized state. If a run stalls, check `serial.txt`
for a panic or the `datamigrator` loop before discarding the overlay, then retry
with the matured overlay. The Linux validation here reached the lock screen on
the third attempt; that is not evidence that the image is broken.

## 11. What not to commit

`data/`, `xnu/out/`, downloaded IPSW/DMG files, guest logs and generated keybags
are ignored by Git and must stay local. Do not commit firmware, credentials,
host names or local network details. The GUI's VNC mode is unauthenticated;
always tunnel it over SSH.
