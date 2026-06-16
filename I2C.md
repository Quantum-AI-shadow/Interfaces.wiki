I2C is handled by NXP => https://www.nxp.com/docs/en/user-guide/UM10204.pdf

<img width="848" height="517" alt="image" src="https://github.com/user-attachments/assets/ad08b06b-9ce2-49e6-b8a6-714053daff22" />


# Signals
1. SCL : Clock Signal
2. SDA : Data Signal
3. GND : GND reference

# Modes

| Feature / Parametric Requirement | Standard-mode (Sm) | Fast-mode (Fm) | Fast-mode Plus (Fm+) | High-speed mode (Hs-mode) | Ultra Fast-mode (UFm) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Bus Arbitration** | Available | Available | Available | **Not Performed** (during transfer) | Not Available |
| **2. Clock Synchronization** | Available | Available | Available | **Not Performed** (during transfer) | Not Available |
| **3. Addressing Mode** | 7-bit and 10-bit | 7-bit and 10-bit | 7-bit and 10-bit | 7-bit and 10-bit | **7-bit Target Selection** (Unidirectional write-only, R/W bit fixed to '0') |
| **4. Max Speed** | 100 kbit/s | 400 kbit/s | 1 Mbit/s | 3.4 Mbit/s | 5 Mbit/s |
| **5. Driver Output Type** | Open-drain | Open-drain | Open-drain | Open-drain / Current-source | Push-Pull |
| **6. Max Capacitance** | 400 pF | 400 pF | 550 pF | 400 pF (Max 100 pF for 3.4 Mbps) | Not Applicable |
| **7. Rise Time** | Min: N/A <br> Max: 1000 ns | Min: 20 ns (or \(20+0.1C_b\)) <br> Max: 300 ns | Min: N/A <br> Max: 120 ns | Min: 10 ns <br> Max: 40 ns (or 80 ns depending on load) | Min: N/A <br> Max: 20 ns |
| **8. Fall Time** | Min: N/A <br> Max: 300 ns | Min: 20 ns (or \(20+0.1C_b\)) <br> Max: 300 ns | Min: 20 ns (or \(20+0.1C_b\)) <br> Max: 120 ns | Min: 10 ns <br> Max: 40 ns (or 80 ns depending on load) | Min: N/A <br> Max: 20 ns |


# SMBus
# PMBus