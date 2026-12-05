## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | M.Kanishka  | **Reg. No.:** | 26006227  |
|---|---|---|---|
| **Date:** | 04-12-2026 | **Batch / Section:** | 26ODJ102 |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="1600" height="987" alt="KVL diagram(ex 1)" src="https://github.com/user-attachments/assets/07705a7f-162a-4513-9dd6-56d9cbb5b12a" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1600" height="1200" alt="KCL diagram(ex 1)" src="https://github.com/user-attachments/assets/e6a541bd-981c-4692-9067-23352b2a1ad7" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1041" height="750" alt="KVL simulation(P)" src="https://github.com/user-attachments/assets/2eee13c0-e347-41ed-987e-a283757f9fa4" />


**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1027" height="431" alt="KCL simulation(proteus)" src="https://github.com/user-attachments/assets/f74a4415-1684-49f6-b885-a71bb0350b62" />



**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 100 | 16.5 | 27.5 | 55 | 99V |
| Practical | 100 | 16.7 | 27.8 | 55.6 | 100.1V |

### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Theoritical | 1.579 | 1.052 | 0.526 | 52.63 | 0.473 | 1.052A |
| Practical | 1.58 | 1.05 | 0.53 | 52.6 | 0.467 | 1.05A |

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="866" height="1601" alt="KVL calc" src="https://github.com/user-attachments/assets/bd4e248b-478f-45e9-85c9-0178b48057d7" />


**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.
<img width="815" height="1594" alt="KCL calc(1)" src="https://github.com/user-attachments/assets/121423e5-15c5-482c-9b74-94524bd57459" />

<img width="1054" height="1599" alt="KCL calc(2)" src="https://github.com/user-attachments/assets/96d647d1-159a-4208-8a39-8654379b5e61" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
