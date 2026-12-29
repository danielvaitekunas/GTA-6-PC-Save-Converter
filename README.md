<div align="center">



<h1>

&#x20; <a href="https://github.com/danielvaitekunas/GTA-6-PC-Save-Converter"><img src="https://raw.githubusercontent.com/danielvaitekunas/GTA-6-PC-Save-Converter/2daecd7fe2a42694fd2368da6e9fb205e7042efb/icons/ICON.svg" alt="GTA VI PC Save Converter Logo" width="200"></a>

&#x20; 

&#x20; GTA VI PC Save Converter

</h1>



<h4 align="center">Converts a console save to the official PC format (Unofficial PC port saves as well).</h4>



&#x20; \[!\[License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

&#x20; \[!\[Language: Rust](https://img.shields.io/badge/Language-Rust-orange.svg)](https://www.rust-lang.org/)

&#x20; !\[Status: Development will be continued as soon as the PC port releases](http://img.shields.io/badge/Status-Development%20will%20be%20continued%20as%20soon%20as%20the%20PC%20port%20releases-darkred.svg)



</div>



\## `What is this?`



\* \*\*GTA VI PC Save Converter\*\* is a pre-compiled, open-source utility written in \*\*Rust\*\* designed to convert \*\*Grand Theft Auto VI\*\* save files from \*\*PS5\*\*, \*\*Xbox Series X|S\*\*, and \*\*unofficial PC ports\*\* into a format that works with the official PC release.



\* Made to read \*\*RAGE\*\* (Rockstar's game engine) save serialization patterns for a fast, safe decryption/encryption of the save data as well as patching its payloads across platforms.



\## `What would it have and how would this work?`



\* \*\*Pre-complied EXEs -\*\* No need to have Rust/Cargo installed and can run the program like you normally would and they can be downloaded in \[Releases](https://github.com).

\* \*\*Converting saves from both PS5 and X|S -\*\* It automatically converts all of the data in the selected save data to the PC format for the PC port to read.

\* \*\*Unofficial PC Ports Supported -\*\* Players that have played through GTA VI via an unofficial PC port (such as `VODKA`, `CNF`, `Tequila`, `LMB` etc.) can convert their save data to access their progress on the official PC port.

\* \*\*Account \& Profile Patching -\*\* Automatically update Social Club / Profile IDs (where applicable) and recalculate header and block checksums for PS5 and X|S saves.

\* \*\*Automatically backups selected save data -\*\* Selected save data will be backed-up before starting native PC conversion to prevent any data loss if anything goes wrong during the process.



\### Underneath this text, is a pipeline of how this app will convert your console/unofficial PC saves to the PC format for GTA 6:



```mermaid

flowchart LR

&#x20;   A\[("Console/Unofficial Save")] --> B\["1. Strip Platform Wrapper<br/><i>(PS5 PFS / Xbox Container)</i>"]

&#x20;   B --> C\["2. Decrypt Source Payload<br/><i>(Source AES-256 Key)</i>"]

&#x20;   C --> D\["3. Parse \& Patch RAGE Stream<br/><i>(PSIN / PSO Blocks + Profile ID)</i>"]

&#x20;   D --> E\["4. Recalculate Checksums \& Re-encrypt<br/><i>(Official PC AES-256 Key)</i>"]

&#x20;   E --> F\[("Official PC Save<br/>")]



&#x20;   style A fill:#1f2937,stroke:#60a5fa,stroke-width:2px,color:#f9fafb

&#x20;   style F fill:#1f2937,stroke:#34d399,stroke-width:2px,color:#f9fafb

```



\## `How can I actually use this?`



1\. Go to the \[Releases](https://github.com) page and download the latest EXE/ZIP (not the source code unless you want to).

2\. Open ``GTAVI-SaveConverter.exe`` and select your save data (automatically backs up your save data before conversion).





\## `Contributions, legal disclaimer AND license`



Feel free to contribute to this repo, provide reverse-engineering notes, and send PRs! Just make sure that no GTA VI PC game files or EXEs, copyrighted assets, or extracted encryption keys are submitted to this repo.



This project is an unofficial, community-driven tool and is \*\*not affiliated with, endorsed by, or connected to Rockstar Games or Take-Two Interactive\*\*. \*\*GTA\*\* and \*\*RAGE\*\* are trademarks of Take-Two Interactive Software, Inc. This project is \[licensed](LICENSE) under the \*\*GNU General Public License v3.0\*\*.



Before converting any console save data, \*\*ALWAYS\*\* back up your save files before using this tool.

