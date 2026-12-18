# Rapid Review Protocol — Parsifal Export

**Title:** Multi-Layer Instrumentation and Performance Impact in System Observability: A Rapid Review  
**Authors:** Omitted for double-anonymous review  
**Registration Date:** January 15, 2026  
**Review Management Platform:** Parsifal (parsifal.co)

---

## 1. Study Objective
To map and analyze multi-layer instrumentation approaches across the computing stack, evaluating their observability characteristics, empirical performance overhead (probe effect), and dynamic reconfiguration strategies that balance diagnostic depth against resource constraints.

## 2. Research Questions (RQs)
- **RQ01:** What instrumentation levels exist across the computing stack, and what observability characteristics does each provide?
- **RQ02:** How do different instrumentation approaches impact system performance and resource utilization?
- **RQ03:** What dynamic reconfiguration strategies and best practices enable effective observability while minimizing runtime overhead?

## 3. Search Strategy
### Primary Search String
`("observability" OR "monitoring") AND ("instrumentation" OR "profiling" OR "tracing") AND ("performance impact" OR "overhead" OR "resource utilization")`

### Scientific Databases Queried
1. IEEE Xplore
2. ACM Digital Library
3. SpringerLink
4. ScienceDirect

### Timeframe
**2003–2025** (spanning foundational dynamic tracing milestones such as SPADE 2003 and DTrace 2004 through 2025 eBPF/GPU observability advances).

## 4. Eligibility Criteria

### Inclusion Criteria (IC)
- **IC01:** Primary focus on software observability and instrumentation techniques.
- **IC02:** Architectural scope addressing computing stack layers (hardware, kernel/OS, VM/runtime, or application/bytecode).
- **IC03:** Empirical evaluation or quantification of performance overhead (CPU, latency, memory, or throughput).
- **IC04:** Proposal or analysis of telemetry tools, frameworks, or architectures.
- **IC05:** Peer-reviewed studies published between 2003 and 2025.
- **IC06:** Full-text manuscripts written in English or Portuguese.

### Exclusion Criteria (EC)
- **EC01:** Duplicate records indexed across multiple databases.
- **EC02:** Informal gray literature and commercial material (corporate blog posts, technical forums, vendor manuals, and marketing whitepapers).
- **EC03:** Exclusive focus on generic operational monitoring without addressing instrumentation or observability trade-offs.
- **EC04:** Studies where instrumentation is mentioned only tangentially or used as a secondary utility rather than a primary contribution.
- **EC05:** Short papers, extended abstracts, and posters with fewer than 4 pages lacking methodological depth or empirical validation.

*Policy on Institutional Theses and Formal Preprints:* Following Rapid Review guidelines (Cartaxo et al., 2018), academic dissertations and formal scientific preprints retrieved via citation-graph snowballing presenting complete quantitative overhead models satisfying IC01 and IC03 are eligible, strictly distinguished from commercial material excluded under EC02.

## 5. Data Extraction and Thematic Synthesis Procedure
For each primary study retained after full-text assessment ($N = 19$), the following structured fields were extracted and cross-validated by a second researcher:
- Instrumentation Layer (Hardware/Physical Host, Kernel/OS, VM/Runtime, Application/Bytecode, Adaptive/Cost-Aware, Predictive Resilience)
- Proposed Tool, Framework, or Architecture
- Granularity, Binding Policy (Static vs. Dynamic), and Empirical Overhead Metrics (CPU, Latency, Memory) — mapped to **RQ02**
- Dynamic Reconfiguration and Overhead Mitigation Strategies — mapped to **RQ03**
- Diagnostic Capabilities, Semantic Richness, and Primary Use Cases — mapped to **RQ01**

Extracted records were synthesized via deductive–inductive thematic coding grounded in the Principle of Orthogonality (Nickerson et al., 2013) to derive the four spatial layers, the six analytical themes of RQ02/RQ03, the eight architectural best practices, and the six future research directions.
