### Should I use a PT1 or BIQUAD on the dterm?
* PT1 and BiQuad filtering is available for both gyro and dTerm independently.
* Some quadcopters seem to be happier with a PT1 while other quadcopters seem to prefer a BiQuad.
* gyro and dTerm LPF type can be set independently. 
* Generally the PT1 seems to produce less problems than the BIQUAD, but in certain circumstances the BIQUAD is better.
* PT1 filters less and therefore has less latency.
* PT1 may be more responsive.
* dTerm PT1 may be less tolerant of high dTerm values and propeller damage.
* BiQuad filters more thoroughly and therefore may have more latency.
* BiQuad over-filtering could be a problem though and having to much of a good thing isn't necessarily good for flying.
* dTerm BiQuad may be more tolerant of high dTerm values and propeller damage.

### Filter tuning is a must!
* Over-filtering can cause problems.
* Under-filtering can cause problems.
* EmuFlight stock defaults are fair for a 5" standard-frame quadcopter, but generally over-filter.
* The goal of filter tuning is to have a quad-specific tune that is neither over-filtered not under-filtered.

### Notable Filtering resources:
 - https://oscarliang.com/betaflight-filtering/
 - https://github.com/betaflight/betaflight/wiki/Gyro-&-Dterm-filtering-recommendations
 - https://www.propwashed.com/notch-filter-practical-guide/
