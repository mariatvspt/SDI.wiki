# Problem:
Individuals who steal for a living are not likely to have a problem with victimizing handicapped people. Therefore, some special precautions are necessary to ensure disabled people are not left at the mercy of thieves. One of the best things that disabled people can do to prevent these thieves from preying on them is to install a home security system. Home security allows you to manage your household through connected devices. For most, it is easy and affordable to manage home security. For others, such as the elderly and disabled, home automation features can provide assistance in maintaining the home and keeping it safe; giving disabled individuals greater independence. The project that we are proposing provides home security for those with impaired sight. 

# Audience:
We are specifically targeting the blind and visually impaired for those that cannot monitor their home.

# Goals & Needs:
Our goal is to keep the visually impaired notified when there are major movements in the entrance and inside of their house while they are away. Assuming that our user has an internet or mobile connection connected to the server, we will connect an Alexa Echo Dot to a LIDAR (Light, Imaging, Detection, and Ranging) sensor controlled by a Raspberry Pi inside the house, and an Raspberry Pi Camera Module to detect a stranger in the entrance of the house. We want to notify the user if there is any strange movements in the house that is compared from the LIDAR sensor results and object tracking from the camera.

# Technical Approach:
Our system comprises of four main components — a Raspberry Pi, Scanse Sweep LIDAR sensor, Raspberry Camera Module, and an Amazon Echo Dot. First, the camera will be placed at the home entrances. These camera will be connected to the Echo Dot. By using OpenCV, a realtime computer vision library, we are able to provide highly accurate object and motion detection and tracking to determine who or what is entering the home. Second, the Scanse Sweep LIDAR sensor will be placed inside the living room, at a medium height vantage point. The Sweep sensor will serve as a backup measure that can detect any motion within the room. Once the system is armed and for some reason the camera is not functioning, the Scanse Sweep will serve as the second line of defense. Through the technique of transmitting packets of micro pulsed light, the Sweep will continuously take samples and determine the location of objects within a 40 meter range. If there is any drastic change in the readings, alerts will be sent to a server. The data transmission protocol used during this communication is the MQTT protocol. MQTT (Messaging Queuing Telemetry Transport) is a lightweight publish/subscribe messaging protocol that is designed for machine to machine telemetry in possible low bandwidth environments. The sensor will be connected to a Raspberry Pi, which acts as a gateway to the MQTT broker, which resides in the cloud. The reason we chose this protocol is because it enables highly scalable solutions without dependencies between the data producer and the data consumer, due to the publish/subscribe architecture in contrast to HTTP. Once the server receives an alert a push notification will be sent to the homeowner’s phone, verifying that the homeowner is not home. If the homeowner is not able to respond to the notification within a specific time frame (1-2 minutes), the Amazon Echo Dot begins to sound an alarm within the home. If the homeowner responds that they are not home, the Amazon Echo Dot will also sound an alarm. In event that the homeowner arrives home and would like to disarm the system, a specific phrase must be spoken to the Alexa (Amazon Echo Dot) within a 1-2 minute time frame and the system will go dormant. Upon departure, the homeowner will arm the system by directing Alexa to do so. This voice activation feature will be created by programming a custom Alexa skill.

# Materials: 
- 2 circular wooden base  
- 5V, 3.5 A power supply  
- Raspberry Pi
- Raspberry Pi Camera
- Stepper Motor
- Adafruit Stepper Motor HAT
- DC Boost Step-Up Converter
- Scanse LIDAR Sweep (Optional)
- Alexa Echo Dot (Optional)

# System Design:  
The Raspberry Pi Camera Module delivers fast, live stream footage and allows continuous recording or stills. The camera has 2.8mm focal length and allows 1920x1080 (1080p) HD video.
The Scanse Sweep is a single plane scanner. This means that as its head rotates counterclockwise, it records data in a single plane. The beam starts out at approximately 12.7mm in diameter and expands by approximately 0.5 degrees. The Sweep can be connected to low level microcontrollers directly using its serial port, or to a PC using the provided USB to serial converter. It also employs a time of flight ranging method. This technique involves transmitting a packet of micro pulses of light in a unique pattern. When this light bounces off an object and returns to the receiving detector, a correlation algorithm is used to identify the unique light pattern from ambient noise. Each light packet is different from the last, which allows multiple Sweep sensors to operate adjacent to each other without interference. The Scanse Sweep uses an optical encoder to measure the angle of the rotating sensor head. The angle that is recorded for a range data point is the angle the sensor is at when the measurement is completed. A schematic of the Sweep is provided below:

# Bill of Materials: 
- Raspberry Pi Camera Module V2-8 Megapixel $19.88 
- DC Boost Step-Up Converter $7.76
- Stepper Motor NEMA 17 $17.59
- Adafruit Stepper Motor HAT*2 $78.84
- Wooden Base Materials (plywood, screws, glue, washers, anchor) $30.83  
- **TOTAL: 167.68**

# Pictures & Updates: 
3-6-19

- Initally proposed object identification project

- Redefined our project to security system for Disabled

3-18-19 

- Wrote Project Proposal

- Drafted Bill of Materials

3-20-19 

- Ordered preliminary parts

- Began development with Scanse Sweep

3-24-19 

- Return IP cameras and Amazon Alexa Dot

- Ordered Raspberry Pi Camera 

4-1-19 

- Designed and measured the wooden platform

- Submitted 3D printing / fabrication request on parts

4-3-19 

- Resubmit 3D printing request

- Ordered Nema 17 stepper motor

- Bought plywood, screw, washer, etc from Home Depot

4-7-19 

- Began OpenCV development

- Tested LIDAR accuracy

4-7-19 

- Tested Nema 17 Motor with power supply

- Tested LIDAR accuracy

4-11-19 

- Stepper Motor Hat caught on fire

- Ordered new stepper motor hat

-Finishing up OpenCV installation

![](https://github.com/mariatvspt/SDI/blob/master/Soldering.png)

4-16-19 

- Ran into issues powering the Nema 17 Motor

- Began testing OpenCV with motor (using power bench in FEDC)

4-19-19 

- OpenCV algorithm was not in sync with the motor

4-20-19 

- Tried different algorithms to better detect motion and move motor

4-25-19 

- Refined movement detection with OpenCV

4-27-19 

- Testing different libraries and uninstalled previous codebase

4-29-19 

- Increase motor speed for smoother rotations

-Installed a new library

![](https://github.com/mariatvspt/SDI/blob/master/BaseDiagram.png)
![](https://github.com/mariatvspt/SDI/blob/master/IMG_6135.JPG)
![](https://github.com/mariatvspt/SDI/blob/master/IMG_6134.JPG)