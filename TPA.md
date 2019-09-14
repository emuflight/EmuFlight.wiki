### TPA
In EmuFlight the TPA works completely differently than in BetaFlight. TPA in EmuFlight has been split into p, i and d. TPA as well has changed so that instead of TPA being the amount that your pids are cut it is instead the percentage your pids will be at full throttle. A TPA of 80 for example means that at full throttle your pid is decreased to 80% of its normal value, whereas a value of 125 means that your pid is increased to 125% of its normal value. Your TPA values can vary from 0 up to 250. TPA has changed to be this way so that you can make TPA boost your pids (used mainly for i and sometimes p).

Defaults for tpa are:

tpa_rate_p 65

tpa_rate_i 125

tpa_rate_d 50