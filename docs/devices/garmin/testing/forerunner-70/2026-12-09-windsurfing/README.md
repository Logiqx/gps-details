### Forerunner 70 - Dynamic Testing - Windsurfing

Author: Michael George

Date: 09 Dec 2026



### Introduction

Actual windsurfing and windfoiling makes up the majority of any watch testing.

This is an ongoing activity but results have been pulivshed after the first 6 sessions.



### Reviewing Individual Sessions

Sessions are always recorded with two Mini Motions as benchmark devices (recording at 5 Hz) and two Garmin watches. In these tests the Garmin watches are a fenix 8 Pro (Synaptics SYN4778) and Forerunner 70 (Airoha AG3352).

Visually inspecting the data in GPS Speedreader often helps to identify issues that don't necessarily show up in the best results. It should be noted that the 1 second lag caused by Garmin's FIT implementation is not deemed to be an issue.

![2026-12-14-speedreader](img/2026-12-14-speedreader.png)

Besides the visual inspection the best results from GPS Speedreader are also compared against the average of the two Motion Minis. The times of the runs are always checked so that the same runs are actually being compared. In this example it can be seen that the fenix 8 Pro was over-reporting by several tenths of a knot for 2 second results.

![2026-12-14-excel](img/2026-12-14-excel.png)



### Summary Statistics

To perform analysis across multiple sessions the sessions stats are converted to absolute values and then averaged. This serves as a simple comparison of the typical errors on the fenix 8 Pro and Forerunner 70.

IMPORTANT: These summary statistics are based on a very limited number of sessions.

![absolute-mean](img/absolute-mean.png)

The 95th percentile is perhaps a better metric than the mean:

![absolute-p95](img/absolute-p95.png)

Finally the worst figures are also shown by the max values:

![absolute-max](img/absolute-max.png)



### Observations

This is a summary of the first 6 sessions on the water, and many more test sessions need to be recorded.

- So far the results from the Forerunner 70 are comfortably within 0.2 kt of the Motions most of the time
- The worst 2 second result (so far) has been 0.3 kt on the Forerunner 70 which is better than the fenix 8 Pro
- The only category where the Forerunner 70 performs worse than the fenix 8 Pro is the hour



### Conclusions

These conclusions are just interim and based on a very limited amount of real-world test data.

- Generally speaking the Forerunner 70 has been performing well on the water and in general outperforms the fenix 8 Pro
- It sometimes fails to detect the full extent of a dip during gybes, and thus improves alphas by 0.1 to 0.2 kt
- Crashes can still result in erroneous readings and described on their own page - [link](../2026-12-13-crash/README.md)
- If further tests produce similar results the FR 70 will be a nice budget option, outperforming some more expensive models



### Next Steps

Keep testing an update the summary stats on this page periodically.

Perhaps 3 more sessions before Christmas and then further testing in the new year!