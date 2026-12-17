### Airoha GNSS Settings

Author: Michael George

Date: 17 Dec 2026



### Overview

I first investigated Airoha commands when investigating [COROS smoothing](../../devices/coros/smoothing/update.md) in Aug 2024.

Topics on this page include:

- Activity Modes
- Fix Rate
- Power Saving Modes
- Other Settings

I have copied some of the original content from the COROS investigation, and included some additions.



### Activity Modes

Airoha provide a number of activity modes which have different dynamic models, filters and limits.

The navigation mode is set by the following proprietary Airoha (PAIR) command:

- 080 PAIR_COMMON_SET_NAVIGATION_MODE

The table below is a brief summary:

|      | Name       | Max Altitude (m) | Max Speed (m/s) |
| ---- | ---------- | ---------------- | --------------- |
| 0    | Normal     | 10000            | 100             |
| 1    | Fitness    | 10000            | 30              |
| 2    | Aviation   | 10000            | ?               |
| 3    | Balloon    | 80000            | ?               |
| 4    | Stationary | 10000            | 10              |
| 5    | Drone      | 10000            | 30              |
| 6    | ?          | ?                | ?               |
| 7    | Swimming   | 10000            | 10              |
| 8    | ?          | ?                | ?               |
| 9    | Bike       | 10000            | 30              |

Locosys say the default is "fitness", but the best for speed sailing would almost certainly be "normal".



### Fix Rate

It is notable that when capturing raw data from Garmin devices using the same Airoha chipset, artefacts due to arm movement are evident. This is predictable (basic [sampling theory](https://en.wikipedia.org/wiki/Nyquist%E2%80%93Shannon_sampling_theorem)), but is described here because there is a chance it is related to the fix that Garmin implemented.

The example below is from a u-blox logger generating fix solutions at 10 Hz, but logging at 5 Hz and 1 Hz. The true cadence of the arm movement is captured by the 5 Hz data (red), but aliasing is clearly evident when logging at 1 Hz (blue).

![apparent fix](img/walking-motions.png)

This is well understood and explained by the Nyquist theorem, but it is interesting to note that the Forerunner 255 (red) exhibits the same aliasing as the 1 Hz u-blox chip (blue). The Forerunner 255 is using exactly the same AG3335M chip as the COROS watches.

![apparent fix](img/walking-fr-255.png)

The fix rate (and NMEA output rate) are set by the following proprietary Airoha (PAIR) commands:

- 050 PAIR_COMMON_SET_FIX_RATE - default = 1000 ms
- 062 PAIR_COMMON_SET_NMEA_OUTPUT_RATE - default = every 1 fix, range = 0 to 20



### Power Saving Modes

Airoha chipsets provide a number of different power saving modes:

- GPS Low Power (GLP)
- Periodic Power Saving
- Ultra Low Power (ULP)
- Adaptive L5 (ADP)
- Duty Tracking Mode (DTM)
- Fitness Low Power (FLP)
- Adaptive Low Power (ALP)

Power saving options are attractive for sports such as running and cycling but they are unnecessary for windsurfing / speedsurfing. Power saving comes at the expense of data quality which in most sports is not hugely important, but for a sport that measures performance using instantaneous top speeds, power saving is highly undesirable.

The speedsurfing community have long been aware that low power settings can significantly impact GPS accuracy. A blog [post](https://boardsurfr.blogspot.com/2014/07/low-power-is-bad.html) by the author of the [GPS Speedreader](https://github.com/prichterich/GPS-Speedreader/) discussed this topic back in 2014.

The following proprietary Airoha (PAIR) commands can be used to enable / disable power saving features:

- 680 PAIR_GLP_ENABLE - only applies to 1 Hz, GPS only, fitness navigation mode
- 690 PAIR_PERIODIC_SET_MODE
- 700 PAIR_ULP_ENABLE - only applies to fitness navigation mode, and not periodic mode
- 710 PAIR_ADP_L5_ENABLE - only applies to 1 Hz, periodic mode, fitness navigation mode
- 720 PAIR_DTM_ENABLE
- 730 PAIR_FLP_ENABLE - only applies to fitness navigation mode
- 732 PAIR_ALP_ENABLE - only applies to normal and fitness navigation modes

All of these power saving features should be disabled for speedsurfing and windsurfing activities.



### Other Settings

Settings pertinent to the quality of PVT solutions, essentially input and output filters:

- 058 PAIR_COMMON_SET_MIN_SNR - default = 9
- 060 PAIR_COMMON_SET_ESTIMATED_NUM - default = 0
- 064 PAIR_COMMON_SET_HACC_LIMIT - default = 0 (disabled)
- 068 PAIR_COMMON_SET_HDOP_THRESHOLD = 0 (disabled)
- 070 PAIR_COMMON_SET_STATIC_THRESHOLD = 0 (disabled)
- 072 PAIR_COMMON_SET_ELEV_MASK - default = 5

Active interference cancellation (AIC) may be desirable:

- 074 PAIR_COMMON_SET_AIC_ENABLE

CPU frequency may need to be changed for higher output rates:

- 106 PAIR_COMMON_SET_CPU_FREQ_LEVEL

Support for BeiDou B1C is specific to the AG3352 and not available on the AG3335M:

- 158 PAIR_COMMON_SET_B1C_ENABLE



### References

Third party documentation that describes the various proprietary Airoha (PAIR) commands.

- [Locosys Commands List](https://www.locosystech.com/Templates/att/LOCOSYS_AG3335M,MN%20Product_Command%20List_v1.1(SDK_3.2.1).pdf?lng=en) - AG3335M
- [SIMCom SIM68D Series NMEA Message User Guide](https://en.simcom.com/technical_files.html?pro_cat=10&pro_li=71&time=0&filetype=0) - confirmed as [AG3335M](https://www.avnet.com/wps/wcm/connect/onesite/3a0ea576-cf1b-4a79-8479-5fff508b3c01/EBV-IoT+-+SIMCom+GNSS+Modules+Info+Sheet.pdf?MOD=AJPERES&CVID=nxzMVxi&CVID=nxvsTVu&srsltid=AfmBOopCaoUOA7bpMqRLKpTbZg2-YQLGgqttJoFp0sA4-TuMiJUObcdp)
- [Quectel LC29H Series & LC79H (AL) GNSS Protocol Specification](https://forums.quectel.com/uploads/short-url/gJTnPOK8MkEJIgLFR7QgjvrpUey.pdf) - confirmed as [AG3335 platform](https://www.quectel.com/news-and-pr/gnss-lc29h-launch/)
- [Quectel LC26G, LC76G, LC86G - Protocol specification](https://www.sigmaelectronica.net/wp-content/uploads/2024/07/quectel_lc26gablc76glc86g_series_gnss_protocol_specification_v1-4.pdf) - confirmed as AG3352
- [REYAX RYS352x PAIR Command Guide](https://robu.in/wp-content/uploads/2024/07/RYS352x_PAIR_Command_Guide.pdf)

