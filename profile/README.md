<p align="center">
  <img src="https://github.com/linspectacles/linspectacles-hub/blob/0741e00f0cc930cbd6a8cd68562fc0f9dc2e458b/linspectacles/assets/linspectacles-logo.png" alt="LinSpectacles penguin X-ray roundel" width="180">
</p>

# LinSpectacles

**Linux Inspection Suite — Expose. Explore. Explain.**

LinSpectacles are focused Linux inspection tools for people who want to see what the system is actually reporting without the hassle of remembering complicated commands.

**Repository: https://github.com/linspectacles**

### What is LinSpectacles?

LinSpectacles is an open-source family of graphical Linux inspectors built around a simple idea: **one subsystem, one focused tool, one honest view of the underlying data**.

Its design principles summarise as:

> Expose the subsystem. Preserve the evidence. Keep the reporting focused.

This means that rather than hiding Linux behind generic dashboards, LinSpectacles gives familiar command-line interfaces a clear graphical face — while preserving their native terminology, provenance, and boundaries.

The project includes several standalone inspectors (the Applets) and a few live monitoring tools (such as the **[LinSpectacles Resource Monitor](https://github.com/linspectacles/linux-resmon)**), and the **[LinSpectacles Hub](https://github.com/linspectacles/linspectacles-hub)**, which brings them together for easier access without making the individual applets dependent on itself.

---

## Applets — definitive index

Each LinSpectacles applet is independently useful and keeps its own Linux subsystem, acquisition sources and scope boundaries explicit.

The index below follows a straightforward **Linux system-layer model**, also used by the **[Applet Organizer](https://github.com/linspectacles/linspectacles.github.io/tree/main/modules/applet_organizer)** module.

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


## Design philosophy

LinSpectacles applications share a few recurring ideas.

### Specialist tools first

LinSpectacles prefers a collection of focused inspectors over one enormous application that tries to explain every Linux subsystem at once.

A good applet should be able to honestly answer:

> **What source am I inspecting, and what does that source actually report?**

### Linux-native semantics

The project may take inspiration from tools on other operating systems, but it does not rename Linux concepts simply to imitate them.

> **Linux data should remain recognisably Linux.**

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

### Expose. Explore. Explain.

By breaking the barriers that oftentimes extensive and obscure commands may bring and providing reliable information of an underlying subsystem, LinSpectacles serve as an excellent learning tool for newcomers and as a dependable aid for veterans alike.

> LinSpectacles strives to become a reference in modular inspection tools that comprehensively offer breadth and depth of analysis into a Linux system.

---

## LinSpectacles Hub

The **[LinSpectacles Hub](https://github.com/linspectacles/linspectacles-hub)** is the optional host/workbench for the applet family.

The applets remain independently useful. The Hub adds shared navigation and optional modules without turning standalone inspectors into tightly coupled components. The six official Hub Modules are maintained in the **[Modules](https://github.com/linspectacles/linspectacles.github.io/tree/main/modules)** directory of the central LinSpectacles repository.

<p align="center">
  <a href="https://linspectacles.github.io/screenshots/hub/linspectacles-hub.png">
    <img
      src="https://linspectacles.github.io/screenshots/hub/linspectacles-hub.png"
      alt="LinSpectacles Hub screenshot"
      width="900"
    >
  </a>
</p>

Hub modules include capabilities such as:

- **[Applet Organizer](https://github.com/linspectacles/linspectacles.github.io/tree/main/modules/applet_organizer)** — Favourites and Linux 13-System-stack Layers for applet navigation.
- **[Boot Environment](https://github.com/linspectacles/linspectacles.github.io/tree/main/modules/boot_environment)** — Adds a Dashboard widget with current boot ID, kernel, command line, firmware and boot-loader context.
- **[Encyclopedia & What’s This?](https://github.com/linspectacles/linspectacles.github.io/tree/main/modules/encyclopedia)** — Hundreds offline Linux definitions, source records, and contextual help.
- **[Privileged Helpers](https://github.com/linspectacles/linspectacles.github.io/tree/main/modules/privileged_helpers)** — Management and provenance of optional applet-declared helpers.
- **[System Identity](https://github.com/linspectacles/linspectacles.github.io/tree/main/modules/system_identity)** — Adds a Dashboard widget with distribution, derived system age, kernel, hostname, desktop and session.
- **[System Pulse](https://github.com/linspectacles/linspectacles.github.io/tree/main/modules/system_pulse)** — Adds a Dashboard widget with live uptime, memory, thermals, I/O pressure, network throughput and battery summary.

The architectural rule is simple:

> **Inspectors inspect Linux. Hub modules enhance the workbench.**

The Hub can run directly from source on **any Linux distro**, as well as RPM-native through COPR; the Hub is also compatible with **[Suite Pythoine](https://github.com/pythoine)** so it can run as a Pythoine managed extension.

---

## Running LinSpectacles

LinSpectacles components are designed to be portable and can run directly from source on **any Linux distro** meeting the minimum requirements — by default, Python3 and PyQt6.

### Directly from soure

On any extracted LinSpectacles applet root folder:

```bash
python3 standalone.py
```

Additionally, applets can be installed into the Hub by ```.zip``` drag-and-drop onto the Dashboard or via its intuitive graphical interface. Once installed, they can simply be launched through the Sidebar.

LinSpectacles Hub can be launched through its extracted root folder:

```bash
python3 main.py
```

### Install as RPM-native packages

LinSpectacles is additionally published for Fedora-based distros through **[COPR](https://copr.fedorainfracloud.org/coprs/brunonlinespace/linspectacles)**. Enable the repository:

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

With standard DNF weak-dependency settings, recommended packages are installed by default. Individual Hub, module and applet packages remain independently installable and removable. Metapackage sources are maintained in **[Metapackages](https://github.com/linspectacles/linspectacles.github.io/tree/main/metapackages)** in the central LinSpectacles repository.

> [!NOTE]
> Further expansion into DEB-based systems is being explored as a second distribution vehicle.

### Integration with Suite Pythoine

Additionally, **[LinSpectacles Hub](https://github.com/linspectacles/linspectacles-hub)** is compatible with **[Suite Pythoine](https://github.com/pythoine/suite)** therefore can benefit from its built-in component management infrastructure.

---

## Project direction

> [!NOTE]
> LinSpectacles is under active development.

LinSpectacles has moved beyond establishing its core Linux inspection coverage.

Current development is increasingly about making the inspector family work together more intelligently, reach more platforms, and become easier to use and distribute.

Current direction includes:
- **Native packaging and publishing** — distributing LinSpectacles through RPM packages and, over time, additional appropriate package formats alongside source releases.
- **TUI counterparts** — developing terminal interfaces for the applet family, sharing inspection logic where practical while keeping the presentation appropriate to a terminal.
- **Cross-platform inspectors** — bringing suitable LinSpectacles inspectors to other operating systems while preserving the native concepts and data sources of each platform.
- **Richer cross-inspector relationships inside the Hub** — connecting related facts from independent applets without making those applets tightly dependent on one another.
- **Greater family-wide parity and consistency** — continuing to align navigation, metadata, provenance, privilege handling and interaction patterns without erasing the specialist character of each inspector.

The next stage is therefore not simply about adding more inspectors. It is about making LinSpectacles a **more connected, portable and broadly distributable inspection ecosystem** while preserving the focused boundaries of the individual tools.

---

## Author

LinSpectacles and the surrounding software family are independent
open-source projects created under the **[brunonlinespace](https://github.com/brunonlinespace)** identity. You can visit my website: [brunonlinespace.neocities.org](https://brunonlinespace.neocities.org/)

Copyright © 2026 Bruno G. Machado

---

## License

See the `LICENSE` file included with the source distribution for the
license applicable to this repository.

Individual applications distributed through or recognised by
LinSpectacles may have their own licensing information and remain
independently maintained sub-projects.

---

## Unmissable links

Browse the organisation for individual applets, experiments and source releases:

- **LinSpectacles GitHub: https://github.com/linspectacles**
- **LinSpectacles Website: https://linspectacles.neocities.org**

Each applet repository documents its own current status, dependencies, version and usage. LinSpectacles Hub and its components are available here:

- **LinSpectacles Hub: https://github.com/linspectacles/linspectacles-hub**
- **LinSpectacles Hub Modules: https://github.com/linspectacles/linspectacles.github.io/tree/main/modules**

LinSpectacles should work on **all Linux distributions** supporting the established requirements. Additionally, RPM-native packages are provided for Fedora-based distros:

- **LinSpectacles Metapackages on GitHub: https://github.com/linspectacles/linspectacles.github.io/tree/main/metapackages**
- **LinSpectacles Repository on COPR: https://copr.fedorainfracloud.org/coprs/brunonlinespace/linspectacles**

---

<p align="center">
  <strong>LinSpectacles — Linux Inspection Suite</strong><br>
  Expose. Explore. Explain.<br>
  <a href="https://linspectacles.github.io">Visit the Website</a>
</p>
