### Hardware Required
- 1x Assembled Dylan
- 1x USB-C to USB-A or USB-C to USB-C depending on the needs of your computer

### Software Required

- The latest version of [EdgeTX Buddy](https://buddy.edgetx.org/), this is just a link
    - To update the radio to the latest version of EdgeTX, the operating system on our radios
- The latest version of [ExpressLRS Configurator](https://github.com/ExpressLRS/ExpressLRS-Configurator/releases)
    - To update the ELRS transmitter and receiver to the latest version of the ELRS protocol
- The latest version of [Betaflight Configurator](https://github.com/betaflight/betaflight-configurator/releases)
    - To update the Flight Controller to the latest version of BetaFlight, the firmware running on the flight controller
- The latest version of [BLHeliSuite32](https://github.com/bitdump/BLHeli/releases/tag/Rev32.10)
    - To change motor spin direction if needed

## Setting Up - Updating Everything

### Part 1: Flight Controller Updated & Configuration

This is a crucial step to ensure that everything is up to date and will work as a combined system. If any of these steps fail, please reference the following guide as a more in-depth resource: https://oscarliang.com/flash-update-betaflight/

Step 1: Open [Betaflight Configurator](https://github.com/betaflight/betaflight-configurator/releases) and connect the drone's flight controller to your computer with a USB-C cable. The Betaflight Configurator software should automatically detect the connected flight controller.

Step 2: In the Betaflight Configurator, navigate to the `Firmware Flasher` tab on the left. Press the `Auto-Detect` button and this should automatically select the correct board for your FC. 

Step 3: Next, select the latest firmware version, and click `Load Firmware [Online]` to download the firmware. Then, click `Flash Firmware` to begin the update, ensuring not to disconnect the USB cable during this process or you could brick the Flight Controller (FC). It should only take a minute or two.

Step 4: After flashing, you should be able to connect by clicking the `Connect` button at the top right corner. When connecting for the first time after flashing, Betaflight will prompt you to apply custom defaults. Always select `Yes`. These defaults configure critical settings like gyro connection and motor pins specific to your Flight Controller.

Step 5: Then, enter the menu and select the configuration and select the receiver protocol to CRSF. Then, enter the switches and select them to function well. 

### Part 2: Updating the Controller Software

Step 1: Open [EdgeTX Buddy](https://buddy.edgetx.org/). Keeping the RadioMaster Boxer turned off, plugged in the USB-C cable into the top port. 

Step 2: Select the latest firmware version and then under the radio model, select `RadioMaster Boxer`. Press the `Flash via USB` button to start the updating process. 

Step 3: After the flashing is complete, when prompted, select the 

### Part 3: Updating the Drone Receiver ELRS

Step 1: Plug in the battery to the drone, and wait for the lights on the receiver to start blinking rapidly. This should occur after approximately one minute, meaning the receiver is now in WiFi mode. With your computer, connect to the receiver's wifi network called `ExpressLRS RX` with network password `expresslrs`. 

### Part 4: Updating the Controller Transmitter ELRS

### Pairing Controller and Drone

## Flight Control

## How to Pilot 