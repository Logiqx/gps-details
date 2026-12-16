## Foreunner 70 - Aliasing Testing

Author: Michael George

Date: 12 Dec 2026



### Overview

Some insights can sometimes be gleaned by recording a brisk walk with devices recording at 1 Hz.

In the past this has been able to identify differences between COROS and Garmin watches using the Airoha AG335M.

This test aimed to compare the behaviour of the AG3352 against the AG3335M and uses Motion-GPS devices for reference.

The walk was split into two halves but since the observations were near-identical this report will focus on the second half of the walk.

Bear in mind that the walking speed during these tests is in the order of 3.5 knots.



### Setup

The left hand was testing the Forerunner 165 (AG3335MN) and Forerunner 70 (AG3352). Reference devices included one Motion GPS recording at 1 Hz and one Motion GPS recording at 5 Hz. The 5 Hz Motion records actual arm movements whilst the 1 Hz Motion is known to exhibit aliasing.

![20261212_153138](img/20261212_153138.jpg)

The right hand was testing the fenix 8 Pro (SYN4778) and fenix 7 Pro (AG3335M). Reference devices included one Motion GPS recording at 1 Hz and one Motion GPS recording at 5 Hz. The 5 Hz Motion records actual arm movements whilst the 1 Hz Motion is known to exhibit aliasing.

![20261212_153052](img/20261212_153052.jpg)





### APPro

#### Max Speed + 2 Seconds

The first image below shows the first half of the walk:

Forerunner 165 (top-left), Forerunner 70 (top-right), fenix 8 Pro (bottom-left), and fenix 7 Pro (bottom-right).

![20261212_155337](img/20261212_155337.jpg)

The second image shows the second half of the walk.

![20261212_161722](img/20261212_161722.jpg)

It is very noticeable how the max speed and 2 seconds are well over 8 knots on the Forerunner 165 and fenix 7 Pro, but under 6 knots on the Forerunner 70. The Forerunner 70 (AG3352) and fenix 8 Pro (SYN4778) see a significant dampening.



#### 100 m + 250 m

Similar observations were made for other statistics.

The Forerunner 165 and fenix 7 Pro show much higher 100 m speeds than the Forerunner 70 and fenix 8 Pro.

![20261212_155550](img/20261212_155550.jpg)

The difference was slightly less pronounced on the second half of the walk, but the general pattern was the same.

The Forerunner 165 and fenix 7 Pro are similar to each other and show higher 100 m speeds than the Forerunner 70 and fenix 8 Pro.

![20261212_161739](img/20261212_161739.jpg)



### GPS Metadata

Unfortunately Garmin have remove the GPS metadata records from their newer watches (including the fenix 8 Pro and Forerunner 70) so there is no opportunity to review that data.



### GPS Speedreader

Looking at the second half of the walk in GPS Speedreader shows the aliasing:

- Red is the 5 Hz Motion and shows something resembling the true speed of the receiver on a swinging arm
- Blue is the 1 Hz Motion and shows the aliasing effect when capturing speed once per second
- Magenta is the Forerunner 165 which exhibits aliasing very similar to the 1 Hz Motion
- Green is the Forerunner 70 which shows how the aliasing is still present but the amplitude is smaller

![speedreader](img/speedreader.png)

The period of the aliasing is approximately 30 seconds, whilst the arms are really swinging around once per second.

The Forerunner 165 exhibits aliasing with the same period as the 1 Hz Motion, Forerunner 165, and Forerunner 255.

The main difference is the amplitude which suggests some kind of filtering.



### Conclusion

These results indicate that there is some logic that is attenuating sudden changes of speed.

It is not clear whether the dampening of the arm speed is being applied by the AG3352 or Garmin.

The fact that the frequency / period of the aliased speeds is identical for all of the 1 Hz devices suggests that it might be the AG3352.
