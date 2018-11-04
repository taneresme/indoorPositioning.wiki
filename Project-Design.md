# Design of the Project
In this project, we are going to make use of fingerprinting and triangulation to localize the agents. That’s why we will need to have at least three access points as Raspberry Pi implementation deployed around the field. After deployment, it simply will be looking like below.

![Figure 1 Organization of sensors in the field](https://github.com/taneresme/indoorPositioning/blob/master/docs/sensor_organization.png)

The organization of the access points can be changing according to the limitation of the field.
## Physical Design
The access points receive signals radiated by the agent through Bluetooth protocol and send them to the consumer server(s) that will store and analyze the data. Physical design for the project will look like below:

![Figure 2 Physical Design](https://github.com/taneresme/indoorPositioning/blob/master/docs/physical_design.png)

* **Access Points:** The modules receiving the signals through Bluetooth which are Raspberry PIs.
* **Access Point Consumer Server(s):** The servers that access points will be sending the data they collected via HTTP or HTTPS. There will be API for access points to connect. These servers also will have a UI application for users to view the locations of the agents.
* **DB:** The database will store the signal levels and fingerprinting data.
## Software Design
The software has two essential parts, first is the application running on Raspberry PIs and the second one to run at the backend.

![Figure 3 Software Design](https://github.com/taneresme/indoorPositioning/blob/master/docs/software_design.png)

* **IndoorPositioning.Beacon.Core:** It is a .NET Standard 2 library project to constitute a standard for the devices that can be used by agents. 
* **IndoorPositioning.Beacon.Bluetooth:** It is a .NET Standard 2 library project to implement the standard that is constituted by IndoorPositioning.Beacon.Core for Bluetooth.
* **IndoorPositioning.Raspberry.Scanner:** It is a .NET Core 2.1 console application project using the IndoorPositioning.Beacon.Bluetooth library to scan the signals of the Bluetooth capable devices.
* **IndoorPositioning.Consumer.Api:** It is a .NET Core 2.1 WebAPI project for the access points (Raspberry PIs) to send their data collected. This application also is where the localization algorithms are implemented.
* **IndoorPositioning.Web:** It is a .NET Core 2.1 MVC project for users to see the positions of the agents and allow them to view the reports related to the system.
