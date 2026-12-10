<div align="center">

# İhsan Yamak

**Automation & Industrial Software Engineer**<br />
*PLC/SCADA Plant Automation & C# / .NET / Avalonia UI Desktop Software*

Ankara, Turkey

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ihsanyamak-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ihsanyamak)
[![Kariyer.net CV](https://img.shields.io/badge/Resume-Kariyer.net-7C3AED?style=for-the-badge&logo=readthedocs&logoColor=white)](https://www.kariyer.net/ozgecmis/iy6zu9s4aq)
[![Email](https://img.shields.io/badge/Email-ihsanyamak%40gmail.com-1E293B?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ihsanyamak@gmail.com)

</div>

---

> [!NOTE]
> **About My Private Repositories:** Most of my production repositories are private due to industrial customer confidentiality and NDA requirements. Explore my open-source libraries below or review the NDA-safe architectural overview of my production systems.

---

## About Me

I am a **Mechatronics Engineer** working on industrial plant automation and custom **.NET desktop management software** for flour, feed, food processing facilities, and licensed grain warehouses.

- **PLC/SCADA & Field Automation:** Writing plant control software from scratch (Structured Text & Ladder) on **Siemens S7** and **Schneider Electric Modicon** PLCs, commissioning **WinCC / Citect SCADA** systems, and leading domestic & international on-site commissioning.
- **Industrial Software Development:** Building **C# / .NET / Avalonia UI / MS SQL Server** desktop applications that communicate directly with PLCs and industrial scales for production management, dosing, yield monitoring, and OEE telemetry beyond standard SCADA capabilities.
- **Standards & Certification:** Certified in **IEC 61499** industrial automation (*Schneider Electric — EcoStruxure Automation Expert*, Nov 2025).

---

## Open-Source Tools & Libraries

MIT-licensed **.NET** and **Avalonia UI** industrial automation tools and libraries, each with `xUnit` tests and GitHub Actions CI:

| Repository | Stack | Overview | CI |
|---|---|---|---|
| **[ScadaGraphics.Studio](https://github.com/ihsanyamak/ScadaGraphics.Studio)** | `C#` `Avalonia 12` `.NET 8/10` `WinCC / OA` `DWG/DXF` | Offline SCADA vector symbol studio & library vault: 46 parametric ISA-101/P&ID/ET 200SP generators, AutoCAD `.dwg`/`.dxf` SCADA optimizer, 1-click dynamic color/state binder, Portal V20 `svghmi.xsd` linter/RTPU simulator, interactive WinCC OA XML panels + companion `.dpl`, pure-C# MS-EMF & halo-free Citect `.bmp` exporter, and CLI. | [![CI](https://github.com/ihsanyamak/ScadaGraphics.Studio/actions/workflows/ci.yml/badge.svg)](https://github.com/ihsanyamak/ScadaGraphics.Studio/actions/workflows/ci.yml) |
| **[WinCcOa.Toolkit](https://github.com/ihsanyamak/WinCcOa.Toolkit)** | `C#` `Avalonia 12` `.NET 8/10` `WinCC OA` `S7-1500` | SIMATIC WinCC OA mass-engineering SDK, Avalonia desktop workbench & CLI: converts TIA Portal S7-1500 / ET 200SP RIO CSV, Tag Table XML, and nested-`STRUCT` SCL `.db` blocks into TAB-validated ASCII Manager V4 (`.dpl`) imports (`S7Plus`/`OPC UA`, `_alert_hdl`, `_archive`), CTRL scripts, native `dpConnectUserData` RIO XML panels with live threshold preview, standalone `.dpl` linter/fixer, and FAT/SAT checklists. | [![CI](https://github.com/ihsanyamak/WinCcOa.Toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/ihsanyamak/WinCcOa.Toolkit/actions/workflows/ci.yml) |
| **[SimaticMl.Toolkit](https://github.com/ihsanyamak/SimaticMl.Toolkit)** | `C#` `.NET 8` `TIA Portal` `OpenXML` | Standalone Siemens TIA Portal V17–V20 SDK: generates SimaticML XML (LAD `SW.Blocks.FC` `FlgNet/v5`, PLC Tags, Watch Tables), SCL `.db` Data Blocks, and Excel-free WinCC HMI Tag `.xlsx` (`TIA_Version=1.7`). | [![CI](https://github.com/ihsanyamak/SimaticMl.Toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/ihsanyamak/SimaticMl.Toolkit/actions/workflows/ci.yml) |
| **[PlcOpenXml.Toolkit](https://github.com/ihsanyamak/PlcOpenXml.Toolkit)** | `C#` `.NET 8` `PLCopen XML` `Schneider` | Zero-dependency IEC 61131-3 PLCopen XML (`tc6_0200`) & Schneider Unity Pro (`.XLD`/`.XSY`) SDK + CLI: surgical block extraction without `<Application>` shell, semantic revision diffing, CODESYS/Modicon memory overlap auditing, and HMI CSV cross-checking. | [![CI](https://github.com/ihsanyamak/PlcOpenXml.Toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/ihsanyamak/PlcOpenXml.Toolkit/actions/workflows/ci.yml) |
| **[PlcInspector.Avalonia](https://github.com/ihsanyamak/PlcInspector.Avalonia)** | `C#` `Avalonia 11` `NModbus` `S7netplus` | Cross-platform Modbus TCP & S7 test/debug desktop tool: `FC01–FC16` read/write, 4-endian (`ABCD/CDAB/BADC/DCBA`) and bit view, TX/RX MBAP hex log, built-in simulator, S7 tag reader, and TIA `.db` offset/overlap analyzer. | [![CI](https://github.com/ihsanyamak/PlcInspector.Avalonia/actions/workflows/ci.yml/badge.svg)](https://github.com/ihsanyamak/PlcInspector.Avalonia/actions/workflows/ci.yml) |
| **[IndustrialPlc.Toolkit](https://github.com/ihsanyamak/IndustrialPlc.Toolkit)** | `C#` `S7netplus` `NModbus` | Thread-safe S7 & Modbus connection pools, scan-cycle coalescing, TIA `.db` offset parser (with nested `STRUCT` and UDT warnings), address conflict checker (DB, S7 `I/Q/M`, Modbus coils/registers), and multi-endian decoder. | [![CI](https://github.com/ihsanyamak/IndustrialPlc.Toolkit/actions/workflows/ci.yml/badge.svg)](https://github.com/ihsanyamak/IndustrialPlc.Toolkit/actions/workflows/ci.yml) |
| **[Avalonia.LadderLogic](https://github.com/ihsanyamak/Avalonia.LadderLogic)** | `C#` `Avalonia 11` `IEC 61131-3` | IEC 61131-3 PLC Ladder Logic AST, scan-cycle execution engine (`NO/NC`, edges, `TON/TOF/TP`, `CTU/CTD`, `CMP`, math, `Set/Reset`), and live power-flow Avalonia diagram viewer. | [![CI](https://github.com/ihsanyamak/Avalonia.LadderLogic/actions/workflows/ci.yml/badge.svg)](https://github.com/ihsanyamak/Avalonia.LadderLogic/actions/workflows/ci.yml) |
| **[Avalonia.OfflineLicensing](https://github.com/ihsanyamak/Avalonia.OfflineLicensing)** | `C#` `RSA-2048` `Avalonia 11` | 128-bit HWID offline asymmetric RSA-2048 licensing core (Windows/Linux/macOS, clock-rollback guard), Avalonia activation window, bootstrapper, and KeyGen desktop app. | [![CI](https://github.com/ihsanyamak/Avalonia.OfflineLicensing/actions/workflows/ci.yml/badge.svg)](https://github.com/ihsanyamak/Avalonia.OfflineLicensing/actions/workflows/ci.yml) |
| **[SqlServer.RemoteStreamBackup](https://github.com/ihsanyamak/SqlServer.RemoteStreamBackup)** | `C#` `MS SQL Server` | Remote SQL Server `.bak` backup over TCP 1433 without SMB shares (`OPENROWSET`) with edition-aware compression, >1.4 GiB striped backups, and atomic retention pruning. | [![CI](https://github.com/ihsanyamak/SqlServer.RemoteStreamBackup/actions/workflows/ci.yml/badge.svg)](https://github.com/ihsanyamak/SqlServer.RemoteStreamBackup/actions/workflows/ci.yml) |
| **[DotNet.SoftPid](https://github.com/ihsanyamak/DotNet.SoftPid)** | `C#` `.NET 8` | Pure .NET 8 Soft-PID controller with setpoint ramping, conditional anti-windup, Manual/Auto bumpless transfer, derivative-on-measurement, `LL/L/H/HH` alarms, and first-order plant simulator. | [![CI](https://github.com/ihsanyamak/DotNet.SoftPid/actions/workflows/ci.yml/badge.svg)](https://github.com/ihsanyamak/DotNet.SoftPid/actions/workflows/ci.yml) |
| **[DotNet.ProcessSpc](https://github.com/ihsanyamak/DotNet.ProcessSpc)** | `C#` `.NET 8` | Pure .NET 8 SPC (`Cp`/`Cpk`), batch dosing giveaway & in-flight optimizer, and `MTBF`/`MTTR`/`OEE`/Pareto downtime calculation library. | [![CI](https://github.com/ihsanyamak/DotNet.ProcessSpc/actions/workflows/ci.yml/badge.svg)](https://github.com/ihsanyamak/DotNet.ProcessSpc/actions/workflows/ci.yml) |

---

## Production Systems Overview (Private / NDA)

The following systems were designed, implemented, and field-commissioned from scratch in live industrial plants:

| System | Core Stack | Key Capabilities |
|---|---|---|
| **Production Management System** | `C#` `.NET` `Avalonia UI` `MS SQL Server` `Siemens S7` | Raw material request/approval workflows, quality tracking, silo inventory management, and Siemens PLC/scale-integrated automated transfer control. |
| **Formula & Batch Dosing Control** | `C#` `.NET` `Avalonia UI` `MS SQL Server` | Recipe and premix/additive management, work orders, batch & tolerance control, ton/hour production reporting, and automated labeling modules. |
| **Yield Monitoring System** | `C#` `.NET` `MS SQL Server` `Charting` | Input–output production yield calculation from scale data, trend & efficiency graphing, and scheduled automated email reporting. |
| **Industrial Telemetry & Maintenance Platform** | `C#` `.NET` `Avalonia UI` `Modbus / S7` `MS SQL Server` | Continuous PLC telemetry acquisition, OEE tracking, configurable alarm rules, PID loop monitoring, silo stock & shift tracking, and programmable telemetry reports. |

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
| **Electrical & Commissioning** | EPLAN Electric P8, MCC Panels, AC/Servo Drives, Weighing & Process Sensor Calibration, PID Tuning |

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
