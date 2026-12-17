### Proprietary Airoha (PAIR) Commands

Author: Michael George

Date: 17 Dec 2026



### Overview

Proprietary Airoha (`$PAIR`) commands were considered in respect to [COROS smoothing](../../devices/coros/smoothing/update.md) and the [Forerunner 255](../../devices/garmin/review/airoha.md) in 2024.

Some of the most important / relevant commands are listed on this page, including the following:

- Accuracy Estimates
- Navigation Modes
- Fix Rate
- Power Saving Modes
- Other Settings

This page uses some of the original content of the COROS smoothing investigation, plus some recent discoveries.



### Accuracy Estimates

The following commands can be used to get 3D accuracy estimates from Airoha chipsets:

- `$PAIR030` PAIR_COMMON_GET_POS_XYZ includes 1-sigma accuracy estimate in meters
- `$PAIR031` PAIR_COMMON_GET_VEL_XYZ includes 1-sigma accuracy estimate in m/s

Quectel also provide the following proprietary command on their Airoha GNSS modules:

- `$PQTMVEL` includes estimate of 2D speed accuracy, 3D speed accuracy, and heading accuracy



### Navigation Modes

Airoha provide a number of activity modes which have different dynamic models, filters and limits.

The navigation mode is set by the following command:

- $PAIR080 PAIR_COMMON_SET_NAVIGATION_MODE

The table below is a brief summary:

|      |    Name    | Max Altitude (m) | Max Speed (m/s) |
| :--: | :--------: | :--------------: | :-------------: |
|  0   |   Normal   |      10000       |       100       |
|  1   |  Fitness   |      10000       |       30        |
|  2   |  Aviation  |      10000       |        ?        |
|  3   |  Balloon   |      80000       |        ?        |
|  4   | Stationary |      10000       |       10        |
|  5   |   Drone    |      10000       |       30        |
|  6   |     -      |        -         |        -        |
|  7   |  Swimming  |      10000       |       10        |
|  8   |     -      |        -         |        -        |
|  9   |    Bike    |      10000       |       30        |

Notes:

- Locosys say the default is "fitness", but the best for speed sailing would almost certainly be "normal" or perhaps "bike"
- The max speeds were taken from the Quectel [LC29H + LC79H](https://forums.quectel.com/uploads/short-url/gJTnPOK8MkEJIgLFR7QgjvrpUey.pdf) protocol specification



### Fix Rate

It is notable that when capturing raw data from Garmin devices using the same Airoha chipset, artefacts due to arm movement are evident. This is predictable (basic [sampling theory](https://en.wikipedia.org/wiki/Nyquist%E2%80%93Shannon_sampling_theorem)), but is described here because there is a chance it is related to the fix that Garmin implemented.

The example below is from a u-blox logger generating fix solutions at 10 Hz, but logging at 5 Hz and 1 Hz. The true cadence of the arm movement is captured by the 5 Hz data (red), but aliasing is clearly evident when logging at 1 Hz (blue).

![apparent fix](img/walking-motions.png)

This is well understood and explained by the Nyquist theorem, but it is interesting to note that the Forerunner 255 (red) exhibits the same aliasing as the 1 Hz u-blox chip (blue). The Forerunner 255 is using exactly the same AG3335M chip as the COROS watches.

![apparent fix](img/walking-fr-255.png)

The fix rate (and NMEA output rate) are set by the following proprietary Airoha (PAIR) commands:

- `$PAIR050` PAIR_COMMON_SET_FIX_RATE - default = 1000 ms
- `$PAIR062` PAIR_COMMON_SET_NMEA_OUTPUT_RATE - default = every 1 fix, range = 0 to 20



### Power Saving

Power saving is attractive for sports such as running and cycling but they are unnecessary for windsurfing / speedsurfing. Power saving comes at the expense of data quality which in most sports is not hugely important, but for a sport that measures performance using instantaneous top speeds, power saving is highly undesirable.

The speedsurfing community have long been aware that low power settings can significantly impact GPS accuracy. A blog [post](https://boardsurfr.blogspot.com/2014/07/low-power-is-bad.html) by the author of the [GPS Speedreader](https://github.com/prichterich/GPS-Speedreader/) discussed this topic back in 2014.

An overview of power saving on the AG3335M is on the Airoha website:

- [Low Power Dual-frequency Multi-constellation GNSS Receiver Designed for Wearable Applications (AG3335 Series) [ION GNSS+ 2022]](https://www.airoha.com/products/p/VXKPfHI9iDCvsRWN).

#### Power Saving Modes

Airoha chipsets provide a number of different power saving modes:

- GPS Low Power (GLP)
- Periodic Power Saving
- Ultra Low Power (ULP)
- Adaptive L5 (ADP)
- Duty Tracking Mode (DTM)
- Fitness Low Power (FLP)
- Adaptive Low Power (ALP)

#### Power Saving Commands

The following commands can be used to enable / disable the power saving modes:

- `$PAIR680` PAIR_GLP_ENABLE - only applies to fitness navigation mode at 1 Hz with GPS only
- `$PAIR690` PAIR_PERIODIC_SET_MODE - designed for asset tracking, livestock monitoring, etc
- `$PAIR700` PAIR_ULP_ENABLE - only applies to fitness navigation mode at 1 Hz
- `$PAIR710` PAIR_ADP_L5_ENABLE - only applies to fitness navigation mode at 1 Hz
- `$PAIR720` PAIR_DTM_ENABLE - reduces position updates to every 2, 5, or 10 seconds
- `$PAIR730` PAIR_FLP_ENABLE - only applies to fitness navigation mode at 1 Hz
- `$PAIR732` PAIR_ALP_ENABLE - only applies to normal and fitness navigation modes

All of these power saving features should be disabled for speedsurfing and windsurfing activities.



### Other Settings

#### Input / Output Filters

Settings pertinent to the quality of PVT solutions, essentially input and output filters:

- `$PAIR058` PAIR_COMMON_SET_MIN_SNR - default = 9
- `$PAIR060` PAIR_COMMON_SET_ESTIMATED_NUM - default = 0
- `$PAIR064` PAIR_COMMON_SET_HACC_LIMIT - default = 0 (disabled)
- `$PAIR068` PAIR_COMMON_SET_HDOP_THRESHOLD = 0 (disabled)
- `$PAIR070` PAIR_COMMON_SET_STATIC_THRESHOLD = 0 (disabled)
- `$PAIR072` PAIR_COMMON_SET_ELEV_MASK - default = 5

#### Active Interference Cancellation

Active Interference Cancellation (AIC) may be useful:

- `$PAIR074` PAIR_COMMON_SET_AIC_ENABLE

#### CPU Frequency

CPU frequency may need to be changed for higher output rates:

- `$PAIR106` PAIR_COMMON_SET_CPU_FREQ_LEVEL

#### BeiDou B1C

Support for BeiDou B1C is specific to the AG3352 and not available on the AG3335M:

- `$PAIR158` PAIR_COMMON_SET_B1C_ENABLE

#### Immediate Speed Mode

Immediate Speed Mode is described by [Locosys](https://www.locosystech.com/en/page/Command-list.html?googsrc=ai-uk), and may be the cause of aliasing on Garmin watches:

- `$PAIR160` PAIR_COMMON_SET_IMMEDIATE_SPEED_MODE - default = 0 (disabled)



### References

Third party documentation that describes the various proprietary Airoha (PAIR) commands.

- [Locosys Commands List](https://www.locosystech.com/Templates/att/LOCOSYS_AG3335M,MN%20Product_Command%20List_v1.1(SDK_3.2.1).pdf?lng=en) - AG3335M + AG3335MN
- [Locosys Commands List](https://www.locosystech.com/Templates/att/LOCOSYS_AG3352Q%20Product_Command%20List_v1.1(SDK_3.2.1).pdf?lng=en) - AG3352Q
- [SIMCom SIM68D Series NMEA Message User Guide](https://en.simcom.com/technical_files.html?pro_cat=10&pro_li=71&time=0&filetype=0) - confirmed as [AG3335M](https://www.avnet.com/wps/wcm/connect/onesite/3a0ea576-cf1b-4a79-8479-5fff508b3c01/EBV-IoT+-+SIMCom+GNSS+Modules+Info+Sheet.pdf?MOD=AJPERES&CVID=nxzMVxi&CVID=nxvsTVu&srsltid=AfmBOopCaoUOA7bpMqRLKpTbZg2-YQLGgqttJoFp0sA4-TuMiJUObcdp)
- [Quectel LC29H Series & LC79H (AL) GNSS Protocol Specification](https://forums.quectel.com/uploads/short-url/gJTnPOK8MkEJIgLFR7QgjvrpUey.pdf) - confirmed as [AG3335 platform](https://www.quectel.com/news-and-pr/gnss-lc29h-launch/)
- [Quectel LC26G, LC76G, LC86G - Protocol specification](https://www.sigmaelectronica.net/wp-content/uploads/2024/07/quectel_lc26gablc76glc86g_series_gnss_protocol_specification_v1-4.pdf) - confirmed as AG3352
- [REYAX RYS352x PAIR Command Guide](https://robu.in/wp-content/uploads/2024/07/RYS352x_PAIR_Command_Guide.pdf)

