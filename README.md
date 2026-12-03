# iOSEmu

<img src="assets/app-icon.png" width="96" alt="iOSEmu application icon">

An **experimental, educational and research project** exploring real iOS
userspace on a patched open-source XNU kernel under QEMU. Native Windows x64
is the current development target. This is an incomplete emulator with known
compatibility and performance limits.

This independent project is **not affiliated with, endorsed by, sponsored by,
or developed in cooperation with Apple Inc.** Apple, iPhone, iOS and related
names are trademarks of their respective owners. Apple firmware and filesystem
images are downloaded separately and are not included in this repository.
Third-party components retain their own licenses.

## Observed status

- Real iOS 16.7.16 / iPhone X SpringBoard home screen, touch, side buttons and
  on-screen keyboard have been observed on native Windows QEMU.
- Host UTC clock, 2/4-core boot, virtio block storage, IPv6 DNS/TLS/HTTP, and
  IPv4 DHCP/default route have been verified in recorded tests.
- Safari can receive real HTML while displaying a **white content area**.
  Settings, wallpaper and widgets also have rendering/service gaps.
- PC keyboard support is in development; GPU acceleration, reliable app
  compatibility, native APFS preparation and application bundling are unfinished.
- The same kernel and prepared root have been booted on Ubuntu x86_64 under QEMU
  TCG (no KVM): SpringBoard lock screen and home screen were verified headlessly
  through the live GUI. Linux is a secondary, research-oriented host path.

See [development status and checklist progress](docs/STATUS.md) for evidence
and pending checks. A booting kernel or a successful download is not a complete
iPhone implementation.

<img src="docs/screenshots/windows-home.jpg" width="330" alt="Actual native Windows emulator showing the iOS Home screen">

[Screenshot context and limitations](docs/SCREENSHOTS.md).

<img src="docs/screenshots/windows-ios-about.jpg" width="270" alt="Actual iOS About screen">
<img src="docs/screenshots/windows-ios-version.jpg" width="270" alt="Actual iOS 16.7.16 build 20H392">

<img src="docs/screenshots/windows-system-info.jpg" width="600" alt="Windows host and emulated iOS system information">

The status bar measures distinct visual changes, not the capture target.
See [measured performance and remaining bottlenecks](docs/PERFORMANCE.md).

## Start on Windows

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python emulator.py doctor
python emulator.py download
python emulator.py inspect
python emulator.py extract
python emulator.py device-tree
python emulator.py probe-root
python emulator.py run --test
# Once a matching kernel and prepared root exist:
python emulator.py gui
```

`run --test` runs a minimal custom PID 1, not Apple's userspace.
Root preparation and kernel requirements are explained in the setup guides.

## Start on Linux (Ubuntu)

The Linux path builds the HFSX root image natively (no helper VM) and can run
the GUI headlessly over Qt's VNC platform plugin. Windows remains the primary
target; see [Linux build and run](docs/LINUX.md) for the complete guide.

<img src="docs/screenshots/linux-lock-screen.png" width="220" alt="Actual iOS lock screen on Ubuntu under QEMU TCG"> <img src="docs/screenshots/linux-home-screen.png" width="220" alt="Actual iOS Home screen on Ubuntu under QEMU TCG">

Both captures are from the same prepared iOS 16.7.16 root on Ubuntu x86_64,
four TCG vCPUs and 4096 MiB guest RAM, using the kernel built by the
`macos-15-intel` XNU workflow. See [screenshot context](docs/SCREENSHOTS.md).

```bash
sudo apt update
sudo apt install -y qemu-system-arm qemu-utils clang lld llvm cmake \
  ninja-build pkg-config build-essential python3 python3-venv python3-pip \
  libfuse3-dev libbz2-dev zlib1g-dev libattr1-dev hfsprogs rsync curl unzip
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python emulator.py doctor

# Firmware, kernel artifact and APFS tool: see docs/LINUX.md
.venv/bin/python emulator.py run \
  --disk-image data/root/ios-root.img \
  --kernel xnu/out/kernel.development.sweet \
  --cpus 4 --memory-mib 4096 --secs 1200
```

Kernel builds are produced by the `xnu` macOS GitHub Actions workflow; Linux
cannot build the Apple kernel locally. The GUI needs a desktop session, or
`QT_QPA_PLATFORM=vnc:size=1200x1000:port=5900` on a headless host.

Three bring-up details are documented in the Linux guide: the per-host
`com.apple.migration` plist that stops `datamigrator` re-executing, the
little-endian `VID1` frame magic, and why TCG boot needs a matured qcow2
overlay and retries. See [bring-up findings](docs/LINUX.md#10-bring-up-findings-from-linux-validation).

## Documentation

- [Windows setup](docs/WINDOWS.md) and [CLI reference](docs/CLI.md)
- [Linux (Ubuntu) build and run](docs/LINUX.md)
- [Desktop UI, controls and settings](docs/GUI.md)
- [How the port works and integrated systems](docs/ARCHITECTURE.md)
- [Verified status, known issues and checklist percentage](docs/STATUS.md)
- [Full TODO list](docs/TODO.md)
- [GPU / Vulkan / OpenGL integration plan](docs/GRAPHICS.md)
- [Screenshots and evidence requirements](docs/SCREENSHOTS.md)
- [Engineering checkpoint and history](docs/NOTES.md)
- [Original phone-port reference](docs/PHONE_PORT_REFERENCE.md)

Development: **dev/window-native**. Windows releases: **window-native**.
Stable cross-platform QEMU: **main**. Development is not automatically promoted
to release/stable. Wrapper/installer comes after emulator validation.

- [Safari white-page investigation](docs/SAFARI_RENDERING.md)
