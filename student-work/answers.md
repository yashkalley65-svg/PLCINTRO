# Assignment 00 — Student Answer Sheet

## Student Information

| Field | Student Response |
|---|---|
| Full name | `[Yash Chhotu Kalley]` |
| GitHub username | `[yashkalley65-svg]` |
| Class/college | `[Shankarlal Khandelwal Collage ,Akola]` |
| Submission date | `[10-08-2026]` |

---

## Section A — Industrial Automation Fundamentals (15 marks)

### Q1. What is industrial automation? Explain it in 3–5 sentences. (5 marks)

`[Industrial automation is the use of control systems, computers, robots, and information technologies to handle industrial machinery and processes]`

### Q2. State any four reasons industries use automation. (4 marks)

1. `[productivity]`
2. `[Safety]`
3. `[Reliabilty]`
4. `[Customer Satisfaction]`

### Q3. Give three examples of processes that can be automated using PLC and SCADA. (3 marks)

1. `[Large dams need to manage gates based on water level]`
2. `[Places where we need to take precautions for human safety]`
3. `[Cooling systems, such as computer servers]`

### Q4. Complete the automation sequence. (3 marks)

```text
__________  →  ____think ______  →  decision__________ action →  __________
```

Explain the meaning of each stage:

`Input: This is the very first step, where the PCI takes input data. The input mainly comes from sensors such as temperature, motion, vision, etc.
Think: After receiving data from the sensors, the PCI processes that data. This is called the thinking process. In this process, the PCI performs different types of analysis that are programmed into it.
Decision: Based on the processed data, the PCI decides what it needs to do. It makes a decision based on the analysis.
Action: In this step, the actual action happens based on the decision made by the PCI.]`

---

## Section B — PLC Fundamentals and Working (25 marks)

### Q5. Expand PLC and explain why it is called an industrial computer. (5 marks)

`[PLC stands for Programmable Logic Controller. It is called an industrial computer because it uses a microprocessor, memory, and software to control machines, but it is built tough to work safely in loud, hot, and dirty factories instead of an office]`

### Q6. Classify each device as a PLC input or PLC output. (5 marks)

| Device | Input or Output? |
|---|---|
| Push button | `[Input]` |
| Proximity sensor | `[Input]` |
| Motor contactor | `[outpu]` |
| Indicator lamp | `[output]` |
| Temperature sensor | `[Input]` |

### Q7. Write the three main PLC working steps in the correct order. (6 marks)

1. `[Input: The PLC reads signals from input devices, such as sensors.]`
2. `[Processing: Now the PLC processes that input using the logic programmed into it.]`
3. `[output: Finally, it generates an output based on the processed input. This output can be a command for anything, such as turning on a light, starting a motor, or controlling anything that was programmed into the PLC's logic.]`

### Q8. What is a PLC scan cycle? Why must it repeat continuously? (5 marks)

`[A PLC scan cycle is the total time a Programmable Logic Controller takes to read inputs, execute the ladder logic program, and update outputs. It must repeat continuously so the controller can monitor fast-changing industrial processes in real time and keep machinery running safely and correctly.]`

### Q9. Identify the PLC section responsible for each function. (4 marks)

| Function | PLC Section |
|---|---|
| Executes the user program | `[CPU (Processor)]` |
| Stores the program and data | `[Memory]` |
| Reads field-device signals | `[Input handler]` |
| Controls external devices | `[Output handler]` |

---

## Section C — SCADA Fundamentals (20 marks)

### Q10. Expand SCADA and explain its purpose. (5 marks)

`[CADA stands for Supervisory Control and Data Acquisition. It is a combination of software and hardware used to monitor, gather real-time data from, and remotely control industrial processes across manufacturing, energy, water treatment, and transportation systems.]`

### Q11. State five important functions of a SCADA system. (5 marks)

1. `[Data Collection]`
2. `[Data Visualization and Reporting]`
3. `[Provide Control over Input & Output Module]`
4. `[Anomaly Detection (Alert)]`
5. `[monitoring]`

### Q12. Why is SCADA described as the “eyes” of an automation system? (4 marks)

`[SCADA is called the "eyes" of an automation system because it provides real-time data collection, central visualization, and remote monitoring of industrial processes. It turns hidden machine data into clear visual screens so operators can see plant status from afar.]`

### Q13. Name four industries or services where SCADA can be used. (4 marks)

1. `[Manufacturing industries]`
2. `[Oil industries.]`
3. `[chemical industries.]`
4. `[Power generation and distribution.]`

### Q14. What is the difference between monitoring and controlling? (2 marks)

`[monitoring: means the concept of observing the data coming from input models or input sensors. In monitoring, we continuously keep an eye on the data and process it. This is called monitoring. Monitoring is usually done through SCADA in industries.

controlling: means controlling the actual behavior of a machine. We can do this using SCADA or a physical control panel; both can perform controlling operations. In this process, we can do things like turn machines on or off, control or manage power, etc.

]`

---

## Section D — PLC, HMI and SCADA Relationship (15 marks)

### Q15. Complete the comparison table. (9 marks)

| System | Main purpose | Typical user/location | Example task |
|---|---|---|---|
| PLC | `[Controls machines]` | `[control panel]` | `[Control a motor based on sensor input]` |
| HMI | `[Displays and controls process]` | `[Operator station]` | `[Show temperature]` |
| SCADA | `[Monitors and controls processes]` | `[Control room]` | `[Monitor whole plant]` |

### Q16. Explain how information travels from a field sensor to a SCADA screen. (6 marks)

`[Information travels from a field sensor to a SCADA screen through a six-step process: physical measurement by the sensor, signal conversion by a transmitter, transmission via field wiring, data processing at an RTU or PLC, network communication over a protocol, and final display on the human-machine interface software.]`

---

## Section E — Industrial Application Challenge (15 marks)

### Scenario: Automatic Water Tank

A tank must fill automatically. A low-level sensor detects when water is low, and a high-level sensor detects when the tank is full. A pump supplies water. The operator should see the tank and pump status on a monitoring screen.

### Q17. Identify the PLC inputs and output. (3 marks)

- Inputs: `[ The low-level and high-level sensors will send input signals to the PLC to indicate how much the tank is filled.]`
- Output: `[In this scenario, the output device should be the motor (pump), which pumps water into the tank.t]`

### Q18. Write the required control behaviour in plain language. (4 marks)

`[Control of behavior is defined as the ability to regulate one's actions and responses, which can be influenced by subjective experiences, such as the loss of control over eating]`

### Q19. State four items that should be visible on the SCADA/HMI screen. (4 marks)

1. `[Water level of the tank
]`
2. `[Manual controllers]`
3. `[Low-level alarm]`
4. `High-level alarm]`

### Q20. Suggest one alarm and one value/event that should be recorded. (4 marks)

- Alarm: `[High water level alarm]`
- Recorded value/event: `[Pump ON/OFF status and time of operation.]`

---

## Submission Checklist

- [✅ ] I entered my student information.
- [ ✅] I answered Questions 1–20.
- [ ✅] I used my own words.
- [ ✅] I checked spellings and technical terms.
- [ ✅] I completed `student-work/reflection.md`.
- [✅ ] I made at least three meaningful commits.
- [ ✅] I checked the Actions result.
- [ ✅] I submitted my repository link to Prof. Dattaraj Vidyasagar.
