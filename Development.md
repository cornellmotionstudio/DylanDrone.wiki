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

![Motor_adapters](https://github.com/MotionStudioCornell/DylanDrone/assets/149438163/d1c4ab7d-cc75-42a4-81d1-31a53df0e7e8)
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

![Zipties](https://github.com/MotionStudioCornell/DylanDrone/assets/149438163/09373699-2793-4976-bc07-7e5168cd67ba)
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

![Dylan_2](https://github.com/MotionStudioCornell/DylanDrone/assets/149438163/ecdbeac6-0c0a-4ab6-a729-e7f9c5500761)
<br>
_Completed Dylan 2_