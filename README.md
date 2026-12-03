## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** | Mira Aravindh K L| **Reg. No.:** | 26010565|
|---|---|---|---|
| **Date:** | 20.11.2026| **Batch / Section:** | 26ODJ084|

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

<img width="1600" height="1200" alt="KVL" src="https://github.com/user-attachments/assets/9ad6761d-f4e8-49bb-bfbc-d934bdb73019" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="1600" height="1200" alt="KCL" src="https://github.com/user-attachments/assets/b1caddaf-0975-4ca2-828a-55398ea7460f" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1047" height="562" alt="WhatsApp Image 2026-10-21 at 10 45 33 PM" src="https://github.com/user-attachments/assets/4dac6a20-11df-4118-b6b4-c4cb44235f01" />



**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1133" height="628" alt="kcl" src="https://github.com/user-attachments/assets/6490444e-68ef-4906-b862-f9871b11187f" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

| S. No. | Supply voltage Vs (V) | VR1 (V) | VR2 (V) | VR3 (V) | VR1 + VR2 + VR3 (V) |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 |100 |16.68 |27.8 |55.6 |100.05 |
| 2 | 100| 16.70|27.8 |55.6 |100 |


### B. KCL – Current measurements

| S. No. | Supply voltage Vs (V) | Total current It (A) | Branch current I1 (A) | Branch current I2 (A) | Branch current I3 (A) | I1 + I2 + I3 (A) |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 |100 |0 |-1.58 |1.05 |0.53 |52.63 |
| 2 | 100|3.156 |1.58 |1.05 |0.526 |52.63 |


## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.



<img width="1440" height="2560" alt="WhatsApp Image 2026-12-03 at 3 55 15 PM" src="https://github.com/user-attachments/assets/774e4170-a58f-4f80-8530-e830202fb7f5" />



<img width="1152" height="1536" alt="WhatsApp Image 2026-11-26 at 7 23 07 PM" src="https://github.com/user-attachments/assets/bfbdcac4-107d-49b0-a677-a66e7590e8dd" />


### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.


<img width="1440" height="2560" alt="WhatsApp Image 2026-12-03 at 3 55 23 PM" src="https://github.com/user-attachments/assets/cca343ab-741b-40ad-b09a-62529f7f4b43" />

<img width="1152" height="1536" alt="WhatsApp Image 2026-11-26 at 7 23 08 PM" src="https://github.com/user-attachments/assets/ca5a770a-5a33-4dc7-b9dc-9f89ee1c23a7" />



**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
