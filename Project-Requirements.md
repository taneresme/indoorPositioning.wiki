# Requirements of the Project

I am going to use .NET technologies in the project to implement needed software that will run on Raspberry Pi. Using .NET technologies will be providing us with easiness in some of the topics and also bringing a little burden of dependencies to the Microsoft technologies. To eliminate some of those dependencies, I will leverage the power of .NET Core, which is an open source framework promoted by Microsoft to support all other platforms such as Linus and Mac OS.

After a little preliminary research, I discovered that we could not run .NET Core on the first generation Raspberry Pis because of the unsupported CPU architecture (ARM v6). I also found something important related to .NET Core, we cannot implement the coded related to Bluetooth without using Windows UWP (Universal Windows Platform) because .NET Core, unfortunately, does not have a cross-platform implementation to communicate the peripheral devices with the capability of Bluetooth.

According to the descriptions above, I can make a list of the requirements like below:

* **Raspberry Pi 3 Model B+:** This is a third generation Raspberry Pi which has an onboard Bluetooth module. Also, it is able to run .NET Core Runtime.
* **A cheap version of beacon or a smartphone:** It will be used when constituting the fingerprinting database and during tests.
* **.NET Core 2.1:** As a development framework.
* **Windows 10 IoT (UWP):** As an operating system to run on Raspberry Pi. 
* **A server or a commodity computer:** To transmit the collected data, store fingerprinting database and execute the localization algorithm.
