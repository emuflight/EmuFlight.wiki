## TBS Crossfire LQ Support (0.3.2+)

* Enable RSSI_ADC in Configurator. Enable RSSI/LQ OSD in Configurator. No AUX channel required. Transmitter should be setup for LQ (default).
* This is a "version 1" implementation and will likely change as needed.
* Set OSD Widget style in CLI: `set osd_lq_format =` [TBS,MODE,FREQ] , default is `TBS` for now.

### Example OSD Widgets:

* TBS: `LQ 300`
* MODE: `2:100`
* FREQ: `150HZ:100`

### LQ Ranges
* LQ Telemetry is sent as 0-100.
* Mode-0 (4Hz) is displayed as 0-100, but you are already failsafed.
* Mode-1 (50Hz) is displayed as 0-100. 
* Mode-2 (150Hz) display depends on OSD Widget style (`osd_lq_format`): If set to `MODE` or `FREQ`, then it displays as 0-100. If set to `TBS` (default), then it displays as LQ times 3, but with a lower limit of 200, so essentially 200-300.  _This will likely change next version._

### Options
* Blink warning is configurable with CLI `set osd_lq_alarm`. Default is `70` (where 3x70=`210`). 
* CLI can enable SNR (Signal to Noise Ratio) and TX Power OSD widgets.
* CLI `get lq` & `get crsf` for options.

### Notes
* Configurator is not yet updated, but Signal-Noise-Ratio and TX-Power can be enabled/positioned with `Unknown 1` & `Unknown 2`.
* Signal-Noise-Ratio and TX-Power can also be enabled in the OSD.
* Older EmuFlight (<=0.3.1) does not support LQ and requires SBUS.