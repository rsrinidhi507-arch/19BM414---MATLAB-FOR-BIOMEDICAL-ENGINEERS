# EXPERIMENT 7: Blood Pressure Regulation Models

## AIM:
To simulate simplified negative-feedback regulation of blood pressure and study disturbance rejection using MATLAB.

## INPUT FILE / PARAMETERS:
File name/model: No external dataset required.

Parameters:
- Reference BP = 100 mmHg
- Initial BP = 90 mmHg
- Feedback Gain (K) = 2
- Time Constant (τ) = 5 seconds
- Simulation Time = 60 seconds
- Time Step = 0.01 seconds
- Disturbance = -15 mmHg (20–30 seconds)

## THEORY/PRINCIPLE:
Blood pressure regulation is an example of a negative-feedback control system. The controller compares the measured pressure with the desired reference pressure and calculates the error. A proportional controller generates a corrective signal to reduce this error.

A temporary disturbance is introduced to observe how the system responds and returns toward the reference pressure. Different feedback gains are compared to study their effect on the system response.

## PROCESSING FLOWCHART:
<img width="818" height="250" alt="image" src="https://github.com/user-attachments/assets/341a6754-8318-4412-a90a-1778951719db" />

## PROCEDURE:
1. Set the reference pressure and initial pressure.
2. Define the simulation parameters and disturbance.
3. Calculate the pressure error.
4. Generate the proportional control signal.
5. Simulate the closed-loop pressure response.
6. Plot the reference and controlled pressure.
7. Plot the disturbance and control signals.
8. Compare the responses for different feedback gains.

## EXPECTED OBSERVATIONS:
1. Reference BP = 100 mmHg.
2. Controller Gain = 2.
3. Minimum Pressure During Disturbance = about 95 mmHg.
4. Final Pressure = 100 mmHg.
5. Effect of Gain = Higher gain generally produces faster corrective action.

## OUTPUT:

## FIGURE 1 - BLOOD PRESSURE REGULATION

<img width="766" height="623" alt="EXP7_FIG1" src="https://github.com/user-attachments/assets/2ba038a1-aa23-48b2-89ec-45885fa2ba5d" />

## FIGURE 2 - DISTURBANCE AND FEEDBACK CONTROL

<img width="762" height="623" alt="EXP7_FIG2" src="https://github.com/user-attachments/assets/f1956fc4-4880-42d5-bfc3-1220b24a53cb" />

## FIGURE 3 - EFFECT OF FEEDBACK GAIN

<img width="766" height="623" alt="EXP7_FIG3" src="https://github.com/user-attachments/assets/022c72db-79ca-420d-8877-5bf9db47780b" />

## RESULT:
The experiment was successfully performed in MATLAB to simulate blood pressure regulation using negative feedback and analyse the effect of disturbance and controller gain on pressure response.
