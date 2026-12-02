# EXPERIMENT NO. 5 – ZENER DIODE AS VOLTAGE REGULATOR

| **Name:** | HARSANTH V | **Reg. No.:** | 26018677 |
|---|---|---|---|
| **Date:** | | **Batch / Section:** | |

---

## AIM

To study the Zener diode as a voltage regulator and to obtain its line regulation and load regulation characteristics.

## APPARATUS REQUIRED

| S. No. | Name of the apparatus | Range | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Zener diode | 1N4735A | 1 |
| 2 | Resistors | 1 kΩ, 10 kΩ | 1 each |
| 3 | Regulated power supply | (0–30) V DC | 1 |
| 4 | Breadboard | — | 1 |
| 5 | Digital ammeter | (0–200) mA | 1 |
| 6 | Digital voltmeter | (0–20) V DC | 1 |
| 7 | Decade resistance box (load RL) | — | 1 |
| 8 | Connecting wires | — | As required |
| 9 | Simulation software | Proteus Design Suite | 1 |

## THEORY

A Zener diode is a heavily doped p-n junction diode, specially made to operate in the breakdown region. When reverse biased beyond a particular voltage, called the Zener breakdown voltage (Vz), it starts conducting heavily. Once it conducts, it maintains an almost constant voltage across its terminals whatever the current through it, i.e. it has a very low dynamic resistance. A series resistor Rs is connected to limit the current, since a high current can permanently damage the device.

In a Zener voltage regulator, the Zener diode is connected in reverse bias in parallel with the load, and the series resistor Rs is connected between the supply and the load. Any change in input voltage or load current changes the Zener current, while the output voltage across the load stays nearly constant at Vz.

**Line regulation:** the ability of the regulator to keep the output voltage constant when the input voltage varies, with the load kept constant.

**Load regulation:** the ability of the regulator to keep the output voltage constant when the load resistance (load current) varies, with the input voltage kept constant.

## PRECAUTIONS

1. While doing the experiment, do not exceed the ratings of the Zener diode; this may damage the diode.
2. Connect the voltmeter and ammeter in correct polarities as shown in the circuit diagram.
3. Do not switch ON the power supply unless the circuit connections have been checked as per the circuit diagram.

## PROCEDURE

### A. Line regulation

1. Connections are made as per the line regulation circuit diagram, with a fixed load resistance RL.
2. Vary the regulated power supply (input) voltage Vin in steps.
3. For each input voltage, note the output voltage Vo across the load and tabulate the readings.
4. Plot a graph of input voltage Vin (x-axis) versus output voltage Vo (y-axis).

### B. Load regulation

1. Connections are made as per the load regulation circuit diagram.
2. Set the input voltage Vin to a constant value above the Zener voltage.
3. Note the no-load output voltage VNL with the load disconnected.
4. Connect the load and vary the load resistance RL in steps; note the output voltage Vo for each value and tabulate the readings.
5. Plot a graph of load resistance RL (x-axis) versus output voltage Vo (y-axis).

## CIRCUIT DIAGRAM

### A. Line regulation

<img width="611" height="397" alt="Screenshot 2026-12-02 223759" src="https://github.com/user-attachments/assets/9170be70-5bbb-4088-8c0c-a7c89439a5ab" />


**Figure 1:** Zener voltage regulator – line regulation

### B. Load regulation

<img width="617" height="408" alt="Screenshot 2026-12-02 223809" src="https://github.com/user-attachments/assets/cd8428aa-ccf4-495d-b78e-2931ce028899" />


**Figure 2:** Zener voltage regulator – load regulation

## SIMULATION USING PROTEUS

Build the Zener regulator circuit in Proteus using the 1N4735A, the series resistor and the load. Vary the input voltage (line regulation) and the load resistance (load regulation), and paste screenshots showing the meter readings.

### A. Line regulation – simulation

<img width="606" height="392" alt="Screenshot 2026-12-02 223850" src="https://github.com/user-attachments/assets/80bbbb3c-9b92-4f73-908d-3b6a4b3f7f65" />
<img width="597" height="382" alt="Screenshot 2026-12-02 223902" src="https://github.com/user-attachments/assets/483004b6-fbad-47a0-ac79-aca4f7854095" />


**Figure 3:** Proteus simulation – line regulation

### B. Load regulation – simulation

<img width="583" height="397" alt="Screenshot 2026-12-02 223921" src="https://github.com/user-attachments/assets/3b7e86ff-be3c-4505-98da-33e87a2073a7" />
<img width="601" height="387" alt="Screenshot 2026-12-02 223937" src="https://github.com/user-attachments/assets/418e9a92-c802-4047-98c0-8794203961f3" />


**Figure 4:** Proteus simulation – load regulation

## TABULATION

### A. Line regulation (RL = ____2000____ Ω, constant)

<img width="338" height="332" alt="Screenshot 2026-12-02 224037" src="https://github.com/user-attachments/assets/de36e293-5195-4d8f-8c79-f51e11a18d37" />


### B. Load regulation (Vin = _______30_ V, constant

<img width="357" height="328" alt="Screenshot 2026-12-02 224047" src="https://github.com/user-attachments/assets/13902028-4a28-4b6e-a46d-ff5093befadb" />

## FORMULAE

- **% Line regulation = (ΔVo / ΔVin) × 100**
- **% Load regulation = (VNL − VFL) / VFL × 100**
- **Series resistance Rs = (Vin − Vz) / (Iz + IL)**

ΔVo – change in output voltage; ΔVin – change in input voltage; VNL – no-load output voltage; VFL – full-load output voltage; Vz – Zener voltage; Iz – Zener current; IL – load current.

## MODEL GRAPH

### A. Line regulation (Vin vs Vo)

<img width="587" height="372" alt="Screenshot 2026-12-02 224102" src="https://github.com/user-attachments/assets/09fada3f-afde-4b31-a13b-451ece56f140" />

**Figure 5:** Line regulation characteristics

### B. Load regulation (RL vs Vo)

<img width="615" height="365" alt="Screenshot 2026-12-02 224125" src="https://github.com/user-attachments/assets/e0731424-5703-4985-afc6-3cbd8b6d0db4" />


**Figure 6:** Load regulation characteristics

## RESULT

Thus, the Zener diode was used as a voltage regulator, and its line regulation and load regulation characteristics were obtained.
