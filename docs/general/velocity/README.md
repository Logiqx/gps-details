## SOG, COG, sAcc, cAcc

Author: Michael George

Date: 7 Dec 2026



### Introduction

GNSS receivers calculate their position and velocity in a reference frame known as Earth-Centred, Earth-Fixed (ECEF).

- Position (${x}, {y}, {z}$)
- Velocity (${v_x}, {v_y}, {v_z}$)

These are subsequently translated into the following:

- Position is converted to latitude, longitude, and height
- Velocity is converted to North, East, Down (NED) components (${v_n}, {v_e}, {v_d}$)
- Covariance matrices for position and velocity are rotated from ECEF to NED

Measures such as Speed Over Ground (SOG) and Course Over Ground (COG) are calculated from the NED components.



### Motivation

The calculations on this page illustrate how SOG, COG, sAcc, and cAcc are calculated within a typical GNSS receiver. The u-blox chipsets use the names `gSpeed`+ `headMot`+ `sAcc` + `headAcc` in messages such as `UBX-NAV-PVT` and `UBX-VEL-NED`.

All of the calculations on this page have been verified against the u-blox M10 using `UBX-NAV-PVT` and `UBX-NAV-COV`. It is worth noting that`UBX-NAV-PVT` contains `gSpeed` which is 2D, and `velN` + `velE` + `velD` which can be used to determine 3D speed.

This has answered questions such as whether `sAcc` and `headAcc` are 1-sigma, and whether `sAcc` relates to `gSpeed` (2D) or `speed` (3D) in `UBX-VEL-NED`. All of the verification was done in Excel and the workbook is available for download via this [link](SYRAC_E2_2026-12-05_19-20.xlsx).



### Notation and Coordinate Frame

The velocity vector ($\mathbf{v}$) contains the individual velocity components:

$$
\mathbf{v} = \left[\begin{matrix} v_{n} \\ v_{e} \\ v_{d} \end{matrix}\right]
$$

The velocity covariance matrix ($\mathrm{P}_v$) represents uncertainties in the velocity components:

$$
\mathrm{P}_v = 
\left[\begin{matrix}
\sigma_{v_{n}}^2 & \sigma_{v_{n} v_{e}} & \sigma_{v_{n} v_{d}} \\
\sigma_{v_{e} v_{n}} & \sigma_{v_{e}}^2 & \sigma_{v_{e} v_{d}} \\
\sigma_{v_{d} v_{n}} & \sigma_{v_{d} v_{e}} & \sigma_{v_{d}}^2
\end{matrix}\right]
$$

When working in 2D it is possible to use a simplified velocity vector:

$$
\mathbf{v} = \left[\begin{matrix} v_{n} \\ v_{e} \end{matrix}\right]
$$

The simplified velocity vector has the corresponding 2 x 2 covariance matrix:

$$
\mathrm{P}_{v}=\left[\begin{matrix}
\sigma_{v_{n}}^{2} & \sigma_{v_{n}v_{e}}\\
\sigma_{v_{e}v_{n}} & \sigma_{v_{e}}^{2}\end{matrix}\right]
$$

Covariance matrices are symmetrical so $\sigma_{v_{n}v_{e}}$ is equal to $\sigma_{v_{e}v_{n}}$.



### Speed Over Ground (SOG)

Speed Over Ground (SOG) is the magnitude (Euclidean norm) of the 2D velocity vector:

$$
s = \sqrt{v_{n}^2 + v_{e}^2}
$$



### Course Over Ground (COG)

Course Over Ground (COG) is the clockwise heading $\psi$ measured from North (azimuth):

$$
\psi = \mathrm{atan2}\>(v_{e},v_{n})
$$

It is worth noting that the parameters for $\mathrm{atan2}$ can vary on different platforms. This example works in Python.

The value of $\psi$ uses radians but can easily be converted to degrees:
$$
\psi_{\text{deg}} = \psi \cdot \frac{180^\circ}{\pi}
$$

Receivers typically normalise results by adding $2\pi$ (or $360^{\circ}$) when $\psi < 0$.



### Horizontal Speed Accuracy

The Jacobian vector ($\mathrm{J}_s$) contains the partial derivatives of speed ($s$) with respect to each velocity component:

$$
\mathrm{J}_s=\left[\begin{matrix}\frac{\partial s}{\partial v_{n}}&\frac{\partial s}{\partial v_{e}}\end{matrix}\right]
$$

Partial derivatives can be calculated using the power rule and the chain rule:

$$
\frac{\partial s}{\partial v_{n}} =
\frac{1}{2}(v_{n}^{2}+v_{e}^{2})^{-1/2}(2v_{n}) =
\frac{v_{n}}{\sqrt{v_{n}^{2}+v_{e}^{2}}} =
\frac{v_{n}}{s}
$$

$$
\frac{\partial s}{\partial v_{e}} =
\frac{1}{2}(v_{n}^{2}+v_{e}^{2})^{-1/2}(2v_{e}) =
\frac{v_{e}}{\sqrt{v_{n}^{2}+v_{e}^{2}}} =
\frac{v_{e}}{s}
$$

The partial derivatives can then be substituted back into the Jacobian vector:

$$
\mathrm{J}_s =
\left[\begin{matrix}\frac{v_{n}}{s} & \frac{v_{e}}{s}\end{matrix}\right]
$$

First-order variance propagation uses the linearised matrix multiplication $\sigma_s^2 \approx \mathrm{J}_s \mathrm{P}_v \mathrm{J}_s^T$:

$$
\sigma_{s}^{2} \approx
\left[\begin{matrix}\frac{v_{n}}{s}&\frac{v_{e}}{s}\end{matrix}\right]
\left[\begin{matrix}\sigma_{v_n}^{2}&\sigma_{v_{n}v_{e}}\\ \sigma_{v_{e}v_{n}}&\sigma_{v_e}^{2}\end{matrix}\right]
\left[\begin{matrix}\frac{v_{n}}{s}\\ \frac{v_{e}}{s}\end{matrix}\right]
$$

Multiplying the matrices together yields the expanded scalar equation for $\sigma_s^2$. The result has been re-factored based on the knowledge that $\sigma_{v_{n}v_{e}}$ is equal to $\sigma_{v_{e}v_{n}}$:

$$
\sigma_{s}^{2}\approx
\frac{v_{n}^{2} \sigma_{v_{n}}^{2} +
v_{e}^{2} \sigma_{v_{e}}^{2} +
2v_{n}v_{e} \sigma_{v_{n}v_{e}}}{s^2}
$$

The 1-sigma speed accuracy ($\sigma_{s}$) is calculated by taking the square root of $\sigma_s^2$:

$$
\sigma_s \approx \frac{1}{s} \cdot
\sqrt{v_{n}^2 \sigma_{v_{n}}^2 +
v_{e}^2 \sigma_{v_{e}}^2 +
2v_{n}v_{e} \sigma_{v_{n}v_{e}}}
$$

$\approx$ reflects a first-order Taylor expansion, which holds well when speed is high relative to velocity noise ($s \gg \sigma_s$) but breaks down near zero velocity.

Note: The speed terms cancel such that speed uncertainty is independent of speed $s^{0}$ assuming constant velocity covariance.



### Course Accuracy

The Jacobian vector ($\mathrm{J}_\psi$) contains the partial derivatives of heading ($\psi$) with respect to each velocity component:

$$
\mathrm{J}_\psi=\left[\begin{matrix}\frac{\partial \psi}{\partial v_{n}}&\frac{\partial \psi}{\partial v_{e}}\end{matrix}\right]
$$

Partial derivatives can be calculated using the quotient rule and the chain rule:

$$
\frac{\partial \psi}{\partial v_{n}} =
-\frac{v_{e}}{v_{n}^{2}+v_{e}^{2}} =
-\frac{v_{e}}{s^2}
$$

$$
\frac{\partial \psi}{\partial v_{e}} =
\frac{v_{n}}{v_{n}^{2}+v_{e}^{2}} =
\frac{v_{n}}{s^2}
$$

The partial derivatives can then be substituted back into the Jacobian vector:

$$
\mathrm{J}_\psi =
\left[\begin{matrix}-\frac{v_{e}}{s^2} & \frac{v_{n}}{s^2}\end{matrix}\right]
$$

Heading variance $\sigma_{\psi}^{2}$ in $\text{rad}^{2}$ is calculated by applying first-order error propagation:

$$
\sigma_{\psi}^{2} \approx
\left[\begin{matrix}-\frac{v_{e}}{s^2} & \frac{v_{n}}{s^2}\end{matrix}\right]
\left[\begin{matrix}\sigma_{v_n}^{2} & \sigma_{v_{n}v_{e}}\\
\sigma_{v_{e}v_{n}} & \sigma_{v_e}^{2}\end{matrix}\right]
\left[\begin{matrix}-\frac{v_{e}}{s^2}\\ \frac{v_{n}}{s^2}\end{matrix}\right]
$$

Multiplying the matrices together yields the expanded scalar equation for $\sigma_\psi^2$. The result has been re-factored based on the knowledge that $\sigma_{v_{n}v_{e}}$ is equal to $\sigma_{v_{e}v_{n}}$:

$$
\sigma_{\psi}^2 \approx \frac{v_{e}^{2}\sigma_{v_{n}}^{2}
+ v_{n}^{2}\sigma_{v_{e}}^{2} - 2v_{n}v_{e}\sigma_{v_{n}v_{e}}}{s^{4}}
$$

The 1-sigma heading accuracy ($\sigma_{\psi}$) is calculated by taking the square root of $\sigma_{\psi}^2$:

$$
\sigma_{\psi} \approx \frac{1}{s^2} \cdot
\sqrt{v_{e}^{2}\sigma_{v_{n}}^{2}
+ v_{n}^{2}\sigma_{v_{e}}^{2} - 2v_{n}v_{e}\sigma_{v_{n}v_{e}}}
$$

The value of $\sigma_{\psi}$ uses radians but can easily be converted to degrees:

$$
\sigma_{\psi,\text{deg}} = \sigma_\psi \cdot \frac{180^\circ}{\pi}
$$

$\approx$ reflects a first-order Taylor expansion, which holds well when speed is high relative to velocity noise ($s \gg \sigma_s$) but breaks down near zero velocity.

Note: The scaling of heading accuracy simplifies to $\frac{1}{s}$ meaning that it will be elevated at lower speeds.



### 2D vs 3D

The test data from the u-blox M10 appears to show that sAcc is reporting the 3D speed accuracy.

$$
s_\text{3D} = \sqrt{v_{n}^2 + v_{e}^2 + v_{d}^2}
$$

The 3D Jacobian fits sAcc in the test data better than the 2D formula described earlier in this document.

$$
\sigma_{s_\text{3D}} \approx \frac{1}{s_\text{3D}}\sqrt{v_{n}^{2}\sigma _{v_{n}}^{2}+v_{e}^{2}\sigma _{v_{e}}^{2}+v_{d}^{2}\sigma _{v_{d}}^{2}+2v_{n}v_{e}\sigma _{v_{n}v_{e}}+2v_{n}v_{d}\sigma _{v_{n}v_{d}}+2v_{e}v_{d}\sigma _{v_{e}v_{d}}}
$$

However, 2D speed accuracy and 3D speed accuracy are near-identical when there is no significant vertical velocity component, and it makes little to no difference for sports such as speed sailing.



### Summary of sAcc and cAcc

Some notes about speed accuracy (sAcc):

- sAcc relates to 3D speed for u-blox
- sAcc is the 1-sigma error estimate
- sAcc is an integer (mm/s)

Some notes about course accuracy (cAcc):

- cAcc is called headAcc by u-blox
- cAcc is the 1-sigma error estimate
- cAcc is a scaled integer (degrees \* 1e-5)
- cAcc will be elevated at lower speeds

General notes:

- To prevent `DivisionByZero` or `NaN` errors when speed approaches zero ($s \approx 0$), receivers often have a low-speed fallback (such as clamping uncertainty or outputting a default value for `cAcc`).
