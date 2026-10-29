I3C is handled by MIPI => [https://www.mipi.org/mipi-i3c-basic-download](https://www.mipi.org/mipi-i3c-basic-download)

# Signals

1. SCL : Clock Signal (push-pull, driven by the active Controller)
2. SDA : Data Signal (open-drain for the address header, push-pull for data)
3. GND : GND reference

# Modes

| Feature / Parametric Requirement | SDR                                    | HDR-DDR       | HDR-TSP                      | HDR-BT (Bulk Transport)                   |
|:---------------------------------|:---------------------------------------|:--------------|:-----------------------------|:------------------------------------------|
| **1. Max Speed (real data)**     | 11 Mbit/s                              | ~20 Mbit/s    | ~30 Mbit/s                   | 24.25 / 48.5 / 97 Mbit/s (1 / 2 / 4 lane) |
| **2. Wires**                     | 2 (SCL, SDA)                           | 2             | 2                            | 2 / 3 / 5                                 |
| **3. SCL Driver**                | Push-Pull                              | Push-Pull     | Not a plain clock (see spec) | Push-Pull (Target may drive on read)      |
| **4. Addressing**                | 7-bit dynamic (static for I2C targets) | 7-bit dynamic | 7-bit dynamic                | 7-bit dynamic                             |

- HDR modes are optional
- SDR clock is 12.5 MHz max; the open-drain address header runs at about 4 MHz
- SCL has no minimum rise/fall time (push-pull)
- I2C repeaters cannot be used

# Addressing

- 7-bit dynamic addresses assigned by the Controller
- Broadcast address : 7'h7E
- Hot-Join address : 7'h02
- SDR arbitration happens in the address header (lowest address wins)
- First address header (7'h7E) must be sent at Fm/Fm+ speed if I2C devices share the bus

# Pull-up Resistor

- Open-drain pull-up and high-keeper pull-up are managed by the Controller
- SDA rise time in open-drain mode is set by the pull-up

# Hot-Plug

- Hot-pluggable devices need failsafe pads (no parasitic current when unpowered)
- I/O pin capacitance of a hot-joining device : 5 pF max (VDD < 1.8 V), 10 pF max (VDD ≥ 1.8 V)
- Connector : ground first, power before I/O pins

# PISI Requirements

| Check | What to simulate | Limit / Reference |
|:------|:-----------------|:------------------|
| Read turnaround | SCL propagation to Target + Target `tSCO` + SDA return to Controller, all within one clock cycle | `tSCO` 12 ns (up to 20 ns in v1.2). Example: 1 m gives about 6 MHz on read |
| Hot-plug signal integrity | Bus with and without the module: stub, connector inductance, capacitance change, ringing | Isolation switch delay under ~1 ns at 12.5 MHz |