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
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-08 at 4 07 09 PM" src="https://github.com/user-attachments/assets/9ddf8c48-aef8-4455-8562-3d9d2bc33155" />


  **MODEL GRAPH:**
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-08 at 4 07 48 PM" src="https://github.com/user-attachments/assets/de9b2f2a-e10c-42c2-928f-37d822578ccb" />
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-08 at 4 08 52 PM" src="https://github.com/user-attachments/assets/8e39219d-833f-4721-8b70-6e9e25212aa3" />


  **TABULATION:**
 <img width="1200" height="1600" alt="WhatsApp Image 2026-12-08 at 4 09 12 PM" src="https://github.com/user-attachments/assets/8bff334b-7fa0-4da9-8e3b-29b9110d51e1" />




**HPF:**
  **CIRCUIT DIAGRAM**
<img width="1600" height="1201" alt="WhatsApp Image 2026-12-08 at 4 14 37 PM" src="https://github.com/user-attachments/assets/b8e0922f-3300-429b-be0b-f9752778e273" />


  **MODEL GRAPH:**
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-08 at 4 15 07 PM" src="https://github.com/user-attachments/assets/1d2ceb38-65d3-421d-8345-e8c8fa22280e" />
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-08 at 4 15 30 PM" src="https://github.com/user-attachments/assets/a103a940-909c-468b-94a3-86a4e70b8a8e" />


  **TABULATION:**

0<img width="1200" height="1600" alt="WhatsApp Image 2026-12-08 at 4 15 50 PM" src="https://github.com/user-attachments/assets/ec494f4b-be03-4eb9-9602-815ea8c19621" />

  **BPF:**
  **CIRCUIT DIAGRAM**
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-08 at 4 19 20 PM" src="https://github.com/user-attachments/assets/95fa6139-bf9e-4d03-8aba-2839dfcd2126" />


  **MODEL GRAPH:**
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-08 at 4 19 45 PM" src="https://github.com/user-attachments/assets/c8838fc7-ecdc-4197-ad48-943977fc49a1" />


  **TABULATION:**
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-08 at 4 20 11 PM" src="https://github.com/user-attachments/assets/866c66b4-3b84-4c72-b8f2-81e61f015390" />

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
    
 <img width="716" height="1100" alt="image" src="https://github.com/user-attachments/assets/6ac56ef5-130b-4ff6-afeb-1400bd55c5cc" />
 <img width="716" height="1020" alt="image" src="https://github.com/user-attachments/assets/96da89a6-6046-4203-8616-36193323aed5" />
 <img width="720" height="972" alt="WhatsApp Image 2026-12-07 at 4 06 19 PM" src="https://github.com/user-attachments/assets/8afe87b0-96f6-4f1a-be51-7e5cd70fa63c"/>
 <img width="465" height="627" alt="image" src="https://github.com/user-attachments/assets/1470f1a5-904e-4e4e-ab97-7548069bed30" />
 <img width="716" height="936" alt="image" src="https://github.com/user-attachments/assets/17f2f68a-1e15-4779-9e35-d218c0ae2771" />
 <img width="716" height="1132" alt="image" src="https://github.com/user-attachments/assets/69212e87-52c4-497c-b5c1-71d3dc6e1d51" />



**RESULT:**
Thus the Active Low pass, High pass and Band Pass Filters are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.
 
