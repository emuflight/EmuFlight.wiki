## Basic TBS Crossfire LQ Support

Enable LQ on transmitter. Enable RSSI_ADC in Configurator. Enable RSSI/LQ OSD in Configurator.

`set osd_lq_format =` [TBS,MODE,FREQ]

* TBS: LQ 0-300
* MODE: 2:0-100
* FREQ: 150HZ:0-100

Blink warning is configurable with CLI `set osd_lq_alarm`. Default is `70` (where 3x70=`210`). 

CLI can enable SNR (Signal to Noise Ratio) and TX Power.
Configurator is not yet updated, but can be eanbled/positioned with `Unknown 1` & `Unknown 2`.

CLI `get lq` & `get crsf` for options.

This is the first implementation and will likely change as needed.
