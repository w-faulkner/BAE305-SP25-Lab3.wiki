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
&nbsp;&nbsp;&nbsp;&nbsp;In this lab, there are four different circuits to create. The first circuit requires a LED, switch, and a 270 ohm resistor. Connect them as shown in Figure 1. For circuit two, you will need a switch, LED, transistor, and a 270 ohm resistor. Wire the circuit on your breadboard as shown in Figure 2. The third circuit will need a 270 ohm resistor, LED, transistor, 1k ohm resistor, and a potentiometer. Refer to Figure 3 to wire the circuit. For the last circuit, you will need a diode, motor, 2.2 ohm resistor, transistor, 1k ohm resistor, and a potentiometer. Wire the circuit on the breadboard by using the schematic shown in Figure 4.  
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
&nbsp;&nbsp;&nbsp;&nbsp; To start this lab, we measured the actual resistance of the resistors which can be found in Table 1. Then, we built the circuit in Figure 1 and measured the voltages at each test point. To measure the voltage, you must place the multimeter in parallel with the circuit. We took measurements with the switch off and then on. Our data is recorded in Table 2. Then, we used Ohm’s Law to calculate the current in the circuit. Circuit two is an LED driven by a transistor as shown in Figure 2. Once again, we measured the voltages at each test point by placing the multimeter in parallel with the circuit. We recorded our data in Table 3 for the switch when it is on and off. Using the data, we used Ohm’s law to measure the current in the LED and R2. In circuit three, we used the transistor to control the LED (Figure 3). We measured the voltage at each test point with the multimeter. We measured the voltages at four different LED brightness: dim, midpoint 1, midpoint 2, and bright. We adjusted the brightness by increasing or decreasing the resistance in the potentiometer. We recorded the voltages in Table 4. Using the recorded data, we then calculated the current at LED1 and R2. We also plotted graphs of I<sub>B</sub>, I<sub>C</sub>, Gain, and V<sub>CE</sub> (Figure 5).  Next, we built circuit four (Figure 4). In this circuit, we controlled the speed of the motor using a transistor and a potentiometer. We used the potentiometer to adjust the speed of the motor. We first set the motor to a very slow speed and measured the voltage across the test points and components. We recorded the data in Table 5. We repeated this for midpoint 1, midpoint 2, and fast motor speed. Using the voltages, we calculated the current through M1 and R2. After we found the currents, we calculated the gain by dividing the current of M1 by the current of R2. Similarly to circuit 3 we also plotted graphs of I<sub>B</sub>, I<sub>C</sub>, Gain, and V<sub>CE</sub> (Figure 6).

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
|LED1 (I<sub>C</sub>)| 11.14 mA| 0.01 mA
|R2 (I<sub>B</sub>)| 4.33 mA| 0.01 mA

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
|LED1 (I<sub>C</sub>)| 0.28 mA|1.52 mA| 10.51 mA| 11.14 mA
|R2 (I<sub>B</sub>)| 0.00 mA| .02 mA| .10 mA| 4.34 mA
|Gain (I<sub>C</sub>/ I<sub>B</sub>)|93.26 |94.33 | 109.66| 2.57

<p align="left">
<caption> <h6> Table 5. Measurements from a circuit where a transistor was used to control a motor's current and speed.</caption>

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
|M1 (I<sub>C</sub>)| 49.05 mA| 53.81 mA| 127.62 mA| 133.33 mA
|R2 (I<sub>B</sub>)| .34 mA| .38 mA| 3 mA| 4.29 mA
|Gain (I<sub>C</sub>/ I<sub>B</sub>)|146.4 | 143.34 |42.58 | 31.09			

<figure>
<p align="left">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab3/blob/main/LED%20Current%20Through%20Transistor2.png" width="800" height="700"
alt="Graphs showing I<sub>B</sub>, I<sub>C</sub>, Gain and V<sub>CE</sub> for various input voltages when controlling LED current with a transistor">
<figcaption> <h6> Figure 5. Graphs showing I<sub>B</sub>, I<sub>C</sub>, Gain and V<sub>CE</sub> for various input voltages when controlling LED current with a transistor.</figcaption>
</figure>
</p>

<figure>
<p align="left">
<img src="https://github.com/w-faulkner/BAE305-SP25-Lab3/blob/main/Controlling%20Motor%20Current%20and%20Speed%20with%20Transistor2.png" width="800" height="700"
alt="Graphs showing I<sub>B</sub>, I<sub>C</sub>, Gain and V<sub>CE</sub> for various input voltages when controlling motor current and speed with a transistor">
<figcaption> <h6> Figure 6. Graphs showing I<sub>B</sub>, I<sub>C</sub>, Gain and V<sub>CE</sub> for various input voltages when controlling motor current and speed with a transistor.</figcaption>
</figure>
</p>

## Discussions
### Circuit 1
&nbsp;&nbsp;&nbsp;&nbsp; Circuit 1 was an introduction to what we would be doing for this lab. By creating a simple circuit (Figure 1) using a switch and LED we demonstrated how opening and closing a switch affects a circuit. In the next parts of the lab, we would remove the switch and replace it with a transistor, in hopes of controlling the light very similarly.
### Circuit 2
&nbsp;&nbsp;&nbsp;&nbsp; Compared to circuit 1, a transistor, and 1000 Ohm were added to circuit 2 (Figure 2). The current through the LED was the same as circuit 1. With the added transistor, we evaluated certain components. When the LED was on the voltage drop (V<sub>CE</sub>) across the transistor (Q1) was 0.022 Volts (Table 3). Our data sheet for the transistor mentions that the transistor has a maximum voltage drop of 1.2 V at saturation. Our measured value is significantly below the saturation value. Therefore we are operating our transistor in the unsaturated region, which explains why we get a replication of the data we found in Circuit 1. The transistor has a low voltage drop and because of that the current stays the same with or without the transistor in the collector branch.

### Circuit 3
&nbsp;&nbsp;&nbsp;&nbsp; Circuit 3 was our first attempt to make a transistor act like a switch in our circuit. To do this we needed to be able to adjust the voltage output to the circuit, therefore a potentiometer was added to the circuit. We worked to dim the LED to the lowest brightness we could visibly see then started recording data. For this, we measured voltages at certain test points, voltages across components, and then calculated current through components (Table 4). We also created graphs of how the varying input voltages affected I<sub>B</sub>, I<sub>C</sub>, Gain, and V<sub>CE</sub>.

### Circuit 4
&nbsp;&nbsp;&nbsp;&nbsp; Lastly we looked at a circuit similar to circuit 3, however instead of an LED, a diode was placed in parallel with an electric motor from a Sparkfun Inventor Kit (Figure 4). In addition, we also collected a variety of data through the same tests points, across the same components, and calculated the currents (Table 5) just like we did with Circuit 3. Here we saw a voltage drop (V<sub>CE</sub>) across the transistor (Q1) to be 0.085 Volts when operating at high speeds. This is a very low-voltage drop, which is very similar to the low-voltage drop of 0.021 Volts we saw when operating the LED at a high brightness in Circuit 3. Unlike Circuit 3 however, the motor had significantly more current flowing through through it compared to the LED. The motor had 133.33 mA of current flowing through while the LED had 11.14 mA. This was expected as we changed the resistor on the collector from our 270 Ohm resistor to the 2.2 Ohm resistor. With a smaller resistor, more current can flow, thus allowing us to have a higher current through the motor. Since the switch could barely support the LED, a transistor switch would be needed to be able to provide the high current that the motor needs to operate.

## Conclusion 
&nbsp;&nbsp;&nbsp;&nbsp; In conclusion, we successfully demonstrated the use of diodes, LEDs, and transistors. We looked at bipolar junction transistors (BJT), as essential components in electronic circuits. Through various circuit configurations, we explored the behavior of BJTs in switching applications and current control devices. Our experiments involved constructing and testing circuits that controlled the current running through an LED and a motor using a transistor. By analyzing the results, we observed how the BJT functions in different operating modes, confirming its effectiveness as a switch and current regulator. We measured voltages and currents in different circuit configurations to gain insights on the behavior of the LED and motor under various conditions. Furthermore, the lab showed the importance of understanding the physical connections and gain characteristics of BJTs, as variations in these parameters significantly influence circuit performance. The practical exercises provided a hands-on approach to reinforcing theoretical concepts and enhanced our understanding of semiconductor devices. 