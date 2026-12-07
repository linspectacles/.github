# LinSpectacles

**Focused Linux inspection tools for people who want to see what the system is actually reporting.**

LinSpectacles is an open-source family of graphical Linux inspectors built around a simple idea: **one subsystem, one focused tool, one honest view of the underlying data**.

Rather than hiding Linux behind generic dashboards, LinSpectacles gives familiar system interfaces a clear graphical face — while preserving their native terminology, provenance, and boundaries.

The project includes standalone inspectors, live monitoring tools, and the **LinSpectacles Hub**, which brings them together without making the individual applets dependent on the Hub.

---

## Applets

Each LinSpectacles applet is independently useful and keeps its own Linux subsystem, acquisition sources and scope boundaries explicit.

The index follows the **Linux system-layer model used by Applet Organizer**. Empty layers are omitted here to keep the organisation profile compact.

### Hardware

- **[Audio Inspector](https://github.com/linspectacles/audio-inspector)** — Inspects kernel ALSA cards, PCM and MIDI interfaces and current-user PipeWire/native PulseAudio devices, endpoints, streams and links without playing or recording audio.
- **[Block Devices](https://github.com/linspectacles/block-devices)** — Inspects Linux block-device topology, geometry and mappings from sysfs, with explicit selected-device signature inspection.
- **[GPU Inspector](https://github.com/linspectacles/gpu-inspector)** — Inspects Linux GPU/DRM devices, nodes, visible process clients, per-client memory regions and reported cumulative engine counters from sysfs and procfs.
- **[Hardware Topology](https://github.com/linspectacles/hardware-topology)** — Maps CPU/cache locality, PCI devices, NUMA structure and IOMMU groups.
- **[Input Devices](https://github.com/linspectacles/input-devices)** — Inspects Linux input devices, event-node metadata, kernel-exposed capabilities and hardware/driver relationships without capturing live input events.
- **[Power and Thermal Inspector](https://github.com/linspectacles/power-thermal-inspector)** — Provides point-in-time inspection of thermal zones, cooling devices, CPU-frequency policies, power supplies and kernel power-cap domains.


### Firmware

- **[Firmware Inspector](https://github.com/linspectacles/firmware-inspector)** — Inspects platform firmware identity, DMI/SMBIOS, ACPI tables, EFI variables, ESRT resources, CPU microcode evidence, Device Tree and local fwupd device/update state.
- **[TPM Inspector](https://github.com/linspectacles/tpm-inspector)** — Inspects TPM devices, exposed PCR snapshots, measured-boot event-log availability and kernel-exposed TPM capability evidence.

### Bootloader

- **[Boot Loaders](https://github.com/linspectacles/boot-loaders)** — Structures boot-loader, ESP and EFI state reported by `bootctl`, with optional narrow privileged visibility.

### Kernel

- **[Cgroups Inspector](https://github.com/linspectacles/cgroups-inspector)** — Browses the cgroup v2 hierarchy, membership, controllers, limits, accounting, events and pressure without becoming a cgroup-management tool.
- **[CPU Vulnerabilities](https://github.com/linspectacles/cpu-vulnerabilities)** — Reports CPU vulnerability and mitigation status directly from `/sys/devices/system/cpu/vulnerabilities`, preserving the kernel's own status text.
- **[Crypto Registry](https://github.com/linspectacles/crypto-registry)** — Exposes the Linux Kernel Crypto API registry reported by `/proc/crypto`, preserving separate registered implementations and their metadata.
- **[Interrupts Inspector](https://github.com/linspectacles/interrupts-inspector)** — Inspects hardware IRQ routing and SoftIRQ counters with per-CPU distribution and available kernel/device context.
- **[IPC Inspector](https://github.com/linspectacles/ipc-inspector)** — Browses Linux pipes, FIFOs, Unix-domain sockets, POSIX message queues and System V IPC objects.
- **[Kernel Modules](https://github.com/linspectacles/kernel-modules)** — Inspects loaded kernel modules using `/proc/modules`, `modinfo` and sysfs, including relationships, parameters, taint context and selected-module symbols.
- **[Kernel Pressure](https://github.com/linspectacles/kernel-pressure)** — Presents Linux Pressure Stall Information for CPU, memory and I/O directly from the kernel PSI interfaces.
- **[Kernel Ring Buffer](https://github.com/linspectacles/kernel-ring-buffer)** — Inspects the native kernel printk ring buffer from `/dev/kmsg`, preserving record fields that formatted output can hide.
- **[Kernel Tunables](https://github.com/linspectacles/kernel-tunables)** — Safely browses the runtime kernel parameter namespace exposed through `/proc/sys` without modifying tunables.
- **[Namespace Inspector](https://github.com/linspectacles/namespace-inspector)** — Browses Linux namespace identities and process membership using procfs references and nsfs relationship ioctls.
- **[Network State](https://github.com/linspectacles/network-state)** — Inspects kernel-reported interfaces, addresses, routes, routing rules, neighbours and logical link relationships through read-only iproute2 JSON snapshots.
- **[Scheduler Inspector](https://github.com/linspectacles/scheduler-inspector)** — Inspects per-thread scheduling policy and affinity, scheduler accounting, per-CPU schedstat state, scheduling domains and global scheduler context.
- **[SELinux Inspector](https://github.com/linspectacles/selinux-inspector)** — Inspects SELinux status, contexts, policy inventories, recent denials and file-context expectations with optional narrow helper-backed visibility.
- **[Timekeeping Inspector](https://github.com/linspectacles/timekeeping-inspector)** — Inspects Linux clocks, the active kernel clocksource, synchronization/time-discipline state and RTC devices.

### Init

- **[Boot Timing](https://github.com/linspectacles/boot-timing)** — Analyses systemd boot timing, per-unit durations, boot phases, milestones and critical paths, with `boot.log` as supporting evidence.
- **[Initramfs Inspector](https://github.com/linspectacles/initramfs-inspector)** — Discovers installed initramfs/initrd images, identifies image properties and can explicitly inspect contents through supported initramfs tooling.
- **[Journal Inspector](https://github.com/linspectacles/journal-inspector)** — Provides structured Journal Entries and Boot List inventories with explicit acquisition controls, filtering and retained journal metadata.
- **[Systemd Inspector](https://github.com/linspectacles/systemd-inspector)** — Inspects runtime units and unit files across system and user managers, including relationships, provenance, cgroups, runtime details and systemd security exposure data.

### Userland

- **[Autostart Inspector](https://github.com/linspectacles/autostart-inspector)** — Inventories configured automatic-start and scheduled-launch entries across systemd, XDG autostart, cron, anacron and supported legacy mechanisms.
- **[Coredumps Inspector](https://github.com/linspectacles/coredumps-inspector)** — Inspects coredump records and metadata visible through `systemd-coredump` / `coredumpctl`.
- **[D-Bus Inspector](https://github.com/linspectacles/dbus-inspector)** — Explores system and session D-Bus names, connections, object paths, interfaces and declared members without activating services or invoking methods.
- **[Login Inspector](https://github.com/linspectacles/login-inspector)** — Inspects the current `systemd-logind` model of sessions, users, seats and manager properties.
- **[Resolver Inspector](https://github.com/linspectacles/resolver-inspector)** — Inspects Linux name-resolution configuration and state through active systemd-resolved data or conventional resolver/NSS fallback context.
- **[Resource Monitor](https://github.com/linspectacles/linux-resmon)** — Live CPU, memory, disk and network monitoring with Linux-native process, service, handle, memory, storage and socket views plus a parallel TUI.
- **[Udev Inspector](https://github.com/linspectacles/udev-inspector)** — Inspects the userspace udev database, properties, recorded device links, on-disk rules, hardware databases, configuration and explicitly captured processed events.
- **[Virtualisation Inspector](https://github.com/linspectacles/virtualisation-inspector)** — Inspects Linux virtualisation capabilities, read-only libvirt connections, managed virtual machines and guest-environment evidence.

### Shell & Terminal

- **[Environment Variables](https://github.com/linspectacles/environment-variables)** — Inspects the environment inherited by the LinSpectacles process, including clearer presentation of path-like values and optional sensitive-value hiding.
- **[TTY Inspector](https://github.com/linspectacles/tty-inspector)** — Inspects Linux TTY/PTY devices, registered TTY drivers and line disciplines, and visible process-to-terminal relationships.

### Filesystem

- **[File Handles](https://github.com/linspectacles/file-handles)** — Reports global Linux file-description and inode-allocation state from procfs.
- **[Filesystem Details](https://github.com/linspectacles/filesystem-details)** — Deeply inspects a selected mounted ext4, XFS or Btrfs filesystem through filesystem-native structural, allocation and explicitly acquired physical-map interfaces.
- **[Mounted Filesystems](https://github.com/linspectacles/mounted-filesystems)** — Inventories mounted filesystems from `/proc/self/mountinfo`, adds capacity data and exposes supported ext4, XFS and Btrfs structural details on demand.
- **[Path Inspector](https://github.com/linspectacles/path-inspector)** — Inspects a user-selected filesystem path through separate Access, Integrity and Usage views with explicit recursive operations.


### Display Server

- **[Display Server](https://github.com/linspectacles/display-server)** — Inspects the current Wayland/X11 graphical session, display-stack evidence, reported outputs, modes and protocols without changing display configuration.

### Desktop Environment

- **[Desktop Integration](https://github.com/linspectacles/desktop-integration)** — Inspects freedesktop desktop-entry registration and MIME association/default resolution across XDG configuration layers.
- **[XDG Portals](https://github.com/linspectacles/xdg-portals)** — Inspects the XDG Desktop Portal frontend/backend model, installed backend descriptors, interface declarations, backend-selection configuration and already-running portal services.

### Applications

- **[Installed Software](https://github.com/linspectacles/installed-software)** — Explicitly scans distribution packages, Flatpak applications, Snap packages and AppImages discovered in configured folders.
- **[Python Packages](https://github.com/linspectacles/python-packages)** — Explicitly inventories Python distributions visible to the running environment through `importlib.metadata`.

### Multi-Layer

- **[Config Inspector](https://github.com/linspectacles/config-inspector)** — Discovers Linux configuration candidates across system, user, vendor and runtime scopes, with metadata, bounded text inspection and optional narrow privileged access.
- **[Problem Finder](https://github.com/linspectacles/problem-finder)** — Explicitly scans a fixed 90-check catalogue across 15 Linux problem categories, with searchable/filterable findings and optional narrow helper-backed visibility.

### Documentation

- **[Info Explorer](https://github.com/linspectacles/info-explorer)** — Browses, searches and reads locally installed GNU Info manuals and nodes through an explicitly acquired index and reference navigation.
- **[Manpage Explorer](https://github.com/linspectacles/manpage-explorer)** — Browses, searches and reads locally installed Linux manual pages with section filtering, local rendering and cross-reference navigation.

---


## Design principles

### Specialist tools first

LinSpectacles prefers a collection of focused inspectors over one enormous application that tries to explain every Linux subsystem at once.

A good applet should be able to answer:

> **What source am I inspecting, and what does that source actually report?**

### Linux-native semantics

The project may take inspiration from tools on other operating systems, but it does not rename Linux concepts simply to imitate them.

Linux data should remain recognisably Linux.

### Read-only by default

Inspectors are designed to observe rather than administer.

Where privileged access is genuinely useful, it should be:

- explicit
- narrow
- read-only
- visibly identified
- implemented through a helper rather than by elevating the GUI

### Provenance matters

Metadata should make it clear where information came from — `/proc`, `/sys`, systemd, the journal, a kernel interface, a package database, or another declared source.

### No hidden scanning

Expensive or privileged inspection should happen because the user asked for it, not because a dashboard silently decided to probe the machine.

### Consistency without sameness

LinSpectacles applets share a common interaction language — inventory, search/filtering, Metadata Details, keyboard navigation, Sources, Options, and export — while still allowing each subsystem to have the specialist controls it genuinely needs.

---

## LinSpectacles Hub

The **[LinSpectacles Hub](https://github.com/linspectacles/linspectacles-hub)** is the optional host/workbench for the applet family.

<p align="center">
  <a href="https://github.com/linspectacles/linspectacles/blob/main/screenshots/hub/linspectacles-hub.png">
    <img
      src="https://raw.githubusercontent.com/linspectacles/linspectacles/main/screenshots/hub/linspectacles-hub.png"
      alt="LinSpectacles Hub screenshot"
      width="900"
    >
  </a>
</p>

The applets remain independently useful. The Hub adds shared navigation and optional modules without turning standalone inspectors into tightly coupled components. The six official Hub Modules are maintained in the **[Modules](https://github.com/linspectacles/linspectacles/tree/main/modules)** directory of the central LinSpectacles repository.

Hub modules include capabilities such as:

- **Applet Organizer**
- **Boot Environment**
- **Encyclopedia & What’s This?**
- **Privileged Helpers**
- **System Identity**
- **System Pulse**

The architectural rule is simple:

> **Inspectors inspect Linux. Hub modules enhance the workbench.**

---

## Installing LinSpectacles

LinSpectacles is published for Fedora through COPR. Enable the repository:

```bash
sudo dnf copr enable brunonlinespace/linspectacles
```

Install the complete suite — the Hub, official Hub Modules and all official applets:

```bash
sudo dnf install linspectacles-full
```

The metapackages can also be installed separately:

- `linspectacles` — recommends the Hub and the official Hub Modules metapackage.
- `linspectacles-applets` — recommends the complete official applet collection.
- `linspectacles-modules` — recommends all six official Hub Modules.
- `linspectacles-full` — installs the complete LinSpectacles suite through `linspectacles` and `linspectacles-applets`.

With standard DNF weak-dependency settings, recommended packages are installed by default. Individual Hub, module and applet packages remain independently installable and removable. Metapackage sources are maintained in **[Metapackages](https://github.com/linspectacles/linspectacles/tree/main/metapackages)** in the central LinSpectacles repository.

---

## Project direction

LinSpectacles has moved beyond establishing its core Linux inspection coverage. Current development is increasingly about making the inspector family work together more intelligently, reach more platforms, and become easier to use and distribute.

Current direction includes:

- **Richer cross-inspector relationships inside the Hub** — connecting related facts from independent applets without making those applets tightly dependent on one another.
- **Cross-platform inspectors** — bringing suitable LinSpectacles inspectors to other operating systems while preserving the native concepts and data sources of each platform.
- **TUI counterparts** — developing terminal interfaces for the applet family, sharing inspection logic where practical while keeping the presentation appropriate to a terminal.
- **Native packaging and publishing** — distributing LinSpectacles through RPM packages and, over time, additional appropriate package formats alongside source releases.
- **Greater family-wide parity and consistency** — continuing to align navigation, metadata, provenance, privilege handling and interaction patterns without erasing the specialist character of each inspector.

The next stage is therefore not simply about adding more inspectors. It is about making LinSpectacles a **more connected, portable and broadly distributable inspection ecosystem** while preserving the focused boundaries of the individual tools.

---

## Repositories

Browse the organisation for individual applets, Hub components, experiments and source releases:

GitHub: **https://github.com/linspectacles/**

COPR: **https://copr.fedorainfracloud.org/coprs/brunonlinespace/linspectacles/**

Each repository documents its own current status, dependencies, version and usage.

Hub: **https://github.com/linspectacles/linspectacles-hub**

Hub Modules: **https://github.com/linspectacles/linspectacles/tree/main/modules**

Metapackages: **https://github.com/linspectacles/linspectacles/tree/main/metapackages**

---

## Philosophy in one line

**Expose the subsystem. Preserve the evidence. Keep the tool focused.**

Website: **https://linspectacles.neocities.org**
