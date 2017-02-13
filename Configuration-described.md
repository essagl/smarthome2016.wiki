The server configuration file smarthome.yml must be passed to the server application as the last parameter.
The following configuration properties are supported:

service to interact with the smarthome board<br>
**boardServiceClass: org.openhpi.smarthome2016.ServiceMockImpl**<br>
a mock implementation of the board service which simulates the presence of the circuit board. This setting is used to develop server characteristics on a PC without GPIO or SPI capabilities, but with the ability to run a full fledged IDE like Eclipse or Idea. This makes the development much easier and faster.<br>
**boardServiceClass: org.openhpi.smarthome2016.ServiceImpl**<br>
switch to the real implementation when running the server application on a raspberry pi with the board attached.

Database settings. A database is used to store user and role data besides the board data which are collected every hour, or when a button or switch changes it's state. In case of default embedded H2 database the URL includes the information where the database file is stored.<br> 
**url: jdbc:h2:./target/smarthome**

The server section configures server parameters like port, or the keystore location for running as secured server.

____

**Calibration**
To calibrate the board create a mcp3008.properties file in the root directory, with a property vRef. The value is equivalent to the boards voltage. Adjust with values between 3.20 and 3.30 (e.g. vRef = 3.25) and restart the Server.