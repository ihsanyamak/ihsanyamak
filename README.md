<div align="center">

# İhsan Yamak

**Automation & Industrial Software Engineer**<br />
*Bridging PLC/SCADA Field Automation with Modern C# / .NET & Avalonia UI Desktop Systems*

Ankara, Turkey · 5+ Years Experience (Automation & Industrial Software)

[![Kariyer.net CV](https://img.shields.io/badge/Resume-Kariyer.net-7C3AED?style=for-the-badge&logo=readthedocs&logoColor=white)](https://www.kariyer.net/ozgecmis/iy6zu9s4aq)
[![Email](https://img.shields.io/badge/Email-ihsanyamak%40gmail.com-1E293B?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ihsanyamak@gmail.com)

</div>

---

> [!NOTE]
> **About My Private Repositories:** Most of my production repositories are private due to industrial customer confidentiality and NDA requirements. Explore my open-source libraries below or review the NDA-safe architectural overview of my production systems.

---

## About Me

I am a **Mechatronics Engineer** specializing in end-to-end industrial plant automation and custom **.NET desktop management software** for flour, feed, food processing facilities, and licensed grain warehouses.

- **PLC/SCADA & Field Automation:** Writing plant control software from scratch (Structured Text & Ladder) on **Siemens S7** and **Schneider Electric Modicon** PLCs, commissioning **WinCC / Citect SCADA** systems, and leading domestic & international on-site commissioning.
- **Industrial Software Development:** Designing and deploying **C# / .NET / Avalonia UI / MS SQL Server** desktop platforms that communicate directly with PLCs and industrial scales to deliver production control, dosing, mass-balance analytics, and OEE telemetry beyond standard SCADA capabilities.
- **Standards & Certification:** Certified in **IEC 61499** industrial automation (*Schneider Electric — EcoStruxure Automation Expert*, Nov 2025).

---

## Open-Source Tools & Libraries

Reusable, NDA-free **.NET 8** and **Avalonia 11** commissioning tools and libraries extracted from real industrial automation and desktop engineering problems — each MIT-licensed with `xUnit` tests and GitHub Actions CI:

| Repository | Stack | Overview | CI |
|---|---|---|---|
| **[SimaticMl.Toolkit](https://github.com/ihsanyamak/SimaticMl.Toolkit)** | `C#` `.NET 8` `TIA Portal` `OpenXML` | Zero-dependency Siemens TIA Portal V17–V20 SDK: generates SimaticML XML (LAD `SW.Blocks.FC` `FlgNet/v5`, PLC Tags, Watch Tables), SCL `.db` Data Blocks, and Excel-free WinCC HMI Tag `.xlsx` (`TIA_Version=1.7`). | [![CI](https://github.com/ihsanyamak/SimaticMl.Toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/ihsanyamak/SimaticMl.Toolkit/actions/workflows/ci.yml) |
| **[PlcInspector.Avalonia](https://github.com/ihsanyamak/PlcInspector.Avalonia)** | `C#` `Avalonia 11` `NModbus` `S7netplus` | Cross-platform PLC commissioning desktop utility: full Modbus TCP `FC01–FC16` read/write, simultaneous 4-endian (`ABCD/CDAB/BADC/DCBA`) + 16-bit LED decoder, live TX/RX MBAP hex monitor, built-in simulator, S7 probe, and TIA `.db` offset & overlap analyzer. | [![CI](https://github.com/ihsanyamak/PlcInspector.Avalonia/actions/workflows/ci.yml/badge.svg)](https://github.com/ihsanyamak/PlcInspector.Avalonia/actions/workflows/ci.yml) |
| **[IndustrialPlc.Toolkit](https://github.com/ihsanyamak/IndustrialPlc.Toolkit)** | `C#` `S7netplus` `NModbus` | Resilient S7 & Modbus connection pools, scan-cycle block coalescing, TIA Portal `.db` offset parser, address conflict checker, and multi-endian (`ABCD/CDAB/BADC/DCBA`) decoder. | [![CI](https://github.com/ihsanyamak/IndustrialPlc.Toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/ihsanyamak/IndustrialPlc.Toolkit/actions/workflows/ci.yml) |
| **[Avalonia.LadderLogic](https://github.com/ihsanyamak/Avalonia.LadderLogic)** | `C#` `Avalonia 11` `IEC 61131-3` | Deterministic PLC Ladder Logic AST, scan-cycle execution engine (`NO/NC`, edges, `TON/TOF/TP`, `CTU/CTD`, `CMP`, `Set/Reset`), and live power-flow Avalonia diagram control. | [![CI](https://github.com/ihsanyamak/Avalonia.LadderLogic/actions/workflows/ci.yml/badge.svg)](https://github.com/ihsanyamak/Avalonia.LadderLogic/actions/workflows/ci.yml) |
| **[Avalonia.OfflineLicensing](https://github.com/ihsanyamak/Avalonia.OfflineLicensing)** | `C#` `RSA-2048` `Avalonia 11` | Hardware-bound (HWID) offline asymmetric RSA-2048 licensing core, drop-in Avalonia activation window, one-line bootstrapper, and KeyGen desktop sample. | [![CI](https://github.com/ihsanyamak/Avalonia.OfflineLicensing/actions/workflows/ci.yml/badge.svg)](https://github.com/ihsanyamak/Avalonia.OfflineLicensing/actions/workflows/ci.yml) |
| **[SqlServer.RemoteStreamBackup](https://github.com/ihsanyamak/SqlServer.RemoteStreamBackup)** | `C#` `MS SQL Server` | Zero-SMB remote SQL Server `.bak` streaming over TCP 1433 (`OPENROWSET`) with auto-compression, >2 GiB striped backups, and atomic retention pruning. | [![CI](https://github.com/ihsanyamak/SqlServer.RemoteStreamBackup/actions/workflows/ci.yml/badge.svg)](https://github.com/ihsanyamak/SqlServer.RemoteStreamBackup/actions/workflows/ci.yml) |
| **[DotNet.SoftPid](https://github.com/ihsanyamak/DotNet.SoftPid)** | `C#` `.NET 8` | Zero-dependency Soft-PID controller with setpoint ramping, conditional anti-windup, derivative-on-measurement, `LL/L/H/HH` alarms, and first-order plant simulator. | [![CI](https://github.com/ihsanyamak/DotNet.SoftPid/actions/workflows/ci.yml/badge.svg)](https://github.com/ihsanyamak/DotNet.SoftPid/actions/workflows/ci.yml) |
| **[DotNet.ProcessSpc](https://github.com/ihsanyamak/DotNet.ProcessSpc)** | `C#` `.NET 8` | Zero-dependency industrial SPC (`Cp`/`Cpk`), batch dosing giveaway & in-flight optimizer, and plant reliability (`MTBF`/`MTTR`/`OEE`/Pareto) analytics engine. | [![CI](https://github.com/ihsanyamak/DotNet.ProcessSpc/actions/workflows/ci.yml/badge.svg)](https://github.com/ihsanyamak/DotNet.ProcessSpc/actions/workflows/ci.yml) |
| **[DotNet.InterRaterStats](https://github.com/ihsanyamak/DotNet.InterRaterStats)** | `C#` `.NET 8` | Zero-dependency statistical reliability engine: Shrout & Fleiss Two-Way `ICC(2,1/2,k/3,1/3,k)`, ANOVA F-test *p*-values, Krippendorff's Alpha, and Pearson *r*. | [![CI](https://github.com/ihsanyamak/DotNet.InterRaterStats/actions/workflows/ci.yml/badge.svg)](https://github.com/ihsanyamak/DotNet.InterRaterStats/actions/workflows/ci.yml) |
| **[Avalonia.LiveAvatars](https://github.com/ihsanyamak/Avalonia.LiveAvatars)** | `C#` `Avalonia 11` `REST` | Unified .NET client SDK for HeyGen LiveAvatar, Anam.ai, and Simli streaming avatars paired with a 60 FPS native Avalonia talking avatar control. | [![CI](https://github.com/ihsanyamak/Avalonia.LiveAvatars/actions/workflows/ci.yml/badge.svg)](https://github.com/ihsanyamak/Avalonia.LiveAvatars/actions/workflows/ci.yml) |

---

## Production Systems Overview (Private / NDA)

The following systems were designed, implemented, and field-commissioned from scratch in live industrial plants:

| System | Core Stack | Key Capabilities |
|---|---|---|
| **Multi-Silo & Raw Material Management** | `C#` `.NET` `Avalonia UI` `MS SQL Server` `Siemens S7` | Multi-silo raw material request/approval workflows, quality tracking, inventory management, and PLC/scale-integrated automated transfer control. |
| **Formula & Batch Dosing Control** | `C#` `.NET` `Avalonia UI` `MS SQL Server` | Recipe and premix/additive management, work orders, batch & tolerance control, ton/hour production reporting, and automated labeling modules. |
| **Real-Time Yield (Mass Balance) Analytics** | `C#` `.NET` `MS SQL Server` `Charting` | Real-time input–output mass balance calculation, trend & efficiency graphing, and scheduled automated email reporting. |
| **Industrial Telemetry, OEE & Dynamic Alarms** | `C#` `.NET` `Avalonia UI` `Modbus / S7` `MS SQL Server` | Continuous PLC telemetry acquisition, OEE analytics, dynamic rule engine, PID loop monitoring, silo stock & shift tracking, and programmable telemetry reports. |

---

## Field-to-Software Reference Architecture

A generalized view of how my custom .NET desktop platforms integrate with field-level automation hardware:

```mermaid
flowchart LR
    subgraph Field["Field & Automation Layer"]
        PLC["Siemens S7 / Schneider Modicon PLCs"]
        SCADA["WinCC / Citect SCADA & HMI"]
        FIELD_DEV["Field Devices & Process Instrumentation"]
    end

    subgraph Proto["Industrial Protocols"]
        BUS["Profinet · Modbus TCP/RTU · S7 · Ethernet/IP · CANopen · AS-i"]
    end

    subgraph App["Custom .NET Industrial Software Layer"]
        ACQ["Industrial Data Acquisition Service (.NET / C#)"]
        RULE["Rule Engine, Dosing & OEE Analytics"]
        DB["MS SQL Server (Production & Telemetry DB)"]
        UI["Avalonia UI Desktop App (Live Charts & Control)"]
        RPT["Automated Reports (Excel / Email / Labels)"]
    end

    PLC --> BUS
    SCADA --> BUS
    FIELD_DEV --> BUS
    BUS --> ACQ
    ACQ --> RULE
    RULE --> DB
    DB --> UI
    RULE --> UI
    DB --> RPT
```

---

## Technical Stack

### Software Engineering & Data
![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Avalonia UI](https://img.shields.io/badge/Avalonia_UI-8B44AC?style=flat-square&logo=avaloniaui&logoColor=white)
![MS SQL Server](https://img.shields.io/badge/MS_SQL_Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![ReactiveUI](https://img.shields.io/badge/MVVM_%2F_ReactiveUI-334155?style=flat-square)
![REST API](https://img.shields.io/badge/API_Development-0F766E?style=flat-square)

### Industrial Automation, PLC & SCADA
| Domain | Technologies |
|---|---|
| **PLC Platforms** | Siemens TIA Portal (S7-1500, S7-1200, S7-300, S7-400), Schneider Electric Modicon (M580, M340, M241, M258, M221), CoDeSys |
| **IEC Languages & Standards** | Structured Text (ST), Ladder Diagram (LD), IEC 61499 (EcoStruxure Automation Expert) |
| **SCADA & HMI** | Siemens WinCC Professional, Citect SCADA / Plant SCADA, Vijeo Designer |
| **Protocols & Fieldbus** | Profinet, Modbus TCP/RTU, Ethernet/IP, CANopen, AS-Interface, Remote I/O |
| **Electrical & Commissioning** | EPLAN Electric P8, MCC Panels, AC/Servo Drives, Field Instrumentation & Weighing Calibration, PID Tuning |

---

## Experience & Education

- **Automation & Industrial Software Engineer** — *Rönesans Endüstriyel Otomasyon Ltd.* (`Apr 2023 – Present`)
  PLC/SCADA plant automation, international commissioning, and custom .NET/Avalonia industrial software platforms.
- **Automation Engineer** — *GALA Sahne Sistemleri* (`Dec 2022 – Apr 2023`)
  EPLAN Electric P8 automation engineering, switchgear sizing, three-line diagrams, and control panel design.
- **Maintenance & Repair Engineer** — *Beksan Çivi Tel Mak.* (`Oct 2021 – Nov 2022`)
  Preventive maintenance planning, critical spare parts inventory, and electrical/mechanical fault management.
- **B.Sc. in Mechatronics Engineering** — *Niğde Ömer Halisdemir University* (`2012 – 2019`)
- **Certification:** *Industrial Automation Using EcoStruxure Automation Expert (IEC 61499)* — Schneider Electric (`Nov 2025`)
