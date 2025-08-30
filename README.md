# FPGA-Based Electronic Voting Machine

This project implements an Electronic Voting Machine (EVM) using FPGA technology.  
The design allows secure and efficient vote casting, counting, and winner declaration  
using hardware components such as pushbuttons, switches, and a 7-segment LED display.

------------------------------------------------------------
Table of Contents
1. Introduction
2. Features
3. System Description
4. Block Diagram
5. Flowchart
6. Improvements
7. Getting Started
------------------------------------------------------------

Introduction
------------
The goal of this project is to design and implement a functional  
Electronic Voting Machine (EVM) using FPGA.  
The system can:  
- Cast votes for multiple parties.  
- Display vote counts individually.  
- Declare the winning party based on the maximum votes.  

------------------------------------------------------------

Features
--------
- Reset functionality for new voting session.  
- Vote casting using four pushbuttons.  
- Vote count display controlled by select switches.  
- Winner declaration through a dedicated switch.  
- FPGA-based implementation ensuring speed and reliability.  

------------------------------------------------------------

System Description
------------------
Components used:  
- Pushbuttons (P1, P2, P3, P4): Cast votes for parties 1, 2, 3, and 4.  
- Selectivity Switches (S1, S2): Select which party’s votes to display:  
    * S1=0, S2=0 → Party 1  
    * S1=0, S2=1 → Party 2  
    * S1=1, S2=0 → Party 3  
    * S1=1, S2=1 → Party 4  
- 7-Segment LED Display: Shows votes or winning party.  
- ON/OFF Switch: Resets the system.  
- WIN Switch: Displays winning party.  

------------------------------------------------------------

Block Diagram
-------------
-------------
```
             +-----------------------+
             |       FPGA Board      |
             |                       |
 P1 -------->|                       |
 P2 -------->|                       |
 P3 -------->|    Vote Counter &     |-----> 7-Segment Display
 P4 -------->|      Controller       |
             |                       |
             |   +----------------+  |
             |   | Select Switch  |  |
             |   |  S1, S2, WIN   |  |
             +-----------------------+
```

------------------------------------------------------------

Flowchart
---------
```
   +-------------------+
   |   System Reset    |
   +---------+---------+
             |
             v
   +-------------------+
   |   Wait for Vote   |
   +---------+---------+
             |
   +---------+---------+
   |                   |
   v                   v
 [P1]                [P2] ...
   |                   |
   v                   v
+-------+          +-------+
| Inc P1|          | Inc P2|
+-------+          +-------+

             .
             .
             v
   +-------------------+
   | Display Selection |
   |   (S1, S2, WIN)   |
   +---------+---------+
             |
     +-------+-------+
     |               |
     v               v
 Display Party    Display Winner
   Vote Count     (Max Vote Party)
```

------------------------------------------------------------

Improvements
------------
1. Multi-digit vote display using extra 7-segments.  
2. Display all parties’ votes simultaneously.  
3. Unified and optimized display driver for efficiency.  

------------------------------------------------------------

Getting Started
---------------
Hardware: FPGA board (xc7a100tcsg324-1)  
Software: Xilinx Vivado (or similar)  

Steps:  
1. Write Verilog code for the voting machine.  
2. Synthesize and implement in Vivado.  
3. Generate and program bitstream to FPGA.  
4. Test system with pushbuttons and switches.  

------------------------------------------------------------
