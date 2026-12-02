<div align="center">

# İhsan Yamak

**Automation & Industrial Software Engineer**<br />
*Bridging PLC/SCADA Field Automation with Modern C# / .NET & Avalonia UI Desktop Systems*

Ankara, Turkey · 5+ Years Experience (OT & IT)

[![Portfolio](https://img.shields.io/badge/Portfolio-ihsanyamak.github.io-0EA5E9?style=for-the-badge&logo=githubpages&logoColor=white)](https://ihsanyamak.github.io)
[![Kariyer.net CV](https://img.shields.io/badge/Resume-Kariyer.net-7C3AED?style=for-the-badge&logo=readthedocs&logoColor=white)](https://www.kariyer.net/ozgecmis/iy6zu9s4aq)
[![Email](https://img.shields.io/badge/Email-ihsanyamak%40gmail.com-1E293B?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ihsanyamak@gmail.com)

</div>

---

> [!NOTE]
> **About My Private Repositories:** Most of my production repositories are private due to industrial customer confidentiality and NDA requirements (**855+ contributions** over the last year are visible in the contribution graph below). Explore my [live portfolio & case studies](https://ihsanyamak.github.io) or review the NDA-safe architectural overview below.

---

## About Me

I am a **Mechatronics Engineer** specializing in end-to-end industrial plant automation and custom **.NET desktop management software** for flour, feed, food processing facilities, and licensed grain warehouses.

- **OT & Field Automation:** Writing plant control software from scratch (Structured Text & Ladder) on **Siemens S7** and **Schneider Electric Modicon** PLCs, commissioning **WinCC / Citect SCADA** systems, and leading domestic & international on-site commissioning.
- **IT & Industrial Software:** Designing and deploying **C# / .NET / Avalonia UI / MS SQL Server** desktop platforms that communicate directly with PLCs and industrial scales to deliver production control, dosing, mass-balance analytics, and OEE telemetry beyond standard SCADA capabilities.
- **Standards & Certification:** Certified in **IEC 61499** industrial automation (*Schneider Electric — EcoStruxure Automation Expert*, Nov 2025).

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

## Reference OT-to-IT Architecture

A generalized view of how my custom .NET desktop platforms integrate with field-level automation hardware:

```mermaid
flowchart LR
    subgraph Field["Field & Automation Layer (OT)"]
        PLC["Siemens S7 / Schneider Modicon PLCs"]
        SCADA["WinCC / Citect SCADA & HMI"]
        SCALE["Industrial Scales & Loadcells"]
    end

    subgraph Proto["Industrial Protocols"]
        BUS["Profinet · Modbus TCP/RTU · S7 · Ethernet/IP · CANopen · AS-i"]
    end

    subgraph App["Custom .NET Industrial Software Layer (IT)"]
        ACQ["PLC & Scale Acquisition Service (.NET / C#)"]
        RULE["Rule Engine, Dosing & OEE Analytics"]
        DB["MS SQL Server (Production & Telemetry DB)"]
        UI["Avalonia UI Desktop App (Live Charts & Control)"]
        RPT["Automated Reports (Excel / Email / Labels)"]
    end

    PLC --> BUS
    SCADA --> BUS
    SCALE --> BUS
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
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![ReactiveUI](https://img.shields.io/badge/MVVM_%2F_ReactiveUI-334155?style=flat-square)
![REST API](https://img.shields.io/badge/API_Development-0F766E?style=flat-square)

### Industrial Automation, PLC & SCADA
| Domain | Technologies |
|---|---|
| **PLC Platforms** | Siemens TIA Portal (S7-1500, S7-1200, S7-300, S7-400), Schneider Electric Modicon (M580, M340, M241, M258, M221), CoDeSys |
| **IEC Languages & Standards** | Structured Text (ST), Ladder Diagram (LD), IEC 61499 (EcoStruxure Automation Expert) |
| **SCADA & HMI** | Siemens WinCC Professional, Citect SCADA / Plant SCADA, Vijeo Designer |
| **Protocols & Fieldbus** | Profinet, Modbus TCP/RTU, Ethernet/IP, CANopen, AS-Interface, Remote I/O |
| **Electrical & Commissioning** | EPLAN Electric P8, MCC Panels, AC/Servo Drives, Loadcell & Scale Calibration, PID Tuning |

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

---

<div align="center">
  Explore the full interactive resume, case studies, and printable CV at <a href="https://ihsanyamak.github.io"><strong>ihsanyamak.github.io</strong></a>
</div>
