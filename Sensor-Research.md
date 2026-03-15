# What are we measuring?
For this project, we are tracking finger movement to a reasonable extent. This means our objective is to at minimum determine the position of the finger along its main axis, giving us the freedom to extend and contract each finger and have those motions replicated in a digital medium. To do this, we will use modern-day methods and sensors to get accurate measurements of our movements.

# What sensors might work well?
The sensors will need to be accurate, lightweight, and have a small enough footprint to be mounted on the backs of the fingers without getting in the way of natural movement.
## IMU Sensors
<img width="259" height="200" alt="image" src="https://github.com/user-attachments/assets/ef804dd8-ea60-4e25-b18d-ae0edcf3696a" />
<img width="625" height="200" alt="image" src="https://github.com/user-attachments/assets/5130f01c-b212-408f-990c-8e77728ac479" />


An Inertial measurement unit(IMU) is a solid-state tracker that relies on Micro-electrical-mechanical systems(MEMS) to measure motion. Since they have no moving parts, they are durable and rugged and can often be found in modern devices such as smartphones, drones, and other aircraft. Most IMUs use a combination of gyroscopes(angular velocity), accelerometers(linear acceleration), and magnetometers(Heading), giving the absolute position based on the tracker's movement. 

One of these on the nail side of each finger will allow us to get the position of the finger tips and calculate the position of the medial and proximal phalanges. By themselves, each finger will have not only its curl and splay measured, but also smaller movements such as rotation, which can give more feedback. Rotational information is not very important when just playing VR but can be useful when handling objects outside of VR.

The downside of using these sensors will be calibration. Since these trackers can only track themselves, they will need to be anchored inside of SteamVR. To do this, we need software that can read positional data from each IMU in a variety of hand poses and attach them to a SteamVR native tracker. After completing this, the trackers will then start to move away from that position due to tiny inaccuracies in data collection, making them drift over time. This means they may need recalibration over the time of a play session.
## Flex Sensors
<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/2a3283f3-b7fb-4dd6-8393-043181d9e07e" />

A flex sensor is a thin, flexible resistive component that changes resistance with the amount of bending, with greater angles producing higher resistance. when bent the conductive ink moves apart, making it harder to pass through the sensor.

Two of these can be mounted on the back of the finger from the Metacarpal to the proximal phalange and from the proximal to the medial phalange. This will allow it to get relevant single-axis movement, with the least amount of mounting required, leaving the fingertips available for real-world interactions such as using a phone, keyboard, or waterbottle.

This sensor does not work well for fluid full finger movement and may be subject to errors when it comes to finger splay and twisting the sensors. They will also need to be calibrated to get better tracking data for each sensor. 

### Velostat
<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/91e8ab73-9d36-49b2-9039-a4e3ce2415b2" />
<img width="260" height="200" alt="image" src="https://github.com/user-attachments/assets/335ccb92-dab6-4264-ae0f-8fef299ff029" />

Velostat is a thin film with conductive carbon atoms distributed throughout its structure. The carbon atoms make the velostat mildly conductive, but when pressure is applied, those atoms are packed tightly together, making it easier for electricity to transfer from one side to the other. This means there is a measurable difference in resistance that can be used to determine if the velostat is bent and to what degree. Although these makeshift sensors aren't as accurate as factory-made sensors, nor are they linear, what they are is inexpensive. One sheet of velostat costs the same as a singular flex sensor, while also being more customizable, with sensors being whatever shape or size needed.

## Potentiometers
<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/921e5889-4b29-4dd0-8ef1-5b9c25801b30" />

Potentiometers are variable resistors used to measure rotational or linear forces. Potentiometers tend to be used in analog controls, such as rotatable knobs or sliders. They can also be spring-loaded, allowing them to return to their original position. These qualities could enable these sensors to measure all hand movements with the right placement. The problem with potentiometers, especially spring-loaded ones, is that they have a large footprint. This means using large amounts of these can increase bulk, making the gloves more cumbersome and limiting movement.

If these spring-loaded sensors are mounted on the back of the hand and used in tandem with strings routed on the back of a finger, they can measure the distance the finger has traveled, and from that, we can infer how curled the finger is. We can also add force feedback here, too. If we increase or decrease the brake force of the string, we can stop the fingers at certain levels of curl.

If mounted parallel with the back of the hand, with string routed to the finger, it can also measure the fingers' rotation/splay. This part could potentially be sized down as the potentiometer only has to rotate a small distance and does not need to return to center.