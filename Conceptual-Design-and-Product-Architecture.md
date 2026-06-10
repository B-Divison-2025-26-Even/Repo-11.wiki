## Establishing Function

### List of Identified Functions

| Sl. No | Function |
|---------|----------|
| 1 | Store Spices |
| 2 | Select Spice |
| 3 | Dispense Spice |
| 4 | Control Dispensing Quantity |
| 5 | Detect Spice Level |
| 6 | Accept User Input |
| 7 | Display Information |
| 8 | Prevent Spillage |
| 9 | Enable Refilling |
| 10 | Enable Easy Cleaning |

---

## Function Tree

```mermaid
graph TD
    A[Smart Spice Dispensing System]

    A --> B[Store Spices]
    A --> C[Select Spice]
    A --> D[Dispense Spice]
    A --> E[Control Quantity]
    A --> F[Provide User Interface]

    B --> B1[Store Multiple Spices]
    B --> B2[Maintain Hygiene]
    B --> B3[Enable Refilling]

    C --> C1[Receive User Selection]
    C --> C2[Identify Selected Spice]

    D --> D1[Activate Dispensing Mechanism]
    D --> D2[Control Spice Flow]
    D --> D3[Prevent Spillage]

    E --> E1[Measure Dispensing Quantity]
    E --> E2[Regulate Dispensing Time]
    E --> E3[Ensure Accurate Output]

    F --> F1[Accept User Input]
    F --> F2[Display System Information]
    F --> F3[Provide Status Alerts]
```

---

## Product Architecture

### Activity 2.1 : Functional Clustering

#### Cluster 1 : Storage and Refilling System
- Spice Containers
- Refill Mechanism
- Spice Level Detection

#### Cluster 2 : Dispensing System
- Motor Driven Auger Screw
- Servo Controlled Valve
- Quantity Control Mechanism

#### Cluster 3 : User Interface System
- Touchscreen Interface
- Display Module
- User Input Controls

#### Cluster 4 : Control System
- Microcontroller
- Motor Driver
- Sensor Processing

#### Cluster 5 : Power Supply System
- Power Adapter
- Voltage Regulation Circuit

---

### Activity 2.2 : Subsystem List

| Subsystem No | Subsystem Name |
|--------------|----------------|
| 1 | Storage and Refilling System |
| 2 | Dispensing System |
| 3 | User Interface System |
| 4 | Control System |
| 5 | Power Supply System |

---

### Activity 3 : Interaction Details

#### Subsystem 1 : Storage and Refilling System
Stores spices hygienically, allows easy refilling, and monitors spice levels.

#### Subsystem 2 : Dispensing System
Dispenses the selected spice accurately using a motor driven auger screw and servo controlled valve.

#### Subsystem 3 : User Interface System
Allows the user to select spices and dispensing quantities through a touchscreen interface.

#### Subsystem 4 : Control System
Processes user commands and controls motors, sensors, and dispensing operations.

#### Subsystem 5 : Power Supply System
Supplies regulated power to all electronic and mechanical components.

---

## Subsystem Description

### Storage and Refilling System
Consists of modular spice containers, refill arrangement, and spice level detection sensors.

### Dispensing System
Responsible for accurate dispensing of spices using controlled mechanical actuation through the auger screw and servo valve.

### User Interface System
Provides communication between the user and the system through touchscreen controls and display modules.

### Control System
Acts as the central processing unit of the Smart Spice Dispensing System and coordinates all operations.

### Power Supply System
Provides stable electrical power required for continuous and reliable operation of the system.