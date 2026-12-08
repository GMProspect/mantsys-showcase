# MantSys - Industrial Maintenance & Spare-Parts Management Core

An offline-capable industrial maintenance management and spare-parts inventory architecture modeled after enterprise Plant Maintenance (PM) and Materials Management (MM) workflows. Designed for high-reliability facilities operating without continuous external connectivity, the system enforces strict relational normalization, atomic inventory accounting, preventive scheduling, and cryptographic auditability.

![Field Instrumentation and Maintenance Inspection beside Industrial Gas Turbine Train](docs/mantsys-field-turbine.jpg)

**Key Features:**
- **Transactional Work-Order Lifecycle:** End-to-end work-order control with due-date tracking, labor-hour confirmation, asset state interlocking, and immutable post-closure records.
- **Preventive Scheduling Engine:** Calendar-based, running-hour (meter), and hybrid preventive maintenance plans with automated order generation and standard spare-part kit allocation.
- **Atomic Inventory & Asset BOM Control:** Overdraft-proof spare-part consumption with historical unit-cost freezing, weighted-average receipt valuation, and equipment-level bills of materials.
- **Cryptographic Audit Trail & Reliability Metrics:** Hash-chained operational logging for tamper detection, real-time MTTR/MTBF estimation, QR asset identification, and auditable CSV reporting.

![Critical Spare-Parts Warehouse and Maintenance Planning Workbench](docs/mantsys-workshop-spares.jpg)

**Connected Engineering Portfolio:**
MantSys operates as the maintenance-execution and spare-parts layer within a broader ecosystem of industrial engineering and automation systems:
- **[Ingenieria 360 Suite](https://github.com/GMProspect/ingenieria-360-suite):** Field diagnostics, instrumentation calibration, and vibration analysis feeding fault findings into work-order execution.
- **[Power-Gen Instrumentation](https://github.com/GMProspect/power-gen-instrumentation):** Instrumentation reliability, diagnostics, and maintenance methodology for rotating machinery and power-generation assets.
- **[TurbineLab](https://github.com/GMProspect/turbinelab):** Experimental rotating-machinery and gas-turbine engineering simulation aligned with operating-hour profiles.
- **[ProcessLab Simulator](https://github.com/GMProspect/processlab-simulator-showcase):** Deterministic discrete-event and virtual PLC digital twin modeling plant cells, failure injection, and reliability throughput.
- **[Smart Factory IoT](https://github.com/GMProspect/smart-factory-iot):** Supervisory telemetry and anomaly detection connecting process supervision to preventive maintenance triggers.
- **[Cronica Platform](https://github.com/GMProspect/cronica-platform):** Structured technical documentation and assisted engineering consultation supporting field procedures and maintenance records.

**Public Scope Notice:**
This repository serves as a public architectural showcase. The core engine, relational schema implementation, verification suite, and operational interface remain in the private working repository.
