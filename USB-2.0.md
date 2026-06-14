# USB 2.0 

## Signals available
1. VBUS : 5V fixed for USB 2.0 (it can be negotiated in USB 3.x with USB PD), 100mA default (500mA max)
2. D+ : Differential pair for data transfer
3. D- : Differential pair for data transfer
4. GND : Reference for the signals and power
5. Shell : Shielding signal 

## Features
* Dynamically attachable and reconfigurable peripherals
* Suitable for device bandwidths ranging from a few kb/s to several hundred Mb/s
* Supports up to 127 physical devices
* Guaranteed bandwidth and low latencies appropriate for telephony, audio, video, etc.
* Dynamic insertion and removal of devices is identified in user-perceived real-time

## Speed modes
1. Low-speed : 1.5Mbps max
2. Full-speeed : 12Mbps max
3. High-speed : 480Mbps max

## Bus Topology
* Maximum allowed tier is 7
* Maximum non-root hub allowed is 5
* Only functions can be available in tier 7
<img width="715" height="539" alt="image" src="https://github.com/user-attachments/assets/fbaca7a3-58ab-487b-9088-2f4a36c0c25e" />

## Modes 
A node can be a device or host 
### Host
* Provides attachment points
### Device
Devices can be one of the following:
#### USB Hub
This provides additional attachment points
Maximum 7 ports can be given out from the hub
#### Functions
This provides capabilities to the system

## Electrical Requirements
* Differential signals should be routed for 90-ohm differential
* It uses NRZI encoding
* Voltage swing on differential lines are 400mV
