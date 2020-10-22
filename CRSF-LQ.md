## TBS Crossfire LQ Support

Enable LQ on transmitter. Enable RSSI_ADC in Configurator. Enable RSSI/LQ OSD in Configurator.

`set osd_lq_format =` [TBS,MODE,FREQ]

example views:

* TBS: LQ 300
* MODE: 2:100
* FREQ: 150HZ:100

Mode-0 (4Hz) and Mode-1 (50Hz), are 0-100.  Mode-2 (150Hz) is 0-300 (0-100 times 3), but you'll never see low numbers if it auto-switches to mode 1.

Blink warning is configurable with CLI `set osd_lq_alarm`. Default is `70` (where 3x70=`210`). 

CLI can enable SNR (Signal to Noise Ratio) and TX Power.
Configurator is not yet updated, but can be eanbled/positioned with `Unknown 1` & `Unknown 2`.

CLI `get lq` & `get crsf` for options.

This is a "version 1" implementation and will likely change as needed.
