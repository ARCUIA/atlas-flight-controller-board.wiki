### Overview
Power Supply Rejection Ratio (PSRR) is a spec that measures a power supply's ability to reject AC noise. Its equation is as follows:
PSSR<sub>dB</sub> = 20*log<sub>10</sub>(V<sub>in</sub>(AC)/V<sub>out</sub>(AC)). 

### Application to ARCUIA
We use PSRR in ARCUIA when picking out LDO regulators. We aim for a higher PSRR to smooth out the V<sub>ripple</sub> from the upstream buck converter. We pair the Buck Converter with the LDO to extract the efficiency of a buck converter (~95%) with the stable, low-noise output of the LDO (~48μV<sub>rms</sub>), while avoiding the V<sub>ripple</sub> (~1-3% V<sub>out</sub>), and harmonics (~20-300MHz) of the buck converter and the low efficiency of the LDO (P<sub>dissipated</sub> = (V<sub>in</sub>-V<sub>out</sub>)*I<sub>Load</sub>). Together they act symbiotically.

### Learn More
[Phil's Lab Youtube Video](https://www.youtube.com/watch?v=6Po74q4gMBU)

### Related Topics
* Reducing HF Noise in Buck Converters can be found on the [DC-DC-Converter-Page](DC-DC-Converters)