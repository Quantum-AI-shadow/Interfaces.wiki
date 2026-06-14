I am referring "USB_PD_R3.2_V1.2_2026_05_20" for this page.

# USB PD

## Features
* Power output negotiation : max 240W
* Renegotiation of the power : Request power based on the immediate requirements
* Bidirectional : Device can provide or consume power

## USB PD Roles
* Source Port : Power delivery will be from the device
* Sink Port : Power will be consumed by the device
* Downstream Facing Port 
* Upstream Facing Port
* Dual Role Power Ports : Can act like both source and sink
* Dual Role Data Ports : This is just for the data, power can be source or sink only
* VCONN source : For powering cable plugs
* Cable Plugs : Cable will have e-marker chips, this will communicate about the cable power handling capacity

## Operational Contracts
| Feature | Type-C Default State | Implicit PD Contract | Explicit PD Contract |
| :--- | :--- | :--- | :--- |
| **Is it a formal PD Contract?** | No, it is a hardware baseline. | Yes, a temporary one. | Yes, the final objective. |
| **When is it active?** | Immediately at plug-in. | During Power/Data Role swaps. | After full negotiation. |
| **PD Messages Exchanged?** | None. | None (it is an interim gap state). | Yes (`Source_Caps` / `Request` / `Accept`). |
| **Primary Purpose** | Provide basic 5V power to boot the device. | Keep the link alive during sudden role swaps. | Deliver maximum safe charging speeds.|

## Electrical Requirements

### Minimum bulk capacitor value to be used would be 10uF or 120uF (based on discrete or shared power supply)
<img width="787" height="277" alt="image" src="https://github.com/user-attachments/assets/5470f641-dba7-4e05-83b9-4c199aa7be5a" />

### There is more requirements for the switching of the voltage, overshoot, undershoot and all other things > Chapter 4.2 onwards in the spec doc

### NOTE
1. If USB cable doesn't have e-marker chip then even if source and sink supports higher power, it will deliver max 60W (20V/3A)
2. E-marker is compulsory if the power should be higher than 60W or need more than 20V voltage or 3A