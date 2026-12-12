# EXPERIMENT 9: Simulink Model for Physiological Systems

## AIM:
To create and simulate a simple closed-loop physiological system using Simulink.

## INPUT FILE / PARAMETERS:
File name/model: Biomedical_Physiological_Feedback

Parameters:
- Reference Input = Step signal
- Controller Gain = 2
- Plant Transfer Function = 1/(5s+1)
- Solver = ode45
- Simulation Time = 30 seconds
- Sensor Gain = 1

## THEORY/PRINCIPLE:
Simulink represents dynamic systems using interconnected blocks. A closed-loop physiological model consists of a reference input, error summation, proportional controller, physiological plant and feedback sensor.

The controller compares the reference input with the feedback signal and generates a corrective output. The Scope displays the system response over time.

## PROCESSING FLOWCHART:

<img width="871" height="249" alt="image" src="https://github.com/user-attachments/assets/6380b11c-f6da-4d32-9be9-db0825bd4625" />

## PROCEDURE:
1. Create or open the Simulink model.
2. Add Step, Sum, Gain, Transfer Function and Scope blocks.
3. Connect the forward and feedback paths.
4. Set the controller gain and plant transfer function.
5. Configure the solver and simulation time.
6. Run the simulation.
7. Observe the output waveform using Scope.
8. Record the response characteristics.

## OBSERVATIONS:
1. Reference Input = Step signal.
2. Controller Gain = 2.
3. Plant Transfer Function = 1/(5s+1).
4. Simulation Time = 30 seconds.
5. Observed Response = Output approaches the reference value.

## OUTPUT:

## FIGURE 1 - SIMULINK BLOCK DIAGRAM

<img width="721" height="357" alt="Biomedical_Physiological_Feedback" src="https://github.com/user-attachments/assets/496c40f4-62ee-42bc-82ff-3bf48a62a73c" />

## FIGURE 2 - SIMULATION OUTPUT (SCOPE)

<img width="1477" height="1129" alt="EXP9_FIG1" src="https://github.com/user-attachments/assets/f82ef189-e6de-44fa-bc73-4f9d9e5b7e3a" />

## RESULT:
The experiment was successfully performed using MATLAB Simulink to model a closed-loop physiological system and observe its response through feedback control.
