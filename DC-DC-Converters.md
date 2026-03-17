### Overview
Responsible for Converting an DC input voltage to an output DC voltage. These converters are known for their high efficiency, but noisy output voltages. For applications that need a stable output voltage, such as MEMS Sensors, RF electronics, etc, a low noise LDO and filter circuits are used downstream to remove unwanted/harmful noise.

### Application to ARCUIA
We utilize a Buck Converter to step-down the 2S LiPo battery voltage (7.4V Nominal) to 5V. This 5V supply is used for the Control Motors, Radio, and as input to the flight controller. Note: the flight controller runs at 3V3, therefore it is passed through an LDO to regulate the voltage down to 3V3. 


### Learn More
* [Good Technical Overview](https://www.monolithicpower.com/en/learning/mpscholar/power-electronics/dc-dc-converters/introduction-to-dc-dc-converters)
* [Youtube Video on Common Buck Converters](https://www.youtube.com/watch?v=PgTR7226sHU)
* [Reducing HF Noise in Buck Converters](https://www.monolithicpower.com/learning/resources/output-voltage-ripple-measurement-and-reduction-for-dc-dc-voltage-regulators?srsltid=AfmBOor-tmQ5SPHu-Yskn-c5fEUQpuyFPLDRF_WjolAhcLANOCRSb9r6)