# Hi, I'm Fehmi Enes Kirazci 👋

I'm a Digital Forensics Engineering student at Fırat University. I build cybersecurity tools in C and Python for examining digital evidence, investigating Windows events, and checking file integrity.

My interests include digital forensics and incident response (DFIR), security operations center (SOC) workflows, malware analysis, threat intelligence, and network and endpoint security. I also explore how machine learning can help identify wireless transmitters and detect attacks on vehicle networks.

[Portfolio and technical blog](https://feneskrzc.github.io) · [LinkedIn](https://www.linkedin.com/in/fehmieneskirazci)

## Digital Forensics & Blue Team

### C17 forensic tools

| Project | What it does |
|---|---|
| [Recycle Bin Parser](https://github.com/feneskrzc/recycle-bin-parser) | Reads Windows Recycle Bin `$I` records to recover original paths, sizes, and deletion times, then matches them to `$R` files. |
| [Evidence Hasher](https://github.com/feneskrzc/evidence-hasher) | Computes multiple hashes in one pass, verifies evidence against manifests, and groups duplicate files by SHA-256. |
| [Hex Inspector](https://github.com/feneskrzc/hex-inspector) | Searches binary files for byte patterns or text, measures Shannon entropy, and extracts selected byte ranges. |
| [File Signature Analyzer](https://github.com/feneskrzc/file-signature-analyzer) | Checks signatures and internal structure across 193 file formats and flags misleading extensions. |

### Python analysis tools

| Project | What it does |
|---|---|
| [Windows Event Analyzer](https://github.com/feneskrzc/windows-event-analyzer) | Reads offline EVTX logs and flags repeated failed logons by account or source IP within a time window. |
| [PE File Analyzer](https://github.com/feneskrzc/pe-file-analyzer) | Inspects PE32 and PE32+ headers, sections, imports, exports, and entropy without executing the file. |
| [IOC Extractor](https://github.com/feneskrzc/ioc-extractor) | Extracts IP addresses, domains, URLs, and hashes from incident notes and logs, reverses defanging, and removes duplicates. |
| [File Integrity Monitor](https://github.com/feneskrzc/file-integrity-monitor) | Compares files with a SHA-256 baseline to report additions, changes, and deletions. |

## Cybersecurity & Machine Learning

- **[RF Device Fingerprinting](https://github.com/feneskrzc/rf-device-fingerprinting)** — An offline research prototype comparing three classifiers on recorded WiSig signals from ten enrolled transmitters.
- **[CAN Bus Intrusion Detection](https://github.com/feneskrzc/can-bus-intrusion-detection)** — Random Forest experiments testing how much detection depends on CAN identifiers and how traffic window length affects classification.

## Security Utilities & Automation

- **[Port Scanner](https://github.com/feneskrzc/port-scanner)** — Reports TCP connection results and port-based service names for authorized network checks.
- **[HTTP Security Header Checker](https://github.com/feneskrzc/http-security-header-checker)** — Reviews HTTP response headers for missing protections, weak policy directives, and server information disclosure.
- **[Habertürk News Scraper](https://github.com/feneskrzc/haberturk-news-scraper)** — Extracts news articles and metadata, exports CSV and JSON, and plots article counts by category.

## Privacy & Android

**[LinkTrim](https://github.com/feneskrzc/LinkTrim)** cleans shared links offline on Android. It strips known tracking parameters, optionally removes surrounding text, and lets you copy or share the result. It requests no Android permissions.

## Developer Tools & 3D Assets

**[glbrestore](https://github.com/feneskrzc/glbrestore)** restores UVs, textures, materials, normals, and tangents from a source GLB to a rigged BoneDry export. It checks that skinning and animation data stay intact.

## Open Source Contributions

| Contribution | Problem and proposed change | Status |
|---|---|---|
| [BoneDry issue #22](https://github.com/wrong-nebula/bonedry/issues/22) | Reproduced texture loss and visible seams after rigging. Traced the loss to GLB import and proposed retaining the original surface attributes. | Open |
| [BoneDry PR #23](https://github.com/wrong-nebula/bonedry/pull/23) | Proposed a Rust patch that carries surface data through rigging, restores per-primitive materials on export, and adds regression tests. | Open, not merged |
| [Hullyeah issue #30](https://github.com/wrong-nebula/hullyeah/issues/30) | Traced flat-colored levels of detail to all-zero texture coordinates. Suggested preserving UV seams during simplification or baking each level separately. | Open |

I use AI assistance in development. The BoneDry pull request credits [Claude Code](https://claude.com/claude-code).

## Technologies & Tools

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C17](https://img.shields.io/badge/C17-A8B9CC?style=flat-square&logo=c&logoColor=black)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-292929?style=flat-square&logo=rust&logoColor=white)
![scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

- **Systems and security labs:** Windows, Linux, Wazuh, Wireshark
- **Data and application development:** NumPy, pandas, Streamlit, Jetpack Compose
- **Build and testing:** CMake, Gradle, GitHub Actions
