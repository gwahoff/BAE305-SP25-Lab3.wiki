## Laboratory Report for Lab 3 of BAE 305

## Lab 3- For Good Measure: Basic Circuits
By: Gretchen Wahoff and Jasmyne Huynh

Date: 2/16/26

## Introduction

The goal of this lab is to verify Kirchhoff's voltage law (KVL), Kirchhoff's current law (KCL), and Thevenin's theorem on circuits soldered during the lab. The lab began with building a series circuit to learn proper soldering techniques. On that circuit, KCL was used to verify its measured current. The second part of the lab included working on a parallel circuit. On this circuit current and voltages were measured and compared to the calculated current and voltages from KCL and KVL. Lastly, on the same circuit, measured and calculated values were compared when a short circuit was created using Thevenin's theorem.

## Methods/ Tests

The first objective of this lab is to learn how to solder a simple circuit using a solder protoboard. 

Using the schematic provided in the lab document and pictured in Figure 1 below, a 1K, 2.2K, and 5.1K resistor were placed in series on the protoboard and then soldered into place. The finished product is shown in Figures 2 and 3 below. 

<img width="314" height="319" alt="Screenshot 2026-02-14 132403" src="https://github.com/user-attachments/assets/9765d4da-35a6-4462-82ce-356e3e7e091f" />

_Figure 1: Schematic of series circuit._


<img width = "314" height = "319" src="https://github.com/user-attachments/assets/453f4854-b537-4503-910d-34cec1f2f474" />

_Figure 2: Completed circuit on protoboard._ 

<img width = "314" height = "319" src = "https://github.com/user-attachments/assets/e1940290-dee0-4514-b3a8-7c976c1525ac" />

_Figure 3: The back side of the protoboard showing the soldered resistors._

Objective 2 is to analyze the circuit using Kirchhoff's voltage and current laws and then apply Thevenin's and superposition theorems to the analysis of electrical circuits. 

This was done by using the series circuit built on the protoboard. We measured the voltage drop across the resistors and the current running through circuit using a Digital Multimeter (DMM). The results from this reading are displayed in Table 2 the results section of this report. 

After measuring voltage drop across the resistors in series we followed the schematic shown in Figure 4 to make a circuit in parallel on a regular breadboard. This was done using 4.7 K ohm, 6.8 K ohm, 15 K ohm, 220 K ohm, and 2.2 K ohm resistors. The completed prototype on the breadboard is shown in Figure 5.

<img width="817" height="373" alt="image" src="https://github.com/user-attachments/assets/f5ca1fb4-eeb1-4348-82f7-99aba85584c5" />

_Figure 4: Schematic of the parallel circuit_

<img width = "314" height= "319" src = " https://github.com/user-attachments/assets/df925f44-0c66-46a7-b509-60be6e133612" />

_Figure 5: Parallel circuit constructed._

From this, the current was measured through each resistor in the circuit using a DMM. The results of this are shown in Table 1 in the results section of this report. Following this we measured the voltage drop across all the resistors and recorded our results in Table 2 in the results section. 

The next step in the lab is to calculate the Thevenin and Norton Equivalence through the circuit. The circuit was set up by removing the 2.2 K ohm resistor, following the schematic in the lab document which is in Figures 6 and 7 below.


<img width="556" height="360" alt="image" src="https://github.com/user-attachments/assets/0b380ef6-bcd2-4fc7-b0bf-01a8edf022c6" />

_Figure 6: Schematic for measuring Thevenin and Norton Equivalence._

<img width= "314" height= "319" src = "https://github.com/user-attachments/assets/29e84be6-3a60-4d54-abc3-27d2d87d5c16" />

_Figure 7: Complete circuit built on a bread board._

We measured the voltage across R4 with the DMM then short circuited the circuit using our DMM measuring the current. Following this measurement we also got the equivalent resistance for the whole circuit. All of these results are displayed in Table 3 in the results section of this report.

## Results

### Table 1. Series Circuit
| Resistor (kOhm) | DMM  Resistance (kOhm) | DMM Voltage (V) |
| :--- | --- | ---: |
| 1 | 0.994 | 1.215 |
| 2.2 | 2.197 | 2.685 | 
| 5.1 | 4.991 | 6.094 | 

When the series circuit was supplied with 10 volts and the actual equivalent resistance (Table 1) KCL said the circuit should have 1.22 mA of current. This was verified with the DMM measuring 1.23 mA.

### Table 2. Voltage Comparison
| Voltage | Measured Magnitude (V) | Calculated Voltages V=IR (V) |
| :--- | --- | ---: |
| V1 | 8.53 | 8.366 |
| V2 | 1.108 | 1.156 |
| V3 | 2.352 | 2.55 | 
| V4 | 3.46 | 3.3 |

### Table 3. Thevenin - Norton Equivalents
| Variable | Measured | Calculated | 
| :--- | --- | ---: |
| Vth | 9.69 V | 9.74 V |
| In | 2.51 mA | 2.50 mA | 
|Rth/Rn | 3.88 kOhm | 3.86 kOhm | 

## Discussion
The goal of this lab was to learn how to solder properly, how to apply Kirchhoff's voltage and current laws, and how to apply Thevenin's and superposition theorems to electrical circuits.

In the first part of the lab we measured the current through each of the resistors. After doing this, we learned that the measured currents were in agreement with Kirchhoff's Current Law because the current entering matched the current that is leaving. This is demonstrated in Table 1 in the results section.

In the second part of this lab we measured the voltage across all the resistors and put both the measured voltage values and the calculated voltage values in Table 2 for comparison. After comparing the calculated and measured values, they are in agreement with Kirchhoff's Voltage Law despite the values being slightly off. That difference can be due to the resistor tolerances, or user error. After calculating the power delivered and power dissipated, the total power dissipated is 15.45 V which is a little bit larger than the power supplied, but still with in range to be considered allowed. 

Finally we calculated RTH, IN, and VTH using circuit analysis. This was done using the equation V = IR. The results are shown in Table 3 above. The calculated values are with in a couple points from each other, still with in tolerance which means they are in agreement with each other. 

## Conclusion

The aim of this lab was to deepen our understanding of Kirchhoff and Thevenin's Laws by comparing measured and calculated values in different circuits. The most important takeaway is that measured values should closely match calculated values in both Kirchhoff and Thevenin circuits. It is also important to understand that, according to  Kirchhoff's Laws, the voltage entering a circuit must equal the voltage dissipated within it. In addition, we learned the importantce of Thevenin's theorem which simplifies complex circuits to allow for easier evaluation. Finally, we gained hands on experience with proper soldering techniques and learned the importance of correctly assembling a circuit as improper set up can potentially damage the equipment we are using. 

