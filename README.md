# Dolly partition drive manager!
** yes its named after actress/singer dolly parton god rest her soul **

Ever been pissed that Linux Has no proper drive manager on some linux distros?
Well BOY DO I HAVE THE APP FOR YOU!

** dolly partition drive manager known as DPDN allows you to manage drives like in windows! **

## Features

### 1. Drive Detection and Identification

- Automatic detection of connected storage devices.
- Identifies:
  - HDDs
  - SATA SSDs
  - NVMe SSDs
  - USB flash drives
  - External HDDs and SSDs
  - SD and microSD cards
  - eMMC storage
  - Optical drives
  - Virtual and loop devices
- Displays detailed drive information:
  - Manufacturer
  - Model
  - Serial number
  - Capacity
  - Firmware
  - Temperature (where available)
  - Connection type
  - Form factor
  - Device path
  - Partition table
  - Read-only status
  - Partition count
- Manufacturer database and brand logo support.
- Automatic drive-list refreshing.
- Manual refresh using F5.

### 2. Storage Overview

- Displays the number of detected storage devices.
- Displays total detected storage capacity.
- Graphical partition layouts.
- Displays partition usage where filesystem information is available.
- Shows used and available storage space.

### 3. Partition Management

- Create GPT partition tables.
- Create MBR partition tables.
- Convert between GPT and MBR.
- Create new partitions.
- Delete partitions.
- Format partitions.
- Resize, shrink and extend supported partitions.
- Change partition labels.
- Configure partition flags.
- Mount and unmount partitions.
- Configure automatic mounting through `/etc/fstab`.
- Check and repair filesystems.

**Supported filesystem formats:**

- EXT2
- EXT3
- EXT4
- NTFS
- FAT32
- exFAT
- Btrfs
- XFS
- Linux Swap

**Currently supported partition resizing:**

- EXT2
- EXT3
- EXT4
- NTFS

### 4. Drive and Partition Cloning

- Clone entire disks.
- Clone individual partitions.
- Smart disk-to-disk cloning.
- Sector-by-sector cloning.
- Copy partition layouts.
- Expand the final partition to fill a larger destination drive in smart clone mode.
- Optional post-cloning verification.
- Source and destination identification.
- Destination overwrite warnings.
- Checks that the destination is not smaller than the source.
- Checks for mounted partitions and invalid source/destination selections.

### 5. SMART Drive Health Monitoring

- Read SMART information from supported drives.
- Display overall drive health.
- Display drive temperature.
- Display power-on hours.
- Display power cycles.
- Display reallocated sectors.
- Display pending sectors.
- Display uncorrectable sectors.
- Display NVMe health information, including:
  - Percentage used
  - Available spare
  - Media errors
  - Total data written, where available
- Run SMART short self-tests.
- Check the health of all detected drives.

### 6. Drive Benchmarking

**Read benchmarks:**

- Sequential read speed.
- Random 4K read performance.
- Random read IOPS.
- Average random read latency.

**Write benchmarks:**

- Sequential write speed.
- Sequential read speed after writing.
- Configurable test sizes.
- Progress reporting.
- Cancellation support.
- Temporary benchmark files are removed after testing.

### 7. Disk Imaging and Backups

- Create complete drive images.
- Create partition images.
- Create optical disc images.
- Save images as:
  - `.img`
  - `.img.gz`
  - `.iso`
- Optional gzip compression.
- Generate SHA-256 checksums.
- Verify image files.
- Restore images to drives or partitions.
- Verify images before and after restoration.
- Destructive restore confirmation.

### 8. Graphical User Interface

The application currently includes eight main sections:

- **Overview** – Storage overview and partition layouts.
- **Drives** – Detected drive information.
- **Partitions** – Partition and filesystem management.
- **Cloning** – Disk and partition cloning.
- **Health** – SMART monitoring and self-tests.
- **Benchmark** – Drive performance testing.
- **Backup** – Image creation, verification and restoration.
- **Settings** – Application configuration.

Additional interface features:

- Sidebar navigation.
- Custom styling.
- Context menus for partition operations.
- Progress dialogs for long-running operations.
- Operation cancellation.
- Confirmation dialogs.
- Automatic refreshing after operations.

### 9. Application Settings

- Configure automatic refresh intervals.
- Enable or disable manufacturer logo downloads.
- Show or hide loop and virtual devices.
- Display PolicyKit integration status.

### 10. Security and Safeguards

- The main application does not run as root.
- Privileged operations use a separate helper.
- PolicyKit integration.
- Administrator authentication for privileged operations.
- Drive identity rechecks before performing operations.
- Drive size and serial validation.
- Checks for mounted partitions and active swap devices.
- Confirmation dialogs for destructive operations.
- Target drive information displayed during destructive operations.
- Clear source and destination identification during cloning.
- Demo mode with sample drives and disabled operations.

---

## Planned Features

The following features are planned for future development and are not currently implemented.

### Advanced Storage Management

- [ ] LUKS encryption management.
- [ ] LVM management.
- [ ] RAID management.
- [ ] Btrfs subvolume management.
- [ ] Btrfs snapshot management.
- [ ] Additional filesystem management options.

### Advanced Cloning

- [ ] Filesystem-aware, used-blocks-only cloning.
- [ ] Support for cloning to smaller drives when the data and partition layout permit it.
- [ ] Automatic filesystem expansion after cloning.
- [ ] Additional filesystem resizing support.

### Drive Health and Benchmarking

- [ ] Extended SMART self-tests.
- [ ] SMART conveyance tests.
- [ ] Drive temperature history graphs.
- [ ] Advanced benchmark options.
- [ ] Benchmark history and comparisons.

### Backup and Recovery

- [ ] Scheduled backups.
- [ ] Incremental backups.
- [ ] File recovery.
- [ ] GNU ddrescue integration.
- [ ] Secure erase.
- [ ] TRIM management.

### Storage Analysis

- [ ] Storage analyser.
- [ ] Duplicate file detection.
- [ ] Large file identification.
- [ ] Storage usage visualisation.

### General Improvements

- [ ] Persistent operation history.
- [ ] Notifications.
- [ ] Language support.
- [ ] Further interface improvements.

---

## Project Vision

The long-term goal of Dolly is to become an all-in-one Linux storage management suite, combining the functionality of traditional disk management utilities, partition editors, drive health monitoring tools, benchmarking software and disk imaging applications.

The aim is to provide users with a single graphical application for managing, monitoring, testing, cloning and maintaining their storage devices.
