This landscape map synthesizes the research space around your **Autonexis** background, ESP32/IoT experience, time-series anomaly detection interests, and practical hardware/data constraints (RTX 3060 Ti 8 GB, public telemetry only, no OEM proprietary access). No final thesis topics are proposed yet.

---

## A. Landscape Map

### 1. Research Subdomains (7 Core Subdomains)

1. **Non-Stationary & Regime-Aware Time-Series Anomaly Detection (TSAD)**
Separating legitimate shifts in operating state (idle, acceleration, highway cruise, warm-up) from true sensor or mechanical faults. Closely tied to concept drift and change-point detection.
2. **Contextual & Multivariate Telemetry Analytics (OBD-II / CAN-Bus)**
Modeling cross-channel dependencies (e.g., coolant temperature relative to RPM, engine load, speed, and intake air temperature) rather than treating a single sensor channel in isolation.
3. **Sliding-Window, Streaming & Online Anomaly Detection**
Handling bounded-memory real-time detection with fixed or adaptive window lengths, directly affecting sensitivity to gradual, persistent drift versus sharp point spikes.
4. **Evaluation Methodology & Metric Theory for TSAD**
Designing fair, non-gaming evaluation protocols that balance recall, false alarm rate (false positive rate / alarm redundancy), and detection delay.
5. **TinyML & Edge-Cloud Collaborative Monitoring Architecture**
Partitioning anomaly detection between resource-constrained microcontrollers (e.g., ESP32 running quantized models or lightweight statistical detectors) and backend REST APIs/databases.
6. **Weakly Supervised, Unsupervised & Synthetic-Augmented Fault Detection**
Mitigating the scarcity of real labeled vehicle failures via one-class learning, normal-only training, or controlled synthetic fault injection.
7. **Software Engineering for Cyber-Physical Monitoring Systems (CPS / IoT)**
Architectural patterns, data-pipeline resilience (packet loss, irregular 1 Hz polling, jitter), maintainability, and alert-fatigue mitigation in production monitoring software.

### 2. Stakeholders

* **Independent vehicle owners & enthusiasts** (seeking actionable warnings without false-alarm fatigue).
* **Small-to-medium fleet operators & logistics companies** (balancing uptime, maintenance costs, and low-cost aftermarket OBD-II hardware).
* **Independent auto-repair shops & diagnosticians** (needing pre-diagnostic telemetry context alongside standard DTCs).
* **Aftermarket telematics / IoT platform developers** (designing scalable APIs, edge firmware, and alerting rules).
* **Insurance & usage-based mobility providers** (interested in vehicle health proxies and driving-mode segmentation).
* **Academic SE & ML researchers** (needing reproducible benchmarks and rigorous evaluation protocols free from proprietary OEM lock-in).

### 3. Adjacent Research Communities

* **PHM (Prognostics and Health Management)** — industrial rotating machinery, RUL (remaining useful life), condition-based maintenance.
* **Automotive CPS & In-Vehicle Network Security** — CAN-bus intrusion detection (shares telemetry constraints, though threat models differ from mechanical/sensor faults).
* **Data Mining / Streaming ML** — concept drift, change-point detection, matrix profile, and online learning.
* **Embedded Systems & TinyML** — quantized inference, memory/latency budgeting on MCUs.
* **Empirical Software Engineering** — benchmarking software architectures, pipeline observability, and reproducible experimental evaluation.

### 4. Typical Datasets, Benchmarks & Experimental Settings

* **Public automotive OBD-II telemetry datasets (zero OEM cost):**
* **carOBD** (open-source GitHub repository): 1 Hz OBD-II captures from a Toyota Etios 2014 covering multiple PIDs (RPM, speed, throttle, engine load, coolant temperature, fuel trims, catalyst temps, etc.), separated by driving mode (`idle`, `drive`, `live`, `ufpe`, `long`). Well suited for studying operating-regime shifts, though largely normal-operation data requiring controlled fault injection or separate fault labeling.
* **OBD-II Sensor Anomaly & Failure Prediction Dataset (Kaggle):** combines 5,897 live records from 39 real vehicles with synthetic failure (`synthetic_cat`) and ambiguous edge-case (`synthetic_gray`) records using aggregated window features (mean, std, max, min, rate of change). Useful for baseline comparisons, though aggregated features limit raw sliding-window delay analysis.
* **OBDb (OBD database):** open community repository of OBD-II command/PID definitions across makes and models (schema/decoding reference rather than a labeled anomaly dataset).


* **Your existing simulated series:** 232 univariate temperature observations (20 labeled anomalies). Statistically too small for final generalization claims, but well suited for **unit verification, smoke testing, and controlled sensitivity analysis** before moving to public multi-channel data.
* **Typical experimental settings achievable on RTX 3060 Ti (8 GB):**
* Offline replay of 1 Hz time-series streams (chronological train/validation/test splits—never random splits).
* Controlled semi-synthetic fault injection (point spikes, stuck-at faults, gradual thermal drift, step shifts) overlaid on real normal driving-mode recordings to measure exact **detection delay** against known fault onset.
* Hardware-in-the-loop or desktop-simulated edge latency/memory profiling (optional ESP32 benchmark for lightweight methods).



---

## B. Problem List

| # | Problem | Type | Rationale |
| --- | --- | --- | --- |
| 1 | **Distinguishing legitimate operating-regime transitions from true anomalies** (e.g., aggressive acceleration or hill climb spiking coolant temperature/load). | **Scientific** | Requires modeling conditional normality or joint distribution shifts under non-stationarity, not just static thresholding. |
| 2 | **Long-duration drift masking ("window contamination") in sliding-window detectors** (slow thermal creep gradually gets absorbed into the rolling mean/std). | **Scientific** | Directly links window length, adaptation rate, and statistical robustness to persistent trend anomalies. |
| 3 | **Fundamental trade-off between detection delay, recall, and false alarm rate (FAR)** across anomaly types (point vs. contextual vs. gradual drift). | **Scientific** | Formal metric studies show no single TSAD metric satisfies all desirable timing, redundancy, and accuracy properties simultaneously. |
| 4 | **Evaluation-metric distortion (e.g., point-adjusted F1 over-crediting late or single-point hits)**. | **Scientific** | Choice of metric can invert algorithm rankings; requires principled, delay-aware and alarm-level evaluation. |
| 5 | **Univariate vs. multivariate observability gap** (a single temperature channel cannot tell whether a rise is caused by high engine load or cooling-system degradation). | **Scientific** | Tests whether minimal conditioning variables (e.g., RPM, speed, load) measurably reduce false alarms over univariate baselines. |
| 6 | **Label scarcity and bias from synthetic fault injection** (synthetic spikes rarely mimic real incipient sensor or mechanical degradation). | **Scientific** | Threatens external validity; raises the question of how detector rankings change between synthetic, gray-zone, and real anomalies. |
| 7 | **Cross-vehicle and cross-drive generalization** (thresholds tuned on one vehicle/trip degrade on another vehicle or ambient climate). | **Scientific** | Domain shift / distribution shift across entities and seasons. |
| 8 | **Change-point vs. anomaly conflation** (abrupt regime shifts trigger sustained false alarms until the detector adapts or resets). | **Scientific** | Distinguishing permanent/semi-permanent state transitions from transient or fault-induced deviations. |
| 9 | **Resource-accuracy trade-offs for edge execution** (e.g., running statistical vs. tree-based vs. lightweight neural detectors under strict RAM/CPU budgets). | **Scientific** | Quantifies Pareto frontiers between detection quality, inference latency, and microcontroller footprint. |
| 10 | **Irregular sampling, jitter, and missing OBD-II PIDs** (real Bluetooth/ESP32 adapters drop frames or poll PIDs asynchronously). | **Hybrid** (Scientific if studying robustness mathematically; Implementation if just interpolating nulls) | Affects sliding-window assumptions and derivative/rate-of-change features. |
| 11 | **Building a REST API and relational DB schema to store telemetry logs.** | **Implementation** | Standard software engineering task; produces working infrastructure (like Autonexis), not new scientific knowledge. |
| 12 | **Creating a web dashboard to plot temperature charts and alert badges.** | **Implementation** | UI/UX engineering task unless evaluated via a formal human-factors/alert-fatigue study. |
| 13 | **Connecting an ESP32 to an ELM327/CAN transceiver and streaming JSON.** | **Implementation** | Integration/firmware task; becomes research only when benchmarking reliability, latency, or on-device algorithms under controlled constraints. |
| 14 | **Deploying a pre-trained model into Docker or cloud hosting.** | **Implementation** | DevOps task; not a defensible Master's research contribution on its own. |

---

## C. Terminology Matrix

| Concept (Plain Language) | Primary Academic Term(s) | Synonyms / Adjacent Terms | Ukrainian Equivalent (for local thesis framing) |
| --- | --- | --- | --- |
| Natural engine state change | Operating regime shift | Operational mode transition, context switch, non-stationarity, sudden concept drift | Зміна режиму роботи двигуна / зміна операційного контексту |
| Slow, lasting deviation | Persistent / gradual drift | Trend anomaly, incipient fault, slow-developing degradation, collective anomaly | Тривале / поступове відхилення (тренд-аномалія) |
| False triggers during normal driving | False alarm rate (FAR) | False positive rate (FPR), spurious alarms, alarm redundancy, alert fatigue | Частка хибних спрацювань / надлишкові тривоги |
| Time between fault start and alert | Detection delay | Time-to-detect (TTD), detection latency, mean time to detection (MTTD), early bias | Затримка виявлення аномалії |
| Sliding-window approach | Rolling-window / streaming TSAD | Online anomaly detection, tumbling vs. sliding window, incremental scoring | Методи з ковзним вікном / потокове виявлення аномалій |
| Using RPM/load to judge temperature | Contextual anomaly detection | Conditional anomaly detection, covariate-aware TSAD, regime-conditioned monitoring | Контекстне виявлення аномалій |
| Injecting fake faults into real data | Semi-synthetic fault injection | Controlled anomaly injection, counterfactual perturbation | Контрольована ін'єкція аномалій / напівсинтетичні дані |
| Sudden normal shift vs. fault | Change-point vs. anomaly separation | Regime change detection, structural break differentiation | Розмежування точок зміни (change-point) та аномалій |
| Running ML on ESP32 | TinyML / edge inference | On-device anomaly detection, resource-constrained inference, quantized neural networks | Граничні обчислення (Edge AI / TinyML) |
| Detecting without fault labels | Unsupervised / one-class TSAD | Semi-supervised novelty detection, normal-behavior modeling | Навчання без учителя / однокласова класифікація |

---

## D. Emerging Directions (2024–2026)

1. **Rigor in TSAD Evaluation Protocols (2024–2026):** Growing critique of naive point-wise and point-adjusted F1 scores has shifted the community toward property-based evaluation frameworks that explicitly penalize alarm redundancy and reward early detection delay (e.g., *Formally Exploring Time-Series Anomaly Detection Evaluation Metrics*, arXiv:2510.17562, Oct 2025).
2. **Time–Frequency & Multi-Branch Architectures for Non-Stationary Series:** Recent work increasingly fuses time-domain and frequency-domain representations (e.g., seasonal/contextual LSTMs and channel-attention models) to handle drift, warping, and subtle collective anomalies better than pure time-domain thresholds.
3. **Joint Anomaly & Change-Point Detection under Concept Drift:** Rather than assuming stationary baselines, newer streaming algorithms explicitly separate abrupt distribution shifts (change points) from isolated or collective anomalies, often using rate-of-change or dynamic threshold adaptation.
4. **Taxonomy Expansion Beyond Point Outliers:** Recent surveys emphasize distinguishing *trend anomalies* (persistent regime shifts/drift), *shape anomalies* (waveform violations within normal bounds), and *seasonal anomalies* (phase/timing distortions).
5. **Lightweight Quantized TinyML on Microcontrollers (e.g., ESP32):** Practical edge workflows increasingly extract compact statistical window features and deploy int8-quantized autoencoders or lightweight detectors directly on microcontrollers without continuous cloud connectivity.
6. **Label-Efficient & Active Refinement:** Because labeled real-world failures remain scarce, recent pipelines pair unsupervised scoring with weak supervision, synthetic edge-case data, or human-in-the-loop feedback.

*(Note: Any specific method names not directly verified in this turn's search results are intentionally omitted to avoid unverified references.)*

---

## E. Candidate Gap Hypotheses

*None of the hypotheses below are asserted as proven gaps yet. Each requires targeted literature verification.*

1. **H1 (Univariate vs. Minimal-Context Conditioning):** Adding only a minimal set of widely available OBD-II context signals (e.g., RPM, engine load, vehicle speed) to lightweight detectors may substantially reduce false alarms during regime transitions compared to univariate temperature detectors, without requiring full vehicle sensor suites.
*Verification evidence needed:* Systematic comparison studies on public OBD-II datasets reporting FAR stratified by driving mode (idle vs. urban vs. highway) for univariate vs. minimal-multivariate baselines.
2. **H2 (Window-Length Sensitivity to Gradual Drift):** Fixed-size sliding-window statistical detectors (e.g., rolling Z-score) may exhibit a measurable "absorption threshold" beyond which slow thermal drift becomes undetected, and adaptive/frozen-baseline mechanisms may outperform them on persistent anomalies.
*Verification evidence needed:* Empirical curves plotting recall and detection delay vs. drift slope and window size across controlled synthetic drift rates.
3. **H3 (Metric-Induced Ranking Reversals in Automotive Telemetry):** Algorithm rankings among simple baselines (Fixed Threshold, Rolling Z-score, Isolation Forest) on OBD-II telemetry may change significantly when evaluated with delay-aware and alarm-redundancy-aware metrics rather than standard point-wise or point-adjusted F1.
*Verification evidence needed:* Spearman/Kendall rank correlations across 3–5 evaluation metrics on the same automotive benchmark predictions.
4. **H4 (Regime-Transition Concentration of False Positives):** A disproportionate share of false alarms in automotive TSAD may cluster tightly around driving-mode transitions (e.g., idle-to-acceleration, cold-start warm-up) rather than occurring uniformly across steady-state driving.
*Verification evidence needed:* Error-distribution analysis mapping false positive timestamps to regime-transition boundaries in multi-mode OBD-II logs (such as `carOBD`).
5. **H5 (Static vs. Regime-Segmented Thresholding):** Segmenting telemetry streams by operating regime (simple rule-based or clustering-based state detection) before applying classic detectors (Z-score, Isolation Forest) may match or rival heavier deep-learning models at a fraction of the compute cost.
*Verification evidence needed:* Literature or benchmark comparisons explicitly testing regime-segmented classical detectors against modern deep TSAD models on identical CPU/RTX-class hardware budgets.
6. **H6 (Under-Reported Detection Delay in Low-Cost OBD-II Studies):** Many applied automotive IoT/OBD-II papers may report only aggregate classification metrics (accuracy, F1, ROC-AUC) while omitting time-to-detect and alarm-count metrics needed for real-time monitoring software.
*Verification evidence needed:* Structured tally of metrics reported in 15–25 recent (2022–2026) OBD-II anomaly detection papers.
7. **H7 (Synthetic-to-Gray-Zone Generalization Drop):** Detectors tuned on sharp synthetic anomalies (spikes/step faults) may suffer steep recall or FAR degradation on subtle/ambiguous "gray-zone" anomalies and gradual drifts.
*Verification evidence needed:* Cross-regime evaluation comparing performance across distinct fault categories (point spike, stuck-at, gradual drift, gray-zone).
8. **H8 (Irregular Sampling Robustness):** Common 1 Hz OBD-II polling jitter and occasional dropped packets may disproportionately degrade derivative/rate-of-change and fixed-index sliding-window detectors unless time-aware windowing is used.
*Verification evidence needed:* Literature checking robustness of automotive TSAD pipelines under simulated packet loss/jitter, plus controlled ablation tests.
9. **H9 (Reference-Window Poisoning vs. Reset Policies):** In streaming monitoring, allowing confirmed or suspected anomalies to enter the sliding-window buffer degrades future sensitivity; simple update-gating policies (freezing baseline updates when anomaly score exceeds a threshold) may substantially improve long-duration fault recall.
*Verification evidence needed:* Prior streaming TSAD literature comparing naive rolling updates vs. gated/robust (median/MAD or update-frozen) windows under prolonged faults.
10. **H10 (Software Architecture Impact on End-to-End Alerting Latency):** In lightweight IoT monitoring stacks (like ESP32 → REST API → DB), most applied ML papers evaluate offline scripts only, leaving gaps in quantifying end-to-end latency, false-alarm suppression logic (e.g., persistence/debounce windows), and operational trade-offs between edge and backend processing.
*Verification evidence needed:* Review of recent SE/IoT automotive monitoring papers checking whether evaluation stops at offline CSV metrics or includes architectural/debounce/latency metrics.

---

## F. Search Terms

Combine one block from each row using `AND` / `OR` in Google Scholar, IEEE Xplore, ACM Digital Library, Scopus, and arXiv:

* **Domain / Data:**
`"OBD-II" OR "automotive telemetry" OR "vehicle sensor" OR "engine coolant temperature" OR "CAN bus"`
* **Core Task:**
`"time series anomaly detection" OR "TSAD" OR "fault detection" OR "novelty detection" OR "outlier detection"`
* **Core Phenomena (Regime & Drift):**
`"operating regime" OR "operational mode" OR "concept drift" OR "change point detection" OR "non-stationary" OR "gradual drift" OR "contextual anomaly"`
* **Methods / Baselines:**
`"sliding window" OR "rolling Z-score" OR "Isolation Forest" OR "adaptive threshold" OR "online anomaly detection" OR "one-class"`
* **Evaluation:**
`"detection delay" OR "time to detect" OR "false alarm rate" OR "alarm redundancy" OR "evaluation metrics" OR "point-adjustment"`
* **Architecture / Edge (if kept in scope):**
`"ESP32" OR "TinyML" OR "edge anomaly detection" OR "IoT monitoring" OR "resource-constrained"`

*High-yield starter query:*

`("OBD-II" OR "automotive telemetry") AND ("anomaly detection" OR "fault detection") AND ("operating regime" OR "driving mode" OR "concept drift" OR "sliding window")`

---

## G. Questions Before Topic Selection

Before narrowing down to 2–3 defensible Master's thesis topics, clarify these decisions:

1. **Software Engineering vs. Pure ML Center of Gravity:** Does your department expect the primary contribution to be **algorithmic/experimental** (e.g., comparing regime-aware detection strategies and evaluation metrics), or **architectural/systems** (e.g., benchmarking an edge-cloud detection pipeline built into Autonexis)?
2. **Scope of Hardware / ESP32:** Do you want to run live experiments on the ESP32 itself (e.g., latency/RAM profiling), or keep the ESP32/Autonexis strictly as the motivating architecture and run all reproducible experiments offline on PC (RTX 3060 Ti)?
3. **Dataset Commitment:** Are you comfortable using a public normal-operation dataset like `carOBD` paired with rigorously documented **controlled fault injection** (to know exact fault onset for detection-delay measurement), and/or cross-checking on the Kaggle aggregated dataset?
4. **Target Fault Taxonomy:** Which anomaly shapes matter most for your thesis claim—**gradual thermal drift** (long-duration deviations), **regime-induced false alarms** (idle/accel/cruise transitions), or **both**?
5. **Time & Page Budget:** How many months do you have until defense/submission, and how many baseline methods can you implement, tune, and validate rigorously without sacrificing experimental depth?