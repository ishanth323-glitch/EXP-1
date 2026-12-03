## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |Ishanth Priyan R V  | **Reg. No.:** |26018959  |
|---|---|---|---|
| **Date:** |3/12/26 | **Batch / Section:** |26ODJ166 |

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

<img width="2517" height="3118" alt="WhatsApp Image 2026-12-03 at 13 42 32" src="https://github.com/user-attachments/assets/b1cbcfa5-b2dd-4720-9f10-50288d2e5df5" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram

<img width="2744" height="2953" alt="WhatsApp Image 2026-12-03 at 13 42 34" src="https://github.com/user-attachments/assets/cf5c06fa-664e-450d-8701-fe5a88b965d4" />



**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="1600" height="900" alt="WhatsApp Image 2026-12-03 at 14 12 58" src="https://github.com/user-attachments/assets/d8ac201e-9140-45d5-9e3b-628cb1c2a18c" />




**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation

<img width="1911" height="1079" alt="Screenshot 2026-10-05 114403" src="https://github.com/user-attachments/assets/a4d37b1d-c866-4b47-a634-b2837e808d19" />



**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements


<img width="1458" height="3438" alt="WhatsApp Image 2026-12-03 at 13 42 33" src="https://github.com/user-attachments/assets/e3035238-ab5a-4f73-900e-eec83be5e713" />


### B. KCL – Current measurements


<img width="1153" height="2628" alt="WhatsApp Image 2026-12-03 at 13 42 33 (1)" src="https://github.com/user-attachments/assets/0b322f64-a029-4b28-8cd4-a5036a79e100" />




## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.

<img width="1600" height="1243" alt="WhatsApp Image 2026-12-03 at 13 54 39" src="https://github.com/user-attachments/assets/0a2bfbdb-45e8-435a-a246-bb45d454acea" />
<img width="1341" height="3650" alt="WhatsApp Image 2026-12-03 at 13 58 35" src="https://github.com/user-attachments/assets/df958770-3f17-461a-a24e-467a1a994870" />



**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.

<img width="918" height="1280" alt="WhatsApp Image 2026-12-03 at 13 58 34" src="https://github.com/user-attachments/assets/24e58c79-2e24-4d17-a7ec-425d1db0b40c" />
<img width="1424" height="1600" alt="WhatsApp Image 2026-12-03 at 13 58 35 (1)" src="https://github.com/user-attachments/assets/923d9b78-43d7-4464-bd07-bfd0231972ed" />


**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
