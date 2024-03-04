
## Dylan Development 

### 10/11 - 10/22
Development of CAD model with all components:
* Frame
* Motors
* ESC/FC
* Receiver
* Ducts
* Propellers (Note: arbitrary propeller model included, see Parts List for exact propellers in final prototype) 
* Battery

![Dylan_assembled](https://github.com/MotionStudioCornell/DylanDrone/assets/149438163/4f5e1c1e-4016-4e1a-bbc3-2fbbc7f5fc94) 
<br>
_CAD of fully assembled quadcopter_
<br>

![Dylan_exploded](https://github.com/MotionStudioCornell/DylanDrone/assets/149438163/4b8df457-65c8-4da0-a401-6b2db000c422) 
<br>
_Exploded view of quadcopter construction_


### 10/22
Ducts printed through RPL received - printed in TPU but quality was subpar, lots of extra material. Evaluated options to get them printed:
* Ask RPL to print again
* Print in Maker Space

Decided to try printing temporary ducts in the Maker Space to accelerate development while also requesting new prints from RPL.

### 10/23
Discovered that the ordered motors do not fit the mounting size of Dylan's frame. The ordered motors had a mounting size of 16mm x 16mm while the frame has 12mm x 12mm
--> 3D printed motor adapters to transition between the two sizes. 


<img src="https://github.com/MotionStudioCornell/DylanDrone/assets/149438163/e0f5ce10-e7a4-4a59-b7b0-c2ad2e1b181d" width=700>
<br>

_Motor adapters_

### 10/27
Received enough parts to develop a second construction of Dylan - herein dubbed Dylan #2. 

### 11/1
Nikolai printed two sets of ducts, one in TPU and one in PETG. Quality was sufficient to allow the propellers to rotate without interference. 

### 11/2
Soldered Dylan #1 motors to ESC and attached PETG ducts. They seem to have the proper ratio of flexibility to rigidity to sustain crashes. 

### 11/3 
Completed construction of Dylan, attached motors, ducts, receiver. Configured Dylan with the controller. <br>
See hardware section for specifics.  

### 11/6 
First flight test with Dylan #1
* Ducts broke after one crash, so they are definitely too brittle. Want to go back to using TPU (contacted RPL to get them reprinted)
* Successfully flies, but slightly unstable

### 11/14
Received TPU ducts from RPL, quality is great. 

Started construction on Dylan #2, but motor adapters leave motor wires misaligned with frame arm.
**Solution:** wrapped wires under arm and zip tied to keep them in place 

<img src="https://github.com/MotionStudioCornell/DylanDrone/assets/149438163/9b576060-22e8-4cb2-9b62-e32de1c69f7f" width=700>
<br>

_Wires ziptied to the frame arm_

### 11/28
Finished soldering Dylan #2 motors to ESC, attached ESC/FC stack to frame.

### 11/29
Completed construction of Dylan #2
* Bind flight controller to transmitter
* Corrected rotation direction of each motor
* Attached propellers to each motor
* Secured all components to the frame
* Tested flight successfully 

<img src="https://github.com/MotionStudioCornell/DylanDrone/assets/149438163/d90dc3c8-6423-4945-a2ca-4391f85fd114" width=700>
<br>
_Completed Dylan 2_

### 2/28
Updated various BetaFlight parameters on **Dylan 1 (with white ducts)** to make the flight experience better, such as setting the max throttle threshold to 50%, and adjusting various rates to the ones shown in the screenshot below:

<img width="1470" alt="Screenshot 2024-02-28 at 11 58 52" src="https://github.com/MotionStudioCornell/DylanDrone/assets/24818707/9234f11a-bc06-4225-8282-977ab5f997f7">

### 3/3
Looking into how to make drone more stable with two different approaches:

#### 1. Optical Flow sensor: 

For this to work, we need to at least be running iNav or ArduPilot. iNav is easier to use and have lesser hardware specifications while ArduPilot supports features such as live telemetry mapping on the computer out of the box. I think the course of action is to first, pursue iNav, and if this does not work, then pursue the ArduPilot option.

In terms of optical flow sensor modules, I think this is the best one for our indoor flying purposes:

1. [Matek Optical Flow Sensor](https://www.amazon.com/Optical-3901-L0X-PMW3901-Quadcopter-Multirotor/dp/B0B9GFS8FM/ref=sr_1_1?crid=26EEC78V0PLGG&dib=eyJ2IjoiMSJ9.2eAXqvgZpeM_t7xLziYfLyhprXh25qqBWgY3ufhRUWuYQR2N1ZmSsKRLdcgdORtXTgmTC9QbN7v_X2sF4wgl27G2yqp7G7k_jt1gDki30BS8kzf9CXMHyvT2i_MWtdwhw39JPlhGD-S0GaOx-wUucoBQXZJ3lE6TjUnjeGoDZzWVHkY12RtEsFH5OkebY0kU.rPLsegMiJGSnUeTPSnpwCR_IegcLffdsTK8DAFLlx0k&dib_tag=se&keywords=matek+optical+flow+sensor&qid=1709447220&sprefix=matek+optical+flow+senso%2Caps%2C129&sr=8-1)

In terms of flight controllers that support iNav, unfortunately we cannot use the default T-Motor ones that we have. Rather, we must use one of the following two options that are in stock and support our 20x20mm mounting pattern for Dylan:

1. H7 Processor (more expensive, but slightly better IMU & processor): https://www.racedayquads.com/products/matek-h743-mini-v3-20x20-flight-controller?keyword=inav%20flight%20controller%2020%20x%2020
2. F4 Processor (less expensive): https://www.racedayquads.com/products/speedybee-f405-mini-3-6s-20x20-flight-controller?keyword=inav%20flight%20controller%2020%20x%2020

#### 2. STM emulating a transmitter which sends signals to the drone based on the relative position of the drone over ESP-32 or something like this:

https://www.youtube.com/watch?v=0ql20JKrscQ&t=500s

This approach seems more feasible, particularly with smaller drones, possible to be run with an ESP-32 acting an emulator which is sending the signals of motion.

---

Additionally investigating the option of adding telemetry to receive information from the drone's sensors such as battery, current draw data, and more with [Airport](https://www.expresslrs.org/software/airport/), using a serial link. 

For this option, we need to have two ELRS transmitters and receivers per Dylan, one operating at 2.4 GHz, that is the control link, and one operating at 900 MHz which is for the telemetry. The 900 MHz telemetry receiver can be connected to a computer where INAV mission planner (the app), or something like this can display data.