# VLSI Design

> [!NOTE]
> **Course commencement: Wednesday, 20 January 2027**
>
> Dear students, the VLSI Design course (ELT-C-19), Semester VIII, will commence on 20 January 2027. Please review the syllabus and visit this repository regularly for lecture materials, assignments and further announcements.

**Course title:** VLSI Designing  
**Course code:** ELT-C-19 · **Semester:** VIII · **Nature:** Core

[Website source](index.html) · [Syllabus](#unit-wise-syllabus) · [Outcomes](#course-and-learning-outcomes) · [Assessment](#assessment) · [Readings](#recommended-readings)

| Credits | Units | Lectures | Contact hours | End-sem | In-sem | Total |
|:--:|:--:|:--:|:--:|:--:|:--:|:--:|
| 4 | 5 | 60 | 60 | 60 | 40 | 100 |

> [!IMPORTANT]
> The supplied syllabus contains DSP-specific description, objectives, prerequisites and learning outcomes, despite the five VLSI units. It also lists an undefined CO5 in the CO–PO mapping. The VLSI-aligned descriptions, objectives, prerequisites and outcomes below are **proposed drafts for faculty approval**. Unit contents, credits, marks and readings are retained. See [source review notes](SOURCE_NOTES.md).

## Course description (proposed)

This course introduces the principles and practice of Very Large Scale Integration (VLSI) design, including MOS device behavior, CMOS logic families, sequential circuits, arithmetic and memory subsystems, FPGA architectures and integrated circuit testing. Students develop an understanding of circuit implementation and evaluate the effects of timing, power and design trade-offs.

**Proposed prerequisites:** Basic semiconductor devices, digital electronics, Boolean algebra, logic circuits and circuit analysis.

## Course objectives (proposed)

1. Build a foundation in MOS transistor operation, CMOS circuits, physical layout and delay estimation.
2. Develop skills in designing and comparing combinational MOS logic families with attention to power and performance.
3. Analyze sequential circuits, storage elements and synchronous timing constraints.
4. Design arithmetic subsystems and memory structures while evaluating speed, area and power trade-offs.
5. Understand FPGA implementation and integrated circuit testing and manufacturability.

## Unit-wise syllabus

Each unit has **12 lectures · 12 contact hours · 12 end-semester marks**.

### Unit I: Introduction to MOS Transistor

- MOS Transistor, CMOS logic, Inverter, Pass Transistor, Transmission gate
- Layout Design Rules, Gate Layouts, Stick Diagrams
- Long-Channel I-V Characteristics, C-V Characteristics, Nonideal I-V Effects, DC Transfer characteristics
- RC Delay Model, Elmore Delay, Linear Delay Model, Logical effort, Parasitic Delay, Delay in Logic Gate, Scaling

**Suggested practical:** Build a CMOS inverter and study its voltage transfer characteristics.

### Unit II: Combinational MOS Logic Circuits

- Circuit Families: Static CMOS, Ratioed Circuits, Cascode Voltage Switch Logic
- Dynamic Circuits, Pass Transistor Logic, Transmission Gates, Domino, Dual Rail Domino, CPL, DCVSPG, DPL, Circuit Pitfalls
- Power: Dynamic Power, Static Power, Low Power Architecture

**Suggested practical:** Compare CMOS logic families and estimate power consumption.

### Unit III: Sequential Circuit Design

- Static latches and Registers, Dynamic latches and Registers, Pulse Registers, Sense Amplifier Based Register
- Pipelining, Schmitt Trigger, Monostable Sequential Circuits, Astable Sequential Circuits
- Timing Issues: Timing Classification of Digital System, Synchronous Design

**Suggested practical:** Design and analyze a latch or register with timing constraints.

### Unit IV: Design of Arithmetic Building Blocks and Subsystem

- Arithmetic Building Blocks: Data Paths, Adders, Multipliers, Shifters, ALUs, power and speed trade-offs
- Case Study: Design as a trade-off
- Designing Memory and Array structures: Memory Architectures and Building Blocks, Memory Core, Memory Peripheral Circuitry

**Suggested practical:** Implement a small arithmetic block and compare design trade-offs.

### Unit V: Implementation Strategies and Testing

- FPGA Building Block Architectures, FPGA Interconnect Routing Procedures
- Design for Testability: Ad Hoc Testing, Scan Design, BIST, IDDQ Testing, Design for Manufacturability, Boundary Scan

**Suggested practical:** Explore FPGA architecture and prepare a basic circuit test plan.

## Course and learning outcomes

> Proposed for faculty approval. These outcomes have been aligned to the five VLSI units; original mapping tables require review.

### CO1: MOS & CMOS fundamentals

Explain MOS transistor characteristics, CMOS operation, layout and circuit delay.

- **LO1.1** (Understand): Define MOS transistor operation and explain I-V, C-V and nonideal behavior.
- **LO1.2** (Apply): Construct CMOS logic, gate layouts and stick diagrams using layout design rules.
- **LO1.3** (Analyze): Analyze inverter DC characteristics, propagation delay and scaling effects.

### CO2: Combinational logic

Design and compare MOS combinational logic circuits considering power consumption.

- **LO2.1** (Understand): Explain static, ratioed, dynamic and pass-transistor logic families.
- **LO2.2** (Apply): Design combinational logic using CMOS, transmission gates and other covered circuit families.
- **LO2.3** (Evaluate): Compare static and dynamic power, circuit pitfalls and low-power approaches.

### CO3: Sequential circuit design

Analyze sequential storage circuits, pipelining and synchronous timing.

- **LO3.1** (Understand): Describe static, dynamic and pulse registers and sense amplifier-based registers.
- **LO3.2** (Analyze): Analyze Schmitt triggers, monostable and astable sequential circuits.
- **LO3.3** (Apply): Apply timing classifications and synchronous design principles to sequential circuits.

### CO4: Arithmetic & memory

Design arithmetic building blocks and analyze memory subsystems.

- **LO4.1** (Apply): Design datapaths, adders, multipliers, shifters and ALUs.
- **LO4.2** (Evaluate): Compare arithmetic architectures in terms of power and speed trade-offs.
- **LO4.3** (Understand): Explain memory architectures, core structures and peripheral circuitry.

### CO5: FPGA implementation & testing

Explain FPGA implementation strategies and evaluate testability and manufacturability.

- **LO5.1** (Understand): Describe FPGA building blocks and interconnect routing.
- **LO5.2** (Analyze): Explain and compare ad hoc testing, scan design, BIST, IDDQ and boundary scan.
- **LO5.3** (Create): Develop a basic testability and manufacturability plan for an integrated circuit.

## Assessment

| Component | Marks |
|---|---:|
| End-semester examination | 60 |
| Two internal examinations | 20 |
| Assignment / Presentation / Attendance / Classroom interaction / Quiz etc. | 20 |
| **Total** | **100** |

## Recommended readings

- CMOS VLSI Design: A Circuits and Systems Perspective — Neil H. E. Weste, David Money Harris, Pearson.
- Digital Integrated Circuits: A Design perspective — Jan M. Rabaey, Anantha Chandrakasan, Borivoje Nikolic, Pearson.

## Publish the course homepage

1. Create a GitHub repository (for example, `VLSI-Design`).
2. Upload the contents of this folder (`index.html`, `README.md`, `SOURCE_NOTES.md`) to the repository root.
3. Commit the changes.
4. In repository **Settings → Pages**, select **Deploy from a branch**, then `main` and `/(root)`, and save.
5. Open the Pages URL once deployment completes. The README also appears on the repository's main tab.

For local preview, open `index.html` in a browser. Study progress is stored only in the student's own browser, not transmitted to the teacher.
