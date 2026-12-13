<!-- PAI-SG-LINKS:BEGIN -->
## Project Links

- [Project Portal](https://statera-library.github.io/#repo-07_vol_13_amr_electrical_architecture)
- [Statera Library Portal](https://statera-library.github.io/)
<!-- PAI-SG-LINKS:END -->

# AMR Electrical Architecture

## About This Volume

**AMR Electrical Architecture** examines the electrical and electronic systems that allow autonomous mobile robots (AMRs) to sense, move, compute, communicate, and operate dependably across different missions. The ten chapters connect application-specific configurations for indoor, outdoor, fleet, inspection, security, ground-penetrating radar (GPR), and CAD2SCAN robots with shared engineering foundations in battery power, sensor interfaces, and onboard computing. The focus is on system-level integration rather than treating electrical parts as isolated devices. Architecture choices must reflect payload, duty cycle, operating environment, maintenance strategy, and the consequences of electrical faults.

**Chapter 01 — Indoor AMR** considers robots used in warehouses, factories, laboratories, and other controlled facilities. It introduces power and control partitioning among traction drives, steering systems, safety scanners, encoders, embedded compute, and auxiliary devices. Indoor integration calls for suitable battery capacity, protective circuits, low-speed maneuvering interfaces, docking and charging connections, and cable routing compatible with service access. The chapter also addresses electrical interfaces needed for localization, emergency stopping, and interaction with nearby equipment. Indoor operation does not remove the need to assess dust, vibration, floor conditions, and electrical noise.

**Chapter 02 — Outdoor AMR** extends the architecture to mobile machines exposed to uneven ground, rain, dust, temperature changes, and longer operating distances. It explores sealing and connector selection, high-current propulsion loads, vibration-tolerant harnesses, thermal management, and the allocation of power for navigation sensors and edge computing. Relevant interfaces may include GNSS, inertial sensors, LiDAR, cameras, and wireless communication. A resilient design must consider electromagnetic compatibility, ingress protection, battery operating limits, and dependable behavior during degraded positioning or communication.

**Chapter 03 — Fleet AMR** examines electrical and communication requirements when multiple robots operate as a coordinated system. Each robot requires local control and protection, while fleet interfaces exchange tasks, health information, charging status, location estimates, and maintenance events. This chapter connects onboard Ethernet and industrial communication networks with Wi-Fi or other wireless links, fleet supervision, charging infrastructure, and operational diagnostics. A central scheduler may optimize activity, but loss of the fleet connection must not compromise essential onboard safety functions. Power and communication availability should be characterized separately.

**Chapter 04 — Inspection AMR** addresses platforms equipped with specialized sensors for industrial inspection and infrastructure monitoring. Additional payloads can include thermal imagers, acoustic sensors, gas detectors, high-resolution cameras, depth sensors, and measurement instruments. The architecture must budget their electrical demand, signal bandwidth, environmental protection, synchronization, and data storage. Instrument isolation, stable supply rails, grounding, and mechanical integration affect measurement quality. Mission-specific constraints may also require controlled lighting, sensor triggering, or operating-state logging so that inspection results are traceable.

**Chapter 05 — Security AMR** considers patrol and monitoring robots that combine autonomous movement with visual observation, remote supervision, communications, and event reporting. It emphasizes secure power and data distribution for cameras, detection sensors, onboard processing, warning interfaces, and network equipment. Architecture decisions must account for continuous or scheduled patrol duty cycles, charging opportunities, network disruptions, privacy-sensitive data handling, and service reliability. Safety functions, cybersecurity protections, and operator communications serve different purposes and should be assessed independently rather than assuming one control addresses every risk.

**Chapter 06 — GPR AMR** examines autonomous platforms carrying ground-penetrating radar equipment for subsurface surveying or inspection. The electrical design must account for instrument supply quality, radio-frequency interference, grounding and shielding, data acquisition rates, platform speed, and synchronized positioning. Motor drives, DC-DC converters, digital processors, and wireless transmitters can become interference sources if not integrated carefully. Repeatable measurements require appropriate sensor mounting, consistent ground coupling where relevant, calibration records, and clear separation between sensing equipment and propulsion power paths. The chapter addresses architectural requirements rather than guaranteeing subsurface detection performance.

**Chapter 07 — CAD2SCAN AMR** connects dimensional inspection and as-built spatial measurements with mobile robot electrical design. It considers precision-oriented LiDAR or scanning instruments, cameras, inertial references, time synchronization, stable power supplies, and data communication to local or external processing resources. Reliable scan alignment depends on calibration and validated spatial transforms as well as electrical integrity. The architecture must support repeatable robot motion, instrument triggering, controlled operating states, and records linking scan data to the intended CAD reference. Claimed measurement precision requires independent end-to-end testing and cannot be inferred solely from sensor specifications.

**Chapter 08 — Battery Architecture** develops a common power foundation across the preceding AMR types. It considers battery chemistry and pack configuration, energy budgeting, peak and continuous loads, state monitoring, battery management systems, contactors, fuses, precharge arrangements where applicable, DC-DC converters, and charger interfaces. The chapter distinguishes traction power from auxiliary supplies and discusses protection coordination, emergency-stop effects, thermal behavior, isolation requirements, and maintainable packaging. Battery sizing must reflect real mission profiles, environmental conditions, reserve requirements, and aging rather than nominal capacity alone.

**Chapter 09 — Sensor Architecture** examines the placement and electrical integration of LiDAR, cameras, IMUs, encoders, GNSS receivers, radar, proximity devices, and safety-rated sensors when required by an application. It connects sensor selection to power quality, signal interfaces, network loading, grounding, cable design, hardware triggering, timestamp accuracy, and sensor-frame calibration. Robust sensing requires a clear distinction between data needed for autonomous perception and protective functions that require separately validated safety architectures. Diagnostics should help identify missing data, intermittent links, degraded sensor health, and synchronization faults before those problems propagate into robot decisions.

**Chapter 10 — Compute Architecture** considers onboard controllers, real-time control units, industrial PCs, embedded accelerators, edge AI processors, storage, and network infrastructure. It examines the electrical consequences of compute selection, including power draw, transient loads, heat dissipation, startup and shutdown sequencing, data-link capacity, and environmental hardening. The design must identify which decisions remain local and time-critical and which information can be handled by On-Premise AI or Cloud AI. Partitioning helps keep safety-related controls and essential machine functions independent of nonessential AI services and external connectivity.

Across all ten chapters, architecture development proceeds from mission requirements to interface definitions, power budgets, protection design, harness and connector selection, communications, verification, and lifecycle maintenance. Traceability between requirements and measurements is essential: a block diagram is a useful design artifact but is not a substitute for calculated limits, qualified components, integration tests, and documented failure responses. Design tradeoffs differ markedly between a compact indoor transport robot, an outdoor all-terrain platform, and a measurement-sensitive inspection vehicle.

Within the **Statera Library** and **Physical AI Spider Grid (PAI-SG)** ecosystem, this volume links electrical engineering to embodied intelligence. Edge AI interacts with physical sensors and actuators; On-Premise AI can support simulation, development, validation, and fleet-level services; Cloud AI can support distributed knowledge and lifecycle analysis. Dependable AMRs require each intelligence layer to respect the physical limits, safety boundaries, and interface contracts established by the robot's electrical architecture. The chapters describe engineering subject coverage, not completed product certification or independently verified field performance.

---

# Statera Working Group — Physical AI Knowledge Initiative

## About This Working Group

The **Statera Working Group** is an open technical knowledge initiative dedicated to building systematic knowledge around **Physical AI, autonomous robotics, embodied intelligence, robot software, AI infrastructure, and intelligent mobility systems**.

Its repositories present technical manuscripts, reference architectures, and engineering studies connecting foundational research with practical development. Coordinated by **Richard Minsoo Go**, the initiative supports technical education, reproducible experimentation, and interdisciplinary collaboration.

---

## Physical AI Spider Grid (PAI-SG)

![Physical AI Spider Grid](assets/Spider_Grid.png)

The **Physical AI Spider Grid (PAI-SG)** connects autonomous machines with **Edge AI**, **On-Premise AI**, and **Cloud AI** in an integrated engineering and knowledge ecosystem. Edge AI supports local perception, control, and physical action. On-Premise AI supports engineering development, simulation, verification, and operational evaluation. Cloud AI supports shared research knowledge and lifecycle analysis. AMR electrical architecture provides the energy distribution, sensor and compute interfaces, communications, protective hardware, and validated physical connections that support intelligent machines across diverse missions.

---

## Global Collaboration

The Statera Working Group welcomes researchers, robotics engineers, electrical architects, mobile robot developers, universities, and organizations interested in technical knowledge exchange and joint research for dependable Physical AI systems.

---

## Research, Contribution, and Donation

These repositories support technical education, research experimentation, and interdisciplinary collaboration. Research partnerships, technical contributions, sponsorship, and donations supporting the initiative are welcome.

---

## Contact

**Richard Minsoo Go**  
Statera Working Group

**Personal / Research Contact:**  
[gominsoo888@gmail.com](mailto:gominsoo888@gmail.com)

**Professional / Business Contact (Hills Robotics):**  
[minsoo.go@hillslogis.com](mailto:minsoo.go@hillslogis.com)

**LinkedIn:**  
[Richard Minsoo Go](https://www.linkedin.com/in/ACoAAE9zpOEBysVwMVitPiTSBZFTYakIHHJ9yEo)

---

**Physical AI Spider Grid (PAI-SG)**  
*Connecting Physical Intelligence — From Edge to Collective Intelligence — For a Smarter Real World*

**Many Robots · One Intelligence · A Smarter Tomorrow**
