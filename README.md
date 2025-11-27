# Radarrange-Equation

Aim:

To calculate the maximum range of a radar system using the Radar Range Equation and verify the results through Scilab programming.

Theory:

The Radar Range Equation is a fundamental relation used in radar system design to determine the maximum range at which a radar can detect a target. 
<img width="668" height="728" alt="506877485-1cc7b58d-a41a-4159-bad2-445992f69dec" src="https://github.com/user-attachments/assets/0c3b3463-1432-49bb-9e93-d0cc92898825" />

Procedure:

)Set Up the Scilab Environment: Open Scilab software and create a new script file (.sce). 
2)Define the Input Parameters: Specify the transmitted power, transmitter and receiver gains, operating frequency, radar cross section, and minimum detectable power. 
3)Compute the Wavelength: Calculate wavelength using the speed of light and operating frequency. 
4)Implement the Radar Range Equation: Use Scilab’s mathematical functions to compute the maximum radar range based on the formula. 
5)Execute the Script: Run the program to obtain and display the maximum radar range.

```
program

Pt = 600;
G = 900;
sigma = 1;
Ae = 3;

Smin = logspace(-12, -6, 100);
Rmax = ((Pt * G * sigma * Ae) ./ (16 * %pi^2 .* Smin)).^(1/4);
subplot(3,1,1);
plot(Smin, Rmax);

Ppeak = linspace(100, 10000, 100);
Rmax2 = ((Ppeak * G * sigma * Ae) ./ (16 * %pi^2 * 1e-10)).^(1/4);
subplot(3,1,2);
plot(Ppeak, Rmax2);

Gt = linspace(100, 2000, 100);
Rmax3 = ((Pt * Gt * sigma * Ae) ./ (16 * %pi^2 * 1e-10)).^(1/4);
subplot(3,1,3);
plot(Gt, Rmax3);
Output waveform:
WhatsApp Image 2025-11-20 at 20 19 15_8de936e3

```
Manual Calculations:
![WhatsApp Image 2025-11-27 at 7 16 02 PM](https://github.com/user-attachments/assets/f878a67c-a4e1-4a4e-bab0-ad0ac305e204)


Result:

Thus, the maximum range of a radar system using the Radar Range Equation is calculated and verified through Scilab programming.
