# Research Preprints and Supporting Archives — Satoshi Kawasaki

[← Profile overview](README.md) · [Research and evidence](https://mikoto-style.co.jp/en/research/) · [ORCID (`0009-0000-9146-6399`)](https://orcid.org/0009-0000-9146-6399)

All 12 manuscripts listed below are **research preprints published on Figshare and have not undergone peer review**. Each entry cites its **version-pinned DOI** (`.v1`, `.v2`, or `.v3`) alongside any bundled or separately deposited reproducibility archives (7 companion items: 6 datasets and 1 software package, for **19 version-pinned DOIs** in total). Preprints and datasets are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); companion software archive `10.6084/m9.figshare.33472249.v1` is licensed under [MIT](https://opensource.org/licenses/MIT). Metadata verified against the public Figshare and DataCite REST APIs through 2026-12-11 (UTC).

## 1. Mathematical Optimization, Stateful Systems, and Certificate-Checked Verification

1. **[Exact Infeasibility Certificates for QPLIB_0686 and QPLIB_0688 via Multiperiod Material Balances](https://doi.org/10.6084/m9.figshare.35299861.v1)**  
   Version-pinned DOI: [`10.6084/m9.figshare.35299861.v1`](https://doi.org/10.6084/m9.figshare.35299861.v1) · Preprint v1 · Published 2026-12-11 (UTC) · License: CC BY 4.0  
   Bundled files in item: preprint PDF (`560,806` bytes) and standalone supporting archive (`.zip`, `511,970` bytes).  
   *Scope and limits*: Derives exact rational multiperiod material-balance and quality-constrained storage bounds proving infeasibility of the distributed `QPLIB_0686` (`gabriel06`) and `QPLIB_0688` (`gabriel08`) pooling formulations, together with finite feasibility-tolerance thresholds and a solver-free Python standard-library checker across the published `.qplib`, `.gms`, and `.lp` files. Applies strictly to the fixed distributed formulations.

2. **[Contract-Indexed State Reduction and Retirement in Audit Machines: A Certificate-Checked RTL Study](https://doi.org/10.6084/m9.figshare.35069368.v3)**  
   Version-pinned DOI: [`10.6084/m9.figshare.35069368.v3`](https://doi.org/10.6084/m9.figshare.35069368.v3) · Preprint v3 · Published 2026-11-21 (UTC) · License: CC BY 4.0  
   Bundled files in item: 29-page preprint PDF (`697,256` bytes) and 68-file standalone supporting archive (`.zip`, `3,796,623` bytes).  
   *Scope and limits*: Studies how observation interfaces, input-admissibility guards, legal-prefix vs. arbitrary-input environments, and partial synchronous reset determine minimal finite-state quotients, five-requirement dead-variable register retirement, synthesized RTL cost (`Yosys 0.33` with `nofsm`), normalized `SEC-ic3-sim` search cost, `Certifaiger 10.4.1` + `lrat-trim` 1-step `LRAT` certificates, and plaintext commitment checking (`0.017–0.025 s` per bundle on two locked instances) across a 72-state reference machine, a parameterized slot family (`4^n <= 4,096`), and a fixed small `Gemmini DMACommandTracker` configuration (`nCmds = 2, maxBytes = 3, tag_t = UInt(1.W)`). Makes no claims regarding post-layout commercial ASIC area/timing/power, retiming-active circuits, cryptographic zero-knowledge secrecy, or upstream `Gemmini` functional defects.

3. **[Task-Preserving Operational Processes with Bounded Local Memory](https://doi.org/10.6084/m9.figshare.34020717.v1)**  
   Version-pinned DOI: [`10.6084/m9.figshare.34020717.v1`](https://doi.org/10.6084/m9.figshare.34020717.v1) · Preprint v1 · Published 2026-09-29 (UTC) · License: CC BY 4.0  
   Bundled files in item: preprint PDF (`442,710` bytes) and supporting archive (`.zip`, `63,994` bytes).  
   *Scope*: Companion theoretical formulation of task-preserving operational processes, minimal contract-equivalence quotients, 1-step factored correspondence, five-requirement scoped dead-variable retirement, and conditional resident-memory and identifier-width bounds.

## 2. Stochastic Thermodynamics, Quantum and Chemical Memory, and Certified Bounds

4. **[Exact memory requirements for retaining path irreversibility in finite Markov systems](https://doi.org/10.6084/m9.figshare.34023840.v1)**  
   Version-pinned DOI: [`10.6084/m9.figshare.34023840.v1`](https://doi.org/10.6084/m9.figshare.34023840.v1) · Preprint v1 · Published 2026-09-29 (UTC) · License: CC BY 4.0  
   Bundled files in item: preprint PDF (`470,263` bytes) and reproducibility archive (`.zip`, `134,763` bytes).  
   - Companion dataset (v1, 2026-12-03 UTC, CC BY 4.0): [Supplementary data and reproducibility code for "Exact memory requirements for retaining path irreversibility in finite Markov systems"](https://doi.org/10.6084/m9.figshare.35205751.v1) ([`10.6084/m9.figshare.35205751.v1`](https://doi.org/10.6084/m9.figshare.35205751.v1))

5. **[Finite-time boost-energy flux and switching-work contrast under matched Unruh–DeWitt coupling protocols](https://doi.org/10.6084/m9.figshare.34004454.v1)**  
   Version-pinned DOI: [`10.6084/m9.figshare.34004454.v1`](https://doi.org/10.6084/m9.figshare.34004454.v1) · Preprint v1 · Published 2026-09-27 (UTC) · License: CC BY 4.0  
   Bundled files in item: preprint PDF (`416,230` bytes) and supporting archive (`.zip`, `87,668` bytes).

6. **[Local prediction response of a leaky diffusion memory under matched mean contact statistics](https://doi.org/10.6084/m9.figshare.34004019.v1)**  
   Version-pinned DOI: [`10.6084/m9.figshare.34004019.v1`](https://doi.org/10.6084/m9.figshare.34004019.v1) · Preprint v1 · Published 2026-09-26 (UTC) · License: CC BY 4.0  
   Bundled files in item: preprint PDF (`366,975` bytes) and reproducibility archive (`.zip`, `70,346` bytes).

7. **[Net chemical-input accounting and certified local prediction comparisons in an autonomous sensor-gated memory](https://doi.org/10.6084/m9.figshare.33940969.v2)**  
   Version-pinned DOI: [`10.6084/m9.figshare.33940969.v2`](https://doi.org/10.6084/m9.figshare.33940969.v2) · Preprint v2 · Published 2026-09-19 (UTC) · License: CC BY 4.0  
   Bundled files in item: preprint PDF (`656,511` bytes) and supplement PDF (`318,338` bytes).  
   - Companion dataset (v2, 2026-09-19 UTC, CC BY 4.0): [Saved interval certificates and data for "Net chemical-input accounting and certified local prediction comparisons in an autonomous sensor-gated memory"](https://doi.org/10.6084/m9.figshare.33940990.v2) ([`10.6084/m9.figshare.33940990.v2`](https://doi.org/10.6084/m9.figshare.33940990.v2))

8. **[Readout-Dependent Prediction Rankings and Certified Noncommuting Quantum Memory](https://doi.org/10.6084/m9.figshare.33756463.v1)**  
   Version-pinned DOI: [`10.6084/m9.figshare.33756463.v1`](https://doi.org/10.6084/m9.figshare.33756463.v1) · Preprint v1 · Published 2026-09-14 (UTC) · License: CC BY 4.0  
   - Companion dataset (v1, 2026-09-14 UTC, CC BY 4.0): [Verification Evidence and Source for Readout-Dependent Prediction Rankings and Certified Noncommuting Quantum Memory](https://doi.org/10.6084/m9.figshare.33756607.v1) ([`10.6084/m9.figshare.33756607.v1`](https://doi.org/10.6084/m9.figshare.33756607.v1))

9. **[Certified Prediction Improvement without Net Contact-Work Recovery](https://doi.org/10.6084/m9.figshare.33702808.v1)**  
   Version-pinned DOI: [`10.6084/m9.figshare.33702808.v1`](https://doi.org/10.6084/m9.figshare.33702808.v1) · Preprint v1 · Published 2026-09-13 (UTC) · License: CC BY 4.0  
   - Companion dataset (v1, 2026-09-13 UTC, CC BY 4.0): [Verification Evidence and Source for Certified Prediction Improvement without Net Contact-Work Recovery](https://doi.org/10.6084/m9.figshare.33703660.v1) ([`10.6084/m9.figshare.33703660.v1`](https://doi.org/10.6084/m9.figshare.33703660.v1))

10. **[Certified Prediction Improvement at Matched Contact Statistics and Entropy Production](https://doi.org/10.6084/m9.figshare.33668626.v1)**  
   Version-pinned DOI: [`10.6084/m9.figshare.33668626.v1`](https://doi.org/10.6084/m9.figshare.33668626.v1) · Preprint v1 · Published 2026-09-12 (UTC) · License: CC BY 4.0  
   Bundled files in item: preprint PDF, verification evidence archive (`.zip`), and source archive (`.zip`).

11. **[Certified Prediction Improvement under Matched Contact Occupancy and Switching Flux in a Finite-State Model](https://doi.org/10.6084/m9.figshare.33643042.v1)**  
    Version-pinned DOI: [`10.6084/m9.figshare.33643042.v1`](https://doi.org/10.6084/m9.figshare.33643042.v1) · Preprint v1 · Published 2026-09-11 (UTC) · License: CC BY 4.0  
    - Companion dataset (v1, 2026-09-11 UTC, CC BY 4.0): [Verification Evidence for Certified Prediction Improvement under Matched Contact Occupancy and Switching Flux in a Finite-State Model](https://doi.org/10.6084/m9.figshare.33644053.v1) ([`10.6084/m9.figshare.33644053.v1`](https://doi.org/10.6084/m9.figshare.33644053.v1))

12. **[Memory Kinetics and State-Dependent Contact in Finite Stochastic Predictors](https://doi.org/10.6084/m9.figshare.33472102.v1)**  
    Version-pinned DOI: [`10.6084/m9.figshare.33472102.v1`](https://doi.org/10.6084/m9.figshare.33472102.v1) · Preprint v1 · Published 2026-09-09 (UTC) · License: CC BY 4.0  
    - Companion software (v1, 2026-09-09 UTC, MIT): [Reproducibility Code for Memory Kinetics and State-Dependent Contact in Finite Stochastic Predictors](https://doi.org/10.6084/m9.figshare.33472249.v1) ([`10.6084/m9.figshare.33472249.v1`](https://doi.org/10.6084/m9.figshare.33472249.v1))  
    - Companion dataset (v1, 2026-09-09 UTC, CC BY 4.0): [Reproducibility Data and Specifications for Memory Kinetics and State-Dependent Contact in Finite Stochastic Predictors](https://doi.org/10.6084/m9.figshare.33472243.v1) ([`10.6084/m9.figshare.33472243.v1`](https://doi.org/10.6084/m9.figshare.33472243.v1))

## 3. Complete Version-Pinned DOI Index (All 19 Figshare Items)

| Published (UTC) | Item Type | Version-Pinned DOI | Title | License |
|---|---|---|---|---|
| 2026-12-11 | Preprint | [`10.6084/m9.figshare.35299861.v1`](https://doi.org/10.6084/m9.figshare.35299861.v1) | Exact Infeasibility Certificates for QPLIB_0686 and QPLIB_0688 via Multiperiod Material Balances | CC BY 4.0 |
| 2026-12-03 | Dataset | [`10.6084/m9.figshare.35205751.v1`](https://doi.org/10.6084/m9.figshare.35205751.v1) | Supplementary data and reproducibility code for "Exact memory requirements for retaining path irreversibility in finite Markov systems" | CC BY 4.0 |
| 2026-11-21 | Preprint | [`10.6084/m9.figshare.35069368.v3`](https://doi.org/10.6084/m9.figshare.35069368.v3) | Contract-Indexed State Reduction and Retirement in Audit Machines: A Certificate-Checked RTL Study | CC BY 4.0 |
| 2026-09-29 | Preprint | [`10.6084/m9.figshare.34023840.v1`](https://doi.org/10.6084/m9.figshare.34023840.v1) | Exact memory requirements for retaining path irreversibility in finite Markov systems | CC BY 4.0 |
| 2026-09-29 | Preprint | [`10.6084/m9.figshare.34020717.v1`](https://doi.org/10.6084/m9.figshare.34020717.v1) | Task-Preserving Operational Processes with Bounded Local Memory | CC BY 4.0 |
| 2026-09-27 | Preprint | [`10.6084/m9.figshare.34004454.v1`](https://doi.org/10.6084/m9.figshare.34004454.v1) | Finite-time boost-energy flux and switching-work contrast under matched Unruh–DeWitt coupling protocols | CC BY 4.0 |
| 2026-09-26 | Preprint | [`10.6084/m9.figshare.34004019.v1`](https://doi.org/10.6084/m9.figshare.34004019.v1) | Local prediction response of a leaky diffusion memory under matched mean contact statistics | CC BY 4.0 |
| 2026-09-19 | Dataset | [`10.6084/m9.figshare.33940990.v2`](https://doi.org/10.6084/m9.figshare.33940990.v2) | Saved interval certificates and data for "Net chemical-input accounting and certified local prediction comparisons in an autonomous sensor-gated memory" | CC BY 4.0 |
| 2026-09-19 | Preprint | [`10.6084/m9.figshare.33940969.v2`](https://doi.org/10.6084/m9.figshare.33940969.v2) | Net chemical-input accounting and certified local prediction comparisons in an autonomous sensor-gated memory | CC BY 4.0 |
| 2026-09-14 | Preprint | [`10.6084/m9.figshare.33756463.v1`](https://doi.org/10.6084/m9.figshare.33756463.v1) | Readout-Dependent Prediction Rankings and Certified Noncommuting Quantum Memory | CC BY 4.0 |
| 2026-09-14 | Dataset | [`10.6084/m9.figshare.33756607.v1`](https://doi.org/10.6084/m9.figshare.33756607.v1) | Verification Evidence and Source for Readout-Dependent Prediction Rankings and Certified Noncommuting Quantum Memory | CC BY 4.0 |
| 2026-09-13 | Preprint | [`10.6084/m9.figshare.33702808.v1`](https://doi.org/10.6084/m9.figshare.33702808.v1) | Certified Prediction Improvement without Net Contact-Work Recovery | CC BY 4.0 |
| 2026-09-13 | Dataset | [`10.6084/m9.figshare.33703660.v1`](https://doi.org/10.6084/m9.figshare.33703660.v1) | Verification Evidence and Source for Certified Prediction Improvement without Net Contact-Work Recovery | CC BY 4.0 |
| 2026-09-12 | Preprint | [`10.6084/m9.figshare.33668626.v1`](https://doi.org/10.6084/m9.figshare.33668626.v1) | Certified Prediction Improvement at Matched Contact Statistics and Entropy Production | CC BY 4.0 |
| 2026-09-11 | Preprint | [`10.6084/m9.figshare.33643042.v1`](https://doi.org/10.6084/m9.figshare.33643042.v1) | Certified Prediction Improvement under Matched Contact Occupancy and Switching Flux in a Finite-State Model | CC BY 4.0 |
| 2026-09-11 | Dataset | [`10.6084/m9.figshare.33644053.v1`](https://doi.org/10.6084/m9.figshare.33644053.v1) | Verification Evidence for Certified Prediction Improvement under Matched Contact Occupancy and Switching Flux in a Finite-State Model | CC BY 4.0 |
| 2026-09-09 | Preprint | [`10.6084/m9.figshare.33472102.v1`](https://doi.org/10.6084/m9.figshare.33472102.v1) | Memory Kinetics and State-Dependent Contact in Finite Stochastic Predictors | CC BY 4.0 |
| 2026-09-09 | Software | [`10.6084/m9.figshare.33472249.v1`](https://doi.org/10.6084/m9.figshare.33472249.v1) | Reproducibility Code for Memory Kinetics and State-Dependent Contact in Finite Stochastic Predictors | MIT |
| 2026-09-09 | Dataset | [`10.6084/m9.figshare.33472243.v1`](https://doi.org/10.6084/m9.figshare.33472243.v1) | Reproducibility Data and Specifications for Memory Kinetics and State-Dependent Contact in Finite Stochastic Predictors | CC BY 4.0 |

---

AI tools assisted implementation, experiments, formal/numerical verification scripting, literature checks, and manuscript preparation under the author's direction and responsibility. Each preprint and archive documents its tested assumptions, verification scope, and limitations.
