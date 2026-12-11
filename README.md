

\# AirSense – Smart Room Monitoring System



AirSense is an IoT-based smart room monitoring project developed using Node-RED and MQTT. It provides a dashboard to monitor room environmental conditions through simulated sensor data.



\## Features



\- Live Temperature Monitoring

\- Live Humidity Monitoring

\- CO2 Level Monitoring

\- Air Quality Status

\- CO2 Warning System

\- Sensor Status and Timestamp

\- Room Environment Summary

\- Sensor Data History (Latest 10 Readings)

\- Room Comfort Analysis

\- Smart Ventilation Recommendations

\- Smart Room Insights

\- Room Health Score

\- Start and Stop Simulation Controls



\## Technologies Used



\- Node-RED

\- MQTT

\- Eclipse Mosquitto

\- FlowFuse Dashboard 2.0

\- JavaScript

\- HTML and CSS

\- Node.js



\## Project Architecture



1\. Node-RED generates simulated sensor readings.

2\. The readings are published through MQTT.

3\. MQTT receives the environmental data.

4\. Node-RED processes the readings.

5\. The dashboard displays live values and environmental insights.



\## Sensor Data



The project currently uses simulated sensor data.



\- Temperature: 22–30 °C

\- Humidity: 40–70 %

\- CO2: 400–1000 ppm



No physical sensors or microcontrollers are connected in the current version.



\## Installation and Setup



\### Requirements



\- Node.js

\- Node-RED

\- Eclipse Mosquitto MQTT Broker

\- FlowFuse Dashboard 2.0



\### Setup



1\. Clone the repository:



&#x20;  ```bash

&#x20;  git clone https://github.com/drashtipatel1999/AirSense-IoT.git

&#x20;  ```



2\. Open the project folder.



3\. Install dependencies:



&#x20;  ```bash

&#x20;  cd data

&#x20;  npm install

&#x20;  ```



4\. Start the Mosquitto MQTT broker.



5\. Start Node-RED:



&#x20;  ```bash

&#x20;  npm start

&#x20;  ```



6\. Open the dashboard:



&#x20;  http://localhost:1881



\## MQTT Configuration



\- Broker: localhost

\- Port: 1883

\- Topic: airsense/room1/sensor



\## Future Improvements



\- Integration with physical IoT sensors

\- ESP32-based sensor connectivity

\- Real-time environmental data collection

\- Remote monitoring capabilities



\## Author



Developed as an IoT portfolio project.



