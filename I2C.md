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

# Pull-up Resistor Calculation

$$\mathbf{R_{p(min)} = \frac{V_{DD} - V_{OL(max)}}{I_{OL}}}$$

*   **$V_{DD}$**: System supply voltage (e.g., 3.3V or 5V).
*   **$V_{OL(max)}$**: Maximum allowable logic low voltage (0.4V for Sm/Fm).
*   **$I_{OL}$**: Minimum sinking drive current capability of the output transistor (3 mA for Sm/Fm; 20 mA for Fm+).

$$\mathbf{R_{p(max)} = \frac{t_r}{0.8473 \times C_b}}$$

*   **$t_r$**: Maximum rise time allowed for the selected mode (1000 ns for Sm; 300 ns for Fm; 120 ns for Fm+).
*   **$C_b$**: Total parasitic bus capacitance of the PCB trace, connectors, and connected pins combined.
*   **$0.8473$**: The constant derived from the exponential RC charge curve climbing from $0.3 \times V_{DD}$ to $0.7 \times V_{DD}$, evaluated cleanly as:
    $$\ln\left(\frac{0.7}{0.3}\right) = \ln\left(\frac{7}{3}\right) \approx 0.8473$$

### Example 

#### Design Requirements:
*   **Protocol Mode**: Fast-mode (Fm, 400 kbit/s)
*   **Supply Voltage ($V_{DD}$)**: 3.3 V
*   **Estimated Bus Capacitance ($C_b$)**: 150 pF

#### Step 1: Calculate the Minimum Boundary
Using standard NXP constraints for Fast-mode ($V_{OL(max)} = 0.4\text{ V}$ and $I_{OL} = 3\text{ mA}$):

$$R_{p(min)} = \frac{3.3\text{ V} - 0.4\text{ V}}{0.003\text{ A}} = \frac{2.9\text{ V}}{0.003\text{ A}} \approx \mathbf{966.67\ \Omega}$$

#### Step 2: Calculate the Maximum Boundary
Using standard NXP constraints for Fast-mode rise time ($t_r = 300\text{ ns}$ or $300 \times 10^{-9}\text{ s}$):

$$R_{p(max)} = \frac{300 \times 10^{-9}\text{ s}}{0.8473 \times (150 \times 10^{-12}\text{ F})} = \frac{300 \times 10^{-9}}{1.27095 \times 10^{-10}} \approx \mathbf{2360.44\ \Omega}$$



# SMBus
# PMBus