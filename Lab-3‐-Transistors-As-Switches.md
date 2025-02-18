# Lab 3- Transistors as Switches
***

### By: Will Faulkner and Lauren Lanham
### February 17, 2025

***
## Summary
&nbsp;&nbsp;&nbsp;&nbsp; In this lab, we learned about the principles and applications of LEDs, diodes, and bipolar junction transistors. By constructing and testing various circuits, we explored how these components function in different configurations. We examined the properties of diodes, which allow current to flow in one direction while blocking it in the other, and studied LEDs, which emit light when current passes through them. Our focus then shifted to BJTs, particularly the TIP 31C transistor, where we observed its role as a switch and current control device. Through our experiments, we measured voltages and currents at various test points, analyzed data, and compared the performance of circuits involving an LED and a motor. This hands-on approach reinforced our theoretical understanding and highlighted the importance of physical connections and gain characteristics in BJTs. 

## Materials
* Resistors with values of 2.2 Ohm, 270 Ohm, and 1 K-Ohm
* An LED
* A sliding switch
* An electric motor
* A NTE 125 diode
* A 1 Kilo-Ohm trimmer potentiometer
* A TIP31C transistor

## Assembly Procedure
&nbsp;&nbsp;&nbsp;&nbsp;In this lab, there are four different circuits to create. The first circuit requires a LED, switch, and a 270 ohm resistor. Connect them as shown in figure 1. For circuit two, you will need a switch, LED, transistor, and a 270 ohm resistor. Wire the circuit on your breadboard as shown in figure 2. The third circuit will need a 270 ohm resistor, LED, transistor, 1k ohm resistor, and a potentiometer. Refer to figure 3 to wire the circuit. For the last circuit, you will need a diode, motor, 2.2 ohm resistor, transistor, 1k ohm resistor, and a potentiometer. Wire the circuit on the breadboard by using the schematic shown in figure 4.  
<figure>
<p align="left">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab3/blob/main/Lab3%20p1.png" width="300" height="300"
alt="Schematic of Circuit 1 Lab 3">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab3/blob/main/IMG_2051.jpg" width="300" height="300"
alt="A circuit on a breadboard">
<figcaption> <h6> Figure 1. The schematic (left) provided in the lab manual to build our first circuit on a prototyping breadboard (right).</figcaption>
</figure>
</p>


<figure>
<p align="left">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab3/blob/main/Lab3%20p2.png" width="300" height="300"
alt="Schematic of Circuit 2 Lab 3">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab3/blob/main/IMG_2052.jpg" width="300" height="300"
alt="A circuit on a breadboard">
<figcaption> <h6> Figure 2. The schematic (left) provided in the lab manual to build our second circuit on a prototyping breadboard (right).</figcaption>
</figure>
</p>


<figure>
<p align="left">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab3/blob/main/Lab3%20p3.png" width="300" height="300"
alt="Schematic of Circuit 3 Lab 3">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab3/blob/main/IMG_2055.jpg" width="300" height="300"
alt="A circuit on a breadboard">
<figcaption> <h6> Figure 3. The schematic (left) provided in the lab manual to build our third circuit on a prototyping breadboard (right).</figcaption>
</figure>
</p>


<figure>
<p align="left">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab3/blob/main/Lab3%20p4.png" width="400" height="300"
alt="Schematic of Circuit 4 Lab 3">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab3/blob/main/IMG_2056.jpg" width="300" height="300"
alt="A circuit on a breadboard">
<figcaption> <h6> Figure 4. The schematic (left) provided in the lab manual to build our fourth circuit on a prototyping breadboard (right).</figcaption>
</figure>
</p>

## Test Equipment
* Fluke 87 V True RMS Multimeter
* D.C. Power Supply

## Test Procedures
&nbsp;&nbsp;&nbsp;&nbsp; To start this lab, we measured the actual resistance of the resistors. Then, we built the circuit in figure 1 and measured the voltages at each test point. To measure the voltage, you must place the multimeter in parallel with the circuit. We took measurements with the switch off and then on. Our data is recorded in table 1. Then, we used Ohm’s Law to calculate the current in the circuit. Circuit two is an LED driven by a transistor as shown in figure 2. Once again, we measured the voltages at each test point by placing the multimeter in parallel with the circuit. We recorded our data in table 2 for the switch when it is on and off. Using the data, we used Ohm’s law to measure the current in the LED and R2. In circuit three, we used the transistor to control the LED (figure 3). We measured the voltage at each test point with the multimeter. We measured the voltages at four different LED brightnesses: dim, midpoint 1, midpoint 2, and bright. We adjusted the brightness by increasing or decreasing the resistance in the potentiometer. We recorded the voltages in table 3. Using the recorded data, we then calculated the current at LED 1 and R2. Next, we built circuit four. In this circuit, we controlled the speed of the motor using a transistor and a potentiometer. We used the potentiometer to adjust the speed of the motor. We first set the motor to a very slow speed and measured the voltage across the test points and components. We recorded the data in table 4. We repeated this for midpoint 1, midpoint 2, and fast motor speed. Using the voltages, we calculated the current through M1 and R2. After we found the currents, we calculated the gain by dividing the current of M1 by the current of R2. 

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

<figure>
<p align="left">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab3/blob/main/LED%20Current%20Through%20Transistor2.png" width="800" height="700"
alt="Schematic of Circuit 4 Lab 3">
<figcaption> <h6> Figure 5. Graphs showing I<sub>B</sub>, I<sub>C</sub>, Gain and V<sub>CE</sub> for various input voltages when controlling LED current with a transistor.</figcaption>
</figure>
</p>

<figure>
<p align="left">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab3/blob/main/Controlling%20Motor%20Current%20and%20Speed%20with%20Transistor2.png" width="800" height="700"
alt="Schematic of Circuit 4 Lab 3">
<figcaption> <h6> Figure 6. Graphs showing I<sub>B</sub>, I<sub>C</sub>, Gain and V<sub>CE</sub> for various input voltages when controlling motor current and speed with a transistor.</figcaption>
</figure>
</p>
## Discussions


## Conclusion 
&nbsp;&nbsp;&nbsp;&nbsp; In conclusion, we successfully demonstrated the use of diodes, LEDs, and transistors. We looked at bipolar junction transistors (BJT), as essential components in electronic circuits. Through various circuit configurations, we explored the behavior of BJTs in switching applications and current control devices. Our experiments involved constructing and testing circuits that controlled the current running through an LED and a motor using a transistor. By analyzing the results, we observed how the BJT functions in different operating modes, confirming its effectiveness as a switch and current regulator. We measured voltages and currents in different circuit configurations to gain insights on the behavior of the LED and motor under various conditions. Furthermore, the lab showed the importance of understanding the physical connections and gain characteristics of BJTs, as variations in these parameters significantly influence circuit performance. The practical exercises provided a hands-on approach to reinforcing theoretical concepts and enhanced our understanding of semiconductor devices. 