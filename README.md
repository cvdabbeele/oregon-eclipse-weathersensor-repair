# Repair: Oregon Scientific Eclipse weather station, outdoor sensor does not transmit

**Date:** 2026-12-26 18:45

The base unit did not show the outdoor temperature. The cause was a small capacitor, `C2`, in the outdoor sensor. `C2` leaked and kept the sensor in reset. The sensor operates correctly without `C2`.

| | With `C2` | Without `C2` |
|---|---|---|
| Resistance from the reset line to ground | 3 kΩ | 2 MΩ |
| Current at 3.15 V | 0.4 mA | 0.04 mA |
| Red LED at power-on | Stays off | Comes on for a moment |
| Base unit | Shows no outdoor data | Receives the sensor |

**Contents:** [Device](#device) | [Repair steps](#repair-steps) | [Root cause](#root-cause) | [Receive and decode the radio signal with SDR](#receive-and-decode-the-radio-signal-with-sdr) | [Replay the burst in SDRangel](#replay-the-burst-in-sdrangel) | [Files](#files) | [License](#license)

## Device

| Part | Model |
|---|---|
| Base unit | Oregon Scientific Eclipse, 3 x AA |
| Outdoor sensor | `THGR511` according to the manual (I did not check the type label), 2 x AAA |
| Sensor board | `TX10V2`, 2018-05-18 |
| Radio | 433 MHz. `rtl_433` identifies the sensor as `Oregon-THGR810`. |

## Repair steps

The steps are in a logical sequence. I did some measurements earlier or later than this sequence shows.

### 1. Find the symptom: no outdoor data

The base unit shows `--.-` for `OUT 1`. The indoor values are correct. Thus, the display and the indoor sensor operate correctly.

The red LED on the outdoor sensor stays off, also at power-on. On a sensor that operates correctly, this LED comes on for a moment at power-on and then goes off again.

![Base unit without outdoor data, next to the outdoor sensor](images/01_fault.jpg)

*Left: the base unit shows dashes for the outdoor temperature and humidity. Right: the outdoor sensor.*

### 2. Open the outdoor sensor and power it with a lab power supply

I used a lab power supply as a replacement for the batteries. I connected 3.15 V to `BAT+` and `BAT-` on the board. The power supply also shows the current.

![Component side of the sensor board](images/02_pcb_component_side.jpg)

*Component side. The chip is below the black epoxy. `C2` is on the left, adjacent to `Q1`. The metal cylinder at the bottom is the clock crystal.*

![Battery side of the sensor board](images/03_pcb_battery_side.jpg)

*Battery side. These parts are at the top, from left to right:*

- *Copper coil: the antenna*
- *`RT` (blue part with a red tip): the temperature sensor*
- *`RH` (white plate): the humidity sensor*

*The round metal dome on the right is the reset button. The channel switch is below the dome.*

### 3. Clean the board: the current is too high

The current was 0.9 mA at first. Subsequent measurements showed 0.66 mA and 0.46 mA. This is too high for a battery sensor that sleeps most of the time.

I pushed the reset button, but the current did not change and the LED stayed off. The LED measures OK: it comes on when I test it with a multimeter in diode mode.

My first assumption was a leakage current through dirt on the board. I cleaned the board with isopropyl alcohol (IPA). This did not solve the problem. The current stayed at 0.4 mA.

### 4. Remove the reset button and the channel switch

I still thought that dirt was the cause. Dirt can stay below these two parts, where the IPA cannot remove it. The parts can also have an internal leak. I removed them to exclude these causes. The metal dome of the reset button broke during the removal.

![Component side after the removal of the switch](images/05_switch_removed_component_side.jpg)

*Component side. The row of open holes at the lower left is for the channel switch.*

![Battery side after the removal of the switch and the reset dome](images/06_switch_removed_battery_side.jpg)

*Battery side. The round pad at the top is the contact of the reset button. The outer ring is ground. The center is the reset line.*

The current was still too high. Thus, dirt was not the cause.

### 5. Check if the oscillator operates correctly

![The crystal signal on the oscilloscope](images/04_scope_crystal.jpg)

*Signal on one leg of the crystal `Y1`. Scale: 10 µs and 1 V per division.*

One period is approximately 30 µs. This is approximately 32 kHz and agrees with a 32.768 kHz clock crystal. The signal goes from 0 V to approximately 3 V. The cursors on the screen (2.14 V) are not at the top of the signal.

The oscillator operates. Thus, the crystal is not the cause, and the chip has power.

### 6. Look for a transmission with a software-defined radio (SDR): no signal

I used an RTL-SDR stick and SDRangel. There was no signal near 433.92 MHz. The sensor did not transmit.

### 7. Measure the reset line: the voltage on `C2` is too low

The red LED must come on for a moment at power-on or after a reset. It stayed off. This can show that the chip does not start. So, I measured the reset line.

![Measurement points on the sensor board](images/07_measurement_points.jpg)

*Measurement points. The most important point is `V3`, the upper end of `C2`. The center pad of the reset button is on the same line.*

| Measurement on the reset line | Result | Expected |
|---|---|---|
| Voltage, reset button not pushed | 0.165 V | Approximately 3 V |
| Voltage with an added 10 kΩ resistor to `VDD` | 0.828 V | Approximately 3 V |
| Resistance across `C2`, power off | 3.3 kΩ | Very high |
| Resistance to ground, power off | 3 kΩ | Very high |

The two voltages agree with a leak of approximately 3 kΩ to ground. Thus, the chip was probably always in reset. This explains why the LED stayed off and why there was no radio signal.

**Note:** The lower end of `C2` is connected to ground. Thus, `Ω1` and `Ω2` in the picture measure the same path. They do not prove that `C2` is defective. Only the removal of `C2` can prove this.

### 8. Remove `C2`: the leak is gone

`C2` is very small. I put Kapton tape on the adjacent parts. Then I heated `C2` until it came off.

Results:

- The resistance from the reset line to ground increased from 3 kΩ to 2 MΩ.
- The current decreased from 0.4 mA to 0.04 mA.
- At power-on, the LED on the sensor now comes on for a moment and then goes off again. It did not do this before (refer to step 1).

**I did not replace `C2`.** The part is too small for me to solder by hand, and the outdoor sensor operates sufficiently well without it. `C2` is across the reset button. It possibly helps to give a clean reset at power-on. If the sensor does not start after a battery change, do these steps:

1. Remove one battery.
2. Wait for some seconds.
3. Insert the battery again.

### 9. Reset the sensor and look for the signal again: bursts at 433.96 MHz

After the reset, the LED came on for a moment. SDRangel now showed one short signal burst every 59 seconds.

![Waterfall in SDRangel with one burst of the sensor](images/15_sdrangel_waterfall.jpg)

*One burst in SDRangel, from the recording in this repository. The upper part shows the signal level for each frequency. The lower part (the waterfall) shows the signal level over time. The red line at marker 7 is the sensor, at approximately 433.96 MHz.*

One burst is approximately 0.3 seconds long. It contains the same message three times. The next picture shows how the transmitter goes on and off.

![Pulses of the burst in the SDRangel Channel Analyzer](images/18_sdrangel_pulses.jpg)

*The first 9.4 ms after a trigger point. A high level shows that the transmitter is on. The sequence of narrow and wide pulses contains the data.*

`rtl_433` decodes the bursts. This table shows three consecutive bursts:

| Time | Temperature | Humidity | Channel | Battery |
|---|---|---|---|---|
| 0 s | 22.6 °C | 34 % | 2 | OK |
| 59 s | 22.5 °C | 34 % | 2 | OK |
| 118 s | 22.5 °C | 34 % | 2 | OK |

The sensor operates again. It used channel 2 when the channel switch was not installed. For the contents of the message, refer to [Receive and decode the radio signal with SDR](#receive-and-decode-the-radio-signal-with-sdr). To make these pictures, refer to [Replay the burst in SDRangel](#replay-the-burst-in-sdrangel).

### 10. Solder the channel switch to the board again

The channel switch selects channel 1, 2 or 3.

1. Solder the switch to the board.
2. Remove the flux with IPA. Do not let IPA touch the humidity sensor (`RH`).
3. Let the board dry.
4. Set the switch to **channel 1**. The ice alert of the base unit operates only with a sensor on channel 1.
5. Disconnect the power and connect it again. This is necessary after each channel change, because there is no reset button.

### 11. Reset the base unit

The sensor transmitted, but the base unit still showed dashes on the correct channel. The base unit had to search for the sensor again.

![Base unit on channel 2, without data](images/09_channel2_no_data.jpg)

*The base unit is on channel 2. There is no reception icon below the `2`.*

1. Keep the sensor on and near the base unit.
2. Push **RESET** in the battery compartment of the base unit.
3. Select the channel of the sensor.
4. Push and hold **▲** and **MODE** at the same time to start the search.
5. Wait for some minutes. The sensor transmits only one time every 59 seconds.

### 12. Do a test with batteries: success

The sensor also operates with two AAA batteries. Do this test before you close the case.

![Base unit on channel 2, with outdoor data](images/10_channel2_receiving.jpg)

*The base unit receives the sensor. The reception icon is below the `2`. The sensor was still on channel 2 during this test.*

The value of 29.0 °C is correct. I heated the sensor to make sure that the value changes. The removal of one capacitor corrected the fault.

### 13. Close the case

Install the board and close the case. Keep the ventilation slots open for the humidity sensor.

### 14. Do a test at the final location

1. Put the sensor outdoors, below the edge of a roof. Keep it away from rain and direct sunlight.
2. Make sure that the base unit receives the sensor for one day.

## Root cause

The root cause was a defective capacitor, `C2`. It had a leak of approximately 3 kΩ and kept the sensor in reset. The sensor operated again after the removal of `C2`.

![The defective capacitor C2 at the tip of a screwdriver](images/08_defective_capacitor_c2.jpg)

*The very small part at the tip of the screwdriver is `C2`.*

## Receive and decode the radio signal with SDR

Tune a software-defined radio (SDR) to 433.92 MHz to receive the data bursts of the sensor. Use [`rtl_433`](https://github.com/merbanan/rtl_433) to decode them:

```bash
rtl_433 -f 433.92M -s 1024k
```

| Property | Value |
|---|---|
| Frequency | Approximately 433.96 MHz |
| Modulation | On/off keying (OOK), Manchester coding |
| Half bit | Approximately 488 µs |
| Burst | 306 ms, the same message three times |
| Interval | 59 s on channel 2 |

### Decode the recorded burst

The recorded burst contains 22.6 °C, 34 % and channel 2. This command decodes it:

```bash
rtl_433 -r data/SensorBurst_433.92M_1024k.cs16 -A
```

Full output:

```text
rtl_433 version 25.12 (2025-12-12) inputs file rtl_tcp RTL-SDR with TLS
[Input] Test mode active. Reading samples from file: data/SensorBurst_433.92M_1024k.cs16
Detected OOK package	@0.195577s
_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _
time      : @0.195577s
model     : Oregon-THGR810                         House Code: 107
Channel   : 2            Battery   : 1             Celsius   : 22.60 C       Humidity  : 34 %
Analyzing pulses...
Total count:  250,  width: 304.67 ms		(311979 S)
Pulse width distribution:
 [ 0] count:  188,  width:  488 us [472;492]	( 500 S)
 [ 1] count:   62,  width:  977 us [976;979]	(1000 S)
Gap width distribution:
 [ 0] count:  186,  width:  487 us [484;492]	( 499 S)
 [ 1] count:   63,  width:  976 us [975;979]	( 999 S)
Pulse+gap period distribution:
 [ 0] count:  166,  width:  976 us [962;979]	( 999 S)
 [ 1] count:   41,  width: 1465 us [1462;1469]	(1500 S)
 [ 2] count:   42,  width: 1953 us [1952;1954]	(2000 S)
Gap+pulse period distribution:
 [ 0] count:    1,  width:  472 us [472;472]	( 483 S)
 [ 1] count:  153,  width:  976 us [975;979]	( 999 S)
 [ 2] count:   29,  width: 1953 us [1951;1956]	(2000 S)
 [ 3] count:   67,  width: 1464 us [1462;1468]	(1499 S)
Timing distribution:
 [ 0] count:  374,  width:  487 us [472;492]	( 499 S)
 [ 1] count:  125,  width:  977 us [975;979]	(1000 S)
 [ 2] count:    1,  width: 10001 us [10001;10001]	(10241 S)
Level estimates [high, low]:   8974,    419
RSSI: -5.2 dB SNR: 26.6 dB Noise: -31.8 dB
Frequency offsets [F1, F2]:    3462,      0	(+54.1 kHz, +0.0 kHz)
Guessing modulation: Manchester coding
view at https://triq.org/pdv/#AAB10301E703D027108080808080808080808080808080808080808080808080819190808080818080919180808091809180908191908180808091908180918080918080808080808091908180808080908180809191808080809191908080808080808080808080808080808080808080808081919080808081808091918080809180918090819190818080809190818091808091808080808080809190818080808090818080919180808080919190808080808080808080808080808080808080808080808191908080808180809191808080918091809081919081808080919081809180809180808080808080919081808080809081808091918080808091918255
Attempting demodulation... short_width: 488, long_width: 0, reset_limit: 980, sync_width: 0
Use a flex decoder with -X 'n=name,m=OOK_MC_ZEROBIT,s=488,l=0,r=980'
[pulse_slicer_manchester_zerobit] Analyzer Device
codes     : {312}0000005f1424d6164402c18a0affffff5f1424d6164402c18a0affffff5f1424d6164402c18a0a
```

### Contents of the message

Each message has a 24-bit preamble, the sync nibble `A` and 19 data nibbles. A nibble is 4 bits. The sensor transmits the lowest bit first.

| Nibble | Received | Meaning |
|---|---|---|
| 1-4 | `F 8 2 4` | Sensor type `F824` |
| 5 | `2` | Channel 2 |
| 6-7 | `B 6` | ID, low nibble first: `6B` = 107 |
| 8 | `8` | Status flags, battery OK. The meaning of the `8` is unknown. |
| 9-11 | `6 2 2` | 22.6 °C, last digit first |
| 12 | `0` | Sign: above zero |
| 13-14 | `4 3` | 34 %, last digit first |
| 15 | `8` | Comfort level, probably "dry" |
| 16-17 | `1 5` | Checksum `51`: the sum of nibbles 1 to 15 |
| 18-19 | `0 5` | CRC-8 `50`: polynomial `07`, start value 0, for nibbles 1 to 15 |

## Replay the burst in SDRangel

An SDR stick is not necessary for this procedure. SDRangel 8.3.0 shows the signal, but it does not have a channel that decodes this sensor. The numbers in the pictures are the step numbers.

**Step 1.** Click `Add Rx device` in the toolbar.

![Step 1](images/11_sdrangel_add_rx.jpg)

**Step 2.** Select `FileInput`.

**Step 3.** Click `OK`. SDRangel opens two tabs: `FileInput Device` and `FileInput Spectrum`.

![Steps 2 and 3](images/12_sdrangel_choose_fileinput.jpg)

**Step 4.** Open `FileInput Device`. Click the yellow folder and select `data/SensorBurst.sdriq`. If the folder is gray, stop the receiver first.

**Step 5.** Set the loop function to on. The button is then orange.

**Step 6.** Click the start button.

![Steps 4, 5 and 6](images/13_sdrangel_choose_file.jpg)

The window then shows the file name and 433,920,000 Hz. `CRC` is green.

![The file is loaded](images/14_sdrangel_file_loaded.jpg)

**Step 7.** Open `FileInput Spectrum`. The signal is immediately to the right of the center.

![Step 7](images/15_sdrangel_waterfall.jpg)

### Show the pulses

**Step 1.** In `FileInput Device`, click the button that adds a channel.

![Step 1](images/16_sdrangel_add_channel.jpg)

**Step 2.** Select `Channel Analyzer`. The picture shows a different channel in the list.

**Step 3.** Click `Apply`. Then click `Close`.

![Steps 2 and 3](images/17_sdrangel_choose_channel_analyzer.jpg)

**Step 4.** Set `Δf` to +43,000 Hz.

**Step 5.** Set the bandwidth (`BP`) to approximately 10 kHz.

**Step 6.** Select `Mag` for `Tra` and for `Trig`.

**Step 7.** Set the trigger level `L:` to approximately 0.30. SDRangel shows `300.00 m`.

**Step 8.** Set `F` (free run) to off. Each picture then starts at a pulse.

**Step 9.** Click `1` (single) to hold the picture.

![Steps 4 to 9](images/18_sdrangel_pulses.jpg)

A narrow pulse is approximately 0.49 ms long. A wide pulse is approximately 0.98 ms long.

## Files

| File | Content |
|---|---|
| `data/SensorBurst.sdriq` | Recorded burst for SDRangel |
| `data/SensorBurst_433.92M_1024k.cs16` | The same burst for `rtl_433` |
| `images/` | Photos and screenshots |
| `LICENSE` | License text |

## License

This report, the photos and the recordings are available under the [Creative Commons Attribution 4.0 International license](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0). You can reuse them if you name `cvdabbeele` as the source.

This is an independent repair report. It has no connection with Oregon Scientific.
