# IEEE 123-Bus Source, Load, and Control Device Parameters

**Case ID: `ieee123-pq-24h-v3-absolute-pv2x-ess1to1-gt3`.** Generated from `case.json` and `network_index.json` for reference; numerical calculations use the machine-readable JSON files in this directory. Base feeder data and nominal loads come from the public IEEE 123-bus OpenDSS model, while added DERs, switching limits, and daily profiles are synthetic test parameters.

**Capacity Baseline.** Total ESS charging and discharging power ratings each match total rated PV active power, with a 4-h energy duration. Three on/off flexible loads (FL01, FL04, FL07) are included while base loads remain unchanged. Three identical gas turbines (GT01, GT02, GT03) connect at buses 47, 18, and 76, respectively.

## 1. Summary and Point of Common Coupling (PCC)

The single PCC is located at slack bus **150** with nominal line-to-line voltage 4.16 kV and three-phase apparent-power limit **5000 kVA**. Permissible phase voltages lie within **0.95–1.05 p.u.** Grid injection is positive and consumption is negative (the base-load table reports positive consumption). Except for per-phase shunt ratings, power and capacity entries are per-device totals. Phases 1, 2, and 3 correspond to A, B, and C; multi-phase controllable assets share total output equally across their connected phases.

| Device Type | Count | Aggregate Rating Summary |
| --- | --- | --- |
| Continuous PV | 8 | 1432 kW; 1572 kVA |
| Discrete-level PV | 8 | 5080 kW; 5868 kVA |
| Energy Storage (ESS) | 6 | 26048 kWh; 6512 kW ch.; 6512 kW dis.; 7163.2 kVA |
| Base Loads | 91 objects / 85 buses | Nominal 3490 kW, 1920 kvar |
| On/off Flexible Loads (FL) | 3 | Total rated consumption 2250 kW, 465 kvar |
| Gas Turbines (GT) | 3 | Total rated active cap 1050 kW; 1200 kVA |
| Switched Shunt Capacitors | 4 | Max nominal total 750 kvar |
| OLTC Regulators | 4 banks / 7 channels | See Section 6 for tap ranges |

Summary entries are nominal device-side ratings and do not imply simultaneous full-rating feasibility or PCC flexibility.

## 2. Photovoltaic (PV) Units

Continuous PV units modulate smoothly between zero and slot-available active power; discrete-level PV outputs are preset fractions of slot-available active power. All PV units provide zero reactive power at night and obey inverter apparent-power limits.

| ID | Type | Bus | Phases | Rated P (kW) | Inverter S (kVA) | Active Levels | Q Limit (kvar) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PVC01 | Continuous | 18 | ABC | 128 | 140 | Continuous | 18.2 |
| PVC02 | Continuous | 35 | ABC | 160 | 174 | Continuous | 22.62 |
| PVC03 | Continuous | 51 | ABC | 190 | 210 | Continuous | 27.3 |
| PVC04 | Continuous | 65 | ABC | 160 | 174 | Continuous | 22.62 |
| PVC05 | Continuous | 76 | ABC | 254 | 280 | Continuous | 36.4 |
| PVC06 | Continuous | 95 | ABC | 190 | 210 | Continuous | 27.3 |
| PVC07 | Continuous | 105 | ABC | 160 | 174 | Continuous | 22.62 |
| PVC08 | Continuous | 108 | ABC | 190 | 210 | Continuous | 27.3 |
| PVD01 | Discrete | 25 | ABC | 2200 | 2574 | 0% / 100% | Capacity limit only |
| PVD02 | Discrete | 47 | ABC | 1800 | 2106 | 0% / 100% | Capacity limit only |
| PVD03 | Discrete | 60 | ABC | 360 | 396 | 0% / 50% / 100% | 51.48 |
| PVD04 | Discrete | 72 | ABC | 240 | 264 | 0% / 50% / 100% | 34.32 |
| PVD05 | Discrete | 83 | ABC | 300 | 330 | 0% / 50% / 100% | 42.9 |
| PVD06 | Discrete | 88 | A | 60 | 66 | 0% / 50% / 100% | 8.58 |
| PVD07 | Discrete | 90 | B | 60 | 66 | 0% / 50% / 100% | 8.58 |
| PVD08 | Discrete | 92 | C | 60 | 66 | 0% / 50% / 100% | 8.58 |

## 3. Energy Storage Systems (ESS)

Charging and discharging efficiencies are both 95%. State of charge (SOC) ranges over 10%–90%, initialized at 50%; terminal SOC evolves freely within energy bounds. The total energy span between SOC limits is 20838.4 kWh. Charging and discharging are mutually exclusive, sharing converter apparent capacity with reactive power.

| ID | Bus | Phases | Charge Max (kW) | Discharge Max (kW) | Converter S (kVA) | Energy Rating (kWh) | Initial E (kWh) | Q Limit (kvar) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| ESS01 | 18 | ABC | 1123 | 1123 | 1235.3 | 4492 | 2246 | 197.648 |
| ESS02 | 47 | ABC | 898 | 898 | 987.8 | 3592 | 1796 | 158.048 |
| ESS03 | 60 | ABC | 1123 | 1123 | 1235.3 | 4492 | 2246 | 197.648 |
| ESS04 | 76 | ABC | 1347 | 1347 | 1481.7 | 5388 | 2694 | 237.072 |
| ESS05 | 95 | ABC | 898 | 898 | 987.8 | 3592 | 1796 | 158.048 |
| ESS06 | 108 | ABC | 1123 | 1123 | 1235.3 | 4492 | 2246 | 197.648 |

## 4. On/Off Flexible Loads (FL)

When ON, each load consumes its rated active and reactive power; when OFF, both are zero. Operating windows are inclusive of endpoints, and required runtime slots obey minimum uninterrupted duration limits.

| ID | Bus | Phases | Rated P (kW) | Rated Q (kvar) | Initial State | Window | Total Slots | Min. Run Slots |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| FL01 | 25 | ABC | 60 | 18 | OFF | 8–22 | 4 | 2 |
| FL04 | 83 | ABC | 90 | 27 | OFF | 8–22 | 4 | 2 |
| FL07 | 150r | ABC | 2100 | 420 | OFF | 3–6 | 2 | 2 |

## 5. Switched Shunt Capacitor Banks

Bank counts start at 0; listed values are nominal per-phase reactive injections at 1 p.u. voltage (actual injection scales with squared phase voltage). Three-phase banks switch together, and each slot with a bank-count change counts as one action.

| ID | DSS Object | Bus | Phases | Step 0/1/2 Q/phase (kvar) | Init. Step | Max Step Change | Daily Action Budget |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CB83 | c83 | 83 | ABC | 0 / 100 / 200 | 1 | 1 | 6 |
| CB88 | c88a | 88 | A | 0 / 25 / 50 | 1 | 1 | 6 |
| CB90 | c90b | 90 | B | 0 / 25 / 50 | 1 | 1 | 6 |
| CB92 | c92c | 92 | C | 0 / 25 / 50 | 1 | 1 | 6 |

## 6. OLTC Voltage Regulators

The four feeder regulators expose seven control channels. Each channel allows at most 2 tap steps per hour and 10 actions per day over ±4 taps around the initial position intersected with physical limits. Bus 150r is the regulated downstream bus (not the slack bus).

| Channel | DSS Transformer | From → To Bus | Phases | Winding | Init. Tap | Ref. Ratio (p.u.) | Tap Step (p.u.) | Admissible Taps |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| creg1a | reg1a | 150 → 150r | ABC Gang | 2 | 6 | 1.0375 | 0.00625 | 2  to  10 |
| creg2a | reg2a | 9 → 9r | A | 2 | 0 | 1 | 0.00625 | -4  to  4 |
| creg3a | reg3a | 25 → 25r | A | 2 | 2 | 1.0125 | 0.00625 | -2  to  6 |
| creg3c | reg3c | 25 → 25r | C | 2 | 0 | 1 | 0.00625 | -4  to  4 |
| creg4a | reg4a | 160 → 160r | A | 2 | 10 | 1.0625 | 0.00625 | 6  to  14 |
| creg4b | reg4b | 160 → 160r | B | 2 | 4 | 1.025 | 0.00625 | 0  to  8 |
| creg4c | reg4c | 160 → 160r | C | 2 | 6 | 1.0375 | 0.00625 | 2  to  10 |

## 7. Base Loads (Native OpenDSS Objects)

Nominal nameplate values are scaled by peak factor 0.64 and the hourly load multiplier in Section 8. DSS models: 1 = constant power, 2 = constant impedance, 5 = constant current magnitude.

| Load ID | Bus.Terminal | Phases | Connection | DSS Model | Nominal kV | Nominal P (kW) | Nominal Q (kvar) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| s1a | 1.1 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s2b | 2.2 | 1 | Wye | 1 | 2.4 | 20 | 10 |
| s4c | 4.3 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s5c | 5.3 | 1 | Wye | 5 | 2.4 | 20 | 10 |
| s6c | 6.3 | 1 | Wye | 2 | 2.4 | 40 | 20 |
| s7a | 7.1 | 1 | Wye | 1 | 2.4 | 20 | 10 |
| s9a | 9.1 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s10a | 10.1 | 1 | Wye | 5 | 2.4 | 20 | 10 |
| s11a | 11.1 | 1 | Wye | 2 | 2.4 | 40 | 20 |
| s12b | 12.2 | 1 | Wye | 1 | 2.4 | 20 | 10 |
| s16c | 16.3 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s17c | 17.3 | 1 | Wye | 1 | 2.4 | 20 | 10 |
| s19a | 19.1 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s20a | 20.1 | 1 | Wye | 5 | 2.4 | 40 | 20 |
| s22b | 22.2 | 1 | Wye | 2 | 2.4 | 40 | 20 |
| s24c | 24.3 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s28a | 28.1 | 1 | Wye | 5 | 2.4 | 40 | 20 |
| s29a | 29.1 | 1 | Wye | 2 | 2.4 | 40 | 20 |
| s30c | 30.3 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s31c | 31.3 | 1 | Wye | 1 | 2.4 | 20 | 10 |
| s32c | 32.3 | 1 | Wye | 1 | 2.4 | 20 | 10 |
| s33a | 33.1 | 1 | Wye | 5 | 2.4 | 40 | 20 |
| s34c | 34.3 | 1 | Wye | 2 | 2.4 | 40 | 20 |
| s35a | 35.1.2 | 1 | Delta | 1 | 4.16 | 40 | 20 |
| s37a | 37.1 | 1 | Wye | 2 | 2.4 | 40 | 20 |
| s38b | 38.2 | 1 | Wye | 5 | 2.4 | 20 | 10 |
| s39b | 39.2 | 1 | Wye | 1 | 2.4 | 20 | 10 |
| s41c | 41.3 | 1 | Wye | 1 | 2.4 | 20 | 10 |
| s42a | 42.1 | 1 | Wye | 1 | 2.4 | 20 | 10 |
| s43b | 43.2 | 1 | Wye | 2 | 2.4 | 40 | 20 |
| s45a | 45.1 | 1 | Wye | 5 | 2.4 | 20 | 10 |
| s46a | 46.1 | 1 | Wye | 1 | 2.4 | 20 | 10 |
| s47 | 47 | 3 | Wye | 5 | 4.16 | 105 | 75 |
| s48 | 48 | 3 | Wye | 2 | 4.16 | 210 | 150 |
| s49a | 49.1 | 1 | Wye | 1 | 2.4 | 35 | 25 |
| s49b | 49.2 | 1 | Wye | 1 | 2.4 | 70 | 50 |
| s49c | 49.3 | 1 | Wye | 1 | 2.4 | 35 | 20 |
| s50c | 50.3 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s51a | 51.1 | 1 | Wye | 1 | 2.4 | 20 | 10 |
| s52a | 52.1 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s53a | 53.1 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s55a | 55.1 | 1 | Wye | 2 | 2.4 | 20 | 10 |
| s56b | 56.2 | 1 | Wye | 1 | 2.4 | 20 | 10 |
| s58b | 58.2 | 1 | Wye | 5 | 2.4 | 20 | 10 |
| s59b | 59.2 | 1 | Wye | 1 | 2.4 | 20 | 10 |
| s60a | 60.1 | 1 | Wye | 1 | 2.4 | 20 | 10 |
| s62c | 62.3 | 1 | Wye | 2 | 2.4 | 40 | 20 |
| s63a | 63.1 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s64b | 64.2 | 1 | Wye | 5 | 2.4 | 75 | 35 |
| s65a | 65.1.2 | 1 | Delta | 2 | 4.16 | 35 | 25 |
| s65b | 65.2.3 | 1 | Delta | 2 | 4.16 | 35 | 25 |
| s65c | 65.3.1 | 1 | Delta | 2 | 4.16 | 70 | 50 |
| s66c | 66.3 | 1 | Wye | 1 | 2.4 | 75 | 35 |
| s68a | 68.1 | 1 | Wye | 1 | 2.4 | 20 | 10 |
| s69a | 69.1 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s70a | 70.1 | 1 | Wye | 1 | 2.4 | 20 | 10 |
| s71a | 71.1 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s73c | 73.3 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s74c | 74.3 | 1 | Wye | 2 | 2.4 | 40 | 20 |
| s75c | 75.3 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s76a | 76.1.2 | 1 | Delta | 5 | 4.16 | 105 | 80 |
| s76b | 76.2.3 | 1 | Delta | 5 | 4.16 | 70 | 50 |
| s76c | 76.3.1 | 1 | Delta | 5 | 4.16 | 70 | 50 |
| s77b | 77.2 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s79a | 79.1 | 1 | Wye | 2 | 2.4 | 40 | 20 |
| s80b | 80.2 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s82a | 82.1 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s83c | 83.3 | 1 | Wye | 1 | 2.4 | 20 | 10 |
| s84c | 84.3 | 1 | Wye | 1 | 2.4 | 20 | 10 |
| s85c | 85.3 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s86b | 86.2 | 1 | Wye | 1 | 2.4 | 20 | 10 |
| s87b | 87.2 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s88a | 88.1 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s90b | 90.2 | 1 | Wye | 5 | 2.4 | 40 | 20 |
| s92c | 92.3 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s94a | 94.1 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s95b | 95.2 | 1 | Wye | 1 | 2.4 | 20 | 10 |
| s96b | 96.2 | 1 | Wye | 1 | 2.4 | 20 | 10 |
| s98a | 98.1 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s99b | 99.2 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s100c | 100.3 | 1 | Wye | 2 | 2.4 | 40 | 20 |
| s102c | 102.3 | 1 | Wye | 1 | 2.4 | 20 | 10 |
| s103c | 103.3 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s104c | 104.3 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s106b | 106.2 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s107b | 107.2 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s109a | 109.1 | 1 | Wye | 1 | 2.4 | 40 | 20 |
| s111a | 111.1 | 1 | Wye | 1 | 2.4 | 20 | 10 |
| s112a | 112.1 | 1 | Wye | 5 | 2.4 | 20 | 10 |
| s113a | 113.1 | 1 | Wye | 2 | 2.4 | 40 | 20 |
| s114a | 114.1 | 1 | Wye | 1 | 2.4 | 20 | 10 |

## 8. Hourly Load and PV Profiles

24 hourly periods starting at 00:00 (period 1). Effective load factor = 0.64 × daily curve multiplier; available PV active power = rated P × PV availability factor. Full per-device series are in `hourly_source_load.json`.

| Period | Load Curve Factor | Effective Load Factor | Total Base P (kW) | Total Base Q (kvar) | PV Avail. Factor |
| --- | --- | --- | --- | --- | --- |
| 1 | 0.72 | 0.4608 | 1608.192 | 884.736 | 0 |
| 2 | 0.69 | 0.4416 | 1541.184 | 847.872 | 0 |
| 3 | 0.66 | 0.4224 | 1474.176 | 811.008 | 0 |
| 4 | 0.65 | 0.416 | 1451.84 | 798.72 | 0 |
| 5 | 0.65 | 0.416 | 1451.84 | 798.72 | 0 |
| 6 | 0.68 | 0.4352 | 1518.848 | 835.584 | 0 |
| 7 | 0.73 | 0.4672 | 1630.528 | 897.024 | 0.03 |
| 8 | 0.8 | 0.512 | 1786.88 | 983.04 | 0.13 |
| 9 | 0.84 | 0.5376 | 1876.224 | 1032.192 | 0.32 |
| 10 | 0.85 | 0.544 | 1898.56 | 1044.48 | 0.54 |
| 11 | 0.84 | 0.5376 | 1876.224 | 1032.192 | 0.73 |
| 12 | 0.83 | 0.5312 | 1853.888 | 1019.904 | 0.89 |
| 13 | 0.82 | 0.5248 | 1831.552 | 1007.616 | 0.97 |
| 14 | 0.81 | 0.5184 | 1809.216 | 995.328 | 1 |
| 15 | 0.82 | 0.5248 | 1831.552 | 1007.616 | 0.92 |
| 16 | 0.85 | 0.544 | 1898.56 | 1044.48 | 0.77 |
| 17 | 0.9 | 0.576 | 2010.24 | 1105.92 | 0.56 |
| 18 | 0.96 | 0.6144 | 2144.256 | 1179.648 | 0.34 |
| 19 | 1 | 0.64 | 2233.6 | 1228.8 | 0.13 |
| 20 | 0.98 | 0.6272 | 2188.928 | 1204.224 | 0.02 |
| 21 | 0.94 | 0.6016 | 2099.584 | 1155.072 | 0 |
| 22 | 0.89 | 0.5696 | 1987.904 | 1093.632 | 0 |
| 23 | 0.82 | 0.5248 | 1831.552 | 1007.616 | 0 |
| 24 | 0.76 | 0.4864 | 1697.536 | 933.888 | 0 |

## 9. Gas Turbines (GT)

Each GT supports on/off commitment with technical active bounds, reactive and apparent-power limits, regular/start-up/shut-down ramping, and minimum up/down times.

| ID | Bus | Phases | Online P Range (kW) | S Rating (kVA) | Q Limit (kvar) | Up/Down Ramp (kW/h) | SU/SD Limit (kW) | Min Up/Down (h) | Init. State/Dur. |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| GT01 | 47 | ABC | 120–350 | 400 | 140 | 125/125 | 160/160 | 2/2 | OFF/2 |
| GT02 | 18 | ABC | 120–350 | 400 | 140 | 125/125 | 160/160 | 2/2 | OFF/2 |
| GT03 | 76 | ABC | 120–350 | 400 | 140 | 125/125 | 160/160 | 2/2 | OFF/2 |

## 10. Stress Variants Derived From the Main Case

Each stress variant inherits the feeder, network model, load/PV profiles, and unlisted device parameters from the main case. Only overridden parameters are listed below.

### Dent Variant (`pressure_main_dent.json`)

| Device | Bus | Phases | Overridden Parameters |
| --- | --- | --- | --- |
| PVD02 | 47 | ABC | Rated P (kW): 1746; S (kVA): 2042.82 |

### Split Variant (`pressure_main_split.json`)

| Device | Bus | Phases | Overridden Parameters |
| --- | --- | --- | --- |
| ESS01 | 18 | ABC | Charge max (kW): 168.45; Discharge max (kW): 168.45; Energy (kWh): 673.8; S (kVA): 185.295; Q limit (kvar): 29.6472 |
| ESS02 | 47 | ABC | Charge max (kW): 134.7; Discharge max (kW): 134.7; Energy (kWh): 538.8; S (kVA): 148.17; Q limit (kvar): 23.7072 |
| ESS03 | 60 | ABC | Charge max (kW): 168.45; Discharge max (kW): 168.45; Energy (kWh): 673.8; S (kVA): 185.295; Q limit (kvar): 29.6472 |
| ESS04 | 76 | ABC | Charge max (kW): 202.05; Discharge max (kW): 202.05; Energy (kWh): 808.2; S (kVA): 222.255; Q limit (kvar): 35.5608 |
| ESS05 | 95 | ABC | Charge max (kW): 134.7; Discharge max (kW): 134.7; Energy (kWh): 538.8; S (kVA): 148.17; Q limit (kvar): 23.7072 |
| ESS06 | 108 | ABC | Charge max (kW): 168.45; Discharge max (kW): 168.45; Energy (kWh): 673.8; S (kVA): 185.295; Q limit (kvar): 29.6472 |
| PVC01 | 18 | ABC | Rated P (kW): 32; S (kVA): 35; Q limit (kvar): 4.55 |
| PVC02 | 35 | ABC | Rated P (kW): 40; S (kVA): 43.5; Q limit (kvar): 5.655 |
| PVC03 | 51 | ABC | Rated P (kW): 47.5; S (kVA): 52.5; Q limit (kvar): 6.825 |
| PVC04 | 65 | ABC | Rated P (kW): 40; S (kVA): 43.5; Q limit (kvar): 5.655 |
| PVC05 | 76 | ABC | Rated P (kW): 63.5; S (kVA): 70; Q limit (kvar): 9.1 |
| PVC06 | 95 | ABC | Rated P (kW): 47.5; S (kVA): 52.5; Q limit (kvar): 6.825 |
| PVC07 | 105 | ABC | Rated P (kW): 40; S (kVA): 43.5; Q limit (kvar): 5.655 |
| PVC08 | 108 | ABC | Rated P (kW): 47.5; S (kVA): 52.5; Q limit (kvar): 6.825 |
| PVD02 | 47 | ABC | Rated P (kW): 1950; S (kVA): 2281.5; Q limit (kvar): 100 |

### Hole Variant v3 (`pressure_main_hole_v3.json`)

| Device | Bus | Phases | Overridden Parameters |
| --- | --- | --- | --- |
| ESS01 | 18 | ABC | Charge max (kW): 56.15; Discharge max (kW): 56.15; Energy (kWh): 224.6; S (kVA): 61.765; Q limit (kvar): 9.8824 |
| ESS02 | 47 | ABC | Charge max (kW): 600; Discharge max (kW): 600; S (kVA): 600; Energy (kWh): 7200; Q limit (kvar): 600 |
| ESS03 | 60 | ABC | Charge max (kW): 56.15; Discharge max (kW): 56.15; Energy (kWh): 224.6; S (kVA): 61.765; Q limit (kvar): 9.8824 |
| ESS04 | 76 | ABC | Charge max (kW): 67.35; Discharge max (kW): 67.35; Energy (kWh): 269.4; S (kVA): 74.085; Q limit (kvar): 11.8536 |
| ESS05 | 95 | ABC | Charge max (kW): 44.9; Discharge max (kW): 44.9; Energy (kWh): 179.6; S (kVA): 49.39; Q limit (kvar): 7.9024 |
| ESS06 | 108 | ABC | Charge max (kW): 56.15; Discharge max (kW): 56.15; Energy (kWh): 224.6; S (kVA): 61.765; Q limit (kvar): 9.8824 |
| PVC01 | 18 | ABC | Rated P (kW): 21.76; S (kVA): 23.8; Q limit (kvar): 3.094 |
| PVC02 | 35 | ABC | Rated P (kW): 27.2; S (kVA): 29.58; Q limit (kvar): 3.8454 |
| PVC03 | 51 | ABC | Rated P (kW): 32.3; S (kVA): 35.7; Q limit (kvar): 4.641 |
| PVC04 | 65 | ABC | Rated P (kW): 27.2; S (kVA): 29.58; Q limit (kvar): 3.8454 |
| PVC05 | 76 | ABC | Rated P (kW): 43.18; S (kVA): 47.6; Q limit (kvar): 6.188 |
| PVC06 | 95 | ABC | Rated P (kW): 32.3; S (kVA): 35.7; Q limit (kvar): 4.641 |
| PVC07 | 105 | ABC | Rated P (kW): 27.2; S (kVA): 29.58; Q limit (kvar): 3.8454 |
| PVC08 | 108 | ABC | Rated P (kW): 32.3; S (kVA): 35.7; Q limit (kvar): 4.641 |
| GT01 | 47 | ABC | Q limit (kvar): 10; Ramp up (kW/h): 45; Ramp down (kW/h): 45 |
| GT02 | 18 | ABC | Q limit (kvar): 10; Ramp up (kW/h): 45; Ramp down (kW/h): 45 |
| GT03 | 76 | ABC | Q limit (kvar): 10; Ramp up (kW/h): 45; Ramp down (kW/h): 45 |
| PVD01 | 25 | ABC | Rated P (kW): 622; S (kVA): 1250; Fixed Q/P ratio: 1.48 |
| PVD02 | 47 | ABC | Rated P (kW): 622; S (kVA): 1250; Fixed Q/P ratio: -1.48 |

Opposite-sign fixed Q/P ratios in Hole v3 are synthetic stress settings not used in the main case. Base loads, OLTCs, and capacitor banks remain unchanged.
