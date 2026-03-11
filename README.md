#  Waterfront Dome Conveyor — PLC Control System

![PLC](https://img.shields.io/badge/PLC-Allen%20Bradley%20ControlLogix-red)
![Software](https://img.shields.io/badge/Software-Studio%205000%20v33-blue)
![HMI](https://img.shields.io/badge/HMI-FactoryTalk%20View%20ME-orange)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

##  Project Overview
Design, programming and installation of a PLC system 
to control the conveyor system for raw sugar discharge 
from ship side to dome silo at a sugar refinery.

##  System Specifications
| Parameter | Details |
|---|---|
| Controller | Allen-Bradley ControlLogix 1756-L71 |
| Software | Studio 5000 Logix Designer v33 |
| HMI | FactoryTalk View Studio ME |
| HMI Terminal | PanelView Plus 1000 |
| Communication | EtherNet/IP, RSLinx Classic |
| Power Supply | 240VAC, 50Hz |
| Conveyors | 25 Mobile Belt Conveyors (12m each) |
| Motor Rating | 11kW per conveyor |
| Hoppers | 5 Hoppers with pneumatic gate valves |

##  What I Built
- Sequential interlock logic for 25 conveyors 
  (MBC01 → MBC25)
- Cascade trip and stop logic
- Belt cut detection via zero-speed sensors
- Hopper gate valve control with safety permissives
- Individual bypass/override mode per conveyor
- HMI screens — Main Overview & Alarm Summary
- UDT design — MBC_UDT & Hopper_UDT

##  Technologies Used
- Allen-Bradley ControlLogix 1756-L71
- Studio 5000 Logix Designer v33
- FactoryTalk View Studio ME
- FactoryTalk Logix Echo (Emulator)
- RSLinx Classic
- EtherNet/IP
- Ladder Logic (LL)

##  Repository Structure
```
├── Documentation/
│   ├── Project_Summary.pdf
│   ├── IO_List.xlsx
│   └── System_Architecture.png
├── Screenshots/
│   ├── Ladder_Logic/
│   └── HMI_Screens/
└── README.md
```

##  Key Engineering Challenges
1. Random conveyor installation — flexible interlock logic handles any physical order.
2. Cascade stop logic — downstream conveyors stop automatically on any upstream fault.
3. Belt cut detection — zero-speed sensors trigger immediate shutdown.
4. Hopper gate safety — gate cannot open until connected conveyor is confirmed running
