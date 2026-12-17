## Garmin Forerunner 70

### Background

Garmin testing during 2025 highlighted GNSS performance of the [vívoactive 6](../../watches/vivoactive.md) was much better than the vívoactive 5. Two of the possible reasons were thought to be a new GNSS chipset, and / or an improved antenna design. When internal photos from the [FCC](https://fccid.io/IPH-04951) were released it was seen that the vívoactive 6 was using the [AG3352](https://www.airoha.com/products/p/zy4r082hgNywp1bg) which is the latest single-band GNSS chipset from Airoha.

The FCC photos of the [Forerunner 170](../../watches/forerunner.md) also show an AG3352, so a Forerunner 70 was purchased to evaluate its performance. It should be noted that FIT files from the vívoactive 6 and Forerunner 70 both share the same GPS product number (4548). They have slightly different version numbers for their GPS software, so implementation details may differ slightly on the two watches.

This document describes the various tests that have been performed on the Forerunner 70 and shares the current findings, pending further testing.



### Approach

A variety of tests are performed to understand the GNSS behaviour on the Forerunner 70.

- Static testing - outdoors
- Static testing - indoors
- Aliasing testing - walking
- Dynamic testing - driving
- Dynamic testing - windsurfing + windfoiling
- Crash analysis

Testing is an ongoing process but the some of the findings have been documented before drawing any final conclusions.



### Test Reports

Each test has its own report which describes the process and includes photos.

| Approach                                    | When                                                   | Comments                                        |
| ------------------------------------------- | ------------------------------------------------------ | ----------------------------------------------- |
| Static testing -  outdoors                  | [2026-11-27](2026-11-27-static/README.md)              | Very good                                       |
|                                             | 2026-11-29                                             | Very good                                       |
| Static testing - indoors                    | [2026-12-12](2026-12-12-indoors/README.md)             | Exceptional                                     |
| Aliasing testing - walking                  | [2026-12-12](2026-12-12-aliasing/README.md)            | Suggests some filtering                         |
| Dynamic testing - driving                   | [2026-12-13](2026-12-13-driving/README.md)             | Suggests some filtering                         |
| Dynamic testing - windsurfing + windfoiling | [2026-12-09](2026-12-09-windsurfing/README.md) onwards | Decent, beating the fenix 8 Pro          |
| Crash analysis                              | [2026-12-13](2026-12-13-crash/README.md) onwards       | Like all watches... slightly problematic |



### Observations

A quick summary of the observations, but readers are advised to read the individual test reports.

- Very good static testing results
- Exceptional results indoors
- Some kind of filtering appears to be implemented on the Forerunner 70
- The Forerunner 70 appears to be more accurate on the water than the fenix 8 Pro
- Distances from the Forerunner 70 generally seem to be a bit higher than the other devices



### Filtering Thoughts

Trawling through various documents listing Proprietary Airoha (PAIR) commands something jumped out.

- `$PAIR160` PAIR_COMMON_SET_IMMEDIATE_SPEED_MODE - default = 0 (disabled)

Locosys states "This mode results in greater acceleration and less smoothing of speed than normal mode".

See the page of [PAIR commands](../../../../chipsets/airoha/settings.md) for more details, and the Locosys documentation that describes `$PAIR160`.



### Interim Conclusions

The Forerunner appears to perform pretty well on the water and especially good for a low budget.

It is not clear whether the static test results have been improved by the filtering, or the raw GNSS performance.

The filtering exhibited in the driving test is not ideal, but on the water tests have been better than the fenix 8 Pro.

A lot more testing needs to be done on the water but the framework is now in place for further testing.



### Next Steps

Further testing is required before drawing any final conclusions about the Forerunner 70.

- The driving test needs to be repeated using an activity such as windsurf, kitesurf, waterski, or jetski
- Further on-the-water testing and updated summary statistics to compare the fenix 8 Pro and Forerunner 170
