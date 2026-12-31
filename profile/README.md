<a href="https://d-mars-org.github.io/openmct-dmars/"><picture><source media="(prefers-color-scheme: dark)" srcset="art/hero-dark.svg"><img src="art/hero-light.svg" width="100%" alt="D-MARS. Sensor readings rise as bars on Mars, fly across as points of light, and rise on Earth one step later."></picture></a>

D-MARS, the Desert Mars Analog Ramon Station, is an initiative to establish an analog research center in Mitzpe Ramon, Israel. This is the software behind its simulated Mars missions. More about the project: [d-mars.org](https://www.d-mars.org/).

### [Mission control for a simulated Mars mission](https://github.com/D-MARS-ORG/openmct-dmars) · [live demo](https://d-mars-org.github.io/openmct-dmars/)

Real habitat telemetry from the AMADEE-20 mission of October 2021, seen live on Mars and ten minutes later on Earth. Built on NASA's Open MCT. It runs in your browser, with nothing to install.

<table>
<tr>
<td width="50%" valign="top"><picture><source media="(prefers-color-scheme: dark)" srcset="art/pipeline-dark.svg"><img src="art/pipeline-light.svg" width="100%" alt="Readings flow from four places through an MQTT base station to a dashboard"></picture><br><b>From sensor to dashboard</b><br><a href="https://github.com/D-MARS-ORG/telemetry-nodes">Sensor nodes</a> (ESP32, C++) measure climate and air quality. The <a href="https://github.com/D-MARS-ORG/telemetry-base-station">base station</a> (MQTT, Python) receives the readings and passes them on.</td>
<td width="50%" valign="top"><b>Earlier work</b><br><br><a href="https://github.com/D-MARS-ORG/power-mon">power-mon</a>: reads the habitat's Axpert power inverter<br><a href="https://github.com/D-MARS-ORG/sensors-portal">sensors-portal</a>: an earlier web page for the sensors<br><a href="https://github.com/D-MARS-ORG/MarsChat">MarsChat</a>: a first simulation of chat between Mars and Earth<br><a href="https://github.com/D-MARS-ORG/Rover-Project">Rover-Project</a>: a rover driven by a Raspberry Pi</td>
</tr>
</table>

<details>
<summary>What is the top picture showing?</summary>
<br>

Real data. The bars are eCO2 readings from the habitat on 17 October 2021, one every ten minutes, on a log scale. The tallest is 37,430 ppm. Each reading takes ten minutes to reach Earth, so Earth is always one bar behind. The pictures are plain SVG files drawn by [a Python script](https://github.com/D-MARS-ORG/.github/blob/main/profile/studio/build.py).

</details>
