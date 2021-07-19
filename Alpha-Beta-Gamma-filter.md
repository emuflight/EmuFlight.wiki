## ABG (αβγ) - https://www.kalmanfilter.net/alphabeta.html

### 0.4.0+
* Adds Alpha-Beta-Gamma filter on dTerm or Gyro. Default is off.
* Used to gain cleaner or more fine-tuned filtering.
* One can achieve a great tune without ABG.  ABG is not a requirement.
* Sweet Spot seems to be 300 - 600 range for ABG alphas.
* As ABG is enabled, P's and D's will likely need decreasing.
* As ABG is enabled, LPF values can likely be raised.

on dTerm:
* `dterm_abg_alpha` (OSD: DTERM ABG ALPHA) Range 0-1000, default 0 (ABG dTerm off)
* `dterm_abg_boost` (OSD: DTERM ABG BOOST) Range 0-2000, default 275
* `dterm_abg_half_life` (OSD: DTERM ABG HL) Range 0-10000, default 50

on Gyro:
* `gyro_abg_alpha` (OSD: GYRO ABG ALPHA) Range 0-1000, default 0 (ABG Gyro off)
* `gyro_abg_boost` (OSD: GYRO ABG BOOST) Range 0-2000, default 275
* `gyro_abg_half_life` (OSD: GYRO ABG HL) Range 0-10000, default 50

AB (αβ) filter reading is very helpful as well: https://en.wikipedia.org/wiki/Alpha_beta_filter