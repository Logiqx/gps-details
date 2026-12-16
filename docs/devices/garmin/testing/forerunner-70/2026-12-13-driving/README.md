### Forerunner 70 - Dynamic Testing - Driving

Author: Michael George

Date: 13 Dec 2026



### Introduction

A short test circuit can be used to test how a GPS reacts to acceleration and deceleration. Three laps of this circuit equate to around 4 km.

![test-track](img/test-track.png)



### Setup

Four Garmin watches were tested simultaneously:

- fenix 8 Pro (SYN4778), fenix 7 Pro (AG3335M), Forerunner 70 (AG3352), Forerunner 255 (AG3335M)

Two Motions were also recording at 5 Hz as benchmark devices.

![20261213_160806](img/20261213_160806.jpg)



### Results

The fenix devices performed pretty well. They both captured the dynamics accurately, and the 1 second delay of the fenix 7 Pro is fairly common on Garmin watches. It is related to how records are saved to FIT files and not considered problematic.

![fenix](img/fenix.png)

The Forerunner 255 was fine, but the Forerunner 70 was sometimes over or under reading. This hasn't really been observed on the water, so it is not clear whether it is related the the generic activity (Wingfoiling in APPro), or just more subtle on the water.

![forerunner](img/forerunner.png)



### Observations

It would appear that either the AG3352 or Garmin are implementing some kind of filtering. The Forerunner 70 is not capturing the vehicle dynamics as faithfully as the other watches which is a little disappointing after such promising static tests.



### Next Steps

This test really needs to be repeated using an activity mode which would not usually be expected to perform any filtering:

- Windsurf
- Kitesurf
- Waterski
- Jetski

It may be that Garmin are doing something different for the "other" activity, and thus impacting the results on this page.
