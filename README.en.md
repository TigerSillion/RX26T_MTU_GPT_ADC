# RX26T: let the PWM timer choose the ADC sampling instant — from a DAC waveform to double-trigger data

[简体中文](README.md) · [Main](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/RX26T_MTU_GPT_ADC.c#L15-L55) · [MTU3/4 configuration](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/Config_MTU3_MTU4/Config_MTU3_MTU4.c#L55-L153) · [ADC configuration](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/Config_S12AD0/Config_S12AD0.c#L55-L112)

Learning synchronized motor-current sampling does not have to begin with a three-phase inverter. First generate a predictable analog signal using the on-chip DAC, then use a PWM counter to request ADC conversions at selected positions, and finally check which times the resulting data belong to. This is much easier to diagnose than reading an ADC register at an unspecified point in the control loop.

The original README had two concise points: DAC sine-wave output and ADC sampling update. The source shows CMT0 updating DA0 from a lookup table, MTU3/4 generating carrier and ADC-start requests, S12AD0 configured for double triggering on AN000, and the crest/trough interrupts copying ADDBLDRA/B results. **The repository name includes GPT, but there is no GPT configuration module in this revision, no FOC algorithm, and no three-phase closed-loop current control.** The interesting lesson is how timer events, conversion completion, buffered updates and CPU reads relate.

![Experiment path from on-chip DAC to ADC](docs/experiment-path.svg)

> All diagrams are derived from the checked-in configuration, not measured oscilloscope traces. This is a low-voltage diagnostic experiment with power stage disconnected. Only one MTU output is enabled and dead-time generation is disabled; it is not a complete protected inverter drive.

## 1. Reconstruct the experiment: which pins matter?

| Signal | MCU port / SC pin number | Purpose |
|---|---|---|
| DA0 | P64 / pin 71 | Analog waveform from DAC, suitable for a high-impedance probe |
| AN000 | P40 / pin 91 | S12AD0 analog input channel 0 |
| MTIOC3B | P71 / pin 56 | Single MTU3/4 PWM observation signal |
| P43 | pin 88 | ADC-end ISR software pulse |
| POE0# | P70 / pin 57 | Configured POE protection input |
| GND | Common board reference | Analog/probe reference; follow board grounding rules |

Only after checking actual board voltage ranges, references, drive capability and load against the datasheet should a low-voltage DA0→AN000 connection be considered. It is a proposed bench connection, not an existing measured wiring record. There is no schematic, wiring photograph, measured waveform or known external resistor. Do not connect DA0 to an energized external output or drive AN000 outside its allowed range.

The relevant pin configuration is [Pin.c](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/r_pincfg/Pin.c#L54-L76) and [SC](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/RX26T_MTU_GPT_ADC.scfg); P43 is a GPIO output in [PORT generation](src/smc_gen/Config_PORT/Config_PORT.c). DA0, MTIOC3B and P43 are three different signals: analog waveform, reference PWM and software response after conversion.

| Development environment / module | Repository evidence |
|---|---|
| MCU | R5F526TFCxFP (RX26T) |
| Project | e² studio HardwareDebug; .cproject CC-RX v3.06.00; historical linker path includes e² studio 202307 |
| FIT / CG | BSP 7.41; S12AD 1.12.0; MTU3/4 1.11.0; POE 1.11.0; DA 1.11.0; CMT 2.3.0; PORT 2.4.1 |
| System clocks | HOCO 16 MHz → PLL ×15 → 240 MHz; ICLK/PCLKA/PCLKC 120 MHz; PCLKB/PCLKD/FCLK 60 MHz |
| Supply configuration | BSP VCC=5000 mV; this is not the actual ADC reference voltage |
| Debug | [Launch](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/RX26T_MTU_GPT_ADC%20HardwareDebug.launch) records E2 Lite, JTAG 6 MHz and enabled 3.3 V target-supply option; it differs from BSP 5 V configuration; actual board voltage unknown |
| Output | Only MTIOC3B; TDERA.TDER=0; the other five outputs are disabled. POE is configured but there is no measured shutdown proof |

See [.cproject](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/.cproject), [BSP](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/r_config/r_bsp_config.h) and [POE](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/Config_POE/Config_POE.c#L55-L115). These are project settings, not bench measurements. Confirm actual hardware, voltage, clocks and wiring before using the experiment.

## 2. Why does the DAC look like a sine wave?

The [CMT0 user code](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/Config_CMT0/Config_CMT0_user.c) contains a 1024-entry unsigned 12-bit table, `full_sine_zero_start`. It is not a floating-point function that bypasses DAC resolution. Each CMI0 ISR passes one table entry to `R_Config_DA0_Set_ConversionValue()`, increments index and wraps it to zero at 1024. The [DAC driver](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/Config_DA/Config_DA.c#L55-L111) masks to the lowest 12 bits and writes DADR0.

Static parsing of the real array shows 1024 values, minimum 0, maximum 4095 and arithmetic mean 2047.5. Several actual entries are:

| Index | DAC code |
|---:|---:|
| 0 | 0 |
| 128 | 600 |
| 256 | 2047 |
| 512 | 4095 |
| 768 | 2048 |
| 1023 | 0 |

This waveform has a DC offset and starts at its lowest point, rather than representing a bipolar voltage. For an ideal 3.3 V full scale, code 600 corresponds to about 0.484 V. Actual full scale, output-drive limits and settling depend on the reference and board load.

### The configuration requests 1 µs; what is actually programmed?

The [CMT0 setup](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/Config_CMT0/Config_CMT0.c#L55-L105) uses PCLKB/8 = 7.5 MHz and the [CMCOR](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/Config_CMT0/Config_CMT0.h#L45) value is 7. The nominal compare-match period is (7+1)/7.5 MHz = **1.0667 µs**, or about 937,500 updates/second. With no interrupt delays, debugger interference or analog settling constraints, one uninterrupted 1024-entry scan takes 1.0923 ms, corresponding to 915.53 Hz. The SC input is a requested 1 µs, not proof of exactly 1 µs per DAC update.

But `R_Config_CMT0_Start()` is commented out in main. The actual start comes from the MTU **TGIB3 ISR**: Stop, index=0, Start. The Start function does not explicitly clear CMTCNT. A periodic TGIB3 can therefore restart the table before the scan finishes. The ideal continuous lookup frequency is not necessarily the actual DA0 frequency.

For example, if TGIB3 reset the index once every 1 ms and there were no interrupt delays, that interval would hold about 937.5 CMT update intervals, less than a complete table. This illustrates why the actual TGIB3 occurrence rate, service delay and CMT restart phase must be captured together, rather than assuming exactly one restart per cycle or a fixed phase.

![DAC waveform plotted from the actual lookup-table data and clock calculation](docs/dac-lut.svg)

## 3. Trigger the ADC from PWM events instead of guessing when to read

The [MTU3/4 generated code](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/Config_MTU3_MTU4/Config_MTU3_MTU4.c#L55-L153) selects complementary PWM mode 3 and PCLKC/1 = 120 MHz. The [Renesas MTU3/GPTW ADC-trigger application note](https://www.renesas.com/en/document/apn/ad-conversion-start-request-delayed-function-using-mtu3gptw-rev100) places TGIA3 at the crest and TCIV4 at the trough in complementary PWM mode. The experiment uses MTU4 up/down counter comparisons.

| Field | Generated value | Ideal translation at 120 MHz |
|---|---:|---:|
| TCDRA / TCBRA | 60000 (0xEA60) | Half carrier about 500 µs |
| Full up and down count | 2×60000 | 1 ms, about 1 kHz |
| MTU3.TGRA/TGRC | 60001 | Generated crest-related setup |
| MTU3.TGRB/TGRD | 10 | Compare value; not by itself proof of external PWM pulse width |
| TADCORA / TADCOBRA | 12000 | Up-count 100 µs |
| TADCORB / TADCOBRB | 48000 | Up-count 400 µs |
| TADCR | UTAE/DTAE/UTBE/DTBE enabled | A/B compare requests enabled on up/down count |
| BF | _8000_MTU_BF_LOW | ADC compare buffer transfers at trough |

If these initial compare values were held constant, the ideal 0→60000→0 triangular count would have four crossing points:

| Time relative to trough | Direction and compare | Ideal counter value |
|---:|---|---:|
| 100 µs | Up A | 12000 |
| 400 µs | Up B | 48000 |
| 600 µs | Down B | 48000 |
| 900 µs | Down A | 12000 |

![Four compare crossings, crest/trough reads and software updates](docs/carrier-trigger.svg)

These are **illustrative request events** calculated from the counter crossings, not four measured conversions, four successful stores or the actual PWM output voltage. Acceptance by the ADC, result-register mapping and sampling/settling/conversion completion timing need separate verification.

The [ADC setup](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/Config_S12AD0/Config_S12AD0.c#L55-L112) selects AN000, Group Scan and double-trigger enable, with Group A triggered by TRG4AN/TRG4BN, Group C disabled. A configured Group B trigger does not prove there are Group B channels in this experiment. ADSSTR0 is 0x1B (27), PCLKD is 60 MHz; simply multiplying 27 by one clock interval gives 450 ns, not the full request-to-S12ADI delay. Results are right-aligned.

The **Mode 3 TGR buffer behavior and the ADC compare buffer's own BF selection** must be distinguished. The [generated timer header](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/general/r_cg_mtu3.h#L215-L244) explicitly selects ADC compare-buffer transfer at the trough; writing TADCOBRA does not automatically mean the active compare of the present half-cycle changed.

## 4. Moving two trigger results to the CPU involves four different stages

The [MTU user ISR code](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/Config_MTU3_MTU4/Config_MTU3_MTU4_user.c) does not save results in the ADC ISR:

| Event | Main action | ADC compare-buffer writes |
|---|---|---|
| TGIA3 (crest) | Read ADDBLDRA and ADDBLDRB once each into adc_buf_crest | A=48000, B=12000 |
| TCIV4 (trough) | Read both same registers into adc_buf_ADI | A=12000, B=48000 |
| TGIB3 | Stop CMT0, set index=0, restart CMT0 | No ADC compare writes |
| S12ADI | Set P43 high, a sequence of NOPs, then low | Does not save ADDBLDRA/B |

Result order, software read order and actual sampling time are not interchangeable. At the crest, the initial ideal up-count requests occur 400 µs and 100 µs before the crest. Subject to the ADC accepting and completing both conversions, the crest ISR then reads the hardware duplication registers. After compare-buffer swaps, transfer timing and subsequent read timing need to be checked independently. The CPU instruction in the trough ISR follows the hardware trough event; do not assume that both software writes became active at the same crest/trough. Create leaves TRWERA.RWE=0 and the user ISR does not explicitly reopen it. Review whether this protection covers TADCOBRA/B in the exact hardware manual and confirm real register readback.

Renesas [TN-RX*-A0282A/E](https://www.renesas.com/en/document/tcu/point-note-usage-extended-double-trigger-mode-12-bit-ad-converter-s12adha-rx26t-group-products) specifically describes A/B duplication-register mapping for the **GPTW** extended double-trigger source. This example uses MTU, so the GPTW-specific behavior cannot automatically be imported into the MTU experiment.

Two results in a motor application are not automatically two independent phase currents. You need the actual power-stage switching state, the current-reconstruction rules and analog delay. This example samples only AN000, one analog channel.

### Is the P43 pulse the sample instant?

No. In the [S12ADI ISR](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/src/smc_gen/Config_S12AD0/Config_S12AD0_user.c), C code drives P43 high, executes NOPs and drives it low. The pulse marks the CPU's response to conversion-complete interrupt, not the instant when the ADC sampling switch opened. ICU priority, same-priority CMT or MTU interrupts, compiled instructions and register access times affect the observation. Capture the PWM event reference, DA0 and P43 together, then identify which edge is the request and which is the software marker.

## 5. Printing 100 entries does not imply continuous fresh acquisition

Main has two arrays, each 100 uint16_t entries (200 B), for a combined 400 B. The ISR counters i/i_AD0 increase by two per capture as long as they are less than 99. After 50 normal pair writes from zero, the arrays are full. The 51st matching ISR sets the corresponding completion flag. **Main clears the flags but never resets i/i_AD0**. The hardware can remain active while neither array receives further fresh data, and repeated flag setting may repeatedly print the same old batch.

The shared completion flags also are not volatile; there is no explicit ISR/foreground synchronization, buffer ownership or dropped-sample tracking. Continuous logging needs separate capture and ownership states and a real CPU-load assessment.

BSP default user charput redirection is disabled, and there is no configured SCI transmitter. Observe printf through the debugger-output path rather than a physical UART. Foreground float-formatting time does not measure ADC conversion time.

Main converts raw codes using `code / 4095 × 3.3`. If raw=2048, this prints 1.6504 V; if the actual ADC reference were 5.0 V, the same code corresponds to about 2.5006 V. The BSP's VCC=5 V setting **does not independently establish** a 5 V ADC reference, nor does the code establish 3.3 V. Record actual VREF/AVCC and preserve raw codes before selecting the conversion coefficient. Otherwise a scaling error can be mistaken for poor ADC accuracy.

The [historical MTU ISR](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/trash/2025-06-22-18-57-04/src/smc_gen/Config_MTU3_MTU4/Config_MTU3_MTU4_user.c) (2025-06-22 18:57:04) already captured crest/trough pairs and restarted the DAC at TGIB3, with no compare-buffer swaps. The [19:55:16 snapshot](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/trash/2025-06-22-19-55-16/src/smc_gen/Config_MTU3_MTU4/Config_MTU3_MTU4_user.c) matches current MTU user code, including the swap writes. The old folder and historical [map](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/HardwareDebug/RX26T_MTU_GPT_ADC.map) (2025-06-22 19:55:23) document the artifacts, not a new successful build or measurement.

## 6. A staged experiment for an engineer

1. Import into a separate offline workspace. Verify exact MCU, configurator modules and current source before building; preserve user edits during regeneration. This README performed no new build.
2. Disconnect power stages and use a low-voltage GPIO/DAC/ADC-only bench. Observe DA0, P71 and P43; confirm DAC reference, input limits and wiring. Start with a known legal reference voltage and inspect raw ADC results before connecting DAC.
3. Establish the actual CMT period and TGIB3 restart rate. Record index and DAC steps instead of trusting the ideal sine plot.
4. Under fixed A/B conditions, compare timer request expectation, P43 rising edge, both duplication-register results and the actual input waveform. Study changing compare buffers only after establishing that baseline.
5. Review TRWERA protection, readback and BF trough transfer on the isolated bench. Capture compare values before and after crest/trough and separate writes to buffers from actual active compares.
6. Record sample sequence, completion/drop counts, raw data and conversion scaling. Verify arrays actually refresh on subsequent captures. This is not inverter protection or an FOC power-stage implementation.

**Evidence:** source, generated settings, 1024-entry lookup table, SC, archived snapshots and historical [map](https://github.com/TigerSillion/RX26T_MTU_GPT_ADC/blob/33288fb07b04ee2bc397a243e3eec3da93932d42/HardwareDebug/RX26T_MTU_GPT_ADC.map) at commit `33288fb07b04ee2bc397a243e3eec3da93932d42`. No new build, download, waveform capture or board run was performed; ADC trigger timing, DAC accuracy and runtime success are not claimed as measured. Firmware, historical files and copyright notices are unchanged.
