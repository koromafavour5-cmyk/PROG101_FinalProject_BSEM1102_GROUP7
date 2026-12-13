CLINIC QUEUE SL – SYSTEM FLOWCHARTS

PROG101 – Final Group Project

1. Overview

This directory contains the designed system flowcharts for Clinic Queue SL, a proposed digital patient queue and triage management system developed to improve patient registration, queue organisation and waiting-time management in hospital outpatient departments.

The flowcharts provide a visual representation of the system's logical operations, decision-making processes and interactions between its major functional modules.

2. Project Objectives

The flowcharts illustrate how the proposed system:

- Registers patients and validates their information.
- Classifies patients into Emergency, Urgent and Routine categories.
- Assigns unique patient queue numbers.
- Prioritises patients according to triage level and arrival time.
- Handles temporary patient absence and return.
- Manages follow-up appointment bookings.
- Calculates average patient waiting time.
- Generates daily operational reports.
- Stores records locally and supports later synchronisation.

3. Flowchart Components

The diagrams use standard flowchart conventions:

Symbol| Function
Oval| Start and termination
Rectangle| Processing operation
Parallelogram| Input and output
Diamond| Decision-making
Arrows| Direction of program execution

4. System Modules Represented

The flowchart documentation covers the following modules:

1. Overall System Flow
2. Patient Registration
3. Triage Classification
4. Queue Priority Management
5. Next Patient Selection
6. Temporary Absence Management
7. Patient Return Processing
8. Follow-up Appointment Booking
9. Daily Report Generation
10. Data Storage and Synchronisation

5. Queue Management Logic

The proposed system follows a priority-based queue management approach.

- Emergency patients receive the highest priority.
- Urgent patients receive the second priority.
- Routine patients receive the third priority.
- Patients with equal priority are ordered according to their arrival time.
- Routine patients waiting more than 60 minutes are upgraded to Urgent under the project's illustrative rules.
- Patients returning within 15 minutes retain their original queue position.

6. Files and Documentation

Clinic_Queue_SL_Flowcharts.pdf

Contains the complete visual representation of the system's algorithms and operational processes.

7. Technical Approach

The flowcharts were designed using structured algorithmic principles and Flowgorithm-inspired notation. They represent the logical design of the proposed system independently of any particular programming language.

The diagrams support algorithm development, logical verification and future software implementation.

8. Project Scope

Clinic Queue SL is a design-based academic project. The flowcharts represent the proposed system behaviour and do not constitute a deployed hospital management application.

The illustrative triage rules require review and approval by qualified healthcare professionals before any real-world clinical implementation.

---

Project: Clinic Queue SL
Course: PROG101
Project Type: Final Group Project
Documentation: System Flowcharts
