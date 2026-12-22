### Hi, I'm Oliver — Electrical & Automation Engineering (B.Eng. 2027) · Verifiable Industrial AI

[![LinkedIn](https://img.shields.io/badge/LinkedIn-oliver--schmitt--eng-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/oliver-schmitt-eng/)

B.Eng. candidate in **Electrical Engineering & Information Technology — Industrial Automation** (Esslingen, Germany · graduating **September 2027**).  
Hands-on industrial engineering experience at **Festo** spanning **LVDS signal decoupling**, **EN IEC 61131-2 analog I/O characterization**, and **Python-based Ex-i intrinsic-safety verification**; upcoming B.Eng. thesis (6th semester, preparatory work in 5th): **Low-Cost Hardware-in-the-Loop (HIL) sensor testing**.  
Academic research project (in progress): **Reproducibility of Agentic Engineering Workflows in MATLAB/Simulink**.

I combine **classical hardware, metrology, control & PLC engineering** with **deterministic Python verification and MCP tooling** — built for reproducibility and engineering traceability (inspired by IEC 61508 and EU Machinery Regulation `EU 2023/1230` auditability patterns).

---

#### Featured 4-Phase Verifiable Industrial AI Suite
> Every repository targets **Python 3.11+**, is MIT-licensed, runs fully offline without paid API lock-in, executes live **Typst PDF** compilation inside **GitHub Actions Ubuntu CI**, and pairs engineering models with deterministic physics, statistical, or safety verification gates.

| # | Repository | What It Solves | Core Stack |
| :-: | :--- | :--- | :--- |
| **1** | [`datasheet-to-sim`](https://github.com/ArcPredator/datasheet-to-sim) | **PDF Datasheet → Verified Simulation** (real multi-variant maxon/FAULHABER tables, strict case-sensitive Pint units, 10-point physics & hot-resistance thermal audit, dual-timescale inrush, SciPy/MATLAB + exact RLC low-pass Bode) | Python 3.11+, Pydantic, Pint, SciPy, pdfplumber/Docling, Typst |
| **2** | [`sysid-studio`](https://github.com/ArcPredator/sysid-studio) | **Noisy CSV → Dynamic Model** (real KU Leuven DaISy lab benchmark + SOPDT dead-time, PT1/PT2/2-channel DC motor ZOH, column-scaled SVD 95% CI, in-sample BIC, Ljung-Box whiteness gate, multi-format `;`/`,` CSV & datasheet drift audit) | NumPy, SciPy (`least_squares`/`expm`), Pint, Matplotlib, Typst |
| **3** | [`twin-anomaly-studio`](https://github.com/ArcPredator/twin-anomaly-studio) | **Digital Twin Light & Sandboxed MCP 2.x Server** (cached ZOH electro-thermal DC drive, demodulated RMS vibration envelope, independent RNG substreams, textbook Cohen's $d$ + noise-debiased SNR, CSV/Parquet + 5 sandboxed MCP tools) | MCP 2.x SDK, PyArrow/Parquet, Pint, SciPy, Pydantic |
| **4** | [`plc-verify-studio`](https://github.com/ArcPredator/plc-verify-studio) | **Spec → IEC 61131-3 ST Verification Gate** (parametric YAML-to-ST, case-insensitive AST parser & static safety linter + optional RuSTy hook, scan-cycle runtime `TON`/`TOF`/`TP`/`TRIG`, per-cycle & 50 ms dead-time invariants, TC6 0201 PLCopen XML w/ `initialValue`) | IEC 61131-3 ST, PLCopen TC6 XML, RuSTy hook, Typst |

---

#### Core Engineering Stack
- **Hardware, Metrology & Automation:** EN IEC 61131-2 Analog I/O, IEC 61131-3 Structured Text, PLCopen TC6 XML, Ex-i Intrinsic Safety Verification, LVDS Signal Decoupling, Electric Drives, Control Systems, MATLAB / Simulink *(upcoming B.Eng. thesis: Low-Cost HIL Sensor Testing)*
- **Software & Verification Engineering:** Python 3.11+, Pydantic, Pint, SciPy/NumPy, Model Context Protocol (MCP 2.x), Apache Parquet, Automated Testing (`pytest`, GitHub Actions Ubuntu CI), Typst
