# CYBR 388 Cyber Investigations and Forensics

## Digital Forensics Toolkit and Evidence Collection Guide

A practical reference for collecting, preserving, examining, and documenting digital evidence using eight tools studied in **CYBR 388: Cyber Investigations and Forensics**.

This guide distinguishes **evidence acquisition** from **evidence analysis**. Some applications collect data from a device or network, while others examine a forensic copy that was collected earlier. Each workflow assumes an authorized academic lab or investigation.

> **Evidence integrity:** Whenever practical, examine verified copies rather than the original media. Document the source, examiner, acquisition method, tool version, collection time, time zone, hash values, and chain of custody. Collect volatile memory before shutting down a live system when justified by the investigation. Do not publish real case evidence, personal data, access tokens, or confidential reports in a public GitHub repository.

## Contents

1. [Tool comparison](#tool-comparison)
2. [Evidence collection and preservation](#evidence-collection-and-preservation)
3. [FEX Imager](#fex-imager)
4. [Autopsy](#autopsy)
5. [Wireshark](#wireshark)
6. [ExifTool](#exiftool)
7. [ExifDataView](#exifdataview)
8. [Volatility Workbench](#volatility-workbench)
9. [RegRipper](#regripper)
10. [The Sleuth Kit](#the-sleuth-kit)
11. [Combined investigation workflow](#combined-investigation-workflow)
12. [Case documentation template](#case-documentation-template)
13. [Official resources](#official-resources)

## Tool comparison

| Tool | Primary purpose | Evidence to collect first | Typical results |
| --- | --- | --- | --- |
| **FEX Imager** | Acquire and verify storage evidence | Physical disk, USB drive, or permitted logical files | E01, RAW/DD, L01, hashes, acquisition log |
| **Autopsy** | Analyze file systems and user activity | Verified E01/RAW disk image or authorized file collection | Recovered files, timelines, keyword hits, reports |
| **Wireshark** | Capture and inspect network packets | Authorized network interface or existing PCAP/PCAPNG | DNS, TCP, HTTP, TLS, conversations, packet evidence |
| **ExifTool** | Extract file and photo metadata | Preserved copies of photos or documents | EXIF, GPS, timestamps, camera details, CSV/JSON |
| **ExifDataView** | View image EXIF metadata in Windows | Preserved JPEG file containing EXIF metadata | Camera data, date/time, GPS, TXT/CSV exports |
| **Volatility Workbench** | Analyze volatile memory | Acquired Windows, Linux, or macOS memory image supported by the selected plugins | Processes, sockets, command lines, memory findings |
| **RegRipper** | Parse offline Windows Registry hives | Extracted SYSTEM, SOFTWARE, NTUSER.DAT, and other hives | User activity, configuration, execution and persistence artifacts |
| **The Sleuth Kit** | Examine disk and file system structures | Verified disk image and known partition offsets | Partition layouts, allocated/deleted entries, recovered files, timelines |

## Evidence collection and preservation

### Recommended procedure

1. Confirm the scope and legal or lab authorization for the device, account, and network.
2. Assign a case identifier and evidence item number.
3. Photograph or record identifying details of a physical device, including its make, model, capacity, and serial number when permitted.
4. For storage devices, use a hardware write blocker when available and acquire a forensic image to a separate destination drive.
5. If examining a running system, consider collecting volatile RAM and relevant network data before shutdown. Document the effect of live acquisition on the system.
6. Calculate and record a cryptographic hash of the acquired evidence. Use the acquisition tool's verification function for E01 and other forensic image formats.
7. Preserve the original or master acquisition, and perform analysis on a working copy.
8. Record all tools, versions, settings, actions, timestamps, interpretations, and limitations.

### Example case directory

Keep the actual evidence directory **outside a public GitHub repository**.

```text
CYBR388_Case001/
    evidence/
        disk/
        memory/
        network/
        extracted/
            registry/
            images/
    analysis/
        autopsy/
        wireshark/
        metadata/
        volatility/
        regripper/
        sleuthkit/
    reports/
    logs/
    hashes/
```

### Calculate SHA256 hashes

**Windows PowerShell:**

```powershell
Get-FileHash "D:\Cases\CYBR388_Case001\evidence\network\capture.pcapng" -Algorithm SHA256 |
    Format-List | Out-File "D:\Cases\CYBR388_Case001\hashes\capture_sha256.txt"
```

**Linux or Kali Linux:**

```bash
sha256sum evidence/network/capture.pcapng > hashes/capture_sha256.txt
```

These commands hash a **single ordinary file**. A segmented E01 acquisition requires verification of the complete evidence set with imaging or EWF tools; hashing only the first `.E01` segment does not validate the full acquired disk content.

---

## FEX Imager

**Developer:** GetData Forensics  
**Official site:** [FEX Imager](https://getdataforensics.com/product/fex-imager/)  
**Download:** [Free FEX Imager](https://getdataforensics.com/product/fex-imager/download/)

### Purpose

FEX Imager collects a forensic copy of a physical storage device or selected logical data. It can produce **E01** and **RAW/DD** disk images and **L01** logical evidence files. The tool supports MD5, SHA1, and SHA256 authentication options. Unlike a normal file copy, a full physical acquisition includes accessible sectors beyond allocated user files.

### Required data

1. The source disk, USB device, or authorized file collection.
2. An examination computer and a destination with sufficient free storage.
3. A hardware write blocker for original storage evidence whenever practical.
4. Case number, evidence number, examiner information, and device identification.

### Collection procedure

1. Connect the source device through the write blocker, if applicable.
2. Start **FEX Imager** on the forensic workstation.
3. Select the acquisition workflow and identify the **physical device** rather than merely copying visible files when a full disk image is required.
4. Confirm the correct source by matching its capacity, model, and identifiers.
5. Select **E01** for a forensic container or **DD/RAW** for a raw image. Use **L01** only when the authorized scope is a logical file collection.
6. Choose a destination on a separate disk and enter case and evidence details.
7. Configure hash calculation, compression, and image segment size as appropriate to the case.
8. Run acquisition, then review the verification result and save the acquisition log.
9. Record any read errors, excluded regions, and unusual device conditions.

### Evidence to preserve

1. All image segments, such as `Evidence01.E01` and any subsequent `Evidence01.E02` files.
2. Recorded source and image hash values and verification status.
3. The acquisition log, tool version, disk identity, acquisition time, and examiner notes.

**Important limitation:** FEX Imager does not acquire Host Protected Area (HPA) or Device Configuration Overlay (DCO) regions when they are hidden from normal device access. Note this limitation if full physical coverage is required.

**Example finding:** `Evidence01.E01` was acquired from a USB device, the acquisition hash was recorded, and the image passed verification. No conclusion about user behavior is made at the acquisition stage.

---

## Autopsy

**Developer:** The Sleuth Kit project  
**Official site:** [Autopsy](https://www.autopsy.com/)  
**Documentation:** [Adding data sources](https://sleuthkit.org/autopsy/docs/user-docs/4.20.0/ds_page.html)

### Purpose

Autopsy is a graphical forensic analysis platform used to examine file systems, recover deleted material when recoverable, search for keywords, inspect user activity artifacts, and prepare reports. Autopsy is **primarily an analysis tool**. A forensic disk image should normally be acquired before loading it into a case.

### Required data

1. An existing verified disk image, such as `.E01`, `.dd`, `.raw`, or `.img`.
2. Alternatively, an authorized set of logical files and folders.
3. Acquisition details and any known image hash or reference hash.
4. The source system's time zone when known.

### Analysis procedure

1. Open Autopsy and select **New Case**.
2. Record the case name, case directory, and examiner details.
3. Choose **Add Data Source**.
4. Select **Disk Image or VM File** for a complete forensic image, then browse to the first E01 segment or the RAW image.
5. Specify the appropriate source time zone and provide known hashes if requested.
6. Enable relevant ingest modules, such as file type identification, hash lookup, keyword search, and recent activity analysis. The exact module names depend on the installed version.
7. Inspect **Data Sources**, **Deleted Files**, extracted artifacts, and the **Timeline** where supported.
8. Identify relevant artifacts, note their source paths and timestamps, and tag findings for reporting.
9. Export selected artifacts and generate a report. Save derived outputs separately from the original image.

### Evidence to preserve

1. The original verified disk image and acquisition log.
2. The Autopsy case database or case folder where policy permits.
3. Exported artifact copies, associated hashes, file paths, timestamps, and report files.
4. A record of enabled ingest modules, tool version, keywords, and analysis choices.

**Interpretation warning:** A deleted file, browser artifact, or timestamp does not by itself establish who performed the action. Correlate findings across other artifacts.

**Example finding:** A document is identified in deleted file records and corroborated by a Windows Recent Documents artifact and relevant Recycle Bin entries.

---

## Wireshark

**Developer:** Wireshark Foundation and contributors  
**Official site:** [Wireshark](https://www.wireshark.org/)  
**Documentation:** [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/)

### Purpose

Wireshark captures or reads network packets and helps reconstruct network communications, including DNS lookups, TCP connections, HTTP requests, and TLS handshakes. It does not prove user intent solely from a packet or connection.

### Required data

1. An existing `.pcap` or `.pcapng` file, **or** permission to capture live traffic on a specific network interface.
2. The capture interface, time window, target scope, and case identifier.
3. Context from endpoint logs or host artifacts for attribution.

### Live collection using the GUI

1. Install Wireshark and the required packet capture driver for your operating system.
2. Select the authorized network interface, such as Ethernet or WiFi.
3. Set an appropriate capture filter only if the scope requires one. Capture filters permanently exclude unmatched packets from the collection.
4. Start capture and note the exact start time and interface.
5. Stop capture after the defined observation window.
6. Save the complete capture as a `.pcapng` file in the evidence directory.
7. Hash the saved capture and preserve the original file before analysis.

### Optional capture using TShark

```bash
# List interfaces; identify the correct interface number.
tshark -D

# Capture for 60 seconds on interface 1.
# Replace 1 with the interface identified above.
sudo tshark -i 1 -a duration:60 -w evidence/network/capture.pcapng
```

### Useful display filters

```text
dns
tcp
http.request
tls.handshake.type == 2
tcp.stream eq 0
ip.addr == 192.0.2.10
```

`192.0.2.10` is a documentation example address and is not an actual suspect address.

### Analysis procedure

1. Open the preserved capture file.
2. Inspect **Statistics > Protocol Hierarchy** to understand protocols present.
3. Inspect **Statistics > Conversations** and **Endpoints** to identify high volume or notable connections.
4. Examine DNS responses, TLS handshakes, and individual TCP streams.
5. Use **Follow > TCP Stream** only when relevant to the protocol and investigation.
6. Record packet numbers, IP addresses, ports, timestamps, byte counts, and any display filters used.
7. Correlate conversations with browser history, host logs, or running processes.

### Evidence to preserve

1. Original PCAP or PCAPNG and SHA256 hash.
2. Capture time window, network interface, capture filters, and collection method.
3. Referenced packet numbers and exported analysis summaries.
4. Notes describing what encrypted traffic does **not** reveal without authorized decryption keys.

**Example finding:** A DNS response resolved a hostname to an IP address, followed by a TLS handshake and sustained TCP traffic. This establishes observable network activity, not the identity or intent of the human user.

---

## ExifTool

**Developer:** Phil Harvey  
**Official site:** [ExifTool](https://exiftool.org/)

### Purpose

ExifTool reads embedded metadata from images and many other file formats. Relevant fields can include camera make, model, original capture date, editing software, and GPS coordinates. It supports bulk metadata extraction and structured exports.

### Required data

1. Preserved copies of relevant image, video, PDF, or other supported files.
2. Original file paths and hashes from the acquisition or extraction process.
3. Context concerning source device clocks, time zones, and file transfers.

### Collect source files

1. Export relevant files from Autopsy or another trusted forensic workflow.
2. Store the exported files under `evidence/extracted/images/`.
3. Record the original image path and calculate a hash of each exported file.
4. Use ExifTool in its default **read mode**. Do not run metadata editing commands against master evidence.

### Analysis commands

```bash
# Examine all available metadata for one file.
exiftool -a -G1 -s evidence/extracted/images/photo01.jpg

# Extract selected fields in a human readable view.
exiftool -FileName -Make -Model -DateTimeOriginal -GPSLatitude -GPSLongitude \
    evidence/extracted/images/photo01.jpg

# Export metadata from an image directory to CSV.
exiftool -r -csv evidence/extracted/images > analysis/metadata/exif_metadata.csv

# Export metadata from an image directory to JSON.
exiftool -r -j evidence/extracted/images > analysis/metadata/exif_metadata.json
```

On Windows, run these commands in PowerShell after installing ExifTool and adding its executable to your `PATH`, or replace `exiftool` with its full executable path.

### Evidence to preserve

1. Source image copies and hashes.
2. The ExifTool output and exact command used.
3. Capture date fields, camera identifiers, location fields, and metadata anomalies.
4. Notes about missing or inconsistent metadata and clock or time zone uncertainty.

**Interpretation warning:** Metadata can be absent, inaccurate, copied between files, or modified. GPS fields may suggest a recorded location but do not independently prove who captured the photograph.

---

## ExifDataView

**Developer:** NirSoft  
**Official site:** [ExifDataView](https://www.nirsoft.net/utils/exif_data_view.html)

### Purpose

ExifDataView is a Windows utility for visually examining EXIF metadata in JPEG images. It can display camera information, timestamps, and available GPS coordinates. It is useful for reviewing metadata without constructing a command line query.

### Required data

1. A preserved `.jpg` or `.jpeg` image containing EXIF metadata.
2. The original evidence path and a hash of the preserved image copy.

### Analysis procedure

1. Download the utility from NirSoft and run `ExifDataView.exe`.
2. Choose **File > Open File** or press `Ctrl+O`.
3. Select the copied JPEG image. You may also drag it into the application.
4. Examine EXIF fields in the upper pane, including camera model, creation details, and GPS information where present.
5. Select a property to inspect its representation in the lower hexadecimal pane.
6. Select relevant rows and use **Save Selected Items** (`Ctrl+S`) to save a TXT, CSV, XML, or HTML report.
7. Record the tool version and the original source of the JPEG file.

### Evidence to preserve

1. Image copy and hash.
2. Exported metadata report and, when useful, a screenshot of the examined fields.
3. Any disagreement with ExifTool or file system timestamps for further investigation.

**Example finding:** A photograph contains camera model and GPS tags that can be compared against other device records. The metadata is supporting evidence, not conclusive proof of authorship.

---

## Volatility Workbench

**Developer:** PassMark Software  
**Official site:** [Volatility Workbench](https://www.osforensics.com/tools/volatility-workbench.html)  
**Memory acquisition option:** [FEX Memory Imager](https://getdataforensics.com/product/fex-memory-imager/)

### Purpose

Volatility Workbench provides a Windows graphical interface to the Volatility memory forensic framework. It analyzes saved RAM images to identify processes, command lines, network connections, and other volatile system artifacts.

**Important distinction:** **Volatility Workbench does not capture RAM by itself.** Acquire a memory image first using an appropriate acquisition tool. Also, **FEX Imager** for disks and **FEX Memory Imager** for RAM are separate products.

### Required data

1. A memory image acquired from an authorized live system, often a `.raw` memory dump.
2. The source operating system, architecture, acquisition time, and capture tool version.
3. A hash and acquisition log for the memory image.
4. Compatible Volatility symbols for the target operating system where required.

### Collect RAM using FEX Memory Imager

1. Obtain FEX Memory Imager from GetData Forensics.
2. Prepare a separate destination drive with capacity sufficient for the RAM capture.
3. On the authorized running Windows system, start the acquisition tool with required privileges.
4. Capture physical RAM to a `.raw` file, documenting the system state and acquisition time.
5. Preserve the acquisition log, calculate the RAM image hash, and perform subsequent analysis on a copy.

**Live response note:** Memory acquisition is inherently invasive and alters some of the running system state. A RAM image may contain credentials, private messages, encryption material, or other sensitive content.

### Analyze with Volatility Workbench

1. Download and extract Volatility Workbench on a Windows examination machine.
2. Run `VolatilityWorkbench.exe` and select the acquired memory dump.
3. Use the command or plugin selector to run appropriate Volatility 3 modules.
4. Start with `windows.info.Info` to identify the system and validate symbol support.
5. Compare `windows.pslist.PsList` with `windows.psscan.PsScan` when investigating unexpected processes.
6. Use `windows.cmdline.CmdLine`, `windows.netscan.NetScan`, and other supported plugins as the case requires.
7. Save output for each command and preserve timestamps, process IDs, parent process IDs, and any relevant addresses.

The exact plugin names and available modules depend on the Workbench and underlying Volatility version. Recent Workbench 3 releases use Volatility 3; older Workbench 2 installations use a different framework and profile workflow.

### Evidence to preserve

1. Original RAM dump and hash.
2. Acquisition tool, host identifier, acquisition time, and memory capture limitations.
3. Volatility command output, plugin names, software versions, and symbol details.
4. Cross references to process execution logs, network captures, or disk artifacts.

**Interpretation warning:** Differences between process enumeration methods can indicate terminated, hidden, or unlinked processes, but they require additional validation.

---

## RegRipper

**Developer:** Harlan Carvey  
**Official repository:** [RegRipper 4.0](https://github.com/keydet89/RegRipper4.0)

### Purpose

RegRipper extracts and interprets forensic artifacts stored in **offline Windows Registry hive files**. The output can reveal system settings, user activity, attached devices, persistence mechanisms, and program execution indicators.

### Required data

Acquire the Windows disk as an image and extract relevant registry hives from the **forensic copy**:

| Registry hive | Typical original Windows path | Investigative value |
| --- | --- | --- |
| `SYSTEM` | `Windows\System32\config\SYSTEM` | Device configuration, services, control sets |
| `SOFTWARE` | `Windows\System32\config\SOFTWARE` | Installed software and application configuration |
| `SAM` | `Windows\System32\config\SAM` | Local account information |
| `SECURITY` | `Windows\System32\config\SECURITY` | Security configuration and policy data |
| `NTUSER.DAT` | `Users\<account>\NTUSER.DAT` | User specific registry artifacts and recent activity |
| `UsrClass.dat` | `Users\<account>\AppData\Local\Microsoft\Windows\UsrClass.dat` | User specific shell and class registration artifacts |

**Preserve applicable `.LOG1`, `.LOG2`, and other registry transaction files** if the analysis might require reconstructing the most recent hive state. RegRipper does not automatically replay those transaction logs.

### Collect and prepare the hives

1. Acquire or obtain a verified forensic disk image of the Windows system.
2. Use Autopsy or another forensic extraction method to export the required hives.
3. Preserve the original paths and hashes of the exported hive files.
4. Place examination copies in `evidence/extracted/registry/`.
5. Keep associated transaction logs and note if the hives were obtained during a live acquisition.

### Run RegRipper on Windows

Open PowerShell in the extracted RegRipper directory. The examples assume the executable is named `rip.exe`:

```powershell
# Run all applicable plugins for the user's registry hive.
.\rip.exe -r "D:\Cases\CYBR388_Case001\evidence\extracted\registry\NTUSER.DAT" -a > `
    "D:\Cases\CYBR388_Case001\analysis\regripper\NTUSER_report.txt"

# Run all applicable plugins against the SYSTEM hive.
.\rip.exe -r "D:\Cases\CYBR388_Case001\evidence\extracted\registry\SYSTEM" -a > `
    "D:\Cases\CYBR388_Case001\analysis\regripper\SYSTEM_report.txt"

# List command options for the installed version.
.\rip.exe -h
```

Alternatively, run `rr.exe` for a graphical workflow. RegRipper 4.0 is licensed for **personal and academic use only** under its published terms; review those terms before using or redistributing it.

### Evidence to preserve

1. Exported registry hives, associated transaction logs, and hashes.
2. RegRipper output, selected plugins, tool version, and analysis date.
3. Extracted Registry key paths, value names, and LastWrite timestamps where relevant.
4. Supporting evidence from file system timelines, logs, or user profile artifacts.

**Interpretation warning:** A Registry artifact may demonstrate that an operating system or user account recorded an action, but attribution to a particular person requires corroboration.

---

## The Sleuth Kit

**Developer:** The Sleuth Kit project  
**Official site:** [The Sleuth Kit](https://www.sleuthkit.org/sleuthkit/)  
**Command reference:** [Official tool overview](https://wiki.sleuthkit.org/TSK-Tool-Overview/)

> The project's correct name is **The Sleuth Kit**, rather than “Slueth Kit.”

### Purpose

The Sleuth Kit (TSK) is a collection of command line forensic tools for examining disk images, volume layouts, file system structures, file metadata, and deleted entries. Autopsy uses The Sleuth Kit as part of its analysis capabilities.

### Required data

1. An acquired and verified disk image, typically `.dd`, `.raw`, or `.img`.
2. For an `.E01` source, an EWF compatible workflow that exposes its raw contents, such as `ewfmount`.
3. The file system partition starting sector, discovered with `mmls`.
4. The image hash, acquisition log, and source time zone.

### Install on Kali Linux

```bash
sudo apt update
sudo apt install sleuthkit ewf-tools
```

### Prepare an E01 image for Sleuth Kit commands

```bash
# Create a directory to expose the E01 contents.
sudo mkdir -p /mnt/ewf

# Mount the first image segment through libewf.
sudo ewfmount evidence/disk/Evidence01.E01 /mnt/ewf

# The exposed raw image is commonly available as /mnt/ewf/ewf1.
mmls /mnt/ewf/ewf1
```

If your installed Sleuth Kit build directly supports E01, direct access may also be possible. The `ewfmount` workflow avoids depending on that capability.

### Examine partition and file system data

The example uses `/mnt/ewf/ewf1` from the mounted E01. The value `2048` is **only an example partition starting sector**. Replace it with the actual start sector shown by `mmls`.

```bash
# Display the disk's partition layout.
mmls /mnt/ewf/ewf1

# Report the file system structure of the selected partition.
fsstat -o 2048 /mnt/ewf/ewf1 > analysis/sleuthkit/filesystem.txt

# List allocated and deleted names recursively with full paths.
fls -r -p -o 2048 /mnt/ewf/ewf1 > analysis/sleuthkit/files.txt

# Prepare an activity timeline body file.
fls -r -m / -o 2048 /mnt/ewf/ewf1 > analysis/sleuthkit/timeline.body

# Generate a comma separated timeline.
mactime -b analysis/sleuthkit/timeline.body -d > analysis/sleuthkit/timeline.csv
```

To extract a file, first obtain the correct metadata address from `fls`. Substitute that numeric address for `12345` below:

```bash
icat -o 2048 /mnt/ewf/ewf1 12345 > evidence/extracted/recovered_file.bin
sha256sum evidence/extracted/recovered_file.bin
```

After finishing the examination, unmount the EWF file system when it is no longer in use:

```bash
sudo umount /mnt/ewf
```

### Common commands

| Command | Use |
| --- | --- |
| `mmls` | Inspect volume and partition layout |
| `fsstat` | Inspect file system metadata |
| `fls` | List allocated and deleted file or directory entries |
| `istat` | Examine a file system metadata record |
| `icat` | Extract content using a metadata address |
| `blkls` | Inspect or extract unallocated file system space |
| `mactime` | Produce a timeline from body file data |

### Evidence to preserve

1. Verified source image and acquisition log.
2. Image layout, partition offsets, and file system parameters.
3. Command history, metadata addresses, recovered files, and their hashes.
4. Timeline output, time zone assumptions, and recovery limitations.

**Interpretation warning:** Deleted directory entries do not guarantee recoverable contents. Overwriting, file system reuse, encryption, and damaged metadata can prevent recovery.

---

## Combined investigation workflow

The tools can be organized into a repeatable process:

```text
Authorized storage device
        |
        v
FEX Imager: acquire E01 or RAW and verify
        |
        +----------------------+
        |                      |
        v                      v
Autopsy: files,              The Sleuth Kit:
user artifacts, timeline     partitions, metadata,
        |                    deleted entries
        |
        +--> Extract image files --> ExifTool / ExifDataView
        |
        +--> Extract Registry hives --> RegRipper

Authorized live system --> RAM acquisition --> Volatility Workbench

Authorized network --> Wireshark capture --> PCAPNG analysis

All findings --> correlate dates, hashes, accounts, paths,
                 IP addresses, and contextual records
             --> document competing explanations
             --> prepare a factual forensic report
```

### Example correlation scenario

Suppose an examiner identifies a suspicious document and network connection:

1. **FEX Imager** produces and verifies an E01 image of the authorized storage device.
2. **Autopsy** reveals a deleted document and artifacts indicating prior access to its path.
3. **The Sleuth Kit** independently examines file metadata and deleted directory entries.
4. **RegRipper** extracts relevant Windows Recent Documents or other user activity artifacts.
5. **Wireshark** shows a DNS resolution, TLS handshake, and network conversation during the relevant period.
6. **Volatility Workbench**, if a memory image was collected, identifies processes and network artifacts to help attribute the observed connection.
7. **ExifTool** or **ExifDataView** examines metadata if the document collection includes photographs.
8. The examiner reconciles timestamps and limitations before describing what the evidence supports.

**Reporting standard:** Distinguish an observation from an inference. A timestamp, file path, network connection, or GPS tag rarely proves a person's intent on its own.

## Case documentation template

Use this template in a separate private case report, not with real sensitive evidence in a public repository.

```markdown
# Case: CYBR388_Case001

## Scope
Authorized device or lab dataset:
Investigation objective:
Examiner:

## Evidence acquisition
Evidence item ID:
Source media or device:
Source location:
Acquisition method and tool version:
Acquisition date and time (UTC):
Original time zone:
Destination and image format:
Hash algorithm and value:
Image verification result:
Write blocker or live acquisition notes:

## Analysis record
Tool and version:
Command or ingest settings:
Artifact name and original path:
Timestamp and time zone:
Observed result:
Interpretation:
Alternative explanations and limitations:
Cross references to other artifacts:

## Conclusion
State only findings supported by the examined evidence.
Identify uncertainties, missing data, and further validation required.
```

## Official resources

1. [GetData Forensics: FEX Imager](https://getdataforensics.com/product/fex-imager/)
2. [GetData Forensics: FEX Memory Imager](https://getdataforensics.com/product/fex-memory-imager/)
3. [Autopsy user documentation](https://sleuthkit.org/autopsy/docs/user-docs/4.20.0/ds_page.html)
4. [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/)
5. [Wireshark TShark manual](https://www.wireshark.org/docs/man-pages/tshark.html)
6. [ExifTool official documentation](https://exiftool.org/)
7. [NirSoft ExifDataView](https://www.nirsoft.net/utils/exif_data_view.html)
8. [PassMark Volatility Workbench](https://www.osforensics.com/tools/volatility-workbench.html)
9. [RegRipper 4.0 repository and licensing](https://github.com/keydet89/RegRipper4.0)
10. [The Sleuth Kit Wiki](https://wiki.sleuthkit.org/TSK-Tool-Overview/)

## Repository usage

Name this file `README.md` at the root of a GitHub repository for it to appear on the repository's landing page. Keep authentic evidence images, RAM dumps, PCAP files, registry hives, and any personal information in a separate controlled location. Publish only sanitized examples, fictional identifiers, methodology notes, and results that are authorized for disclosure.

**Course:** CYBR 388 Cyber Investigations and Forensics  
**Document type:** Academic laboratory reference  
**Documentation reviewed:** December 2026
