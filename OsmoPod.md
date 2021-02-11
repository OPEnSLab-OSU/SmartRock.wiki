## OsmoPod V1.0 Sensor Package

More information about the OsmoPod can be found [Here](https://github.com/OPEnSLab-OSU/PNNLFluxV1/wiki/OsmoPod)

### Bill of Materials

Item Description | Notes | Quantity per 1 SR | Part Number | Dist. Website 
------ | ------ | ------ | ------- | ------
OsmoPod_Shield | Laser cut from 1/16" extruded acrylic sheet. | 1 | #### | [McMasterCarr](https://www.mcmaster.com/8589K11/)
OsmoPod PCB |  | 1 | #### | 
10k Resistor | Soldered onto PCB | 2 | RR1220P-103-D | [Digi-Key](https://www.digikey.com/en/products/detail/susumu/RR1220P-103-D/432854)
100nF Capacitor | Soldered onto PCB | 1 | CL21F104ZBCNNNC | [Digi-key](https://www.digikey.com/en/products/detail/samsung-electro-mechanics/CL21F104ZBCNNNC/3889093)
MS5803 Sensor | Pressure and temperature sensor. | 1 | MS580302BA01-00 | [Digi-key](https://www.digikey.com/en/products/detail/te-connectivity-measurement-specialties/MS580302BA01-00/5277629)
Long Male Headers | EC probes for sensing. | 1 | 400 | [Adafruit](https://www.adafruit.com/product/400)
2-pin Male JST | EC probe wires. | 1 | B07449V33P | [Amazon](https://www.amazon.com/Shappy-Pieces-Connector-Silicone-Female/dp/B07449V33P/)
4-pin Male JST | I2C wires for MS5803. | 1 | 4330130986 | [Amazon](https://www.amazon.com/2-0MM-Female-Single-Connector-Wires/dp/B0732MMD7K)
1/4" Heat Shrink | about 1/2" long | 1 |  |

### OsmoPod Assembly Guide

Please read through the entire assembly guide before you begin.

1. Start by _*lightly_ tinning one of the OsmoPod board traces. Clean up any solder that is bridging across traces or sticking up so the sensor can sit as level as possible. 

2. Align the MS5803 with the indicator pin on the bottom of the sensor and use a clamp (I use a small binder clip) to hold the sensor in place.

3. With the board in a vise and the sensor clamped in place, solder the sensor to the board. Use the contacts on the side and the extra trace to make solid contact.

3. Test for shorts under the sensor using the continuity setting on the multi meter. The image below shows which pads are connected where. If any of the pins are connected under the sensor or solder has bridged between traces add rosin and re-flow the solder to un-bridge those connections.

4. Flip the board over and solder the two surface mount resistors (R1 & R2) and one surface mount capacitor (C1) to the corresponding pads.

![Solder R1, R2, C1](https://github.com/OPEnSLab-OSU/SmartRock/blob/master/Previous%20Revisions/media/OsmoPod_Components.gif)

5. Take 3 long male headers and pull out the center header using pliers. Using a measuring device pull the two remaining headers so (_)mm of the header is exposed from one side and the two headers are even. Install the headers on to the board in the GND and EC holes from the bottom of the board.

6. Solder the headers in place making sure they are flush with the PCB, then tin the inside posts to connect the JST wires. 

7. Slip a piece of heat shrink over the 2-pin JST for the EC and the 4-pin JST for the I2C for the MS5803. Then solder the EC wires to their corresponding probes. 

8. Insert the I2C wires into their corresponding holes in the PCB. The ground of the I2C should be soldered to the pad of the capacitor next to the VCC hole with the wire pointing towards the inside of the PCB. After the ground is soldered the rest of the wires can be soldered in place.  

9. Slide the heat shrink down over the exposed headers and organize the wires before sealing them.

10. With the epoxy mixed, less than 10mL needed, apply it carefully to the top of the PCB until the entire PCB is covered. Apply super glue to the OsmoPod_Shield near the MS5083 sensor hole then apply the shield to the epoxied PCB and apply pressure until the super glue has set. Be careful to avoid getting superglue or epoxy in the MS5803 Sesnor and epoxy or glue on the EC Probes above the acrylic.  

11. Add more epoxy to close the gap between the PCB and the Acrylic shield if needed. Then clamp the two together (Once again using small binder clips) while the glue sets. 

The OsmoPod is ready to be tested and then installed on an acrylic face plate.
