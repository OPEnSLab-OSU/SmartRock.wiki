<p align="center">
    <img src="https://user-images.githubusercontent.com/22950096/106803380-03dd9180-6619-11eb-9fe8-4dbe40daf72f.png" alt="logo" height="150"></a>
<p>

Project Leads: **Tyler Slaght**

Project Members: **Chris Milford**, **Owen Schwab**, **Max Emrich**, **Virginia Morgan**

Past team members **Bryce Truong**, **Annika Sundstorm**, **Brenda Fasse**, **Colin Hale-Brown**

Interested in the project? Email us at: slaghtt@oregonstate.edu


## Overview
Small streams are often ignored in hydrological modeling by entities that generate public data of water resources. This is primarily due to the high cost of stream surveying equipment typically only available to large organizations that can afford them. This is an issue because the water quality, habitability, and flow of large streams are significantly impacted by the many small streams flowing into them. With these data many things become possible including tracing sources of pollution, observing ecosystem behavior, and identifying weather events.

Smart Rock aims to create a low-cost device to monitor remote streams through the ideals and goals of citizen science. The device could be used as a learning tool for students, teachers, and other citizen scientists. Deploying Smart Rock in streams will allow for more accurate data collection of small and seasonal streams.

## Description
![opened SR](https://github.com/user-attachments/assets/d4c5ff5e-d12c-4ed4-8117-dbb610dd4d03)

Current water quality monitoring systems are expensive, time consuming to implement, and require consistent skilled labor to maintain. These qualities restrict their use and limit the geographical resolution of data. Our goal with Smart Rock is to alleviate these issues with an open source, low cost, and technically accessible sensor suite. The intended result of this work allows data to be collected throughout a watershed; even in varied and/or harsh conditions to improve system wide watershed knowledge.
Smart Rock records temperature, pressure (water depth), turbidity, electrical conductivity, and dissolved oxygen of waterways. The sensor can take data on one charge for ~12 months with a data frequency of 15 minutes – although the frequency can be modified, affecting battery life. 
Smart Rock pulls together industry trusted sensors with new designs optimized for accuracy, electrical efficiency and ease of use. Most notable among the sensors are the DF robot atmospheric oxygen sensor and the OPEnS in-house electrical conductivity sensor. The use of the atmospheric oxygen sensor is unique to Smart Rock. It is protected from moisture with a silicone gas permeable layer, which allows the use of a much less expensive sensor resistant to fouling. The 4-wire high-frequency Wenner array electrical conductivity sensor has been proven to output consistent calibrated data also resilient to fouling. 
Improvements have been made in the past year to many subsystems based off in-lab and external feedback. The most visible change is the overhauled structure of Smart Rock; done to make its assembly, deployment, and recovery as intuitive as possible. Long term dissolved oxygen testing and electrical conductivity accuracy have produced consistent results. Remaining steps for Smart Rock v.4 consists of tuning minor design elements and final documentation.


This sensor package is designed with followable open source build guides and documentation so you can build your own with the proper equipment.


<!--
| Specification  | Metric | Value| SR Version | Date |
| ------------- | ------------- | ------------- | ------------- | -------------
| Battery life	| Months  | In Testing | 12 |
| Electrical conductivity | µs | In Testing | 3 |
| MS5803 Pressure | mbar | In Testing | 3 |
| MS5803 Temperature | °C | In Testing | 3 | 
| Turbidity | JTU | In Testing | 3 |
-->

### Included Sensors

<details>
<summary>Central Electronics System</summary>

The central electronics of the Smart Rock consist of an [Adafruit FeatherM0 Proto](https://www.adafruit.com/product/2772) microcontroller and an [OPEnS Lab Hypnos](https://github.com/OPEnSLab-OSU/OPEnS-Lab-Home/wiki/Hypnos) manager board.

Insert pic of Feather/Hypnos stack

The Feather M0 Basic Proto is an Arduino-compatible microcontroller that runs on 3.3 volts. The Feather acts as the main microcontroller for Smart Rock. Integrated into the electronics stack, the Feather runs the Smart Rock code and operates the I2C interface to connect all of the peripheral devices together. The Feather saves data to the SD card on the Hypnos board as a .csv file.

The Hypnos board is an I2C integrated real time clock and data logger. A coin cell battery is plugged into the board to keep time even when a battery is not connected through the Feather. The Hypnos also controls the power rails on the central electronics stack to allow the device to "sleep" and save power between measurements. Data is written and read to and from an SD card via I2C through the Hypnos.

</details>

<details>
<summary>Pressure/Temperature Sensor</summary>

General Description/how it works: 
The pressure sensor runs on 3 volts from a microcontroller or direct source. The MS5803 Pressure sensor uses piezoresistivity to output pressure readings. Piezoresistivity is the change in electrical resistivity of a semiconductor when mechanical strain is applied. The sensor converts an analog output into a 24 digit output that runs on the I2C protocol. The sensor additionally provides a 24 digit output for temperature. The sensor has been calibrated at 2 temperatures and 2 pressures and 6 coefficients are calculated and stored in a 128-bit PROM. When taking new readings, the device first reads this calibration data. The digital pressure data (D1) and digital temperature data (D2) are read and temperature and pressure are then calculated. Temperature is calculated in two steps: subtracting the read temperature from the reference temperature and comparing to the temperature coefficient from calibration. Then, the electrical sensitivity is read and the actual temperature calculation is used in another calculation regarding the pressure offset caused by temperature. Following I2C protocol communication, SDA (Serial Data) output conveys the pressure and temperature readings to a microcontroller.

![pressure](https://user-images.githubusercontent.com/55994278/68499563-51006700-020e-11ea-9e18-eb9015dd35ad.png)

MS580302BA Water Level Spec
| Pressure | Condition | Min | Max | Unit |
| -------- | --------- | --- | --- | ---- |
| Operating Range | Full Accuracy | 300 | 1100 | mbar |
| Extended Range | Linear Range | 10 | 2000 | mbar |
| Absolute Accuracy | at 25°C |  |  |  mbar |
| Absolute Accuracy | at 25°C |  |  |  mbar |
| Absolute Accuracy | at 25°C |  |  |  mbar |
| Absolute Accuracy | at 25°C |  |  |  mbar |
| Maximum Error | VDD=1.8V...3.6V | -2.5 | +2.5 | mbar |
| Stability |  | -1 | +1 | mbar/yr |

MS580302BA Water Temperature Spec
| Temperature | Condition | Min | Max | Unit |
| ----------- | --------- | --- | --- | ---- |
| Range |  | -40 | +85 | °C |
| Absolute Accuracy | at 25°C | -0.8 | +0.8 | °C |
| Absolute Accuracy | -20...85°C | -2.0 | +2.0 | °C |
| Absolute Accuracy | -40...85°C | -4.0 | +4.0 | °C |
| Maximum Error | VDD=1.8V...3.6V |-0.5 | +0.5 | °C |

The data above is from the data sheet provided by the manufacturer, a complete data sheet for the sensor can be found [here](https://www.te.com/commerce/DocumentDelivery/DDEController?Action=showdoc&DocId=Data+Sheet%7FMS5803-02BA%7FB3%7Fpdf%7FEnglish%7FENG_DS_MS5803-02BA_B3.pdf%7FCAT-BLPS0010) if you are interested in more details.

Smart Rock Use Validation:
	The pressure and temperature gives a two for one. Costing $20.53, this sensor provides the two primary measurements we need with one sensor. Measuring temperature and depth of a stream are the most useful in determining basic data about a remote and unknown stream. With a custom PCB designed for this sensor, connecting the sensor to the microcontroller is made easier. Following I2C protocol, the sensor is already implemented into our LOOM_Library. This allows for the programming of the system to be simple. The sensor gives accurate and useful data within our budget. The size of the sensor is also fairly small and easy to make water proof.

</details>

<details>
<summary>Turbidity Sensor</summary>

One of the most important indicators of water quality is the total particulate matter suspended in the water. We measure this characteristic by using infrared light to determine the water’s turbidity or “cloudiness”. In order to do this, we use a method of measuring the backscatter of infrared light that is emitted from a transmitter, and returned to an adjacent receiver. For this, we use [Adafruit's VCNL4010](https://www.adafruit.com/product/466) infrared proximity breakout board.

![VCNL4010](https://github.com/user-attachments/assets/ad906da8-3844-4d8c-8c55-132b4a235bd9)

This allows us to measure turbidity without seeing changes due to ambient light . Additionally, because the sensor is a one-point infrared sensor we don't need to cut a hole in the faceplate for it to sit in the water, and can instead measure the turbidity through the clear acrylic faceplate, reducing our possible leak points.

</details>

<details>
<summary>4-Pin Electrical Conductivity Breakout Board</summary>

The EC (Electrical Conductivity) Breakout board is the baseboard of the Smart Rock. This breakout board ties all of the electronics together. It includes headers for the Central Electronics System and four I2C ports for the peripheral sensors. This board also hosts the signal processing for the Wenner-circuit EC sensor, which is sampled via the ADS1115 (our Analog to digital converter) to be sent to the Hypnos through the I2C bus. We have recently finished designing the newest version of this board to include a higher range, accuracy, and precision on the EC sensor, check it out [here!](https://github.com/OPEnSLab-OSU/SmartRock/tree/master/PCB/4-pin_EC_Breakout) 
Board layout shown below.

<img width="1361" height="375" alt="EC Board Render" src="https://github.com/user-attachments/assets/51df99a5-c149-408a-bac5-110880247f86" />

The newly designed version 5 of our 4-pin EC breakout board has yielded promising initial results, with an increased range between 10 uS/cm and 12800 uS/cm! This new version also has much higher precision and accuracy, with reduced noise and variance due to the method of sampling the measured signals form the water. In previous versions, we have tried rectifying the AC signal at the input of the ADS1115 which can be inconsistent and cause other issues. In this version however, we are using a track and hold method for sampling the signal, giving us a more accurate value from the signal. Below are some images from our early calibrations with this new board.

<img width="725" height="400" alt="SR12 Calibration" src="https://github.com/user-attachments/assets/462def0b-4fea-4f67-881a-c245da742310" />

For more information on the version 5 of the 4-pin EC breakout board, check out Paul Gasper's paper.

Last Edited: 2/17/2025
 
</details>

### Casing Design

The **outer case** is made of a piece of PVC with an union fitting at one end and a cap at the other. The union fitting and cap are mounted to the PVC using a layer of primer, then a layer of PVC cement. The smaller diameter, unthreaded, section of the union fitting is discarded and replaced with a circular piece of acrylic. This piece of acrylic has laser-cut holes for the sensors to be epoxied to make water-tight. The o-ring in the union fitting is coated in silicone grease to ensure a waterproof seal when the end of the union fitting is screwed back on with the acrylic. This modded union fitting design is used so that the electronics may be accessed and so that we can have the sensors protruding from one end without getting their wires twisted and tangled when the end is removed. 

![SmartRock_Enclosure](https://github.com/OPEnSLab-OSU/SmartRock/assets/75811760/9ec8264b-4a92-42c3-be1f-3b84d96cc122)
_*Note this image is just the PVC enclosure._

The **internal structure** is made up of an acrylic platform that slides into the PVC enclosure. The electronics are then mounted this acrylic structure and slid into the case. Using the acrylic structure makes it easy to remove/access the electronics and holds everything in place. The electronics stack up on the slide allowing for a compact design.

![image](https://github.com/user-attachments/assets/f78033fb-d5b8-4cdb-bba0-c40d1d60665c)

_*Note that the image above does not include electronics._

## What's New?

<details>
<summary>Switching to a new Turbidity Sensor!</summary>

Through Smart Rock version 4, we were using [DFRobot's Analog Turbidity Sensor](https://www.dfrobot.com/product-1394.html) as it was cost effective, easy to use, and gave reliable qualitative results in a controlled setting. 

![Turbidity](https://user-images.githubusercontent.com/55994278/68499653-92911200-020e-11ea-93e1-7fa27406e73d.png)

Unfortunately, this turbidity sensor is sensitive to ambient light. This means that there is some ambiguity of what causes turbidity data to rise or fall, actual TSS or light hitting the sensor. This was a major issue for Smart Rock as its intended use is outside where light changes frequently.
To remedy this we designed 3d printed caps to cover the sensor in an attempt to reduce incoming ambient light.

![Turbidity cap](https://github.com/OPEnSLab-OSU/SmartRock/assets/103607529/1ceab77d-a1f5-4326-8f35-a9cca0772860)

The full test can be viewed [here](https://github.com/OPEnSLab-OSU/SmartRock/blob/master/Documentation/Turidity%20Cap%20Test.pdf)

In this test we observed marginal benefit from using the black turbidity cap, but we decided to look for a new way to measure turbidity moving forward.

![Turb Test](https://github.com/OPEnSLab-OSU/SmartRock/assets/103607529/e228da4a-256d-4ce9-a22a-1bb09d8f1675)

Luckily, we found a method described in a research paper by [Theodore Langhorst](https://assets-eu.researchsquare.com/files/rs-2793579/v1/2ba5304e-41be-4b7c-9a20-8ce541fc2cef.pdf), that is unaffected by ambient light making it much more suitable for environmental use than our previous sensor. This sensor is also contained in a smaller footprint, creates one less leak point in the faceplate, and is cheaper than the previous sensor making it an all around upgrade to our previous version.

![VCNL](https://github.com/user-attachments/assets/b91e5ae4-af4e-4c38-96ba-7d5e8361564e)

From our lab tests with this sensor, we can retrieve accurate measurements of turbidity in NTU after calibrating each sensor upon assembly. For our initial smart rocks, we calibrated these sensors with turbidity standard solutions. An example of one of these calibrations is shown below.

![turb](https://github.com/user-attachments/assets/8c22c3e1-c9da-44c3-9898-397bb29d4204)

This method of calibration is unsustainable however, as turbidity standard solutions are very expensive. Instead, we used these calibrated sensors to assign turbidity values in NTU to various concentrations of suspended bentonite clay mixed into clear water. This equation can now be used to calibrate all future sensors with the far cheaper bentonite clay. Below is our resulting calibration graph relating the concentration of bentonite clay (x-axis) to the measured NTU (y-axis). 

![Bent](https://github.com/user-attachments/assets/d246efc0-c446-4ce9-8b91-0326fc28304a)

</details>

<details>
<summary>Adding Dissolved Oxygen to the Smart Rock!</summary>

Now that we are arriving at a finalized state on the four main water characteristics we aimed to measure with the Smart Rock, it's time we tried exploring with some other crucial sensors. To start off, we are experimenting with an [I2C oxygen sensor](https://wiki.dfrobot.com/Gravity_I2C_Oxygen_Sensor_SKU_SEN0322#target_8) from DFRobot that uses a semi-permeable membrane to separate the gasses from the surrounding water to measure dissolved oxygen. This method can also be used to measure other important gasses, but oxygen will be the starting point for the Smart Rock.

![oxygen](https://github.com/user-attachments/assets/99742cf4-c459-49aa-8a1a-b28296281aed)

One of the biggest roadblocks we are working to move past is the physical space limitation of the Smart Rock faceplate. With the current sensor layout, it is difficult to find a way to make the D.O. sensor fit, but we are looking into ways we can allocate more space for it.

</details>

<details>
<summary> Better EC board mounting system! </summary>


Previously, we used a stack of 3mm bolts and nuts to mount the EC board, Hypnos board, and feather. This was fiddly to assemble, expecially with the small hardware used, and needed to be carefully torqued evenly. We implemented heat set brass nuts - so a single 3mm bolt per corner is all that is needed. We didn't even need to modify the acrylic! 


![bare heatset](https://github.com/user-attachments/assets/4cca4bdc-6bd8-4157-8502-fd75a0fc44d9)
![heatset with bolts](https://github.com/user-attachments/assets/780c8f5b-0744-4da6-9b60-3fe51bd99d64)

</details>

<details>
<summary> Better field deployment mount </summary>

To deploy a Smartrock in a creek, the first step is to drive a length of rebar into the stream bed. Previously, we used an acrylic plate with a series of u-bolts to hard mount the SR to the bar, but this required several tools to tighten a couple of nuts underwater. This was difficult to acomplish without loosing parts to the water and the acrylic had a tendency to break.

**Insert picture of old system here**

Our updated system uses one u-bolt that mounts a Smartrock to a length of pipe. This is assembled in the lab or next to the creek. The pipe is then slid over the rebar, and two lock nuts are simply tightened. This system is much stronger and is much easier to deploy in unpleasant conditions. Additionally, it reduces manufacturing steps and eliminates the need for a Bridgeport style mill.

**Insert picture of new system here.**

</details>

## Objectives

*  Low cost

*  Durable

*  Senses underwater pressure for depth

*  Senses stream temperature

*  Senses turbidity

*  Senses salinity

*  Battery life of at least 3 months

*  Clean and user-friendly electronics packaging

*  Keeps time for data collections

*  Connects to user easily

*  Waterproof

*  Remains in the location of placement

*  Safe for the environment

*  Withstand freezing temperatures

*  Easy internal access

*  Easy to retrieve and transport

## Outcomes

Current capabilities of Smart Rock sensors are depth measurement with accuracy within 0.13 mbar resolution as compared to an out of water pressure sensor, temperature accuracy of fewer than 0.01°C, turbidity measured in JTU, and a salinity measurement with an accuracy of less than 5 parts per million. Future developments will have flow sensing from the use of multiple high-accuracy pressure sensors. Battery life for Smart Rock is up to 3 months with low power sleep, a function that limits power usage from the device when dormant. This can be extended by taking data less often than once every 20 minutes. The device currently costs ~ $250 with these specifications and custom parts and takes about 10 hours to assemble and program.

<!--
### Field Test January 2020
![FieldTestphoto](https://user-images.githubusercontent.com/22950096/98614763-ef099000-22ad-11eb-8338-27d382e8bbb8.JPG)
![Turbidityresults](https://user-images.githubusercontent.com/46762333/80996902-72c15c00-8df5-11ea-9c2e-b5dc42e5fc3a.JPG)
![TDSResults](https://user-images.githubusercontent.com/46762333/80996988-91275780-8df5-11ea-907d-722e793f9230.JPG)
![BatteryResults](https://user-images.githubusercontent.com/46762333/80997060-ad2af900-8df5-11ea-9e59-19daa2c9bf59.JPG)
-->

## Future

The Smart Rock team is developing and revising the Smart Rock to improve the user experience and improve the quality of the Smart Rock. 

## Resource List

[Github repository](https://github.com/OPEnSLab-OSU/SmartRock) where code, design files, and guides can be found.

### Tutorials

Here are resources from the [2020](https://github.com/OPEnSLab-OSU/SmartRock/tree/master/Workshop%20Materials/CUAHSI%202020) and [2021](https://github.com/OPEnSLab-OSU/SmartRock/tree/master/Workshop%20Materials/CUAHSI%202021) CUAHSI workshops.

## Key Words
OPEnS, SmartRock, Smart Rock, Feather M0, Adalogger, Arduino, Stream, Water Monitor, Hydrological Data, Hydrological Monitoring, Pressure, Temperature, Electrical Conductivity, Dissolved Solids, Turbidity, seasonal streams, small streams

## References

Software

*  Fusion 360. (2018). San Rafael, California: Autodesk.

*  EAGLE CAD. (2018). San Rafael, California: Autodesk.

*  Arduino IDE. (2020). Turin, Italy: Arduino
