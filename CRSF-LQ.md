## TBS Crossfire LQ in OSD Support (0.3.2+)

* This is a "version 1" implementation and will likely change as needed.
* No AUX channel required for OSD LQ Display.
* Enable RSSI/LQ OSD in Configurator.
* Transmitter should be setup for LQ (default).
* Set OSD Widget style in CLI: `set osd_lq_format =` [TBS,MODE,FREQ] , default is `TBS` for now.
* If your RSI/LQ continuously blinks, then enable RSSI_ADC in Configurator.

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
* Older EmuFlight (<=0.3.1) does not support LQ OSD Display.


***

@Alf-Dee Tip:
So, I finally managed to understand how to set **Crossfire LQ  in the DJI OSD** on emu 0.3.2 and Crossfire 4.x (it should work also on EMU 0.3.x, but for some reason I had to reconfigure it. So if you can't see anything, reset all parameters and restart).

* If you have crossfire firmware prior to 4.x (4 still in beta) you need to manually configure on XF rx channel 8 to output LQ (See picture of my radio. Instead of Channel 12 you should see Channel 8). If you have crossfire firmware 4.x or newer XF rx outputs LQ on channel 8 by default freeing up channel 12 at your disposal.
* In the Emu 0.3.4 configurator disable RSSI_ADC in configuration tab. (This seems to work only on analogue VTX).
* In the Receiver tab enable RSSI Channel on AUX 4. (this should work with both CX 3.x and 4.x).
* In the OSD tab you have to enable RSSI/LQ value
* If it still don't work, try forcing the LQ mode manually in the CLI
set osd_lq_format = tbs and then type save
* Also, it isn't necessary but I always set in the Failsafe tab the AUX 4 Line to "Set" 1000. If you leave it with the Hold flag you won't see the LQ to 0 if you shut down your transmitter
* LQ will be displayed in DJI osd between 0 and 100. In my tests I never saw it dropping below 90 at 25mw power output, so I guess you should turn around and come back if you drop below 70-75
