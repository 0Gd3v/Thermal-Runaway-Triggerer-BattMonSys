# Thermal-Runaway-Triggerer-BattMonSys

> **System description template:** Replace the bracketed prompts with project-specific information and remove any sections that do not apply.

## Overview

This system is intended to trigger a thermal-runaway event in lithium-based batteries for investigation of early detection and mitigation. The current research focus is the use of MOS gas sensors to detect trace hydrogen (H₂) as an early indicator.

**Project status:** [Prototyping]
**Maintainer(s):** [Longie and SS-lab]
**Last updated:** [2026-12-25]

## Objectives and scope

- **Objective:** In order to mitigate the thermal runaway event, we need to induce it first to see its limits. This purpose is what birthed this system, which is for stressing lipo battery either electrically or thermally. In theory, after a few tries, the system will be able to controllably stresses a lipo battery right on the verge of total melt-down.  
- **In scope:** This project is open sourced, and all design and codes will be in the archive folder for future Researchers, builders to upgrade. 


<div align="center">
  <img src=".github/archive/data/PCB-3D.png" alt="PCB front" width="800"/>
</div>
<br>

<div align="center">
  <img src=".github/archive/data/PCB-3D-back.png" alt="PCB back" width="800"/>
</div>
<br>

## System description

The system take in 24V-5A for driving a modified buck charger and a silicone heat-pad bundled with a k-type thermal coupler. In essence, the electrical stressor is just a higher power battery charger without the typical BMS, which is replaced by a MCU for dynamically change the charging, over-charging, over-draining cyle and intense. Other functions are for driving venting fan, isolating valves and safety check. 

### Architecture

<div align="center">
  <img src=".github/archive/data/SysBD.png" alt="Battery stressor Block Diagram" width="800"/>
</div>
<br>

### Hardware

| Component | Model / version | Purpose |
| --- | --- | --- |
| [Component] | [Model] | [Purpose] |

### Software

| Component | Version | Purpose |
| --- | --- | --- |
| [Language, library, or tool] | [Version] | [Purpose] |

## Setup

### Requirements

- [Required hardware]
- [Operating system and software dependencies]

### Installation

1. [Preparation step]
2. [Installation step]
3. [How to confirm setup]

## Use

[Describe the intended workflow, required inputs, and where outputs are written. Link to detailed procedures where appropriate.]

## Configuration

[Document configuration files, parameters, defaults, and any environment variables. Do not include credentials or other secrets.]

## Validation and results

- **Validation method:** [Test or calibration method]
- **Expected result:** [Expected behavior]
- **Known limitations:** [Limitations or unresolved issues]

## Safety

Battery thermal-runaway experiments can cause fire, toxic emissions, and injury. Perform work only under an institutionally approved risk assessment, with appropriate containment, monitoring, emergency procedures, and trained supervision. This repository is descriptive and is not a substitute for approved experimental procedures.

## Archive

Archived project materials are organized under [`archive/`](archive/). See [`archive/README.md`](archive/README.md) for the folder guide and naming convention.

## Contributing

[Describe how to report issues, propose changes, and submit contributions.]

## License

See [LICENSE](LICENSE).
