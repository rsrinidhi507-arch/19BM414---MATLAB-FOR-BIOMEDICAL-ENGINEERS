# EXPERIMENT 6: Simulation of Heart Dynamics

## AIM:
To simulate simplified cardiac activation and pressure dynamics using MATLAB.

## INPUT FILE/PARAMETERS:
File name/model: No external dataset required.

Parameters:
- Heart Rate (HR) = 72 beats/min
- Time Constant (τ) = 0.20 seconds
- Simulation Time = 10 seconds
- Time Step = 0.001 seconds
- Baseline Pressure = 40 mmHg
- Peak Pressure = 120 mmHg

## THEORY/PRINCIPLE:
Heart dynamics can be represented using mathematical models that describe how physiological variables change over time. In this experiment, a periodic cardiac activation signal is generated based on the selected heart rate and used to simulate the pressure response.

A first-order dynamic equation is used to calculate the pressure variation over time. The time constant controls the speed of the pressure response, while the heart rate determines the frequency of cardiac activation. MATLAB is used to generate, simulate and visualize these physiological signals.

## PROCESSING FLOWCHART:
<img width="902" height="264" alt="image" src="https://github.com/user-attachments/assets/765fb7cb-3591-4b1d-bd77-25701555ac64" />

## PROCEDURE
1. Set the heart rate and simulation parameters.
2. Generate a periodic cardiac activation signal.
3. Initialize the pressure with the baseline value.
4. Apply a first-order difference equation to simulate pressure changes.
5. Plot the cardiac activation signal.
6. Plot the simulated pressure response.
7. Compare cardiac activation at different heart rates.
8. Record the numerical observations such as mean, maximum and minimum pressure.

## OBSERVATIONS:
1. Heart Rate = 72 beats/min.
2. Time Constant = 0.20 seconds.
3. Mean Simulated Pressure = about 51 mmHg.
4. Maximum Simulated Pressure = about 86 mmHg.
5. Minimum Simulated Pressure = about 41.5 mmHg.

## OUTPUT:

## FIGURE 1 - CARDIAC ACTIVATION SIGNAL

<img width="760" height="623" alt="EXP6_FIG1" src="https://github.com/user-attachments/assets/cd8c625f-e251-4e4a-b5f2-294ce507e50d" />

## FIGURE 2 - SIMULATED HEART PRESSURE

<img width="755" height="623" alt="EXP6_FIG2" src="https://github.com/user-attachments/assets/99a7bb60-b84d-4a02-9172-3ccdaa858ead" />

## FIGURE 3 - EFFECT OF HEART RATE

<img width="760" height="623" alt="EXP6_FIG3" src="https://github.com/user-attachments/assets/6fecc80c-0e03-4489-bfc1-662b0b8ee055" />


## RESULT:
The experiment was successfully performed in MATLAB to simulate cardiac activation and pressure dynamics and analyse the effect of different heart rates.
