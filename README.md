# inductor-rf-verilog-a-models

Verilog-A models for RF inductors, designed for use with ngspice and OpenVAF.

## Features

- Frequency-dependent resistance and inductance due to skin effect
- Five-stage RL network for skin effect approximation
- Automatic calculation of parasitic capacitance from the self-resonant frequency
- Adjustable parasitic resonance loss
- Parasitic pad capacitance and interconnect inductance
- Predefined models fitted to manufacturer characteristic data
- Support for instance-level parameter configuration

## Requirements

- ngspice with OSDI support
- OpenVAF

## Model

The `inductor_rf` module is a three-terminal inductor model consisting of two signal terminals (`p1`, `p2`) and a ground terminal (`gnd`).

### Equivalent Circuit

![RF Inductor Equivalent Circuit](images/inductor_rf_equivalent_circuit.png)

The intrinsic inductor consists of a main inductance, a DC series resistance, and a five-stage skin effect network. A parasitic capacitance with a series loss resistance is connected in parallel with the intrinsic inductor.

### Model Parameters

| Parameter | Description | Unit | Default |
|---|---|---|---:|
| `l` | Nominal inductance | H | 100e-9 |
| `rdc` | DC series resistance | Ω | 0.5 |
| `srf` | Self-resonant frequency | Hz | 2.0e9 |
| `rp` | Parasitic capacitance series resistance | Ω | 25.0 |
| `k_skin` | Skin effect coefficient | Ω/√Hz | 1.0e-4 |
| `alpha_skin` | Skin effect inductance ratio | — | 0.1 |
| `ratio_skin` | Skin effect cutoff frequency ratio | — | 4.0 |
| `cpad1` | Parasitic capacitance from pad 1 to ground | F | 0.0 |
| `cpad2` | Parasitic capacitance from pad 2 to ground | F | 0.0 |
| `lwire1` | Parasitic inductance of interconnect 1 | H | 0.0 |
| `lwire2` | Parasitic inductance of interconnect 2 | H | 0.0 |

### Skin Effect

The skin effect network consists of five parallel RL stages connected in series. The network approximates the increase in resistance and the decrease in internal inductance with increasing frequency.

The frequency-dependent resistance due to skin effect is approximately proportional to the square root of frequency:

$$
R_{\mathrm{skin}}(f) \approx k_{\mathrm{skin}}\sqrt{f}
$$

The nominal inductance is divided into the main inductance and the total inductance of the skin effect network:

$$
L_{\mathrm{main}} = (1-\alpha_{\mathrm{skin}})L
$$

$$
L_{\mathrm{skin}} = \alpha_{\mathrm{skin}}L
$$

The resistance and inductance of each stage are geometrically distributed:

$$
R_i = R_0 a^{i/2}
$$

$$
L_i = L_0 a^{-i/2}
$$

where $a$ is the cutoff frequency ratio (`ratio_skin`) and $i=0,1,\ldots,N-1$. The number of stages $N$ is fixed at five.

The inductance of the first stage is calculated as

$$
L_0 =
\frac{L_{\mathrm{skin}}}
{\displaystyle\sum_{i=0}^{N-1}a^{-i/2}}
$$

The resistance of the first stage is calculated as

$$
R_0 =
\frac{k_{\mathrm{skin}}^2(\sqrt{a}-1)^2}
{2\pi L_0}
$$

The cutoff frequency of each stage is given by

$$
f_i = \frac{R_i}{2\pi L_i}
= f_0 a^i
$$

The resulting impedance of the skin effect network is

$$
Z_{\mathrm{skin}}(j\omega) =
\sum_{i=0}^{N-1}
\frac{j\omega L_i R_i}
{R_i+j\omega L_i}
$$

At low frequencies, the total inductance of the intrinsic inductor approaches the nominal inductance:

$$
L_{\mathrm{main}}+\sum_{i=0}^{N-1}L_i=L
$$

### Self-Resonance

The intrinsic parasitic capacitance is calculated from the specified self-resonant frequency and nominal inductance:

$$
C_p = \frac{1}{(2\pi f_{\mathrm{SRF}})^2 L}
$$

A series resistance $R_p$ is included in the parasitic capacitance branch to account for additional losses around the self-resonant frequency.

The impedance of the intrinsic inductor is given by

$$
Z_s(j\omega) =
R_{\mathrm{dc}}+j\omega L_{\mathrm{main}}
+Z_{\mathrm{skin}}(j\omega)
$$

$$
Z(j\omega) =
\left(
\frac{1}{Z_s(j\omega)}
+\frac{1}{R_p+\frac{1}{j\omega C_p}}
\right)^{-1}
$$

The actual self-resonant frequency may differ from the specified value due to the frequency dependence of inductance and parasitic losses.

### Mounting Parasitics

Parasitic capacitances (`cpad1`, `cpad2`) and interconnect inductances (`lwire1`, `lwire2`) can be specified to account for PCB mounting effects.

These parameters are set to zero by default.

## Supported Components

The following component-specific models are defined in `pre_osdi_inductor_rf_models.spice`.

### Murata LQW18AN Series

Wire-wound RF inductors in the 0603 / 1608 Metric package.

The following plots compare the simulated inductance, Q factor, and impedance with manufacturer characteristic data.

| Model Name | Inductance | Q Factor | \|Z\| |
|---|:---:|:---:|:---:|
| `lqw18an_10n` | <a href="images/lqw18an_10n_inductance.png"><img src="images/lqw18an_10n_inductance.png" width="200"></a> | <a href="images/lqw18an_10n_q.png"><img src="images/lqw18an_10n_q.png" width="200"></a> | <a href="images/lqw18an_10n_z.png"><img src="images/lqw18an_10n_z.png" width="200"></a> |
| `lqw18an_15n` | <a href="images/lqw18an_15n_inductance.png"><img src="images/lqw18an_15n_inductance.png" width="200"></a> | <a href="images/lqw18an_15n_q.png"><img src="images/lqw18an_15n_q.png" width="200"></a> | <a href="images/lqw18an_15n_z.png"><img src="images/lqw18an_15n_z.png" width="200"></a> |
| `lqw18an_22n` | <a href="images/lqw18an_22n_inductance.png"><img src="images/lqw18an_22n_inductance.png" width="200"></a> | <a href="images/lqw18an_22n_q.png"><img src="images/lqw18an_22n_q.png" width="200"></a> | <a href="images/lqw18an_22n_z.png"><img src="images/lqw18an_22n_z.png" width="200"></a> |
| `lqw18an_33n` | <a href="images/lqw18an_33n_inductance.png"><img src="images/lqw18an_33n_inductance.png" width="200"></a> | <a href="images/lqw18an_33n_q.png"><img src="images/lqw18an_33n_q.png" width="200"></a> | <a href="images/lqw18an_33n_z.png"><img src="images/lqw18an_33n_z.png" width="200"></a> |
| `lqw18an_47n` | <a href="images/lqw18an_47n_inductance.png"><img src="images/lqw18an_47n_inductance.png" width="200"></a> | <a href="images/lqw18an_47n_q.png"><img src="images/lqw18an_47n_q.png" width="200"></a> | <a href="images/lqw18an_47n_z.png"><img src="images/lqw18an_47n_z.png" width="200"></a> |
| `lqw18an_68n` | <a href="images/lqw18an_68n_inductance.png"><img src="images/lqw18an_68n_inductance.png" width="200"></a> | <a href="images/lqw18an_68n_q.png"><img src="images/lqw18an_68n_q.png" width="200"></a> | <a href="images/lqw18an_68n_z.png"><img src="images/lqw18an_68n_z.png" width="200"></a> |
| `lqw18an_100n` | <a href="images/lqw18an_100n_inductance.png"><img src="images/lqw18an_100n_inductance.png" width="200"></a> | <a href="images/lqw18an_100n_q.png"><img src="images/lqw18an_100n_q.png" width="200"></a> | <a href="images/lqw18an_100n_z.png"><img src="images/lqw18an_100n_z.png" width="200"></a> |
| `lqw18an_150n` | <a href="images/lqw18an_150n_inductance.png"><img src="images/lqw18an_150n_inductance.png" width="200"></a> | <a href="images/lqw18an_150n_q.png"><img src="images/lqw18an_150n_q.png" width="200"></a> | <a href="images/lqw18an_150n_z.png"><img src="images/lqw18an_150n_z.png" width="200"></a> |
| `lqw18an_220n` | <a href="images/lqw18an_220n_inductance.png"><img src="images/lqw18an_220n_inductance.png" width="200"></a> | <a href="images/lqw18an_220n_q.png"><img src="images/lqw18an_220n_q.png" width="200"></a> | <a href="images/lqw18an_220n_z.png"><img src="images/lqw18an_220n_z.png" width="200"></a> |
| `lqw18an_330n` | <a href="images/lqw18an_330n_inductance.png"><img src="images/lqw18an_330n_inductance.png" width="200"></a> | <a href="images/lqw18an_330n_q.png"><img src="images/lqw18an_330n_q.png" width="200"></a> | <a href="images/lqw18an_330n_z.png"><img src="images/lqw18an_330n_z.png" width="200"></a> |
| `lqw18an_470n` | <a href="images/lqw18an_470n_inductance.png"><img src="images/lqw18an_470n_inductance.png" width="200"></a> | <a href="images/lqw18an_470n_q.png"><img src="images/lqw18an_470n_q.png" width="200"></a> | <a href="images/lqw18an_470n_z.png"><img src="images/lqw18an_470n_z.png" width="200"></a> |

## Usage

Compile `inductor_rf.va` using OpenVAF and place the generated `inductor_rf.osdi` file in the `osdi` directory.

On Windows, the provided `compile.bat` can be used to compile the model.

Load the OSDI model and the predefined model definitions:

```spice
.include 'pre_osdi_inductor_rf_models.spice'
```

### Predefined Models

```spice
N1 p1 p2 0 lqw18an_10n
N2 p3 p4 0 lqw18an_100n
N3 p5 p6 0 lqw18an_470n
```

Model parameters can also be specified individually for each instance.

```spice
N1 p1 p2 0 lqw18an_100n cpad1=50f cpad2=50f
```

### Custom Model

```spice
.model custom_inductor inductor_rf (
+ l=100n rdc=0.5 srf=2.0G rp=25
+ k_skin=1.0e-4 alpha_skin=0.1 ratio_skin=4.0
+ )

N1 p1 p2 0 custom_inductor
```

## Examples

The `examples` directory contains simulation examples demonstrating the frequency-dependent characteristics of RF inductors.

- [`lqw18an_test.spice`](examples/lqw18an_test.spice)

  Inductance, Q factor magnitude, and impedance magnitude of a 100 nH inductor in the LQW18AN series, extracted from AC analysis over a frequency range of 10 MHz to 3 GHz.

- [`skin_effect.spice`](examples/skin_effect.spice)

  Frequency-dependent series resistance due to skin effect over a frequency range of 100 kHz to 3 GHz. At low frequencies, the series resistance is dominated by the DC resistance, while at higher frequencies, it increases approximately in proportion to the square root of frequency.

## Notes

- The skin effect network provides a finite-stage approximation of frequency-dependent resistance and inductance.
- Magnetic saturation, temperature dependence, DC bias dependence, and other nonlinear effects are not included.
- Mounting parasitics depend on the PCB stack-up, pad geometry, and interconnect layout.
- The predefined models are independently developed approximations based on manufacturer characteristic data and are not official manufacturer-provided models.
- Relative paths used by `pre_osdi` depend on the ngspice working directory.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
