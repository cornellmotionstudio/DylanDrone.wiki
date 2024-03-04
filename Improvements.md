## 3/3

### Making Dylan more stable with two different approaches:

**1. Optical Flow sensor:**

For this to work, we need to at least be running iNav or ArduPilot. iNav is easier to use and have lesser hardware specifications while ArduPilot supports features such as live telemetry mapping on the computer out of the box. I think the course of action is to first, pursue iNav, and if this does not work, then pursue the ArduPilot option.

In terms of optical flow sensor modules, I think this is the best one for our indoor flying purposes:

1. [Matek Optical Flow Sensor](https://www.amazon.com/Optical-3901-L0X-PMW3901-Quadcopter-Multirotor/dp/B0B9GFS8FM/ref=sr_1_1?crid=26EEC78V0PLGG&dib=eyJ2IjoiMSJ9.2eAXqvgZpeM_t7xLziYfLyhprXh25qqBWgY3ufhRUWuYQR2N1ZmSsKRLdcgdORtXTgmTC9QbN7v_X2sF4wgl27G2yqp7G7k_jt1gDki30BS8kzf9CXMHyvT2i_MWtdwhw39JPlhGD-S0GaOx-wUucoBQXZJ3lE6TjUnjeGoDZzWVHkY12RtEsFH5OkebY0kU.rPLsegMiJGSnUeTPSnpwCR_IegcLffdsTK8DAFLlx0k&dib_tag=se&keywords=matek+optical+flow+sensor&qid=1709447220&sprefix=matek+optical+flow+senso%2Caps%2C129&sr=8-1)

In terms of flight controllers that support iNav, unfortunately we cannot use the default T-Motor ones that we have. Rather, we must use one of the following two options that are in stock and support our 20x20mm mounting pattern for Dylan:

1. H7 Processor (more expensive, but slightly better IMU & processor): https://www.racedayquads.com/products/matek-h743-mini-v3-20x20-flight-controller?keyword=inav%20flight%20controller%2020%20x%2020
2. F4 Processor (less expensive): https://www.racedayquads.com/products/speedybee-f405-mini-3-6s-20x20-flight-controller?keyword=inav%20flight%20controller%2020%20x%2020

**2. STM emulating a transmitter:**

Which sends signals to the drone based on the relative position of the drone over ESP-32 or something like this:

https://www.youtube.com/watch?v=0ql20JKrscQ&t=500s

This approach seems more feasible, particularly with smaller drones, possible to be run with an ESP-32 acting an emulator which is sending the signals of motion.

---

### Incorporating telemetry

Additionally investigating the option of adding telemetry to receive information from the drone's sensors such as battery, current draw data, and more with [Airport](https://www.expresslrs.org/software/airport/), using a serial link. 

For this option, we need to have two ELRS transmitters and receivers per Dylan, one operating at 2.4 GHz, that is the control link, and one operating at 900 MHz which is for the telemetry. The 900 MHz telemetry receiver can be connected to a computer where INAV mission planner (the app), or something like this can display data.

![](https://www.expresslrs.org/assets/images/airport-hardware.png)

Look into which modules support this airport functionality and whether to run iNav, ArduPilot, or BetaFlight.
