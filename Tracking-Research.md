# What are we tracking?
I am trying to place a SteamVR-compatible tracking device on the hand to serve as an anchor point for the rest of the sensors to be built around. Different trackers have their advantages, such as cost, size, weight, accessibility, accuracy, and transmission. Having this tracking data will allow us to infer the positions of other sensors based off callibration data.

***

# Lighthouse-Based Tracking
<img width="240" height="158" alt="image" src="https://github.com/user-attachments/assets/361189d7-1b8d-4ecb-a03c-2f5ff71f2fee" />

Lighthouses use lasers to activate photodiodes on tracked devices, allowing these devices to triangulate the location of that device in the playspace based on the time the beam hits due to the motors in the lighthouse spinning at a consistent speed.

## Vive Trackers
<img width="250" height="200" alt="image" src="https://github.com/user-attachments/assets/ce39a76a-e161-48ba-9591-bf96adad81c2" />

Vive trackers have been the standard for full-body tracking for years, as Steam and HTC co-developed the technology. This position allowed them to have their first generation of trackers shipped to market alongside the Valve Index's basestations.

These trackers don't offer many features beyond their main goal of sending positional data. What they do have in terms of features is the ability to transmit basic gestures through its rear pogo pins natively. This is limited only to haptic feedback, ground, grip, trigger, trackpad, and system button. This means power and data transmission will need to be added externally.
  
## Tundra Trackers
<img width="300" height="200" alt="image" src="https://github.com/user-attachments/assets/07424dc3-3018-4205-9723-1c4dbbc03d10" />

The tundra trackers are a smaller, lighter alternative to the Vive trackers, made from a Tundra Labs Kickstarter project.

With the trackers being smaller than Vives obscurring problems can arise with the trackers' line of sight to the basestation. This problem doesn't affect the accuracy of the tracking, but instead the consistency in unoptimal play spaces. 

Tundra trackers can transmit analog variables through the developer expansion board or custom alternatives. It can also support power output, allowing the components to be powered without any external medium. These qualities make this tracker the best in-class method for glove motion tracking.
## Controller-Based Tracking
<img width="200" height="200" alt="image" src="https://github.com/user-attachments/assets/a590c233-3635-4986-a51b-de83a4da6ee2" />

Controllers come in many shapes and sizes and are often packaged together with the head-mounted display. They offer a similar set of features to the Vive trackers but with a larger footprint. The upside of using a controller other than availability is its fallback controls.

***

# IMU-Based Tracking


***

# FluxPose