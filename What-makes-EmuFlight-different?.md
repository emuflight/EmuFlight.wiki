### What makes EmuFlight different?
EmuFlight is a fork of ButterFlight that has had many additions making it worthy of attention. Most notably is the addition of the Helio IMUF filtering on all flight controllers. With EmuFlight being a fork of ButterFlight, EmuFlight is quite similar to betaflight 3.5 except with many improvements making the switch to EmuFlight very worthwhile.

What features does EmuFlight have that Betaflight does not? 
* Feathered PIDs (previously Buttered PIDs, calculating the dterm using measurement which is smoother)
* IMUF filtering on all flight controllers
* i_decay (unique way of handling iterm building during quick moves)
* EmuBoost and Boost Limit (similar to feedforward but retaining a more organic feel, also EmuBoost and Feathered PIDs have a happy relationship)
* EmuFlight uses different methods to calculate dterm filtering than Betaflight (tuning dterm and dterm filters remains easier than before)
* GPS has been updated to allow for a sort of geofencing to make flying in French regions legal
* TPA is split into p, i and d 
* TPA can be a boosting factor now especially useful in conjunction with the iterm* 
* AKK VTX hack on each build (no longer the need to download a special branch for this!)
* This list keeps growing!