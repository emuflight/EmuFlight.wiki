## TBS Crossfire LQ Support

* Enable LQ on transmitter. Enable RSSI_ADC in Configurator. Enable RSSI/LQ OSD in Configurator. No AUX channel required.
* This is a "version 1" implementation and will likely change as needed.
* Set OSD Widget style in CLI: `set osd_lq_format =` [TBS,MODE,FREQ] , default is `TBS` for now.

### Example OSD Widgets:

* TBS: `LQ 300`
* MODE: `2:100`
* FREQ: `150HZ:100`

### LQ Ranges
* LQ Telemetry is sent as 0-100.
* Mode-0 (4Hz) and Mode-1 (50Hz), are displayed as 0-100. If OSD Style is set to TBS (osd_lq_format = TBS), then for Mode-2 (150Hz) the LQ is multiplied by 3, but a lower limit of 200 is set, so you'll not see <200 unless it's in mode-1. This will likely change.

### Options
* Blink warning is configurable with CLI `set osd_lq_alarm`. Default is `70` (where 3x70=`210`). 
* CLI can enable SNR (Signal to Noise Ratio) and TX Power OSD widgets.
* CLI `get lq` & `get crsf` for options.

### Notes
* Configurator is not yet updated, but can be enabled/positioned with `Unknown 1` & `Unknown 2`.
