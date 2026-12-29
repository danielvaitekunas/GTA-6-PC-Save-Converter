<div align="center">

<h1>
  <a href="https://github.com/danielvaitekunas/GTA-6-PC-Save-Converter"><img src="https://raw.githubusercontent.com/danielvaitekunas/GTA-6-PC-Save-Converter/2daecd7fe2a42694fd2368da6e9fb205e7042efb/icons/ICON.svg" alt="GTA VI PC Save Converter Logo" width="150" align="absmiddle"></a>
  GTA VI PC Save Converter
</h1>

<h4 align="center">Converts a console save to the official PC format (Unofficial PC port saves as well).</h4>

[![GitHub: danielvaitekunas](https://img.shields.io/badge/GitHub-danielvaitekunas-green?logo=github)](https://github.com/danielvaitekunas)
[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue?logo=GPLv3)](LICENSE)
[![Language: Rust](https://img.shields.io/badge/Language-Rust-orange?logo=rust)](https://www.rust-lang.org/)

![Status: PLANNED to start development as soon as the PC port releases](https://img.shields.io/badge/Status-PLANNED%20to%20start%20development%20as%20soon%20as%20the%20PC%20port%20releases-darkred?logo=AdBlock)

<h3 align="center">Please note that the features for this app are PLANNED and CAN change when the official PC port releases. Reverse-converting saves to the console format is a POTENTIAL feature that may be implemented in the future.</h3>

</div>

## `What would this be?`

* **GTA VI PC Save Converter** is planned to be a pre-compiled, open-source tool written in **Rust** designed to convert **GTA VI** save files from **PS5**, **Xbox Series X|S**, and **unofficial PC ports** into a format that works with the official PC release.

* This app is planned to read **RAGE** (Rockstar's game engine) save serialization patterns for a fast, safe decryption/encryption of the save data as well as patching its payloads across platforms.

## `What would it have and how would this work?`

* **Pre-compiled EXEs -** No need to have Rust/Cargo installed and can run the program like you normally would and they can be downloaded in [Releases](https://github.com/danielvaitekunas/GTA-6-PC-Save-Converter/releases).
* **Platform-specific tutorials -** You can select your initial platform and the app will show a tutorial on how to extract save data, you can skip it if you already know what to do. For those that start a tutorial, the app will ask which console state applies and show the relevant guide based on its state such as **Jailbroken** (Will utilise PS5 Save Mounter) or **Normal** (Will utilise SaveGarage).
* **Converting saves from both PS5 and X|S -** It automatically converts all of the data in the selected save data to the PC format for the PC port to read.
* **Unofficial PC Ports supported -** Players that have played through GTA VI via an unofficial PC port (such as `VODKA`, `CNF`, `Tequila`, `LMB` etc.) can convert their save data to access their progress on the official PC port.
* **Account & Profile Patching -** Automatically update Social Club / Profile IDs (if applicable) and recalculate header and block checksums for PS5 and X|S saves.
* **Automatic save backups -** Selected save data will be backed up before starting native PC conversion to prevent any data loss if anything goes wrong during the process.

### Underneath this text, are flowcharts of how this app will convert your console/unofficial PC saves to the PC format for GTA VI:

<p style="text-align: center;"><strong>App Overview</strong></p>

```mermaid
flowchart LR
    A["Select Save"] --> B["Validate & Preview"]
    B --> C["Conversion Settings"]
    C --> D["Convert"]
    D --> E["Results & Logs"]
```


<p style="text-align: center;"><strong>Proposed conversion pipeline</strong></p>

```mermaid
flowchart LR
    A[("Console/Unofficial Save")] --> B["1. Strip Platform Wrapper<br/><i>(PS5 PFS / Xbox Container)</i>"]
    B --> C["2. Decrypt Source Payload<br/><i>(Source AES-256 Key; assumed)</i>"]
    C --> D["3. Parse & Patch RAGE Stream<br/><i>(PSIN / PSO Blocks + Profile ID)</i>"]
    D --> E["4. Recalculate Checksums & Re-encrypt<br/><i>(Official PC AES-256 Key; assumed again)</i>"]
    E --> F[("Official PC Save")]

    style A fill:#1f2937,stroke:#60a5fa,stroke-width:2.5px,color:#f9fafb
    style F fill:#1f2937,stroke:#34d399,stroke-width:2.5px,color:#f9fafb
```

<!-- this is where allat comes -->
<p style="text-align: center;"><strong>Detailed App Flow</strong></p>

<details>
  <summary><strong>Save Selection & Detection</strong></summary>

```mermaid
flowchart LR
    A(["Open Application"]) --> B{"Select Save"}
    B -->|Automatic| C["Search Save Folders"]
    B -->|Manual| D["Browse Files"]
    C --> E["Select Save"]
    D --> E
    E --> F["Detect Platform & Format"]
```
</details>

<details>
  <summary><strong>Validation & Save Viewer</strong></summary>

```mermaid
flowchart LR
    A["Detected Save"] --> B{"Supported Format?"}
    B -->|No| C["Display Error"]
    B -->|Yes| D{"Valid Save?"}
    D -->|No| C
    D -->|Yes| E["Display Save Information"]
    E --> F["Save Viewer"]
```
</details>

<details>
  <summary><strong>Conversion Settings & Modes</strong></summary>

```mermaid
flowchart LR
    A["Save Viewer"] --> B{"Select Mode"}
    B -->|Inspect| C["View Save Details"]
    B -->|Dry Run| D["Check Conversion Compatibility"]
    D --> E["Display Results"]
    B -->|Convert| F["Choose Output Location"]
    F --> G["Configure Backup Settings"]
    G --> H["Start Conversion"]
```
</details>

<details>
  <summary><strong>Conversion & Progress</strong></summary>
  <p align="center"><strong>FYI: Percentages are estimates and may vary between stages and save files.</strong></p>

```mermaid
flowchart TD
    A(["0% · Start conversion"]) --> B["10% · Create backup if enabled"]
    B -->|Backup created or skipped| C["25% · Decode and parse save"]
    B -->|Backup failed| H["Stop and show error"]
    C --> D["50% · Migrate supported data"]
    D --> E["75% · Encode output"]
    E --> F["90% · Verify converted save"]
    F -->|Valid| G["100% · Save file and show completion"]
    F -->|Invalid| H
```
</details>

<details>
  <summary><strong>Results, Logs & Recovery</strong></summary>

```mermaid
flowchart LR
    A["Conversion Result"] --> B{"Successful?"}
    B -->|Yes| C["Display Output Location"]
    B -->|No| D["Display Error Details"]
    C --> E["View Conversion Log"]
    D --> E
    D --> F["Restore Backup if Available"]
```
</details>

<!-- finally finished -->
---

## `How can I actually use this?`

1. Go to the [Releases](https://github.com/danielvaitekunas/GTA-6-PC-Save-Converter/releases) page and download the latest EXE/ZIP (not the source code unless you want to).
2. Open ``GTAVI-SaveConverter.exe`` and select your save data (automatically backs up your save data before conversion).


## `Contributions, legal disclaimer AND license`

Feel free to contribute to this repo, provide reverse-engineering notes, and send PRs! Just make sure that no GTA VI PC game files or EXEs, copyrighted assets, or extracted encryption keys are submitted to this repo.

This project is an unofficial, community-driven tool and is **not affiliated with, endorsed by, or connected to Rockstar Games or Take-Two Interactive**. **GTA** and **RAGE** are trademarks of Take-Two Interactive Software, Inc. This project is [licensed](LICENSE) under the **GNU General Public License v3.0**.

Before converting any console save data, **ALWAYS** back up your save files before using this tool.