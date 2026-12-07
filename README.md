# EX.No.4 - Generate the Prompt and evaluate that for following prompt patterns - Zero-shot Prompting.• Few-shot Prompting - Chain of Thought - Persona Pattern - Reverse Prompting - Graph Prompting - Active Prompting

## Name: Sadhana R
## Register Number: 212225240129
## AIM

To create prompts using seven different prompt engineering techniques such as Zero-Shot Prompting, Few-Shot Prompting, Chain-of-Thought Prompting, Persona Pattern, Reverse Prompting, Graph Prompting, and Active Prompting. To compare the generated outputs using different AI tools and evaluate their performance using a Rubric Evaluation method.

## SCENARIO

### Selected Use Case: IoT-Based Manufacturing Automation System

A manufacturing company wants to improve production efficiency by using IoT devices and embedded controllers. The system automatically monitors machines, detects faults, reduces downtime, and optimizes energy consumption.

The main objectives are:

- Improve production efficiency by 30%.
- Minimize machinery downtime using predictive maintenance.
- Enable real-time monitoring and remote control.
- Reduce energy consumption by optimizing manufacturing processes.

### Target Audience

Manufacturing companies working in automotive, electronics, and food processing industries.

## AI TOOLS USED

1. ChatGPT
2. Google Gemini

## PROCEDURE

The following seven prompting techniques are used to generate responses for the selected manufacturing automation use case.

# 1. ZERO-SHOT PROMPTING

### Definition

Zero-Shot Prompting involves giving direct instructions to an AI model without providing any examples. The AI generates a response based on the given instruction.

### Prompt

"Explain how an IoT-Based Manufacturing Automation System works. Describe the role of IoT sensors, embedded controllers, machine monitoring, predictive maintenance, and energy optimization. Use simple English."

### ChatGPT Output

An IoT-Based Manufacturing Automation System uses smart devices and sensors to monitor and control manufacturing equipment automatically.

The system works through the following components:

1. **IoT Sensors:** Collect information such as temperature, vibration, and machine performance.
2. **Embedded Controllers:** Process the collected information and control machine operations.
3. **Real-Time Monitoring:** Continuously monitors machine conditions and production activities.
4. **Predictive Maintenance:** Identifies possible machine problems before major failures occur.
5. **Energy Optimization:** Monitors energy consumption and helps reduce unnecessary power usage.

**Benefits:**

- Improves production efficiency.
- Reduces machine downtime.
- Supports remote monitoring.
- Saves energy and operating costs.

Thus, IoT-based manufacturing automation helps industries improve productivity and manage equipment efficiently.

### Gemini Output

An IoT-Based Manufacturing Automation System uses connected sensors and intelligent controllers to automate industrial operations.

Its working process includes:

- **Data Collection:** Sensors collect machine information such as temperature, speed, and vibration.
- **Data Processing:** Embedded controllers process the collected data.
- **Machine Monitoring:** The system continuously checks machine performance.
- **Predictive Maintenance:** Unusual machine conditions are identified to prevent unexpected failures.
- **Energy Management:** Energy usage is monitored to improve efficiency.

This system helps manufacturing industries reduce manual monitoring, minimize downtime, improve production quality, and manage energy consumption effectively.

# 2. FEW-SHOT PROMPTING

### Definition

Few-Shot Prompting provides a few examples to an AI model before asking it to perform a similar task. It helps the AI understand the expected response pattern.

### Prompt

"Here are two examples of machine monitoring:

Example 1:

Machine Condition: High Temperature

System Action: Generate a warning and recommend maintenance inspection.

Example 2:

Machine Condition: Normal Temperature

System Action: Continue normal machine operation.

Now provide similar machine condition and system action examples for an IoT-Based Manufacturing Automation System. Include vibration detection, equipment failure, and high energy consumption."

### ChatGPT Output

| Machine Condition | System Action |
|---|---|
| High Temperature | Generate an alert and recommend machine inspection. |
| Normal Temperature | Continue normal machine operation. |
| High Vibration | Identify possible mechanical problems and recommend maintenance. |
| Equipment Failure | Stop the affected process safely and notify the maintenance team. |
| High Energy Consumption | Generate an alert and recommend energy optimization. |

These examples show how an IoT-based system can identify unusual machine conditions and support timely maintenance activities.

### Gemini Output 

| Machine Condition | Detection Method | Recommended Action |
|---|---|---|
| High Temperature | Temperature Sensor | Generate an alert and inspect the equipment. |
| Normal Temperature | Temperature Sensor | Continue regular operation. |
| Excessive Vibration | Vibration Sensor | Schedule maintenance inspection. |
| Machine Failure | Sensor Data and Controller Alerts | Notify the maintenance department. |
| High Energy Usage | Energy Monitoring Sensor | Analyze power consumption and optimize usage. |

Few-Shot Prompting helps create consistent machine monitoring examples by following the given input and output pattern.

# 3. CHAIN-OF-THOUGHT PROMPTING

### Definition

Chain-of-Thought Prompting encourages the AI model to organize a complex task into logical steps and provide a step-by-step explanation.

### Prompt

"Explain the working process of an IoT-Based Manufacturing Automation System in a step-by-step manner. Cover the following stages:

1. Data Collection using IoT sensors.
2. Data Processing using embedded controllers.
3. Real-Time Machine Monitoring.
4. Fault Detection.
5. Predictive Maintenance.
6. Energy Optimization.

Explain the purpose of each stage and how it contributes to improving manufacturing efficiency."

### ChatGPT Output

The working process of an IoT-Based Manufacturing Automation System consists of six main stages.

**Step 1: Data Collection**

IoT sensors collect machine information such as temperature, vibration, speed, and energy consumption.

**Step 2: Data Processing**

Embedded controllers receive and process the collected sensor information.

**Step 3: Real-Time Monitoring**

The system continuously monitors machine performance and displays the information on a monitoring dashboard.

**Step 4: Fault Detection**

The system identifies unusual machine conditions and generates alerts.

**Step 5: Predictive Maintenance**

Machine condition data is analyzed to identify possible maintenance requirements before unexpected failures occur.

**Step 6: Energy Optimization**

The system monitors power consumption and identifies opportunities to reduce unnecessary energy usage.

**Final Outcome:**

These stages help manufacturing industries improve production efficiency, reduce downtime, and manage resources effectively.

### Gemini Output 

An IoT-Based Manufacturing Automation System follows a sequence of operations to improve industrial productivity.

1. **Sensor Installation:** Sensors are installed on manufacturing equipment to collect operational data.
2. **Data Acquisition:** Sensors continuously collect temperature, pressure, vibration, and energy information.
3. **Controller Processing:** Embedded controllers process the collected information.
4. **Monitoring and Analysis:** The system analyzes equipment performance and identifies unusual conditions.
5. **Maintenance Alerts:** Alerts are generated when possible equipment problems are detected.
6. **Energy Management:** Energy consumption is analyzed to identify inefficient operations.

By connecting these stages, the manufacturing company can improve equipment reliability, reduce production interruptions, and support better resource management.

# 4. PERSONA PATTERN

### Definition

Persona Pattern assigns a specific role or personality to the AI model. It helps generate responses from a particular professional perspective.

### Prompt

"Act as an Industrial IoT Engineer working in a manufacturing company. Design an IoT-Based Manufacturing Automation System to improve production efficiency. Explain the required sensors, embedded controllers, monitoring methods, predictive maintenance techniques, and energy management features. Present the explanation in simple technical English."

### ChatGPT Output

As an Industrial IoT Engineer, I recommend developing an IoT-Based Manufacturing Automation System with the following components.

**1. Sensors**

Temperature, vibration, pressure, and energy sensors are used to collect machine information.

**2. Embedded Controllers**

Microcontrollers or industrial controllers receive sensor data and manage equipment operations.

**3. Monitoring System**

A centralized dashboard displays machine status, production information, and energy consumption.

**4. Predictive Maintenance**

The system analyzes machine conditions and identifies possible equipment problems.

**5. Energy Management**

Energy monitoring helps identify unnecessary power consumption and improve energy efficiency.

**Expected Benefits:**

- Improved production efficiency.
- Reduced machine breakdowns.
- Better equipment monitoring.
- Lower energy consumption.
- Improved maintenance planning.

As an Industrial IoT Engineer, I recommend combining sensors, controllers, and monitoring software to create an efficient manufacturing environment.

### Gemini Output 

As an Industrial IoT Engineer, I would design a smart manufacturing system that connects industrial machines through IoT technology.

### Required Components

- **Temperature Sensors:** Monitor machine temperature.
- **Vibration Sensors:** Identify unusual machine vibrations.
- **Pressure Sensors:** Monitor pressure conditions in equipment.
- **Embedded Controllers:** Process sensor information and control operations.
- **IoT Gateway:** Transfers machine data to the monitoring platform.
- **Monitoring Dashboard:** Displays real-time production and equipment information.

### System Working

The sensors collect machine data and transfer it to embedded controllers. The controllers process the information and communicate with the monitoring platform. The system analyzes equipment conditions and generates alerts when maintenance is required.

### Expected Benefits

1. Better production monitoring.
2. Reduced equipment downtime.
3. Improved predictive maintenance.
4. Efficient energy management.
5. Better industrial decision-making.

This solution supports the development of a smart and connected manufacturing environment.

# 5. REVERSE PROMPTING

### Definition

Reverse Prompting involves providing an expected output to the AI model and asking it to generate a suitable prompt that could produce a similar response.

### Prompt

"Consider the following expected report:

'An IoT-Based Manufacturing Automation System uses smart sensors to collect machine data. Embedded controllers process the collected information and monitor equipment conditions. The system detects unusual machine behaviour and generates maintenance alerts. It also helps monitor energy consumption and improve production efficiency.'

Analyze this expected output and generate a detailed prompt that could produce a similar report. Include the scenario, important technical concepts, objectives, and expected output format."

### ChatGPT Output

### Generated Prompt

"Act as an Industrial IoT Specialist. Explain an IoT-Based Manufacturing Automation System used in modern manufacturing industries.

Include the following sections:

1. Introduction to manufacturing automation.
2. Role of IoT sensors in collecting machine information.
3. Function of embedded controllers in processing data.
4. Real-time equipment monitoring.
5. Fault detection and predictive maintenance.
6. Energy consumption monitoring and optimization.
7. Benefits of automation in improving production efficiency.

Use simple technical English, clear headings, and bullet points. Explain how these components work together to reduce machine downtime and improve industrial productivity."

### Gemini Output 

### Generated Prompt

"You are an expert in Industrial IoT and smart manufacturing technologies. Prepare a technical report describing an IoT-Based Manufacturing Automation System.

The report should explain:

- How IoT sensors collect machine operating information.
- How embedded controllers process sensor data.
- How the monitoring platform tracks equipment performance.
- How fault detection identifies abnormal machine conditions.
- How predictive maintenance helps reduce unexpected downtime.
- How energy monitoring supports efficient power usage.

Organize the report with an introduction, system components, working process, applications, and benefits. Use simple and clear language suitable for engineering students."

# 6. GRAPH PROMPTING

### Definition

Graph Prompting represents information using nodes and connections to explain relationships between different components of a system.

### Prompt

"Create a flowchart representing an IoT-Based Manufacturing Automation System. Include the following components:

- IoT Sensors
- Embedded Controllers
- Data Collection
- Data Processing
- Machine Monitoring
- Fault Detection
- Predictive Maintenance
- Energy Optimization

Show the connections between these components using arrows. Present the flowchart using Mermaid syntax and explain the function of each component."

### ChatGPT Output

### IoT-Based Manufacturing Automation Flowchart

```mermaid
flowchart TD
    A[IoT Sensors] --> B[Data Collection]
    B --> C[Embedded Controllers]
    C --> D[Data Processing]
    D --> E[Machine Monitoring]
    E --> F[Fault Detection]
    F --> G[Predictive Maintenance]
    E --> H[Energy Optimization]
    G --> I[Improved Production Efficiency]
    H --> I
```

### Component Explanation

1. IoT Sensors collect machine information.
2. Data Collection gathers the sensor readings.
3. Embedded Controllers process the collected information.
4. Data Processing prepares information for analysis.
5. Machine Monitoring displays equipment conditions.
6. Fault Detection identifies unusual machine behaviour.
7. Predictive Maintenance supports timely maintenance.
8. Energy Optimization reduces unnecessary power consumption.

### Gemini Output 

### Manufacturing Automation System Graph

```mermaid
flowchart TD
    A[Manufacturing Machines] --> B[IoT Sensors]
    B --> C[Embedded Controller]
    C --> D[Central Monitoring System]
    D --> E[Performance Analysis]
    E --> F[Fault Alerts]
    E --> G[Predictive Maintenance]
    D --> H[Energy Monitoring]
    F --> I[Reduced Downtime]
    G --> I
    H --> J[Energy Efficiency]
    I --> K[Improved Production]
    J --> K
```

### Explanation

The graph represents how manufacturing machines are connected to IoT sensors and embedded controllers. The collected data is analyzed through a central monitoring system. Fault alerts and predictive maintenance help reduce equipment downtime, while energy monitoring improves power efficiency.

# 7. ACTIVE PROMPTING

### Definition

Active Prompting identifies missing or uncertain information and uses relevant questions or examples to improve the quality of the generated response.

### Prompt

"I want to design an IoT-Based Manufacturing Automation System. Before preparing the final system design, identify the important information that is missing from the given scenario.

Ask me five relevant questions about machine types, sensor requirements, production monitoring, maintenance needs, and energy consumption. After receiving my answers, prepare a suitable manufacturing automation system design based on the collected information."

### ChatGPT Output

To design a suitable IoT-Based Manufacturing Automation System, I need the following information:

1. **Machine Types:** What types of manufacturing machines are used in the industry?
2. **Sensor Requirements:** Which parameters should be monitored, such as temperature, vibration, pressure, or speed?
3. **Production Monitoring:** Should the system monitor production output continuously or at fixed intervals?
4. **Maintenance Needs:** Does the company require automatic maintenance alerts or predictive maintenance reports?
5. **Energy Consumption:** Which machines consume the most electricity, and should the system monitor their energy usage?

After receiving these details, I can prepare a suitable system design based on the company's requirements.

### Gemini Output 

Before developing the manufacturing automation solution, I would like to understand the company's requirements through the following questions:

1. What are the major machines and equipment used in the manufacturing process?
2. Which machine parameters need continuous monitoring?
3. Does the company require remote access to monitor and control equipment?
4. What types of machine failures or maintenance problems occur frequently?
5. What are the main energy-saving goals of the company?

These answers will help determine the suitable sensors, controllers, monitoring platform, maintenance methods, and energy management features.

---

# EVALUATION USING RUBRIC METHOD

## Rubric Evaluation Criteria

Each AI-generated response is evaluated using five criteria. Each criterion carries a maximum of 5 marks.

| Evaluation Criteria | Description | Marks |
|---|---|---:|
| Accuracy | Correctness of the generated information | 5 |
| Relevance | Connection with the given manufacturing scenario | 5 |
| Clarity | Simplicity and understandability of the response | 5 |
| Completeness | Coverage of the important concepts | 5 |
| Instruction Following | Ability to follow the given prompt requirements | 5 |
| **Total** | | **25** |

## Performance Comparison

| Prompt Type | ChatGPT Score | Gemini Score | Better Performing Platform |
|---|---:|---:|---|
| Zero-Shot Prompting | 23/25 | 22/25 | ChatGPT |
| Few-Shot Prompting | 24/25 | 23/25 | ChatGPT |
| Chain-of-Thought Prompting | 24/25 | 23/25 | ChatGPT |
| Persona Pattern | 24/25 | 24/25 | Tie |
| Reverse Prompting | 23/25 | 22/25 | ChatGPT |
| Graph Prompting | 24/25 | 24/25 | Tie |
| Active Prompting | 23/25 | 23/25 | Tie |
| **Total Score** | **165/175** | **161/175** | **ChatGPT** |

## DETAILED EVALUATION

### 1. Zero-Shot Prompting

- ChatGPT provided a direct explanation of the manufacturing automation system.
- Gemini explained the important components clearly.
- Both platforms covered sensor monitoring and predictive maintenance.
- ChatGPT provided a slightly more organized explanation.

### 2. Few-Shot Prompting

- Both platforms followed the given examples.
- ChatGPT presented machine conditions and system actions clearly.
- Gemini included an additional detection method column.
- Both generated relevant machine monitoring examples.

### 3. Chain-of-Thought Prompting

- ChatGPT explained the working process in six clear stages.
- Gemini presented the complete process in a sequential format.
- Both platforms explained data collection and machine monitoring.
- ChatGPT provided slightly more detailed explanations.

### 4. Persona Pattern

- ChatGPT responded from the perspective of an Industrial IoT Engineer.
- Gemini explained the system components using a professional approach.
- Both included sensors, controllers, and monitoring systems.
- Both generated relevant engineering-oriented responses.

### 5. Reverse Prompting

- ChatGPT generated a prompt with clear sections.
- Gemini provided a detailed prompt with technical requirements.
- Both successfully identified the important concepts from the expected report.
- ChatGPT included a more structured output format.

### 6. Graph Prompting

- Both platforms generated Mermaid flowcharts.
- ChatGPT represented the major system components clearly.
- Gemini included the manufacturing machines as the starting point.
- Both demonstrated the relationships between monitoring, maintenance, and energy optimization.

### 7. Active Prompting

- Both platforms generated five relevant questions.
- ChatGPT focused on machine types and sensor requirements.
- Gemini included remote monitoring and energy-saving requirements.
- Both helped identify missing information needed for system design.

---

# RESULT SUMMARY

| Category | Best Performer | Reason |
|---|---|---|
| Best Overall AI Platform | ChatGPT | Higher sample evaluation score and clear explanations. |
| Best Zero-Shot Output | ChatGPT | Direct and organized explanation. |
| Best Few-Shot Output | ChatGPT | Followed the given examples effectively. |
| Best Chain-of-Thought Output | ChatGPT | Provided clear step-by-step information. |
| Best Persona Output | ChatGPT & Gemini | Both provided professional explanations. |
| Best Reverse Prompting Output | ChatGPT | Generated a well-structured prompt. |
| Best Graph Prompting Output | ChatGPT & Gemini | Both produced understandable flowcharts. |
| Best Active Prompting Output | ChatGPT & Gemini | Both asked relevant clarification questions. |

# OBSERVATIONS

1. Zero-Shot Prompting generated direct answers without requiring examples.
2. Few-Shot Prompting produced consistent outputs by following the provided examples.
3. Chain-of-Thought Prompting organized complex manufacturing operations into logical steps.
4. Persona Pattern generated responses from an Industrial IoT Engineer's perspective.
5. Reverse Prompting successfully generated suitable prompts from the expected output.
6. Graph Prompting represented the relationships between manufacturing components using flowcharts.
7. Active Prompting identified missing information through relevant questions.

# MOST EFFECTIVE PROMPTING TECHNIQUE

After evaluating all seven prompting techniques, Graph Prompting and Persona Pattern were identified as highly useful for the selected manufacturing automation use case.

### Reasons for Selecting Graph Prompting

- Clearly represents the system architecture.
- Shows relationships between different components.
- Makes the manufacturing workflow easier to understand.
- Helps explain the data flow between sensors and controllers.
- Provides a visual representation of the system.

### Reasons for Selecting Persona Pattern

- Provides professional and role-specific explanations.
- Focuses on relevant engineering concepts.
- Helps generate practical system design suggestions.
- Produces content suitable for technical reports.

# CONCLUSION

The experiment demonstrates the effectiveness of seven different prompt engineering techniques in generating responses for an IoT-Based Manufacturing Automation System.

Zero-Shot Prompting generated direct explanations, while Few-Shot Prompting followed the given examples. Chain-of-Thought Prompting explained the manufacturing process step by step. Persona Pattern generated professional responses from an Industrial IoT Engineer's perspective. Reverse Prompting generated suitable prompts from an expected output. Graph Prompting represented system components through flowcharts, and Active Prompting identified missing information using relevant questions.

Both ChatGPT and Google Gemini generated useful responses. Based on the sample rubric evaluation, ChatGPT achieved a higher overall score of 165/175, while Gemini achieved 161/175. Graph Prompting and Persona Pattern were identified as particularly useful techniques for explaining and designing manufacturing automation systems.

# RESULT

Thus, the seven prompt engineering techniques (Zero-Shot, Few-Shot, Chain-of-Thought, Persona Pattern, Reverse Prompting, Graph Prompting, and Active Prompting) were successfully demonstrated using the IoT-Based Manufacturing Automation System as the selected use case. The generated responses were compared and evaluated using the Rubric Evaluation method. The experiment helped understand how different prompting techniques improve the relevance, clarity, structure, and usefulness of AI-generated responses.
