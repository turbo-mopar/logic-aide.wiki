# LogicAIDE Living Heritage Wiki

Welcome to the cleanroom Chrysler `2.2L` / `2.5L` / `2.0L` / `2.4L` powertrain knowledge base for **LogicAIDE**. Every article is attributed by trust tier (`Tier 1` factory manuals & verified harness pinouts, `Tier 2` engineering calculators & bench measurements, `Tier 3` community cross-checks) and normalized for deterministic RAG retrieval.

> [!CAUTION]
> **Read-Only ECU Protection**: LogicAIDE is strictly **read-only** with respect to live vehicle ECU flashing and stock ROM baselines (`rom/inputs/`, `rom/stock_baselines/`). All emulator, SCI, and calibration workflows stage verified artifacts offline only.

## Knowledge Categories

| Category | Status | Trust Tier | Overview |
| :--- | :--- | :--- | :--- |
| **ECU Families** | `verified` | `Tier 1` | [ECU Families Overview](ecu-families-overview) |
| **ROM & SCI Protocol** | `verified` | `Tier 2` | [ROM & SCI Overview](rom-and-sci-overview) |
| **Turbo & Airflow** | `verified` | `Tier 2` | [Turbo & Airflow Overview](turbo-and-airflow-overview) |
| **Drivetrain & Swaps** | `verified` | `Tier 1` | [Drivetrain & Swaps Overview](drivetrain-and-swaps-overview) |
| **Wiring & Diagnostics** | `verified` | `Tier 1` | [Wiring & Diagnostics Overview](wiring-and-diagnostics-overview) |
| **Hardware Bench** | `verified` | `Tier 2` | [Hardware Bench Overview](hardware-bench-overview) |

### Wave A Verified Reference Articles

- [OEM Chrysler Turbos](oem-chrysler-turbos) — Factory Garrett `T03`/`TB03`/`VNT25` and Mitsubishi `TE04H`/`TD04LR` baselines
- [TurboCalc Compressor Catalog](turbocalc-compressor-catalog) — `145` calibrated turbos, 4-point affine equations, and `NIST SP 811` conversions
- [Cylinder Head Flowbench Atlas](cylinder-head-flowbench-atlas) — `#445`, `#782`, `G-Head`, and `16V` DOHC flowbench curves

### Wave B Verified Reference Articles

- [Chrysler LM / PM 6803 Reference](lm-pm-6803) — `1984–1987` dual-box `6803`, `27128` vs. split `2x 2764` (`GLHS`), `MC146823`/`ADC0808`, and `976 -> 7812.5` baud polling
- [Chrysler SMEC 68HC11 Reference](smec-68hc11) — `1988–1989` dual-board `68HC11`, `27C256` `$B600`–`$B7FF` EEPROM hole, `DRBFunctionTable`, and `90 °C` IAT reference
- [Chrysler SBEC & SBEC-II 68HC11 Architecture](sbec-68hc11) — `1990–1993+` single-board `68HC11`, `0xF2`/`0xF6` SCI dispatch, and `60 °C` IAT transition
- [60-Way Harness Pin 11 Safety Matrix](pin-11-safety-matrix) — Pre-connect DMM ohmmeter gate separating SMEC blank Pin 11 from SBEC grounded Pin 11
- [Chrysler SCI 7812.5 & 62,500 Baud Protocol](sci-7812-and-62500-protocol) — `0x12` handshake, `0xF2`/`0xF4`/`0xF6` RAM reads, and Faulty or Unplugged Sensor Filter contract
- [DRB-II Commands, 10-Protocol XREF & Fault Registers](drb-ii-commands-and-prompts) — `0x10`–`0x1C` dispatcher, `26`-entry `DRBMemoryTable`, `402`-variable XREF, and `ERR0`–`ERR3` bitfields
- [68HC11 / 6803 Fuel & Spark Math: BATOFF, PEFTBL, WOTTBL & MAP Scaling](fuel-and-spark-math-peftbl-wottbl) — Fixed-point `BATOFF` deadtime, `PEFTBL`/`WOTTBL` lookups, `2-bar`/`3-bar` scaling, and `<= 11 ms` calibration model parity

### Wave C Verified Reference Articles

- [16V DOHC ECC / EDZ Hybrid Swap & K-Block Machining Guide](dohc-ecc-hybrid-swap-guide) — `4.00 in` bore-center 3-tier guard, external AN oiling circuit, 7 swap checklist keys, and `PEFTBL` / Hall-sync notes
- [Chrysler FWD Transaxles: A555, A568, A413 Ratios, Rollout Math & Helical LSD QC](a555-a568-a413-transaxles) — Assembly-tag gearset matrix, tire rollout RPM-to-MPH inference, `A525` girdle `P4349444`, and helical LSD teardown QC
- [SMEC 28C256 & Bank-Switched Socket Read-Only Hardware Notes](smec-28c256-read-only-socket-notes) — `Pin 11` DMM isolation, `SST27SF020` / Ostrich 2.0 `28-pin` vs. `32-pin` alignment, and `28C256` + `74HC00` BOM
- [SCI, Knock Box Conditioning & Waste-Spark DIS Adaptor Hardware Notes](knock-and-dis-conditioning) — `4N25` / `1N4733A-TR` opto-isolated SCI/knock BOM, `Knock_Board` review, and `PIC12F629`/`PIC16F690` DIS adaptor notes

### Wave D Verified Reference Articles

- [`60-Way` `SMEC` & `SBEC` Connector Atlas (`1988–1993`)](60-way-connector-atlas) — `1988 P-Body SMEC` (`1-xx` + `14-Way` `2-xx`) vs. `1990–1993 SBEC`, plus `Pin 2/3`, `Pin 11/12`, `Pin 25/51`, `Pin 45` safety gates
- [`50-Way` Bulkhead & `1984` `40-Way` Firewall Disconnect Atlas](50-way-bulkhead-atlas) — `87 G`, `88 K/P/D`, `89 G`, and `89 S-Body` (`CCD Bus`) `50-Way` cavity matrix vs. `1984 L-Body` `40-Way` (`8-612`)
- [Chrysler `DRB-II` Error Registers & Fault Isolation Trees (`Code 11`–`Code 55`)](drb-ii-fault-trees) — `Code 11`–`Code 55` register map (`SMEC` `$001E–$0025` vs. `SBEC` `$001F–$0026`), `DRB` `0x10`–`0x17`, and diagnostic decision tree

### Wave E Verified Reference Articles (Cleanroom Web Harvest)

- [LM, SMEC & SBEC Connector Evolution and MPSciLink Interface](lm-smec-sbec-connector-evolution) — `1984–1993+` `LM`/`PM` -> `SMEC` -> `SBEC` signal migration (`MiniMopar`) and `MPSciLink`/`MPScandroid` `SCI` wiring notes (`Turbo-Mopar (pre-2017 Wayback archive)`)
- [Key-Dance Fault Codes, Switch Tests & 2.2L/2.5L Ignition Bench](key-dance-fault-codes-and-ignition-bench) — `ON-OFF-ON-OFF-ON` `Code 11`–`Code 55` blink retrieval, switch tests, `0.025–0.035 in` gap/`MSD` rules, and `Gus Mahon` plug reading
- [8V Cylinder Heads, Camshafts & 2.2L/2.5L Turbo Builds](eight-valve-heads-camshafts-and-turbo-builds) — `#445`/`#782` castings, `112 vs 114 mm` valves, `OSJ` & `1989` cam-cap oiling guards, `20+ psi` roller vs. slider cams, and `Gus Mahon` strip progressions
- [Chrysler OEM Turbocharger Reference (Wave E Enriched)](oem-chrysler-turbos) — `1984–1993` flange/wastegate spotter's guide, `M26`/`M3`/`M4`/`N` nickel markings, Grainger valves, and `TI -> TII` swaps
- [Chrysler FWD Transaxles: A555, A568, A413 (Wave E Enriched)](a555-a568-a413-transaxles) — `A460`–`A568` hardware evolution, `6`/`8`-bolt flywheels, `1991+` spline split, and `A413` transfer gears & clutch-pack clearances

## Topic Map

```mermaid
flowchart TD
    home["LogicAIDE Living Heritage Wiki (Home)"]
    ecu["ECU Families (LM 6803 / SMEC 68HC11 / SBEC)"]
    rom["ROM & SCI Protocol (0xF2 / 0xF4 / 0xF6)"]
    turbo["Turbo & Airflow (TurboCalc v5 / G-Head)"]
    drive["Drivetrain & Swaps (4.00 in Bore-Center Matrix)"]
    wiring["Wiring & Diagnostics (52/60-Way & Pin 11)"]
    bench["Hardware Bench (Ostrich 2.0 / Knock / DIP)"]

    home --> ecu
    home --> rom
    home --> turbo
    home --> drive
    home --> wiring
    home --> bench
    ecu --> rom
    ecu --> wiring
    turbo --> drive
    rom --> bench
```

## Navigation Chrome

- Sidebar index: [`_Sidebar.md`](_Sidebar)
- Trust-tier & safety footer: [`_Footer.md`](_Footer)
