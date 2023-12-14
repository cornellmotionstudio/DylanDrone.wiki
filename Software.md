### Hardware Required

- 1x Assembled Dylan
- 1x RadioMaster Boxer Controller
- 1x USB-C to USB-A or USB-C to USB-C depending on the needs of your computer

### Software Required

Please install the latest version of all of the following software:

- [EdgeTX Buddy](https://buddy.edgetx.org/), this is just a link
    - To update the radio to the latest version of EdgeTX, the operating system on our radios
- [ExpressLRS Configurator](https://github.com/ExpressLRS/ExpressLRS-Configurator/releases)
    - To update the ELRS transmitter and receiver to the latest version of the ELRS protocol
- [Betaflight Configurator](https://github.com/betaflight/betaflight-configurator/releases)
    - To update the Flight Controller to the latest version of BetaFlight, the firmware running on the flight controller (FC)
- [BLHeliSuite32](https://github.com/bitdump/BLHeli/releases/tag/Rev32.10)
    - To change motor spin direction if needed

## Updatin'` & Configuratin'

### Part 1: Updating the Controller Software

I strongly recommend referencing this guide if you have any issues or confusion: https://oscarliang.com/flash-edgetx/#How-to-Update-EdgeTX

Step 1: Open [EdgeTX Buddy](https://buddy.edgetx.org/). Keeping the RadioMaster Boxer turned off, plugged in the USB-C cable into the top port. 

Step 2: Select the latest firmware version and then under the radio model, select `RadioMaster Boxer`. Press the `Flash via USB` button to start the updating process. 

### Part 2: Updating the Drone Receiver ELRS

I strongly recommend referencing this guide if you have any issues or confusion: https://www.expresslrs.org/software/updating/wifi-updating/

Step 1: Open [ExpressLRS Configurator](https://github.com/ExpressLRS/ExpressLRS-Configurator/releases). Select the latest firmware version under the `Releases` drop-down. Next, under the `Target` section, in the `Device category` drop-down select `Happymodel 2.4 GHz`, and in `Device`, select `HappyModel EP1/EP2 2.4GHz RX`. In `Flashing Method`, choose `WIFI`. Configure `Device options` as shown in the image below. Under `Flashing Options`, press the `BUILD` button and the building will commence. 

<img width="1359" alt="Screenshot 2023-12-14 at 11 47 06" src="https://github.com/MotionStudioCornell/DylanDrone/assets/24818707/b301cbb2-5b1e-4ce8-81eb-0f3a9e4e7bd1">

<img width="1111" alt="Screenshot 2023-12-14 at 11 51 00" src="https://github.com/MotionStudioCornell/DylanDrone/assets/24818707/b7a6751e-601d-42e7-adef-7980ead5bbba">

Step 2: After the build is complete, a finder or file explorer window will pop-up with the resulting firmware.bin file. Keep this tab open.

<img width="1138" alt="Screenshot 2023-12-14 at 11 52 10" src="https://github.com/MotionStudioCornell/DylanDrone/assets/24818707/5c64923c-d7c9-4743-b77b-54492822775a">

Step 3: Plug in the battery to the drone, and wait for the lights on the receiver to start blinking rapidly. This should occur after approximately one minute, meaning the receiver is now in WiFi mode. With your computer, connect to the receiver's wifi network called `ExpressLRS RX` with network password `expresslrs`.

Step 4: Once the connection is successful, a webpage will popup. Select the `update` menu and drag the file into the firmware file attach box. Then, press the `Begin Flashing` button. The WiFi will disconnect before the update status reaches 100%, this is normal. 

Step 5: Unplug the battery and then plug it back in, waiting another minute to connect to the receiver once more. Once connected, verify that the firmware version matches the one that was just flashed on it. If not, repeat Steps 1-4. Under `Binding Phrase`, type in the binding phrase you would like to use. In our case, we used `Dylan1` for Dylan 1 and `Dylan2` for Dylan 2. Press the `Save Changes` button and the receiver will reboot. You can now disconnect power, and the receiver updating and configuration is now complete. 

Step 2: Building the program in ExpressLRS Configurator - attach a screenshot

### Part 3: Updating the Controller Transmitter ELRS

I strongly recommend referencing this guide if you have any issues or confusion: https://www.expresslrs.org/quick-start/transmitters/rm-internal/

This is very similar to the steps above for the ELRS receiver configuration. 

Step 1: Open [ExpressLRS Configurator](https://github.com/ExpressLRS/ExpressLRS-Configurator/releases). Select the latest firmware version under the `Releases` drop-down. Next, under the `Target` section, in the `Device category` drop-down select `RadioMaster 2.4 GHz`, and in `Device`, select `RadioMaster Boxer Internal 2.4GHz TX`. In `Flashing Method`, choose `WIFI`. Under `Flashing Options`, press the `BUILD` button and the building will commence. 

<img width="1373" alt="Screenshot 2023-12-14 at 12 06 41" src="https://github.com/MotionStudioCornell/DylanDrone/assets/24818707/4a424e04-78b0-4ba0-b6e0-183b36dd6775">

Step 2: After the build is complete, a finder or file explorer window will pop-up with the resulting firmware.bin file. Keep this tab open.

Step 3: Turn on the controller by holding down the power button for a few seconds. Then, press the `SYS` button and select the first item in the menu by pressing on the scroll wheel. It should contain something along the lines of `ExpressLRS Lua`. Once in the menu, scroll down to the `Enable WIFI option`. With your computer, connect to the transmitters's wifi network called `ExpressLRS TX` using network password `expresslrs`.

Step 4: Once the connection is successful, a webpage will popup. Select the `update` menu and drag the file into the firmware file attach box. Then, press the `Begin Flashing` button. The WiFi will disconnect before the update status reaches 100%, and this is absolutely normal. 

Step 5: Enter the `ExpressLRS Lua` menu again, and verify that the firmware version matches the one that you built. If not, repeat Steps 1-4. 

Step 6: Enable the WiFi once more with the `Enable WIFI option` and connect to it. Under `Binding Phrase` on the web page, type in the binding phrase you would like to use. In our case, we used `Dylan1` for Dylan 1 and `Dylan2` for Dylan 2. **It is important that the transmitter and receiver's binding phrases match**. Press the `Save Changes` button and the receiver will reboot. While still in the `ExpressLRS Lua` menu, toggle the `Model Match` option to `ON`.

### Part 4: Flight Controller Updating & Configuration

I strongly recommend referencing this guide if you have any issues or confusion: https://oscarliang.com/flash-update-betaflight/

Step 1: Open [Betaflight Configurator](https://github.com/betaflight/betaflight-configurator/releases) and connect the drone's flight controller to your computer with a USB-C cable. The Betaflight Configurator software should automatically detect the connected flight controller.

Step 2: In the Betaflight Configurator, navigate to the `Firmware Flasher` tab on the left. Press the `Auto-Detect` button and this should automatically select the correct board for your FC. 

Step 3: Next, select the latest firmware version, and click `Load Firmware [Online]` to download the firmware. Then, click `Flash Firmware` to begin the update, ensuring not to disconnect the USB cable during this process or you could brick the Flight Controller (FC). It should only take a minute or two.

Step 4: After flashing, you should be able to connect by clicking the `Connect` button at the top right corner. When connecting for the first time after flashing, Betaflight will prompt you to apply custom defaults. Always select `Yes`. These defaults configure critical settings like gyro connection and motor pins specific to your Flight Controller.

Step 5: Then, enter the menu and select the configuration and select the receiver protocol to CRSF. Then, enter the switches and select them to function well. 

### Pairing Controller and Drone

The transmitter and receiver with the same binding phrase should now automatically connect, indicated by a solid light on the receiver and by "reception bars" on the controller's main screen. When pressing the arm button, the drone propellers should spin.

### Part 5: Motor Spin Direction Configuration

What might happen is that the motors won't spin in the right direction as per the diagram in BetaFlight. All motors should be rotating inwards relative to the frame, so opposite motors should have the same spin direction.

[Insert diagram of spin directiomn]

Follow this guide to set this up: 

## Flight Control

Adjust the rates on the transmitter output.

## How to Pilot 

**Just send it** 🤙

> With that being said, it is important to be gentle, especially as these are being flown in an indoors enviornment! 

[LiftOff](https://www.liftoff-game.com) & [Joshua Bardwell's learning how to fly playlist](https://www.youtube.com/watch?v=SpuXqNakP2A&list=PLwoDb7WF6c8lCKhQOTy-Vb9LfW0VAIrTP&index=1&t=0s) are very, very good! 

## Further Reading/Resources
- [Joshua Bardwell](https://www.youtube.com/@JoshuaBardwell)
- [Oscar Liang](https://oscarliang.com)
- [ExpressLRS](https://github.com/ExpressLRS)
- [BetaFlight](https://github.com/betaflight)