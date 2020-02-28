### Should I use a PT1 or BIQUAD on the dterm?
This is something we have been trying to figure out for a while. Some quadcopters seem to be happier with a PT1 while other quadcopters seem to prefer a BIQUAD. If you are having dterm noise problems I would suggest switching from a PT1 to a BIQUAD. Generally the PT1 seems to produce less problems than the BIQUAD, but in certain circumstances the BIQUAD is better.  PT1 filters less and therefore has less delay; however, BIQUAD filters more thoroughly. Overfiltering is a problem though and having to much of a good thing isn't good.

Notable Filtering resources:
 - https://oscarliang.com/betaflight-filtering/
 - https://github.com/betaflight/betaflight/wiki/Gyro-&-Dterm-filtering-recommendations
 - https://www.propwashed.com/notch-filter-practical-guide/
