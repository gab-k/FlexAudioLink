# Hardware Notes

## ICs
- **SoC** nRF54LM20A-QGAA (QFN52; the DK uses the PAAA CSP, so DK pin numbers and P3 do not apply)
- **Codec** NAU88L21 (QFN32)
- **PMIC** nPM1300-QEAA
- **Battery protection** Q1/Q2 provide reverse-polarity protection. Use a single-cell Li-ion or LiPo pack with its own protection circuit; plan B (TP4056 + DW01A) is in git history (`Input_Charger_Power.kicad_sch`, commit 99d6249)
- **Order codes** every part with an MPN has hidden `LCSC` and `Mouser` fields (Mouser: verified number, or "not verified" / "not stocked"); alternates carry their codes in `Alt MPN` / `Alt MPN 2`. Supply risks as of 2026-12-19: nRF54LM20A-QGAA (LCSC 0; Mouser 0, 688 of -R7 and 934 of -R expected 2027-01-20), nPM1300-QEAA-R7 (LCSC 3; Mouser 79 in stock, 9000 on order, -R 35980 on order), JST S2B-PH (LCSC 0, Mouser in stock). Nordic -R7 / -R = same chip on a 7 inch / 13 inch reel; Mouser cuts tape from either. Chinese-only parts carry a western alternate in the `Mouser` field (J1: GCT USB4105-GF-A on the widened dual footprint; J301: Same Sky SJ2-35894D-SMT-TR on the shared PJ-342 footprint)

---

## Passive BOM review

The passive sourcing review covers all 90 fitted capacitors, resistors, inductors, ferrite beads and crystals on the default board. It lists 35 unique parts, checked 2026-12-20. The schematic holds the selected MPN, order codes, datasheet and `JLCPCB Class`. Confirm inventory and pricing at order time.

- All 35 selected codes showed LCSC stock. At the first published USD price tier per part, the fitted quantities cost about $2.01 per board before order minimums, assembly, shipping and taxes. The smallest stock margin was [C96446](https://www.lcsc.com/product-detail/C96446.html) with 1,980 pieces for ten per board. JLCPCB and LCSC report separate stock figures.
- JLCPCB listed 2 Basic codes (14 placements) and 33 Extended codes (76 placements). The selected BOM excludes alternative Basic parts. Check stock in the intended channel. Some Basic codes had JLCPCB stock but zero LCSC stock. The [0201 packages require Standard PCBA](https://jlcpcb.com/blog/reduce-pcb-assembly-cost-prototype), where [feeder loading applies to both classes](https://jlcpcb.com/help/article/pcb-assembly-price).
- Mouser codes identify catalog listings. Stock at Mouser may differ. C102–C104 use [CCTC C18164586](https://www.lcsc.com/product-detail/C18164586.html) for availability (100 nF, 16 V X7R, 0201). The matching Murata option [C668346](https://www.lcsc.com/product-detail/C668346.html) had only 120 pieces at LCSC. For these capacitors and Y101, the Mouser alternatives are different parts. For Y102 the Mouser codes are packaging variants.
- C114 and C115 remain unpopulated until antenna tuning. R7–R9 use the same jumper as R3/R6 and are excluded from default quantities. See [J2 assembly options](#j2-assembly-options).

Default two-pin build, excluding DNP parts R7–R9 and C114–C115. Counts group by nominal value and package. Voltage, dielectric, tolerance and current requirements can split one group into multiple order codes.

| Capacitor | 0201 | 0402 | 0603 | Total |
| --- | ---: | ---: | ---: | ---: |
| 1.5 pF | 2 | — | — | 2 |
| 2.0 pF | 1 | — | — | 1 |
| 1 nF | — | 2 | — | 2 |
| 10 nF | — | 2 | — | 2 |
| 100 nF | 3 | 10 | — | 13 |
| 1 µF | — | 4 | — | 4 |
| 2.2 µF | 4 | 4 | — | 8 |
| 4.7 µF | — | 1 | 8 | 9 |
| 10 µF | — | 1 | 10 | 11 |
| **Total** | **10** | **24** | **18** | **52** |

| Resistor | 0201 | 0402 | 0603 | Total |
| --- | ---: | ---: | ---: | ---: |
| 0 Ω | 2 | 2 | — | 4 |
| 2.2 Ω | — | — | 1 | 1 |
| 33 Ω | — | 7 | — | 7 |
| 200 Ω | 1 | 1 | — | 2 |
| 2 kΩ | — | 1 | — | 1 |
| 4.7 kΩ | — | 3 | — | 3 |
| 10 kΩ | — | 4 | — | 4 |
| 33 kΩ | — | 2 | — | 2 |
| 47 kΩ | — | 2 | — | 2 |
| 100 kΩ | — | 2 | — | 2 |
| 1 MΩ | — | 1 | — | 1 |
| **Total** | **3** | **25** | **1** | **29** |

Group the purchasing BOM by MPN, value, package, tolerance, voltage and dielectric.

| Positions | Common part | Selection |
| --- | --- | --- |
| R1, R4 | [Yageo RC0402FR-0747KL](https://www.lcsc.com/product-detail/C93943.html) | 47 kΩ, 1% |
| R2, R105, R106 | [Yageo RC0402FR-074K7L](https://www.lcsc.com/product-detail/C105871.html) | 4.7 kΩ, 1% |
| All ten 100 nF 0402 positions | [Samsung CL05B104KA5NNNC](https://product.samsungsem.com/mlcc/CL05B104KA5NNN.do) | 25 V X7R, ±10%, about 92 nF typical at 5 V |
| C2–C4, C7–C9, C11, C16, C301, C316 | [Samsung CL10A106MA8NRNC](https://product.samsungsem.com/mlcc/CL10A106MA8NRN.do) | 10 µF 0603, 25 V X5R, ±20%. [LCSC C96446](https://www.lcsc.com/product-detail/C96446.html), Mouser 187-CL10A106MA8NRNC. C2–C4 accepted for prototype layout. Production qualification pending. |

All nonzero 0402 resistors use 1% tolerance. Keep the low-resistance battery links separate from the 0201 RF links. Retain the MCU decoupling packages, the 25 V VBUS requirement at C1 and the low-leakage X7R requirement at C309.

## Power Rails
| Rail | Source | Voltage | Load |
|---|---|---|---|
| VSYS | nPM1300 power path (VBUS or VBAT) | 3.0–5.0 V | nPM1300 PVDD, LDO1 input, status LEDs |
| +1V8 (BUCK1, VOUT1) | VSYS | 1.8 V (VSET1 47k) | nRF VDD, codec VDDB, nPM1300 VDDIO, I2C pull-ups |
| VDDA_1V8 (BUCK2, VOUT2) | VSYS | 1.8 V (VSET2 4k7) | codec VDDA only (analog + headphone charge pump) |
| VDDMIC_3V3 (LDO1) | VSYS | 3.3 V (set by firmware) | codec VDDMIC and U302–U304 |

- VDDA needs a buck, not an LDO: the headphone amp runs from VDDA (~60 mA+ at full scale into 32 ohm), LDOs are 50 mA max.
- Keep BUCK2 at **1.8 V**. The codec VDDA operating limit is 1.98 V and its absolute maximum is 2.2 V.
- Force BUCK2 into PWM mode during audio playback or capture to reduce ripple. Return to automatic mode when idle. For GPIO control, select the input with `BUCKPWMCTRL`.
- LDO1 starts disabled. Enable it at 3.3 V for VDDMIC (3.0–3.6 V). As VSYS falls, LDO1 loses regulation and its output follows VSYS minus the dropout voltage. Nordic specifies **25 mV typical** at 50 mA with a 3.3 V setpoint.

### Battery shutdown and VDDMIC margin
- The remaining capacity near cutoff depends on the pack, temperature and load. Check the discharge curve for the selected pack.
- Shut down at **3.2–3.3 V** under load using the nPM1300 VBAT reading or fuel gauge.
- Set **VSYSPOF to about 3.1 V** in `POFCONFIG` (default 2.7 V, range 2.5–3.4 V). Check that the threshold exceeds the pack protection cutoff and that VSYS is already above the new threshold before applying it to avoid a reset.
- At 3.1 V on VSYS, the nominal margin above the 3.0 V VDDMIC minimum is 100 mV before dropout. Verify VDDMIC at the codec under peak load and across temperature. Allow for threshold tolerance, wiring losses and transients when choosing the final shutdown voltage.
- Codec has no power-sequencing requirement (wait 1 ms after VDDA before I2C, 1 ms after I2C setup before I2S clocks).

---

## Probe access

TP2–TP9 are optional 1 mm exposed copper pads without paste. Keep them accessible for bring-up and omit individual pads if layout space is tight. Probe NTC at R3 pad 1.

| Pad | Net | Measurement |
|---|---|---|
| TP2 | GND | Probe reference |
| TP3 | VBAT | PMIC side of the battery protection circuit |
| TP4 | VSYS | System supply |
| TP5 | +1V8 | BUCK1 digital rail |
| TP6 | VDDA_1V8 | BUCK2 codec rail |
| TP7 | VDDMIC_3V3 | LDO1 microphone and audio switches |
| TP8 | I2C_SDA | Bus data |
| TP9 | I2C_SCL | Bus clock |

## nRF54LM20A — Schematic Reminders
Source: **nRF54LM20B-QGAA reference package** (4L config 1, rev 1.0, 2026-11-17, `temp/nrf54lm20b-qgaa_reference_package_2026-11-17`). Same QFN52 (QGAA) and pinout as the LM20A (the B only adds the Axon NPU); A and B share one datasheet, so this reference applies as-is (U2 stays nRF54LM20A). The DK (PCA10184) uses the CSP, so its values do not apply.
- VDD: **10µF 0402** (X6S 6.3 V) + **100nF 0201** at each VDD pin (6, 42, 51)
- DC-DC: DCC → **L101 4.7µH 0603** (≥120 mA, ≤0.65 Ω) → DECD, **C107 2.2µF 0201** — Murata LQM18PN4R7MFRL (LCSC C114862; 620 mA, 550 mΩ)
- DECD → **FB101** → DECA, **C108 2.2µF 0201**. FB101: **Murata BLM03AG121SN1D** (LCSC C97850), alt **TDK MMZ0603S121CT000** (LCSC C76801); reference spec 120 Ω @ 100 MHz, ≥200 mA, ≤500 mΩ DCR, 0201
- DECRF tied to **DECA**, own **C109 2.2µF 0201** (no FB2 / L5 ∥ C8 as on the DK). C107–C109 use [Murata GRM033C80G225ME01D](https://pim.murata.com/asset/pim4/ceramicCapacitorSMD/GRM033C80G225ME01-01A-EN_PDF_CERAMICCAPACITORSMD) (4 V X6S, ±20%, 0201). The DK’s GRM033D80E225ME47D (2.5 V X6T) was out of stock at LCSC and JLCPCB. Confirm effective capacitance and regulator behavior on the prototype before production.
- DECUSB: **C106 2.2µF 0201** (X5R 10 V); VBUS pin: **C105 4.7µF 0402** (X5R 10 V)
- USB VBUS: from connector VBUS via **R101 2R2 0603** (not nPM1300 VBUSOUT); ESD on D+/D− (DK: PRTR5V0U2F + CMC DLM0NSM900HY2D; this design: Nexperia PRTR5V0U2X,215 (LCSC C12333), alt ElecSuper PRTR5V0U2AX-ES (LCSC C19170897, same SOT-143 pinout, 1.0 pF typ); no CMC)
  - D101 uses pin 1 for GND, pin 2 for D+, pin 3 for D− and pin 4 for connector VBUS. Place D101 at J1.
- TXRTUNE: **R102 200R 1% 0201** to VSS
- Antenna: **AE101 on-board MIFA** (TI SWRA117D, `RF_Antenna:Texas_SWRA117D_2.4GHz_Left`, 15.5 × 6 mm, pad 2 = ground via). RF_FEED → **R103 0R** (test break) → **J102 U.FL** test port (DNP) → pi match **C114 (DNP) / R104 0R / C115 (DNP)** → MIFA
  - Tuning (once per enclosure, dongle and headset separately): remove R103, fit J102, calibrate VNA (open/short/load + port extension), board in its enclosure (battery in, worn/plugged in as in use, ferrites on the VNA cable), measure S11, fit 1–2 parts (0201 C or L) for S11 < −10 dB over 2.400–2.4835 GHz, refit R103, remove J102
- SWD: **J101 Tag-Connect TC2030-NL** pads (no part fitted): 1 VTref (+1V8), 2 SWDIO, 3 nRESET, 4 SWCLK, 5 GND, 6 SWO n/c. Cable TC2030-CTX-NL to J-Link. Needed for first flash, recovery and RTT; updates can go via USB (MCUboot) later
- Configure the internal crystal load capacitors in firmware for Y101 and Y102.
- 32 MHz XO (Y101): 2016 4-pin, CL 8 pF. nRF limit at CL 8 pF is ESR ≈ 100–130 Ω (DS fig. 17), so the 1612 YXC XL4EL89CKI (150 Ω max) is out. Fitted: **YXC XL7EL89CKI-111YLC-32M** (LCSC C2965582, 80 Ω); alt **Murata XRCGB32M000F2P01R0** (LCSC C1985928, 100 Ω max: at the limit, typical ESR is lower; NDK NX2016SA-32MHZ-EXS00A, 60 Ω, has more margin). Epson X1E0002510059 (1612, 100 Ω) is borderline
- 32.768 kHz XO (Y102): 2012, CL 9 pF, **Epson X1A0000610008** (FC-12M, LCSC C96341, 90 kΩ ≤ 100 kΩ). Optional (LFRC works for BLE ±500 ppm), fitted because it is cheap and saves LFRC calibration current. Load caps internal
  - [Epson FC-12M ordering guide, sections 2 and 5](https://download.epsondevice.com/td/pdf/td_xtal_32khz/FC-12M_X1A0000610008_en.pdf) specifies 9 pF for X1A0000610008xx. The suffix selects packaging. Mouser 732-32.7680KA-AC0 corresponds to X1A000061000814 (1,000 per reel) and 732-32.7680KA-AC3 to X1A000061000812 (250 per reel). Check the full Epson code when ordering because Mouser also lists a conflicting 12.5 pF attribute.
- RF match (ANT → RF_FEED, 50 Ω after C113): **L103 2.7nH** (LQP03HQ2N7B02) → **C111 1.5pF** shunt → **L104 2.0nH** (LQP03HQ2N0B02) → **C112 2.0pF** shunt → **L105 2.0nH** → **C113 1.5pF** shunt. Caps Murata GJM03 C0G ±0.05 pF: C111/C113 **GJM0335C1E1R5WB01D**, C112 **GJM0335C1E2R0WB01D**.
  - Simulated with Murata .s2p data (`temp/rf/nordic_net.py`): ANT pin sees ~35–45 + j40–47 Ω, loss ~0.3 dB. 3rd-harmonic notch = C112 self-resonance (~7.35 GHz) → do not substitute RF parts. 2nd-harmonic notch = C111 + its ground trace to pin 35 (~0.5 nH, ~−60 dB) → copy that geometry. 50 Ω point = RF_FEED

## nRF54LM20A — GPIO Map (QFN52)
QFN52 only has P0.03–09, P1.00–09/15/16/18–21/24/29–31, P2.00–05. TDM and TWIM2x are in the PERI domain → P1.
Clock-capable (/CK) P1 pins on QFN52: P1.03, P1.04, P1.07, P1.18, P1.24.

| Pin | Net | Peer |
|---|---|---|
| P1.03/CK | I2S_MCLK | codec MCLK (TDM MCK) |
| P1.04/CK | I2S_BCLK | codec BCLK (TDM SCK) |
| P1.05 | I2S_FS | codec FS |
| P1.06 | I2S_DACIN | codec DACIN (TDM SDOUT) |
| P1.07/CK | I2S_ADCOUT | codec ADCOUT (TDM SDIN) |
| P1.16 | I2C_SDA | nPM1300 0x6B, NAU88L21 0x1B |
| P1.18/CK | I2C_SCL | TWIM SCL must be on a clock pin (datasheet v1.0, table 79); P1.15 is unused |
| P1.29 | PMIC_INT | nPM1300 GPIO0 |
| P1.30 | PMIC_GPIO1 | nPM1300 GPIO1 |
| P1.31 | PMIC_GPIO2 | nPM1300 GPIO2 |
| P1.00 | CODEC_IRQ | codec IRQ |
| P1.08 | AUDIO_MODE | U302–U304 high = headset, low = line-in (pull-down) |
| P1.20/P1.21 | XL1/XL2 | 32.768 kHz crystal |

Firmware: the DK overlay (P1.10–14 TDM, P3.11/12 I2C) does not fit QFN52; the custom board needs its own overlay/board files.

## nRF54LM20A — Layout Reminders
- Copy the reference layout (`.PcbDoc`/Gerbers in the package) around U2 and the RF match
- RF matching as close as possible to ANT pin
- MIFA: copy SWRA117D geometry exactly; no copper on any layer under/around the antenna area, at a board edge, away from battery/jack/USB. Pi match + J102 pads right at the feed, 50 Ω coplanar line from C113
- C111 ground ONLY to pin 35 (VSS_PA) on the top layer; pin 35 ONLY to the EP under the IC
- Stackup: **JLCPCB JLC04161H-3313**, 4 layers, 1.6 mm, impedance control on. Nordic requires top-to-L2 dielectric ≤ 100 µm (reference: 100 µm)
  - L1 35 µm (1 oz) / 3313 prepreg **99.4 µm, εr 4.1** / L2 15.2 µm (0.5 oz) / core 1.265 mm (εr 4.6) / L3 / 3313 99.4 µm / L4 35 µm
  - L2 = solid GND under the nRF and the whole RF section; L3 = power/signals
  - Alternative: JLC04161H-1080 (76.4 µm, εr 3.91) also meets the rule; all other JLC 1.6 mm 4-layer stackups (incl. the default 7628, 210 µm) do not
- 50 Ω RF line (C113 → pi match → MIFA) on L1, referenced to L2: microstrip ~0.16 mm, or coplanar with ground ~0.15–0.16 mm width / 0.15 mm gaps with ground vias every ~1 mm along both sides (preferred). Estimates from formulas: confirm in JLC's impedance calculator (includes solder mask, ~1–2 Ω lower)
- DECA/DECD/DCC passives same side as IC, short traces
- P2 is high-speed port — follow Nordic high-speed routing rules

---

## NAU88L21 — Schematic Reminders (CODEC sheet, DS Rev 2.8 §11 + fig. 5)
- VDDA (pins 6/21/32): VDDA_1V8 from BUCK2 (abs max 2.2 V). 10µ at pin 6, 4.7µ+100n at pin 32, 100n at pin 21
- VDDB: +1V8 (BUCK1), 4.7µ+100n. VDDMIC: VDDMIC_3V3 (LDO1), 4.7µ+100n
- VREF: **4.7µF** low-leakage to VSSA
- Charge pump: **C310–C312, 2.2 µF each**, X5R or X7R rated for at least 6.3 V. C310 bridges CPCA and CPCB. C311 and C312 return CPOUTP and CPOUTN to VSSCP.
- Headphone: HPOUTL/R ground-centred, to the jack through U302 and U304. Each output has a 33 Ω + 10 nF Zobel network on the codec side of the switch.

### J301 audio jack

J301 uses the CTIA contact order. The normally closed tip switch connects to JKDET through R309 (10 kΩ) with C315 (1 nF) to ground. OMTP plugs swap the ground and microphone contacts.

| Source | Part | Order codes | Manufacturer terminals in footprint pad order 1–6 |
|---|---|---|---|
| Primary | [Shou Han PJ-342](https://datasheet.lcsc.com/datasheet/pdf/bcc8dec0db9ef8189a202e7c1231bfc0.pdf) | LCSC C668606 | 5, 2, 6, 3, 7, 4 |
| Alternate | [Same Sky SJ2-35894D-SMT-TR](https://www.sameskydevices.com/product/resource/sj2-3589x-smt.pdf) | LCSC C4991838, Mouser 490-SJ2-35894DSMT-TR, DigiKey 2223-SJ2-35894D-SMT-TRCT-ND | 1, 4, 3, 2, 11, 10 |
| Alternate | [Hanxia HX PJ-342](https://datasheet.lcsc.com/datasheet/pdf/575f4e4a87eeeb7d4bdd832904ec9b34.pdf) | LCSC C5184835 | 1, 2, 3, 4, 5, 6 |

- The shared `Jack_3.5mm_PJ-342_SJ2-3589x` footprint numbers pads by position. Pads 1–6 are sleeve, ring 2, ring 1, tip, ring switch (unused) and tip switch. The older G-Switch PJ-342C has a different footprint.
- The rectangular pads cover the three nominal land patterns. Pad 6 extends inward to accommodate Shou Han’s 2.6 mm tip-switch land. The two 1.5 mm non-plated holes are 2.4 mm and 9.4 mm behind the body front. Same Sky and Hanxia specify 1.4 mm holes, so allow for extra play during assembly.
- For enclosure clearance, the body front is at local y = −6 mm and the nose projects another 2 mm. [Same Sky CAD model](https://www.sameskydevices.com/product/resource/3dmodel/sj2-35894d-smt-tr)

- JACK_GND: jack ground contact, HPFB sense and MICL− reference; tied to GND at the jack via NT301
- Mic: MICBIAS → R310 (200 Ω) → R311 (2 kΩ) → MIC. C316 (10 µF) bypasses the junction to GND. C320 (1 nF) connects MIC to GND. R312 (100 kΩ) feeds MICDET from MIC, with C317 (100 nF) from MICDET to GND. Disable the internal 2 kΩ resistor. MICL− 4.7µ to JACK_GND; MICL+ from U303 (mic via 4.7µ, or line L)

### Audio routing

Fit three [TI TMUX2819DSGR](https://www.ti.com/lit/ds/symlink/tmux2819.pdf) SPDT switches (LCSC C53283915, Mouser 595-TMUX2819DSGR). The [TMUX4819DSGR](https://www.ti.com/lit/ds/symlink/tmux4819.pdf) ([LCSC C53283917](https://www.lcsc.com/product-detail/C53283917.html)) is a pin-compatible alternate. Both use the DSG0008A 2 × 2 mm WSON footprint with an exposed ground pad.

| Switch | Common D (6) | Line-in · SEL low · SA (1) | Headset · SEL high · SB (5) |
|---|---|---|---|
| U302 | Jack tip | LINE_L | HPOUTL |
| U303 | MICL+ | LINE_L through R315 and C322 | Microphone through C318 |
| U304 | Jack ring 1 | LINE_R | HPOUTR |

- P1.08 drives all three SEL inputs (pin 7) at 1.8 V. R317 pulls AUDIO_MODE low at reset. The right line input reaches MICR+ through R316 and C323. C319 and C321 reference the negative inputs to JACK_GND.
- Enable LDO1 at 3.3 V in both modes. Keep MICBIAS off for line-in. VDD (8) and EN (3) connect directly to VDDMIC_3V3. Place one 100 nF capacitor at each switch (C324 for U302, C325 for U303 and C326 for U304). Ground pin 4, exposed pad 9 and the internally unconnected pin 2 per TI guidance.
- With VDD at 0 V the analog paths are high impedance. The TMUX2819 supports ±5.5 V on the switch path and the TMUX4819 supports ±15 V. A 2 Vrms sine wave peaks at ±2.83 V, within both switch ranges. The codec input has a separate swing limit.
- R315 and R316 (33 kΩ) form a divider with the [NAU88L21](https://www.nuvoton.com/export/resource-files/en-us--DS_NAU88L21_DataSheet_EN_Rev3.7.pdf) nominal 12 kΩ input. For a low-impedance 2 Vrms source, each driven input sees about 2 × 12 / (33 + 12) = 0.53 Vrms (0.75 V peak) in the passband. This leaves about 0.15 V to either rail at 0.9 V bias on 1.8 V VDDA. Verify clipping and THD on both channels at 2 Vrms with the PGA initially at 0 dB. Raise gain for quieter sources as needed. The PGA can recover the extra 6.2 dB attenuation versus 10 kΩ, but it also amplifies input noise.
- R313 and R314 return the tip and ring 1 to JACK_GND through 10 kΩ. R313 holds the tip near ground for jack detection in line-in mode.

### Codec configuration

- MICBIAS level: VDDA to ~2.4 V (not 1.53×VDDA = 2.75 V), so the bias keeps headroom when VDDMIC sags to ~3.0 V at low battery
- I²S uses **33 Ω series resistors R301–R305** for edge damping. Place each resistor close to its driver.
  - Place R301 (MCLK) and R304 (DACIN) at the nRF and R305 (ADCOUT) at the codec.
  - Place R302 (BCLK) and R303 (FS) at the clock master.
  - Check ringing and timing at the receiving pins during bring-up. Fit 0 Ω if bypassing a resistor. Leaving it unpopulated opens the signal path.
- I²C uses SDIO/SCLK on the shared bus.
- GPIO1/CSB: 10k to GND → I2C address 0x1B (high = 0x54). IRQ: push-pull, internal pull configurable

---

## Audio jack ESD protection

D301 protects the tip (JACK_T), D302 protects ring 1 (JACK_R) and D303 protects the microphone sleeve (MIC). All three use 5 V bidirectional TVS diodes in the KiCad `Diode_SMD:D_SOD-882` footprint.

- Fit [ElecSuper TPD1E10B06DPYR-ES](https://datasheet.lcsc.com/datasheet/pdf/0dab9dd5daa4d9d7654d6e922fec35a1.pdf?productCode=C5199245) (LCSC C5199245, 15 pF typical). The alternate is [Nexperia PESD5V0S1BL,315](https://assets.nexperia.com/documents/data-sheet/PESD5V0S1BL.pdf) (LCSC C84374, Mouser 771-PESD5V0S1BL315, 35 pF typical).
- Place all three at J301. Route each contact to its TVS pad before continuing to the audio circuitry. Give each diode a short, direct via to the GND plane. Keep these discharge paths separate from JACK_GND and the HPFB and microphone sense traces.

## Audio jack and input checks

- [ ] On first samples of each J301 source, check post fit, solder joints and plug clearance. Confirm CTIA continuity and verify that pads 6 and 4 are connected with no plug and open on insertion.
- [ ] Check jack detection in both audio modes. With the JKDET pull-up to VDDA enabled and no plug, the closed tip switch connects JKDET through R309 to the tip, which R313 pulls toward JACK_GND. Insertion opens the switch and JKDET should rise. Configure the detection polarity and interrupt edge accordingly.
- [ ] Verify ESD immunity at J301 on the assembled board in both audio modes. Check audio and jack detection after testing.
- [ ] With the board off, check VDDMIC_3V3 and VDDA for back-powering from a line source during insertion and with the plug seated. The TN contact can connect the tip to JKDET through R309 during insertion, bypassing the audio switches.

---

## nPM1300 — Schematic Reminders
Based on the [nPM1300 reference circuits](https://docs.nordicsemi.com/r/bundle/ps_npm1300/page/chapters/hw_layout/ref_circuitry/frontpage.html), PS v1.4, Configuration 1 with the unused second LDO terminated as in Configuration 2.

- Keep LOADSW2/LDO2 disabled. U1 pins 30 and 31 both connect to GND per Figure 58 (QFN, p. 158). The ERC exception covers only the resulting conflict between pin 31 and the GND power flag. C10 and C12 are removed. Retain C14 (1 µF) even without a load on [VBUSOUT](https://docs.nordicsemi.com/r/bundle/ps_npm1300/page/vbusin.html-unique_35881163).
- Place C11 and C16 in parallel at U1 pin 29. [Nordic recommends two 10 µF capacitors](https://docs.nordicsemi.com/r/bundle/nwp_050/page/wp/nwp_050/ldo_output_capacitor.html) with ≥6 µF effective total. At 3.3 V the [Samsung 25 V part](https://product.samsungsem.com/mlcc/CL10A106MA8NRN.do) gives about 6.6 µF each, or 13.2 µF typical locally. Keep C307 at the codec. Verify output stability and startup droop at the intended load.
- **Prototype decision** — retain Samsung CL10A106MA8NRNC for C2–C4. Place C2 and C3 close to [PVDD](https://docs.nordicsemi.com/r/bundle/nwp_050/page/wp/nwp_050/buck_input_capacitor.html) with short returns to PVSS1 and PVSS2 respectively. Place C4 close to [VSYS](https://docs.nordicsemi.com/r/bundle/nwp_050/page/wp/nwp_050/vsys_output_capacitor.html). Each needs ≥4 µF effective. Samsung’s typical curve gives 4.72 µF at 5 V and 4.30 µF at 5.5 V (25 °C, 1 kHz, 1 V AC). The ±20% tolerance leaves worst-case compliance unconfirmed.
  - During bring-up, check ripple and EMI at maximum USB voltage and load. Before production, confirm the minimum effective capacitance across bias, ripple, temperature and aging using manufacturer data or qualification testing. Revisit the package if needed.
- Select **2.2 µH** for L1 and L2 per nPM1300 PS v1.4 Table 30. Use tolerance ≤ 20%, DCR ≤ 400 mΩ, saturation current > 350 mA and rated current > 200 mA. C7 and C8 each need ≥ 4 µF effective capacitance and ESR ≤ 50 mΩ (10 µF nominal, 0603).
  - For C7 and C8 the [CL10A106MA8NRNC](https://product.samsungsem.com/mlcc/CL10A106MA8NRN.do) typical DC bias curve gives about 8.7 µF at 1.8 V (25 °C, 1 kHz, 1 V AC). The zero-bias resistance curve gives about 8.6 mΩ near 3.6 MHz. Verify at operating ripple and temperature and recheck any substitutions.
  - Load estimate: BUCK1 < ~30 mA (nRF + codec VDDB), BUCK2 ≤ ~100 mA peaks (headphones, class-G). Parts sized to the Nordic spec anyway (start-up/current-limit peaks): **Murata DFE201610E-2R2M=P2** (LCSC C337891, Isat 2.4 A, 140 mΩ, 0806); alt **TDK MLP2016V2R2MT0S1** (LCSC C307746, 1 A, 170 mΩ)
- VSET1: **47k 1%** → BUCK1 1.8 V at startup
- VSET2: **4k7 1%** → BUCK2 1.8 V at startup (never floating)
- VBUS: 4.7 µF (25 V: VBUS is 22 V tolerant) + 100 nF. VBUSOUT: 1 µF. VSYS/PVDD: 3× 10 µF + 1 µF, two of the 10 µF return to PVSS1/PVSS2 (buck input loop, as on the DK). VBAT: 2.2 µF. VDDIO: 100 nF. LDO1 has 10 µF at its input and 2× 10 µF at its output
- CC1/CC2 straight to USB-C (internal 5.1k Rd, no external resistors)
- USB-C J1: **DEALON USB-TYPE-C-018** (LCSC C2927038, 16-pin, HRO TYPE-C-31-M-12 footprint). Project footprint copy `USB_C_Receptacle_HRO_TYPE-C-31-M-12_S1` (all four shell pads use `SH` to match J1’s grounded shield pin). SBU pads unused. The footprint is widened to also take **GCT USB4105-GF-A** (Mouser 640-USB4105-GF-A): signal pads stretched 0.2 mm at each end, rear shell slots 1.2 → 1.45 mm; pegs and shell positions were already identical
- VBUSOUT: OV/UV-protected VBUS for host sensing only (7.5 Ω); on the nRF54LM20-DK it only has a 1 µF cap. The nRF VBUS pin is fed from connector VBUS via R 2R2 (DK: VBUS:nRF → 2R2 → VBUS_5V0 → K7). D+/D− go to the nRF, not the PMIC
- J2 accepts either a two-pin or three-pin [JST PH side-entry SMT header](https://www.jst-mfg.com/product/pdf/eng/ePH.pdf). Pin 1 is always VBAT_CONN (+). See [J2 assembly options](#j2-assembly-options) before fitting the header or connecting a pack.
- Reverse polarity: **ADI AN-171 Fig 7** (charger-safe; plain gate-to-GND P-FET fails because the charger turns it on with a reversed pack: "the battery charger becomes a battery discharger", Q1 then burns I_CHG x (Vth + Vbat))
  - **Q1 AO3401A** = MP2 pass FET: drain to J2 +, source to VBAT. Correct pack: fully on (~85 mΩ at 2.5 V, ~17 mV at 200 mA), conducts both ways. Alt **Diotec MMFTP3401** (30 V, ±12 V, Vgs(th) 0.7–1.3 V, 90 mΩ at 2.5 V; LCSC C3280186, Mouser), alt 2 Diodes DMG2305UX-7 (LCSC C150470, Mouser 621-DMG2305UX-7, ±8 V: fine for Q1 only)
  - **Q2 AO3401A** = MP1 detector: source to VBAT, gate to J2 + (net VBAT_CONN), drain to Q1 gate. Reversed pack pulls its gate negative, it shorts Q1 G-S, Q1 stays off with or without charger. Sees 2x Vbat on G-S: needs Vgs ≥ ±12 V, so **DMG2305UX is NOT allowed here**; alt Diotec MMFTP3401
  - **R4 47 kΩ** pulls Q1’s gate to GND faster and reduces sensitivity to leakage compared with 1 MΩ. **R5 1 MΩ** across Q1 biases Q2 off without a pack. With Q1 on, R5 sees only the small voltage drop across Q1. With VBAT at +4.2 V and J2 pin 1 at −4.2 V, R5 passes 8.4 µA and R4 draws about 89 µA through Q2.
  - With USB off and a reversed 4.2 V pack, Q2 connects R4 to VBAT. The ideal DC divider gives VBAT ≈ −4.2 V × R4 / (R4 + R5) = −0.19 V. Equal values (including the 100 kΩ pair in [AN-171 Fig. 7](https://www.analog.com/en/resources/app-notes/2020/06/01/07/09/an-171.html)) give −2.1 V. The nominal margin to the [nPM1300 absolute minimum](https://docs.nordicsemi.com/r/bundle/ps_npm1300/page/chapters/abs_max_ratings/doc/abs_max_ratings.html) of −0.3 V is only 0.11 V. This estimate ignores leakage, clamps and transients.
  - A lower-voltage pack inserted while the charger is already regulating at constant voltage can turn Q2 on before C6 discharges and leave Q1 off. Test whether disabling the charger, letting VBAT fall and re-enabling it restores charging on the nPM1300.
  - Verify steady-state VBAT across temperature and scope the dip during reversed insertion with a current-limited battery simulator. AN-171 Fig. 11 shows a dip on a different charger. Never reverse a live LiPo for testing.
- By default the nPM1300 inhibits charge startup below VBATLOW (2.1 V typical). A pack reading 0 V at its terminals may have an open protection circuit. Do not rely on the board to recover it.
- R3 (0 Ω) grounds the PMIC NTC input only for packs without a thermistor.
- SHPHLD is open with an internal 30–80 kΩ pull-up. With no button fitted, applying USB VBUS wakes the board from Ship or Hibernate. Hibernate can also wake automatically using the [nPM1300 wake-up timer](https://docs.nordicsemi.com/r/bundle/ps_npm1300/page/chapters/core_components/ship/doc/ship-mode.html).
- LED0/1/2: 5 mA sinks, anodes to VSYS, no resistors. Defaults: LED0 charge error, LED1 charging, LED2 host
  - Current is fixed at 5 mA (not programmable, on/off only); blink/dim only by toggling LEDDRVnSET/CLR over I²C. A series resistor does not dim a current sink
  - D1–D3 are 0402: D1 red XINGLIGHT XL-1005SURC (C25503345), D2 green XL-1005UGC (C965793), D3 blue XL-1005UBC (C22355736); Western alternates on the same footprint: Würth WL-SMCC 150040RS73240 / 150040GS73240 / 150040BS73240 (Mouser 710-…, numbers not verified)
  - Pin needs ≥ 0.5 V headroom: InGaN green/blue (~3 V) need VSYS ≳ 3.4 V, so they dim/go out on battery near empty. Red works down to cutoff → use red for low battery/errors. Place the three close together (1–1.5 mm) under one light pipe/diffuser
- GPIO0 = PMIC_INT to nRF; GPIO1/2 spare to nRF; GPIO3/4 NC (default input with pull-down)
- I2C address 0x6B, shares the bus with the codec (0x1B); R105 (SCL) and R106 (SDA) each pull up to +1V8 through 4.7 kΩ

### J2 assembly options

Fit **one** header. Use a protected single-cell pack and verify its numbered contacts against the pack drawing. Connector keying alone does not establish polarity or thermistor position.

Fit exactly two links from the table and leave the other three positions empty. R6 and R7 connect pin 2 to GND and NTC respectively. R8 and R9 do the same for pin 3. R3 grounds NTC when the pack has no thermistor.

| J2 pins 1, 2, 3 | Header | Fit | Do not populate | Firmware NTC |
| --- | --- | --- | --- | --- |
| BAT+, GND, unused (default) | S2B-PH-SM4-TB | R3, R6 | R7, R8, R9 | Disabled |
| BAT+, NTC, GND | S3B-PH-SM4-TB | R7, R8 | R3, R6, R9 | Enabled |
| BAT+, GND, NTC | S3B-PH-SM4-TB | R6, R9 | R3, R7, R8 | Enabled |

- Use [Yageo PT0402-R-070RL](https://yageogroup.com/content/datasheet/asset/file/PYU-PT-GROUP_521_ROHS_L#page=5) for all five positions (0402, 0 Ω, [LCSC C2129351](https://www.lcsc.com/product-detail/C2129351.html), Mouser 603-PT0402-R-070RL). Using one part simplifies assembly. R3, R7 and R9 only carry NTC signals.
- **R6 and R8 require low-resistance links.** For substitutions, verify a maximum resistance of 10 mΩ or less and a current rating of at least 3 A in the datasheet. The nominal 0 Ω marking alone is insufficient. The fitted link carries the full charge and discharge current. At 800 mA, 10 mΩ adds up to 8 mV between pack negative and PMIC ground, compared with 40 mV for a 50 mΩ link. Route both R6 and R8 for the full battery current. Check hot-plug inrush on the prototype.
- Disconnect USB and the battery before rework. Verify continuity from the selected negative contact to GND. For three-pin packs, check that NTC is free of shorts to GND and that the pack thermistor returns to pack negative.
- The default `JST_PH_S2B_S3B_SM4_Horizontal_2P` footprint uses the S2B stencil and model (JST C295747 or XUNPU WAFER-PH2.0-2PWB C3029440). For three pins, use `JST_PH_S2B_S3B_SM4_Horizontal_3P` and update the assembly BOM to JST S3B-PH-SM4-TB(LF)(SN). Apply the selected resistor population to the BOM and placement file. Both footprints have identical copper, mask, courtyard and origin. Each stencil omits unused J2 pads. Keep J2 fixed on the PCB and offset the S3B placement center by +1 mm along local X toward pin 3. Check enclosure clearance for the wider housing.

### J2 reverse battery protection

Expected operating states for the AN-171 Figure 7 circuit on the INPUT sheet. CV means constant voltage.

| Pack at J2 | Charger | Q1 pass | Q2 sense | Expected behavior at the PMIC |
| --- | --- | --- | --- | --- |
| Absent | USB off | Off | Off | VBAT falls to ground as C6 discharges. |
| Absent | VBAT driven | On | Off | R5 biases Q2 off. J2 pin 1 can be live. |
| Correct polarity | USB off | On | Off | Q1 body diode starts conduction. R4 pulls the gate low and Q1 powers the board. |
| Correct polarity | Charging | On | Off | Charge current flows through Q1 to the pack. R5 sees only the drop across Q1. |
| Reversed | USB off | Off | On | Q2 ties the Q1 gate to its source. Q1 blocks the main battery path. |
| Reversed | VBAT driven | Off | On | Q1 blocks the main path. A small current still flows through R5. |
| Lower-voltage pack | In CV at insertion | May stay off | May turn on | Q2 can turn on before C6 discharges and leave the pack disconnected. |
| Reversed insertion | Active at insertion | On to off | Off to on | VBAT can dip briefly before Q1 disconnects the reversed pack. |

### nPM1300 firmware setup

- Configure ICHG (default 32 mA), VTERM and the discharge limit for the selected pack before enabling charging. Keep `BCHGVBATLOWCHARGE = 0`.
- With R3 fitted, disable NTC monitoring. With a pack thermistor connected through R7 or R9 and R3 removed, select the matching NTC type and enable monitoring.
- The VBUS current limit defaults to 100 mA on connection. Check source capability before raising it and reapply the limit on reconnect.
- Both bucks start from VSET1 and VSET2. Follow the [power rail settings](#power-rails) for LDO1 and BUCK2 and the [shutdown guidance](#battery-shutdown-and-vddmic-margin) for VSYSPOF.

#### Charger startup and battery removal (firmware TODO)

Keep the charger off while a newly connected pack establishes VBAT through Q1. This reduces the risk of Q2 holding Q1 off when USB is connected first.

1. On boot or VBUS attachment, check the charger state over I²C. Charging defaults to disabled after a PMIC reset. Use `BCHGENABLECLR` if already enabled. An MCU restart alone does not establish the PMIC reset state.
2. Let VBAT settle, then sample it with the PMIC ADC. If pack presence or voltage is uncertain, leave charging disabled and recheck periodically.
3. Once a valid pack is confirmed, apply the pack and USB settings above, then set `ENABLECHARGING` in [BCHGENABLESET](https://docs.nordicsemi.com/r/bundle/ps_npm1300/page/chapters/core_components/ctrl_reg/doc/charger-registers.html-register.bchgenableset). If removal is suspected, disable charging and repeat the check.

**Bench validation required.** Nordic’s [charging cycle documentation](https://docs.nordicsemi.com/r/bundle/ps_npm1300/page/chapters/charger.html-charging_cycle) lists `BATTERYDETECTED`, `EVENTBATDETECTED` and `EVENTBATLOST` as unavailable. The charger can drive VBAT with no pack and C6 can retain charge after shutdown. A single plausible ADC reading cannot confirm pack presence. Test USB-first insertion, removal during charging and reinsertion of a lower-voltage pack. Establish a reliable removal check, settling time and voltage criteria before relying on this sequence.

## nPM1300 — Layout Reminders
- PVSS1/PVSS2: route to the buck output cap ground, then to GND through net ties NT1/NT2 with their own via
- Footprint `nPM1300_QFN32_5x5mm_P0.5mm_EP3.8x3.8mm_ThermalVias`: land pattern per PS v1.4 fig. 76 (EP 3.8 mm, 0.28×0.55 pads, 9× 0.3 mm vias). EP paste is 8 bars (1.65 × 0.45/0.475 mm, ≈42 % coverage) placed in the via-free strips between via rows, kept ≥ 0.275 mm from every via centre, so standard unplugged vias are fine
- Linear charger: dissipation ≈ (VBUS − VBAT) × ICHG, give the EP copper and vias
