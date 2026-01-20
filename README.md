# ESP32 firmware (for Elecrow) with OTA update feature.

## Steps to run the project. 

1. Clone this repo to a preferred location on your system. 
2. Open VSCode with PlatformIO installed on the directory: `Elecrow-ESP32-S3-OTA-Client`.
3. Wait for PlatformIO to finish configuring project. 
4. Connect the **Elecrow** device via USB. 
5. Press the **->** *Upload* button to build and flash the firmware and wait for this to finish!
6. Click on the PlatformIO alien icon. 
7. Under `Platform/` click on **Build Filesystem Image**, and wait. 
8. Under `Platform/` click on **Upload Filesystem Image**, and wait. 


## How to test OTA Update feature ?

1. Touch the Wi-Fi icon on taskbar of Elecrow device screen.
2. Press Scan and wait for the process to finish.
3. Choose Wi-Fi SSID and provide password and press Connect and wait.
4. Press Back.
5. Press **Show Config.** button to view the JSON configuration presently loaded in memory, 
   from the **LittleFS filesystem**.
6. Press **OTA Update** button. 
7. Wait for the update process to finish (if there is an update available).

## What happens internally ?

When the **OTA Update** button is pressed, the firmware fetches the latest JSON configuration data from OTADrive.com and saves it as `/config.json` in the LittleFS filesystem.

Next, it will check if a new firmware version is available. If it's available, 
then the firmware update process will commence. 

You can see the progress bar updating in real-time as well as the percentage increasing.
Once finished the Elecrow device will **reboot** automatically.

After reboot you can see that the firmware has been updated to the new version.


Thankyou very much for reading this documentation!

-- Aravind A (S/O Sindhu) (January 06, 2026 05:48 AM IST)
