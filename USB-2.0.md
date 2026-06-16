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
#### 1. USB Hub
* This provides additional attachment points
* Maximum 7 ports can be given out from the hub
#### 2. Functions
* This provides capabilities to the system

## Electrical Requirements
* Differential signals should be routed for 90-ohm differential
* It uses NRZI encoding
* Voltage swing on differential lines are 400mV

## PISI Requirements
* Check for 90-ohm differential [the differential TDR set to 400 ps]
* Eye patterns as per the spec (check Figure 7-12 onwards)
<img width="595" height="290" alt="image" src="https://github.com/user-attachments/assets/509239f0-1643-43e2-8993-676998180640" />
* P & N length matching should be less than 100ps
* Trace capacitance should be less than 10pF
