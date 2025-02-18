# Lab 3- Transistors as Switches
***

### By: Will Faulkner and Lauren Lanham
### February 17, 2025

***
# Summary
&nbsp;&nbsp;&nbsp;&nbsp; 

## Materials
* Resistors with values of 2.2 Ohm, 270 Ohm, and 1 Kilo-Ohm
* An LED
* A sliding switch
* An electric motor
* A NTE 125 diode
* A 1 Kilo-Ohm trimmer potentiometer
* A TIP31C transistor

## Assembly Procedure
&nbsp;&nbsp;&nbsp;&nbsp;
## Test Equipment
* Fluke 87 V True RMS Multimeter
* D.C. Power Supply
## Test Procedures
&nbsp;&nbsp;&nbsp;&nbsp; 

&nbsp;&nbsp;&nbsp;&nbsp; 

&nbsp;&nbsp;&nbsp;&nbsp; 
## Test Results
<p align="left">
<caption> <h6> Table 1. A table showing that the resistors we used or this lab were<br\>acceptable resistances across each resistor.</caption>

|Resistance| Tolerance| Measure Value| Acceptable|
|---|---|---|---|
|270 Ohm|5% |269.2 Ohm| Yes| 
|1 K-Ohm| 5%| 990.97 K-Ohm| Yes|
|2.2 Ohm| 5%| 2.1 Ohm| Yes|

<p align="left">
<caption> <h6> Table 2. Measurements from the circuit with an LED connected directly to a switch.</caption>

|Test Point| Voltage (Switch On)|Voltage (Switch Off)|
|---|---|---|
|T2|1.980 Volts|5 Volts
|T3|0 Volts|3.57 Volts
||||
|**Component**|**Voltage Across (Switch On)**| **Voltage Across (Switch Off)**
| R1| 3 Volts| 0 Volts
| LED1| 1.982 Volts| 0.06 Volts
| S1| 0 Volts| 3.58 Volts
|||
| | **Current Through (Switch On)**| **Current Through (Switch Off)**
|LED1| 11.14 mA| 0.01 mA|

<p align="left">
<caption> <h6> Table 3. Measurements from a circuit with an LED connected through a transistor.</caption>

|Test Point| Voltage (Switch On)|Voltage (Switch Off)
|---|---|---|
|T2|2 Volts| 5 Volts
|T3 (V<sub>CE</sub>)| 0.022| 3.585 Volts
|T5 (V<sub>BE</sub>)|0.7 Volts| 0 Volts
|T6| 5 Volts| 0 Volts
|||
|**Component**| **Voltage Across (Switch On)**| **Voltage Across (Switch Off)**
|R1| 3 Volts| 0 Volts
|LED1| 1.979 Volts| 0.060 Volts
|R2| 4.30 Volts| 0 Volts
|S1| 0 Volts| 4.53 Volts
|||
||**Current Through (Switch On)**| **Current Through (Switch Off)**
|LED1 (I<sub>C</sub>)| 10.65 mA| 0.01 mA
|R2 (I<sub>B</sub>)| 4.30 mA| 0.01 mA

<p align="left">
<caption> <h6> Table 4. Measurements from a circuit where a transistor was used to control the current through an LED.</caption>

|Test Point| Voltage (Dim LED)| Voltage (Midpoint 1)| Voltage (Midpoint 2)| Voltage (Bright LED)|
|---|---|---|---|---|
|T2| 4.92 Volts| 4.57 Volts| 2.156 Volts| 2 Volts
|T3 (V<sub>CE</sub>)| 4.2 Volts| 2.76 Volts| .181 Volts| 0.021 Volts
|T5 (V<sub>BE</sub>)| .538 Volts| .58 Volts| .63 Volts| .699 Volts
|T6| .541 Volts| .59 Volts| .725 Volts| 5 Volts
|||||
|**Component**| **Voltage Across (Dim LED)**| **Voltage Across (Midpoint 1)**| **Voltage Across (Midpoint 2)**| **Voltage Across (Bright LED)**
|R1| .076 Volts| .41 Volts| 2.83 Volts| 3 Volts
|LED1| 1.72 Volts| 1.806 Volts| 1.97 Volts| 1.978 Volts
|R2| .003 Volts| 0.016 Volts| 0.095 Volts| 4.3 Volts
|||||
| |**Current Through (Dim LED)**| **Current Through (Midpoint 1)**| **Current Through (Midpoint 2)**| **Current Through (Bright LED)**
|LED1 (I<sub>C</sub>)| 0.30 mA| 1.42 mA| 10.42 mA| 11 mA
|R2 (I<sub>B</sub>)| 0.02 mA| .03 mA| .11 mA| 4.3 mA
|Gain (I<sub>C</sub>/ I<sub>B</sub>)|15 mA|47.33 mA | 94.72 mA| 2.56 Ma

<p align="left">
<caption> <h6> Table 5. Measurements from a circuit where a transistor was used to control a motor current and speed.</caption>

|Test Point| Voltage (Slow Motor)| Voltage (Midpoint 1)| Voltage (Midpoint 2)| Voltage (Fast Motor)
|---|---|---|---|---|
|T2| 4.88 Volt| 4.89 Volts| 4.8 Volts|4.83 Volts|
|T3 (V<sub>CE</sub>)| 4.08 Volts| 3 Volts| 0.125 Volts|0.085 Volts
|T5 (V<sub>BE</sub>)| .646 Volts| .655 Volt| 0.7 Volts|.715 Volts
|T6| .979 Volts| 1.03 Volts| 3.961 Volts| 4.997 Volts
| | | |
|**Component**|	**Voltage Across (Slow Motor)**| **Voltage Across (Midpoint 1)**| **Voltage Across (Midpoint 2)**| **Voltage Across (Fast Motor)**
|R1| .103 Volts| .113 Volts| 0.268 Volts| .164 Volts
|M1| 1.65 Volts| 2.45 Volts| 4.5 Volts| 4.73 Volts
|R2| 0.332 Volts| .372 Volts| 2.97 Volts| 4.8 Volts
| | | |
| |**Current Through (Slow Motor)**| **Current Through (Midpoint 1)**| **Current Through (Midpoint 2)**| **Current Through (Fast Motor)**
|M1 (I<sub>C</sub>)| 45mA| 51 mA| 115 mA| 30 mA
|R2 (I<sub>B</sub>)| .34mA| .39 mA| 3 mA| .2 mA
|Gain (I<sub>C</sub>/ I<sub>B</sub>)|132.26 | 130.77 |38.33 | 27.91			


## Discussions
### 

## Conclusion 
&nbsp;&nbsp;&nbsp;&nbsp; 