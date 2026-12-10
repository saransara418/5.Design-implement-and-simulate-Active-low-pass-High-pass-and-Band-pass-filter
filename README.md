# 5.Design-implement-and-simulate-Active-low-pass-High-pass-and-Band-pass-filter

**AIM:**
To design and obtain the frequency response of i)	First order Low Pass Filter (LPF) ii)	First order High Pass Filter (HPF) iii)	Band pass filter and also simulate it using LT-Spice.

**APPARATUS  and SOFTWARE REQUIRED:**
S.No	Name of the Apparatus	Range
1.	Function Generator	3 MHz
2.	DSO	30 MHz
3.	Dual RPS	(0 – 30) V
4.	Op-Amp	µA741
5.	Bread Board	
6.	Resistors	1.6K,10K,5.86K,38.8K,7.9K
7.	Connecting wires and probes	As required
8.  LT SPICE software

**THEORY:**

**LOW PASS FILTER**

A LPF allows frequencies from 0 to higher cut of frequency, fH. At fH the gain is 0.707 Amax, and after fH gain decreases at a constant rate with an increase in frequency. The gain decreases 20dB each time the frequency is increased by 10. Hence the rate at which the gain rolls off after fH is 20dB/decade or 6 dB/ octave, where octave signifies a two fold increase in frequency. The frequency f=fH is called the cut off frequency because the gain of the filter at this frequency is down by 3 dB from 0 Hz. Other equivalent terms for cut-off frequency are -3dB frequency, break frequency, or corner frequency.
 
**HIGH PASS FILTER**

The frequency at which the magnitude of the gain is 0.707 times the maximum value of gain is called low cut off frequency. Obviously, all frequencies higher than fL are pass band frequencies with the highest frequency determined by the closed –loop band width all of the op-amp.

**BAND PASS FILTER**

A band pass filter has a pass band between two cutoff frequencies fH and fL such that fH > fL. Any input frequency outside this pass band is attenuated. There are two types of band-pass filters. Wide band pass and Narrow band pass filters. We can define a filter as wide band pass if its quality factor Q <10. If Q>10, then we call the filter a narrow band pass filter. A wide band pass filter can be formed by simply cascading high-pass and low-pass sections. The order of band pass filter depends on the order of high pass and low pass sections.

**DESIGN:LPF & HPF**

Given: fH = 1 KHz = 1/ (2πRC)
Let C = 0.1 µF, R = 1.6 KΩ
For n = 2, α (damping factor) = 1.414, Passband gain = Ao = 3 - α =3 – 1.414 = 1.586.
Transfer function of second order butterworth LPF as:
H(s) = 1.586/S2 + 1.414 s + 1
Now	Ao = 1 + (Rf / R1) = 1.586 = 1 + 0.586
Let Ri = 10 KΩ, then Rf = 5.86 KΩ

**DESIGN: BAND PASS FILTER**

Design a BPF to pass a band of 400Hz to 2KHz with a pass band gain of 4.
1.	Select the highest cut-off frequency of LPF as fH = 10 KHz and the lowest cut-off frequency of HPF as fL = 1 KHz.
2.	Design the HPF first by taking fL = 1KHz. Assume the value of C < 1μf.
3.	 Let C = 0.1μf.
4.	Calculate R from the expression. Given: fH = 2KHz = 1/ (2πR1C1)
5.	Let C1 = 0.1 µF, R1 = 7.9 KΩ
Given: fL = 400Hz = 1/ (2πR2C2)
Let C2 = 0.1 µF, R2 = 39.8 KΩ
Pass band Gain=4
Now		Ao = 1 + (Rf / R1) 2-1=(Rf / Ri)
Ri = Rf
Let Ri = Rf = 10 KΩ


**PROCEDURE - (LPF & HPF):**

1.	Connect the circuit as shown in the circuit diagram.
2.	Select the corresponding cut-off frequency (higher or lower) and determine the value of C&R. select the value of R1 & Rf depending on desired passband gain Af..
3.	Apply a constant voltage input sinusoidal signal to the non-inverting terminal of op-amp.
4.	Tabulate the output voltage Vo with respect to different values of input frequency.
5.	Calculate passband gain and plot the graph of frequency versus voltage gain & check the graph to get approximately the same characteristic as shown in the model graph.
 
**BAND PASS FILTER**

1.	Select the lower and higher cut-off frequency and calculate the value of R & C for the given frequencies.
2.	Design for LPF & HPF separately and then combine the circuit by first placing the HPF followed by a LPF (i.e) HPF in series with LPF.
3.	Connect the circuit as shown in the circuit diagram.
4.	Apply a constant voltage input sinusoidal signal to the non-inverting terminal of op-amp.
5.	Tabulate the output voltage Vo with respect to different values of input frequency.
6.	Calculate passband gain and plot the graph of frequency versus voltage gain & check the graph to get approximately the same characteristic as shown in the model graph.
 

**LPF:**
  **CIRCUIT DIAGRAM**
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-08 at 4 07 09 PM" src="https://github.com/user-attachments/assets/33255dcc-a8d5-40fb-b1af-152c36053f74" />


  **MODEL GRAPH:**
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-08 at 4 07 48 PM" src="https://github.com/user-attachments/assets/72ccbdec-834d-4314-a48a-838b61f1bece" />
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-08 at 4 08 52 PM" src="https://github.com/user-attachments/assets/86446818-811f-46a5-9498-421553f8b0b6" />


  **TABULATION:**
 <img width="1200" height="1600" alt="WhatsApp Image 2026-12-08 at 4 09 12 PM" src="https://github.com/user-attachments/assets/db8dd41d-15df-4f24-a632-54d95c05fbae" />




**HPF:**
  **CIRCUIT DIAGRAM**
<img width="1600" height="1201" alt="WhatsApp Image 2026-12-08 at 4 14 37 PM" src="https://github.com/user-attachments/assets/4c1aeea5-09d4-4443-b503-806595fabe94" />


  **MODEL GRAPH:**
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-08 at 4 15 07 PM" src="https://github.com/user-attachments/assets/a7ee8bfc-04a4-4c18-8748-006e1315cf91" />
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-08 at 4 15 30 PM" src="https://github.com/user-attachments/assets/7bf464c4-118f-4cc8-9f7c-49c8bdc889d4" />


  **TABULATION:**
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-08 at 4 15 50 PM" src="https://github.com/user-attachments/assets/30948904-5bbc-4e02-9184-81a5dfdc8620" />

  **BPF:**
  **CIRCUIT DIAGRAM**
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-08 at 4 19 20 PM" src="https://github.com/user-attachments/assets/95e740d2-27da-4047-85f0-026a71bfe2ca" />


  **MODEL GRAPH:**
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-08 at 4 19 45 PM" src="https://github.com/user-attachments/assets/6825c1bf-56ca-4e78-ade6-58ce5c05a4e7" />


  **TABULATION:**
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-08 at 4 20 11 PM" src="https://github.com/user-attachments/assets/1eeca3bb-ea0c-4c90-a0f2-46eaa7ce0bb3" />

**LT-SPICE Tool:PROCEDURE:**
•	Double click on LT-Spice icon.
•	New schematic window open.
•	Pick and paste the required component from the library and draw the circuit diagram .
•	Complete the connection.
•	Save the file by giving file name.
•	Click on the run option ->click advanced open ->select Ac analysis->enter the amplitude time delay stop time value.
•	Click on the run option ->simulation window opens->place the probe ->output graph is obtained.
 
  **LT SPICE**
  **CIRCUIT and Waveform**
   **LOW PASS FILTER**

  <img width="662" height="360" alt="image" src="https://github.com/user-attachments/assets/ffdfb2fe-c66a-4f64-90e9-b35cbe89ca60" />

  <img width="465" height="627" alt="image" src="https://github.com/user-attachments/assets/33e32d26-f2ad-4549-8edd-94d42d21c48e" />

 **HIGH PASS FILTER**

 <img width="657" height="370" alt="image" src="https://github.com/user-attachments/assets/969a646a-6974-4ba7-9a7f-202199c4dec8" />

<img width="716" height="936" alt="image" src="https://github.com/user-attachments/assets/5ddf997e-35a9-47c3-849d-e2d886ca1bfd" />

**BAND PASS FILTER**

<img width="665" height="340" alt="image" src="https://github.com/user-attachments/assets/38879309-c75d-4a7a-9e5b-d4a6b586e781" />

<img width="716" height="1132" alt="image" src="https://github.com/user-attachments/assets/ae8661db-b197-41c1-8023-883617a50b73" />


**RESULT:**
Thus the Active Low pass, High pass and Band Pass Filters are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.
 
