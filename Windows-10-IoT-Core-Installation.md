# Prerequisites
* An SD Card that has the capacity at least 8 GB.

# Introduction
Windows 10 IoT means lightweight operating systems for low-power devices and embedded systems supported by Microsoft update infrastructure. It has inbuilt tools for security and management and also has UWP (Universal Windows Platform) application architecture and Azure cloud connectivity. There are three different versions:
* **Windows 10 IoT Enterprise:**
  * Full version Windows for industrial devices.
  * Runs desktop and UWP applications
* **Windows 10 IoT Mobile Enterprise:**
  * Lighter than the Windows on phones, for all mobile devices.
  * Runs only UWP applications
* **Windows 10 IoT Core:**
  * Free and low configuration version of Windows built for the smallest devices
  * Runs Windows Native & UWP applications

# Installing Windows 10 IoT Core without using Windows 10
The easiest way to install Windows 10 IoT Core is using a PC running on Windows 10. But there is an alternative way for older Windows versions.
* Download Windows 10 IoT Core version for Raspberry Pi by visiting [here](https://www.microsoft.com/en-us/software-download/windows10IoTCore). It will be downloading an ``iso`` file.
* You have to use Deployment Image Servicing and Management (dism.exe) to flash Windows 10 IoT Core on your SD card. You cannot use the dism.exe program coming with Windows 8. That's why we should follow the steps below:
  * Download Windows ADK for Windows 10 (Assessment and Deployment Kit) by visiting [here](https://docs.microsoft.com/en-us/windows-hardware/get-started/adk-install). DO NOT download the ADK for Windows 8 or something.
  * Run the executable downloaded.
* Mount the ``iso`` downloaded by double-clicking and run ``Windows_10_IoT_Core_for_RPi.msi`` inside.
* Open a command prompt as an administrator and navigate the folder ``C:\Program Files (x86)\Microsoft IoT\FFU\RaspberryPi2\``
* It is time to find disk number of the SD card. Run the commands: 
  * ``diskpart``: will launch diskpart program.
  * ``list disk``: will list all disk on the PC. Note the disk number of SD card on your computer.
  * ``exit``: exits diskpart
* By using the command prompt that you have launched as an administrator, run the command following: ``"C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Deployment Tools\x86\DISM\dism.exe" /Apply-Image /ImageFile:flash.ffu /ApplyDrive:\\.\PhysicalDriveN /SkipPlatformCheck``. **Do not forget to change the _N_ in _PhysicalDriveN_ with the disk number you noted.**