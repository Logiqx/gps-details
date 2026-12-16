## Foreunner 70 - Indoor Testing

### Overview

GNSS testing will usually aim to optimise the performance of all of the devices. The Airoha AG3352 claims a number of advantages, and in theory, GPS L1C plus BeiDou B1C should outperform the usual GPS L1 C/A and BeiDou B1I. Both signals include data-free pilot channels, so receivers can use much longer coherent integration times (20 ms or more, compared to the usual 1 ms of the primary code) for greater weak-signal sensitivity. Additionally, their use of BOC modulation makes them significantly less prone to multipath interference.

Running a static test indoors was intended to test the Doppler-derived speed but also saw an impact on the precision of latitude and longitude when the signal is potentially degraded.



### Methodology

Total duration = 4 hours 10 mins, but the first 5 minutes and last 5 minutes are discarded.

Four different watches:

- Forerunner 70 (AG3352) - single band
- Forerunner 165 (AG3335MN) - single band
- Forerunner 255 (AG3335M) - single band
- fenix 7 Pro (AG3335M) - multi-band

![garmin-watches-labelled](img/garmin-watches-labelled.jpg)



### Observations

The images below show the data from the 4 watches in GPSResults. The grid size is 10 m and unlike outdoor static testing we see the position wander throughout the tests. Garmin watches ordinarily clamp the position when there is little movement but the degraded signal is enough to allow the static test to capture the movement.

The Forerunner 70 stands out in that there are no positional changes being recorded, presumably small enough for Garmin to clamp the position. The recorded speed (thanks to APPro Windsurf) is also much smaller than the other watches.

![gpsresults](img/gpsresults.png)



#### Speeds

- Speeds are 4 or 5 times higher than the outdoor static test - see [2026-11-27](../2026-11-27-static/README.md)
- Speeds are MUCH better on the Forerunner 70 than the other 3 watches
- The relative performance of all the watches seems consistent with the outdoor testing



#### Positions

- Latitude and longitude are being updated on all except the Forerunner 70
- Degradation of the signals for 3 of the watches ensure the changes in latitude / longitude are recorded
- Presumably the changes in latitude / longitude on the Forerunner 70 are so small that Garmin clamps the position



### Statistics

The chart below shows the mean speed (knots) and standard deviation for each watch.

![mean+stdev](img/mean+stdev.png)

The actual figures:

| device                       | points | max   | mean  | stddev |
| ---------------------------- | :----: | :----: | :----: | :----: |
| fenix 7 Pro (multi-band)     | 13685  | 1.179 | 0.287 | 0.173  |
| Forerunner 165 (single-band) | 14371  | 1.397 | 0.279 | 0.178  |
| Forerunner 255 (single-band) | 14369  | 1.433 | 0.317 | 0.187  |
| Forerunner 70 (single-band)  | 14374  | 0.308 | 0.045 | 0.030  |



The chart below shows various percentiles for each watch.

![percentiles](img/percentiles.png)

The actual figures:

| device                       | p50   | p68   | p95   | p99.7 | p100  |
| ---------------------------- | :----: | :----: | :----: | :----: | :----: |
| fenix 7 Pro  (multi-band)    | 0.254 | 0.345 | 0.617 | 0.907 | 1.179 |
| Forerunner 165 (single-band) | 0.254 | 0.345 | 0.617 | 0.943 | 1.397 |
| Forerunner 255 (single-band) | 0.290 | 0.381 | 0.671 | 1.016 | 1.433 |
| Forerunner 70 (single-band)  | 0.036 | 0.054 | 0.109 | 0.181 | 0.308 |



### Conclusions

The Forerunner 70 was the clear winner in these tests, but subsequent testing casts some doubt about how much of this is due to the raw GNSS performance vs internal filtering (either by Airoha or Garmin).

It is possible that variations in speed or position are being slightly dampened by internal filters; either the Kalman filter in the AG3352 or within Garmin's GPS software. Nevertheless the absence of large spikes (usually indicative of issues in real life) is very encouraging.
