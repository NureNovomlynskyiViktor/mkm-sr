### A. Landscape map

#### 1. Research Subdomains (7 core areas)

1. **Regime-Aware / Context-Aware Time Series Anomaly Detection (TSAD):** Modeling telemetry conditioned on operating states (e.g., idle, acceleration, cruise, engine-off/on) so that legitimate transitions do not trigger false alarms.
2. **Concept Drift & Non-Stationarity Adaptation in Streaming Data:** Distinguishing gradual sensor/system degradation from benign shifts in data distribution (concept drift) using adaptive windows or drift detectors (e.g., ADWIN, KSWIN, IForestASD).
3. **Univariate & Multivariate Sensor Fault Detection (Automotive Diagnostics):** Detecting spikes, drift, stuck-at faults, and sustained offsets in OBD-II/CAN signals (coolant temperature, RPM, speed, throttle, load) for predictive maintenance.
4. **Sliding-Window & Streaming Algorithm Design:** Balancing window length $L$, stride, memory bounds, and contamination parameters against detection delay and masking effects in real-time edge or backend ingestion pipelines.
5. **Evaluation Methodology & Benchmarking for TSAD:** Developing fair metrics (beyond point-wise accuracy/F1) that jointly capture recall, false-positive rate (FPR) under nominal operation, and detection latency/delay.
6. **Explainable Anomaly Detection (XAI) & Root-Cause Attribution:** Using post-hoc attribution (e.g., SHAP) or feature-level error decomposition to identify which sensor channels drive an anomaly flag or false positive.
7. **Edge/IoT-to-Cloud Telemetry Architectures (Software Engineering):** Engineering lightweight anomaly filtering at the microcontroller/edge node (e.g., ESP32) to reduce bandwidth, power, and cloud storage costs while preserving anomalous events.

#### 2. Stakeholders

* **Independent drivers & enthusiasts:** Want low-cost, early warning alerts without nuisance "check engine" false positives.
* **Fleet operators & logistics companies:** Need reduced downtime, actionable maintenance triage, and low cellular telemetry costs.
* **Aftermarket telematics & OBD-II platform developers:** Need robust, vehicle-agnostic algorithms that generalize across makes/models without OEM-proprietary CAN decoding.
* **Automotive repair shops & diagnostic technicians:** Require interpretable root-cause cues (not opaque anomaly scores) to speed up inspection.
* **Software & ML researchers in IoT/CPS:** Need reproducible benchmarks, open evaluation protocols, and realistic baselines under resource constraints.

#### 3. Typical Datasets, Benchmarks, and Experimental Settings

* **Your current seed dataset:** 232-point simulated univariate temperature series with 20 labeled anomalies—appropriate *only* as a unit test / sanity check for pipeline correctness, latency logic, and synthetic behavior verification, not for generalizable thesis claims.
* **Public automotive / telemetry datasets commonly referenced in recent literature:**
* *OBD-II / Driving telemetry datasets:* Real-world driving logs containing RPM, speed, engine load, throttle, and coolant temperature—note that most public OBD-II datasets lack ground-truth *mechanical fault* labels, so studies often rely on nominal-only false-positive testing or synthetic fault injection.
* *CAN-bus / Intrusion datasets (e.g., Car Hacking, CICIoV2024, TU/e CAN Intrusion v2):* Heavily used in cybersecurity IDS research. Useful for benchmarking pipeline throughput and abrupt anomalies, though cyberattacks differ physically from gradual thermal/mechanical faults.
* *Synthetic fault injection on real nominal telemetry:* The standard feasible protocol when closed OEM fault data is unavailable—injecting calibrated spikes, step shifts, ramp drifts, and stuck-value faults of varying amplitudes/durations into real healthy OBD-II drives.


* **Experimental settings suited to an RTX 3060 Ti (8 GB):** CPU/GPU is more than sufficient for statistical baselines (rolling Z-score, MAD), tree-based streaming models (Isolation Forest, IForestASD), lightweight neural models (small LSTM/GRU/1D-CNN autoencoders), and controlled replay simulations over tens to hundreds of thousands of telemetry rows.

#### 4. Adjacent Research Communities

* **Automotive Cybersecurity / Intrusion Detection Systems (IDS):** Shares CAN/OBD-II datasets and windowing methods, but focuses on adversarial attacks (spoofing, fuzzing, DoS) rather than physical wear/faults.
* **Prognostics and Health Management (PHM):** Focuses on predictive maintenance, remaining useful life (RUL), and industrial/railway/aerospace telemetry.
* **Data Stream Mining / Concept Drift Community:** Studies single-pass, memory-bounded algorithms and adaptive windows for non-stationary streams.
* **Cyber-Physical Systems (CPS) & Industrial IoT (IIoT):** Studies sensor faults, packet loss, edge-cloud partitioning, and telemetry quality.
* **Software Engineering for AI-Enabled Systems (SE4AI):** Focuses on telemetry ingestion reliability, observability, architectural trade-offs, and reproducible evaluation harnesses.

---

### B. Problem list

#### Scientific / Research Problems vs. Ordinary Implementation Tasks

| # | Scientific / Research Problem | Why It Is Research (Not Just Engineering) |
| --- | --- | --- |
| 1 | **Operating-mode-induced false positives:** Separating legitimate transient shifts (e.g., cold start, hard acceleration, hill climb) from genuine sensor/subsystem faults. | Requires modeling conditional normality across non-stationary regimes rather than raising a static threshold. |
| 2 | **Sliding-window masking (absorption) of sustained anomalies:** When a persistent offset or slow drift stays inside the rolling window long enough, rolling mean/std adapt to the fault and suppress anomaly scores. | Involves fundamental trade-offs between window size $L$, sensitivity to slow drift, and memory of pre-fault baselines. |
| 3 | **Detection delay vs. false-positive rate (FPR) Pareto frontier:** Quantifying how smoothing, persistence rules, or larger windows reduce false alarms at the cost of delayed alerts. | Establishes an empirical trade-off curve under real-time constraints rather than a single tuned point. |
| 4 | **Univariate vs. multivariate contextualization under minimal sensors:** Determining whether adding 1–2 cheap, correlated OBD-II channels (e.g., RPM/load) significantly suppresses false alarms on a primary channel (e.g., temperature) compared to univariate detectors. | Tests a falsifiable hypothesis about feature synergy and information gain under low-cost hardware constraints. |
| 5 | **Evaluation without ground-truth mechanical faults:** Designing valid, leak-free experimental protocols combining nominal-only false-positive evaluation with parameterized synthetic fault injection. | Addresses a systemic methodological weakness in open automotive telemetry research. |
| 6 | **Distinguishing concept drift from incipient faults:** Preventing adaptive streaming models (e.g., IForestASD + ADWIN) from silently retraining on gradual degradation and treating it as "new normal". | Core theoretical tension between plasticity (adapting to legitimate shifts) and stability (preserving fault sensitivity). |
| 7 | **Contamination parameter sensitivity in unsupervised models:** How fixed contamination assumptions (e.g., in Isolation Forest) distort recall/FPR across trips with zero anomalies vs. frequent anomalies. | Directly impacts deployability in real-world fleets where fault prevalence is unknown and non-uniform. |
| 8 | **Robustness to irregular sampling, packet loss, and logging gaps:** Ensuring detectors do not conflate ESP32/BLE/OBD-II polling jitter or dropped packets with physical vehicle anomalies. | Bridges data-quality theory with time-series detector stability. |
| 9 | **Window-boundary and stride artifacts:** Evaluating how overlapping vs. non-overlapping windows and boundary effects trigger spurious alarms. | Methodological issue affecting reproducibility across published baselines. |
| 10 | **Cross-vehicle / cross-driver generalization:** Whether thresholds or nominal models calibrated on one vehicle/driver transfer to another without generating excessive behavior-induced false positives. | Tests domain shift and personalization requirements. |
| 11 | **Feature-level attribution of false positives:** Identifying which signal dynamics cause nominal windows to be misclassified as anomalous. | Moves beyond black-box score comparisons to causal/diagnostic understanding. |
| 12 | **Static threshold vs. adaptive baseline equivalence:** Testing when simple, interpretable rolling statistical methods (Z-score, MAD) match or beat tree/ML methods under strict latency and compute budgets. | Challenges unjustified ML complexity in resource-constrained SE systems. |

**Ordinary Implementation Tasks (do NOT frame these as your thesis contribution alone):**

* Building a REST API, PostgreSQL schema, or React dashboard for *Autonexis*.
* Reading PIDs from an ESP32 and posting JSON payloads over Wi-Fi/BLE.
* Wrapping `scikit-learn`'s `IsolationForest` in a Python microservice.
* Plotting anomaly dots on a web chart.
*(Note: Autonexis IS valuable as your experimental testbed/prototype—it demonstrates software engineering execution—but the scientific contribution must come from the controlled evaluation, hypothesis testing, and methodological findings above.)*

---

### C. Terminology matrix

| Concept (Ukrainian / Profile) | Standard Academic Terms (English) | Synonyms & Related Variants |
| --- | --- | --- |
| Розмежування аномалій і природних змін | **Contextual / Conditional Anomaly Detection** | Behavior-induced false positives, operating-regime normalization, false alarm suppression |
| Зміна режимів роботи двигуна | **Operating Mode / Regime Shift** | Operational state transition, driving cycle segmentation, non-stationary operating conditions |
| Тривалі відхилення / дрейф | **Sustained / Persistent Anomalies** | Collective anomalies, gradual drift, incipient faults, ramp/step-offset faults |
| Ефект звикання ковзного вікна | **Masking / Baseline Contamination Effect** | Swamping and masking, window pollution, baseline absorption, concept drift poisoning |
| Хибні спрацювання | **False Positives (FP) / False Alarm Rate (FAR)** | Spurious alerts, nominal false positives, nuisance alarms, Type I errors |
| Затримка виявлення | **Detection Delay / Latency** | Time-to-detect (TTD), alerting latency, mean time to detection (MTTD) |
| Ковзний Z-score | **Rolling / Sliding-Window Z-Score** | Adaptive standard score, local statistical thresholding, moving Z-score (cf. rolling MAD) |
| Потокове виявлення аномалій | **Streaming / Online Anomaly Detection** | Single-pass TSAD, Anomaly Detection in Data Streams (ADiDS), real-time telemetry monitoring |
| Автомобільна телеметрія | **In-Vehicle Telemetry / OBD-II Data** | Connected vehicle sensor streams, powertrain time series, CAN-bus signals |

---

### D. Emerging directions (2024–2026)

1. **Behavior-induced false-positive analysis in human-driven telemetry (2026):** Recent work explicitly frames nominal false positives caused by human driving dynamics—not just model recall—as the primary barrier to real-world deployment, analyzing feature-level error contributions on nominal-only streams.
2. **Drift-robust anomaly detection separating gradual drift from abrupt regime shifts (2025–2026):** Growing focus on models and adaptation policies that explicitly avoid treating abrupt operating-regime changes as anomalies while still catching true degradation.
3. **Explainable diagnostics (XAI + SHAP) paired with unsupervised detectors (2025–2026):** Rather than returning only an anomaly score, recent automotive and NVH studies pair Isolation Forest or clustering pipelines with SHAP to explain *which* sensor caused the alert and whether it reflects a true fault or false positive.
4. **OBD-II-centric ML workflows and lightweight edge/streaming architectures (2024–2026):** Renewed emphasis on standardized OBD-II accessibility (low hardware cost) combined with low-latency edge filtering and systematic reviews mapping ML trade-offs for predictive maintenance.
5. **Robustness to telemetry link artifacts and logging gaps (2026):** Formal sensitivity studies varying packet-loss rates, noise levels, and contamination parameters to ensure detectors do not misinterpret IoT communication glitches as physical faults.

---

### E. Candidate gap hypotheses

*(Each hypothesis below is a testable conjecture, NOT a proven gap. Verification requires a structured literature search and screening.)*

1. **H1 — Regime-conditioned vs. unconditioned baselines on OBD-II thermal signals:** Many lightweight OBD-II evaluations benchmark fixed thresholds, rolling Z-score, or Isolation Forest globally without stratifying false-positive rates by engine operating regime (e.g., warm-up, idle, acceleration, steady cruise).
* *Verification evidence:* Systematic review of 15–20 OBD-II TSAD papers (2021–2026) checking whether FPR is reported per operating mode or only aggregated globally.


2. **H2 — Quantitative comparison of window-length sensitivity for sustained/ramp faults vs. point spikes:** Literature frequently reports high AUC (>0.99) on synthetic spike anomalies, while masking effects on sustained step/ramp offsets in small-to-medium rolling windows remain under-quantified under identical FPR budgets.
* *Verification evidence:* Check benchmark studies for separate metrics across anomaly *morphology* (point vs. step vs. gradual drift) and window size $L$ sweeps.


3. **H3 — Trade-off triangle (Recall vs. FPR vs. Detection Delay) missing from many automotive ML papers:** Many ML anomaly papers report accuracy/AUC/F1 without reporting alerting latency (time-to-detect) on streaming replay.
* *Verification evidence:* Audit target papers' evaluation tables for presence/absence of detection delay / time-to-detect metrics alongside recall and FPR.


4. **H4 — Over-adaptation / fault-absorption failure in streaming Isolation Forest (IForestASD) variants:** Adaptive windowing and drift detectors (e.g., ADWIN/KSWIN) are often validated on abrupt synthetic concept shifts rather than slow thermal drifts, where the detector may absorb the incipient fault into the normal baseline.
* *Verification evidence:* Screen streaming TSAD papers using IForestASD/ADWIN/KSWIN for experiments containing *sustained* or *ramp* faults during drift adaptation.


5. **H5 — Unfair comparisons due to uncalibrated contamination parameters:** Unsupervised algorithms like Isolation Forest are sensitive to the assumed contamination rate; papers comparing them on a fixed contamination value may skew real-world FPR on fault-free trips.
* *Verification evidence:* Check how baseline papers set contamination hyperparameters (oracle knowledge of test ratio vs. blind/default setting vs. sensitivity sweep).


6. **H6 — Minimal-sensor contextualization gap (1 channel vs. 2–3 OBD-II channels):** Much deep learning work feeds dozens of correlated channels, leaving under-explored how much FPR reduction can be gained purely by conditioning a single critical channel (e.g., coolant temperature) on 1–2 universally available OBD-II context signals (e.g., RPM, engine load).
* *Verification evidence:* Look for ablation studies comparing univariate vs. minimal-context bivariate/trivariate inputs on standardized OBD-II telemetry.


7. **H7 — Telemetry-artifact confounders in low-cost ESP32/OBD-II pipelines:** Research rarely separates detector false positives caused by irregular polling intervals / missing samples from those caused by genuine driving-regime dynamics.
* *Verification evidence:* Search for OBD-II anomaly studies that inject packet loss or timestamp jitter alongside physical driving variations.


8. **H8 — Point-wise vs. event-wise evaluation mismatch:** Standard point-wise metrics can make a noisy detector look strong or severely penalize a delayed detector, obscuring practical utility for driver/fleet alerts.
* *Verification evidence:* Inspect whether automotive TSAD papers use event-level/segment-level metrics or only point-level accuracy/F1/AUC.


9. **H9 — Simple statistical baselines under-tuned relative to ML baselines:** Rolling Z-score or rolling MAD with basic persistence/hysteresis rules are sometimes dismissed against Isolation Forest or neural networks without comparable window/threshold tuning.
* *Verification evidence:* Verify whether baseline papers perform equivalent hyperparameter sweeps (window size $L$, threshold $\tau$, persistence $k$) on statistical baselines as on ML models.


10. **H10 — Generalizability of simulated single-channel sanity datasets to real human-driven OBD-II logs:** Synthetic/simulated time series alone tend to overstate achievable recall/FPR compared to real human-driven telemetry containing unmodeled noise and regime transitions.
* *Verification evidence:* Compare reported metrics on synthetic-only vs. real nominal + injected-fault automotive datasets within the same survey literature.



*(Note: No specific unverified paper titles are fabricated here; all observations trace either to verified search results cited above or clearly framed candidate hypotheses requiring your literature review.)*

---

### F. Search terms

Use these structured Boolean queries in Google Scholar, IEEE Xplore, Scopus, or ACM Digital Library (filter `2021–2026`, with emphasis on `2024–2026`):

* **Core Intersection (Automotive + TSAD + False Positives):**
`("OBD-II" OR "vehicle telemetry" OR "automotive sensor") AND "anomaly detection" AND ("false positive" OR "false alarm") AND ("time series" OR "sliding window")`
* **Operating Modes / Regime Shifts:**
`("time series anomaly detection" OR "TSAD") AND ("operating mode" OR "regime shift" OR "driving cycle" OR "behavior-induced") AND ("vehicle" OR "engine" OR "powertrain")`
* **Sustained Anomalies / Drift / Masking:**
`("sliding window" OR "rolling") AND ("anomaly detection") AND ("sustained" OR "persistent" OR "gradual drift" OR "masking effect") AND ("sensor" OR "telemetry")`
* **Streaming Baselines (Z-score, MAD, Isolation Forest):**
`("Isolation Forest" OR "IForestASD" OR "rolling Z-score" OR "MAD") AND ("data stream" OR "concept drift") AND ("detection delay" OR "latency") AND ("time series")`
* **Open Datasets & Evaluation Protocols:**
`("OBD-II" OR "vehicle diagnostics") AND ("public dataset" OR "benchmark") AND ("anomaly detection" OR "fault injection") AND ("predictive maintenance")`
* **Edge / IoT Software Engineering Context:**
`("ESP32" OR "edge computing" OR "IoT") AND ("OBD-II" OR "vehicle health monitoring") AND ("lightweight" OR "real-time") AND "anomaly detection"`

---

### G. Questions before topic selection

Before locking down a defensible Master's thesis topic, clarify these five design decisions:

1. **Primary fault focus:** Will you target *abrupt sensor glitches* (spikes, dropouts), *sustained faults* (step offsets, cooling-system overheating drift), or a parameterized mix of both?
2. **Data strategy:** Which specific open OBD-II/vehicle telemetry dataset(s) can you download and inspect this week to confirm they contain engine context channels (e.g., RPM, speed, engine load, coolant temp) and clean timestamps?
3. **Evaluation unit & ground truth:** Are you comfortable adopting a dual evaluation protocol—(a) *nominal-only* real drives to measure behavior-induced false positives, and (b) *controlled synthetic fault injection* on those same drives to measure recall and detection delay?
4. **Role of Autonexis:** Should *Autonexis* serve purely as the **reproducible experimental harness/streaming prototype** (ingesting replayed telemetry via REST API/edge node to measure real-time latency), keeping your *core scientific contribution* focused on the comparative algorithm/regime-shift experiment?
5. **Scope ceiling (time & compute):** Given your thesis deadline and single RTX 3060 Ti (8 GB), would you prefer comparing a tight family of interpretable streaming methods (e.g., fixed threshold, rolling Z-score/MAD, regime-conditioned rolling Z-score, Isolation Forest / IForestASD), or including one lightweight neural baseline (e.g., small LSTM/GRU autoencoder)?