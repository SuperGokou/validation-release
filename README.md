# 17: Test, Validation and Safety Release System (V&V and Safety Release)

> 🌐 English | [中文 / Chinese](README.zh.md)

> Module: Safety & Validation | Priority: P0 (final gate for mass production / market launch, holds veto power) | Upstream/Downstream Dependencies: validates the end-to-end performance of all algorithm projects (01–09); release depends on 13 large-scale simulation (mileage evidence), 14 shadow mode (real-distribution and takeover evidence), 15 functional safety / SOTIF (Safety Case), 16 cybersecurity / OTA (upgrade compliance); directly determines whether 18 NOA / 19 AVP / 20 Robotaxi can go to mass production / market launch | Responsible Team: Validation & Safety Release Board (VSRB) + Test Engineering Department | Target Mass Production / Deployment Time: L2++ NOA release system 2025Q4, L3 release (R157) 2026Q4, L4/Robotaxi release 2027

---

## 1. Project Overview and Value

This project builds the **Multi-Pillar V&V system** and the **Quantitative Safety Release decision mechanism** for the autonomous driving system. It answers one fundamental question: **"On what grounds can we prove this version is safe enough to push to real users / to operate on public roads?"**

Three pillars:
- **Simulation**: massive, controllable, including extreme/hazardous scenarios, providing statistical-confidence mileage (interfaces with 13).
- **Proving Ground**: repeatable physical validation of high-risk scenarios (AEB, cut-in, MRM).
- **Public Road**: real distribution, long-tail scenarios, providing takeover-rate / collision-rate statistics (interfaces with 14).

Release is not a subjective judgment of "it passed testing"; it is an objective decision based on the **Safety Case (GSN)** + **statistical-confidence takeover-rate / collision-rate thresholds** + **scenario coverage**, issued by an independent release board (VSRB) with **veto power**, and guaranteeing **end-to-end traceability** (requirement—test—evidence—decision—responsibility).

| Dimension | Without This Project | With This Project |
|------|-----------|---------|
| Release basis | Subjective, gut feeling | Statistical confidence + Safety Case objective decision |
| Responsibility traceability | Ambiguous | Full chain traceable: decision-maker, evidence, version |
| Market access | No systematic argumentation | Meets R157 / access-pilot release requirements |
| Regression risk | Changing A breaks B, unknown | Automated regression + golden scenario library gatekeeping |

---

## 2. Technical Background and Current Status (Comparison of Standards/Regulations)

| Standard/Regulation/Method | Scope | Status (2026) | Adopted by This Project |
|----------------|------|-------------|-----------|
| ISO 34502 | Test methods for autonomous driving scenario safety evaluation | Current | Scenario library and test methods |
| ISO 34503 | ODD taxonomy definition | Current | ODD boundaries and coverage |
| ISO 34504 | Scenario classification | Current | Scenario layering |
| ISO/TS 5083 | Safety design and verification for automated driving | Current | Multi-pillar validation framework |
| ISO 21448 SOTIF | Verification/Validation (§9–10) | Current | Residual risk validation |
| ISO 26262 | Safety verification and validation | Current | Safety requirement verification |
| UNECE R157 (ALKS) | L3 audit + test + on-vehicle trial | Current | Direct target for L3 release |
| New assessment methods (NATM, R171, etc.) | Multi-pillar type-approval methods | Evolving | Three-pillar benchmark |
| ADS test standards such as GB/T 41798 | Autonomous driving test methods | Current | Domestic test methods |
| Intelligent connected vehicle access and on-road pilot | L3/L4 access release | In pilot | Release/filing basis |
| Safety Case (GSN) | Structured safety argumentation | Industry practice | Core release document |
| PEGASUS / SAKURA methods | Scenario-driven validation | Industry methods | Scenario generation and coverage |

**Selection Rationale**:
1. **No pillar can be neglected**: pure road testing cannot exhaust the long tail (would require tens of billions of kilometers), pure simulation has a sim2real gap, and a pure proving ground lacks real distribution. The three pillars are complementary, and simulation must be calibrated with road testing (interfaces with 14).
2. **Statistical-confidence release**: drawing on "autonomous driving must achieve a Positive Risk Balance (PRB)"—i.e., significantly better than humans. Use takeover rate / collision rate + confidence interval as objective thresholds, rather than mileage count itself.
3. **GSN Safety Case**: organizes the safety case from 15, the simulation evidence from 13, and the real evidence from 14 into an auditable, demonstrable structure, serving as the basis for VSRB decisions.
4. **Golden regression scenario library**: must be passed before any version/OTA, preventing iteration regressions.

---

## 3. System/Architecture

### 3.1 Multi-Pillar Validation and Release System Architecture

```
   Version to be released (integration of algorithms 01-09)
            │
   ┌────────┼─────────────────────────┐
   ▼        ▼                          ▼
┌──────┐ ┌──────────┐            ┌──────────┐
│Pillar A│ │Pillar B    │            │Pillar C    │
│Simul. │ │Proving Grd │            │Public Road │
│(13)  │ │(high-risk  │            │(14 fleet)  │
│massive│ │ controlled)│            │takeover    │
│+      │ │AEB/cut-in/ │            │rate/       │
│extreme│ │MRM/        │            │collision   │
│scen.  │ │emerg.brake │            │rate/mileage│
└──┬───┘ └────┬─────┘            └────┬─────┘
   │          │                       │
   └──────────┼───────────────────────┘
              ▼
   ┌─────────────────────────────┐
   │ Evidence aggregation (Lake)  │
   │ Scenario cov | KPI | regress │
   └──────────────┬──────────────┘
                  ▼
   ┌─────────────────────────────┐
   │ Safety Argumentation (GSN)  │◄── 15 Safety Case
   │ + Quant release (stat conf) │◄── 16 OTA/cybersec compliance
   └──────────────┬──────────────┘
                  ▼
   ┌─────────────────────────────┐
   │ Release Review Board VSRB(veto)│
   │ → access / market / canary  │
   └──────────────┬──────────────┘
                  ▼   End-to-end traceability (req-test-evidence-decision-responsibility)
            18 / 19 / 20 mass production launch
```

### 3.2 Quantitative Release Decision Flow (Tiered Gates)

```
 G0 unit/integration verification ─► G1 simulation pillar met (scenario coverage + mileage) ─►
 G2 proving ground met ─► G3 public road met (takeover rate / collision rate, statistical confidence) ─►
 G4 Safety Case review (15 evidence closed) ─► G5 cybersecurity/OTA compliance (16) ─►
 G6 VSRB release decision (issuance + responsibility registration) ─► canary rollout ─► operational monitoring (back to 14)
```

### 3.3 Regression and Traceability Data Flow

```
 Requirement (DOORS) ─► Test cases ─► Scenario library ─► Execution (13/proving ground/14) ─► Evidence
   ▲                                                        │
   └──────── Bidirectional Traceability Matrix (RTM) ◄────── Decision records (VSRB) ◄┘
 Golden regression scenario library: mandatory 100% pass before every version/OTA; failure blocks release
```

---

## 4. Key Methods and Technologies

### 4.1 Scenario-Based Testing (ISO 34502 / PEGASUS)

Three-layer scenario abstraction + sources:

| Layer | Meaning | Source |
|------|------|------|
| Functional scenario | Semantic description (unprotected left turn) | ODD decomposition |
| Logical scenario | Parameterized ranges (cut-in distance 5–30m, Δv 10–40 km/h) | Experts + data |
| Concrete scenario | Executable instance with parameters fixed to specific values | Sampling / combinatorial explosion |

Scenario sources: ① systematic ODD decomposition (known); ② real long tail from 14 shadow mode (unknown-unsafe, SOTIF Area 3); ③ accident databases; ④ adversarial/search generation (importance sampling based on failures).

### 4.2 Quantitative Release: Takeover Rate / Collision Rate under Statistical Confidence

The core is to convert "safety" into a **statistically verifiable proposition** and provide confidence intervals:

- **Critical Disengagement Rate**: number of safety-critical takeovers per thousand kilometers.
- **Collision / at-fault collision rate**: number of accidents per million kilometers, must achieve a **Positive Risk Balance (PRB)**—better than the human baseline.
- **Confidence criterion**: at a given confidence level (e.g., 95%), the upper bound of the true failure rate is below the threshold. Estimated using Poisson/binomial distributions or Bayesian methods; **rare events require large mileage**; therefore a "massive simulation mileage + road-test calibration" combination is adopted to reduce the pure road-test mileage requirement.

**Release Threshold Examples (tightening with level)**:

| Metric | L2++ NOA | L3 (ALKS) | L4/Robotaxi |
|------|----------|----------|-------------|
| Safety-critical takeover rate | < 1 / 1000 km | < 1 / 10000 km | < 1 / 50000 km |
| At-fault collision rate (vs human baseline) | ≤ human | < 50% of human | < 20% of human (PRB) |
| Effective simulation mileage required for release | ≥ 10 million km | ≥ 100 million km | ≥ 1 billion km |
| Effective road-test mileage required for release | ≥ 500 thousand km | ≥ 3 million km | ≥ 10 million km |
| Statistical confidence level | 90% | 95% | 95%+ |

### 4.3 Scenario Coverage

- **ODD coverage**: combinatorial coverage rate across ODD dimensions (road/weather/lighting/traffic density).
- **Logical-scenario parameter coverage**: combinatorial testing (pairwise/n-wise) + boundary coverage.
- **Real-distribution alignment**: the simulation scenario distribution must be consistent with the 14 shadow real distribution (KL divergence threshold), avoiding "grinding meaningless mileage."

### 4.4 Regression Testing

- **Golden Set**: historical bugs, critical safety scenarios, 100% pass required before version/OTA.
- **Continuous Validation (CI for AD)**: every model/code merge triggers a simulation smoke test + full regression (overnight).
- **No-degradation gate for metrics**: key KPIs must not degrade beyond the threshold relative to the previous released version.

### 4.5 Safety Case Argumentation (GSN)

Using Goal Structuring Notation to decompose "the system is safe enough" into sub-goals (Goal) → strategies (Strategy) → evidence (Solution):

```
G0: Residual risk within the ODD is acceptable (ALARP/PRB)
 ├─ S1: Argued per FuSa (15)      → Sn: PMHF/FMEDA evidence
 ├─ S2: Argued per SOTIF (15)     → Sn: triggering-condition coverage, simulation evidence
 ├─ S3: Multi-pillar statistical validation → Sn: takeover/collision rate + confidence interval (13/14)
 └─ S4: Cybersecurity/OTA does not weaken safety → Sn: R155/R156 compliance (16)
```

### 4.6 Responsibility and Traceability

- **Bidirectional Traceability Matrix (RTM)**: requirement ↔ test ↔ evidence ↔ decision.
- **Release decision registration**: version, evidence snapshot, review opinions, issuer, date, tamper-proof archiving (supports accident review and regulatory filing).

---

## 5. Functional/Compliance Requirements and Metrics (Quantitative KPIs)

| ID | KPI | Target | Verification Means |
|------|-----|--------|---------|
| VV-01 | Scenario library scale | ≥ 100,000 logical scenarios | Scenario library statistics |
| VV-02 | ODD coverage | ≥ 95% | Coverage analysis |
| VV-03 | Sim-real distribution consistency (KL divergence) | ≤ threshold | 14 calibration |
| VV-04 | Golden regression scenario pass rate | 100% (before release) | CI |
| VV-05 | sim2real key-metric error | ≤ 10% | Proving ground benchmark (13) |
| VV-06 | Safety-critical takeover rate (L3) | < 1 / 10000 km | Road-test statistics (14) |
| VV-07 | At-fault collision rate (L4) | < 20% of human (PRB) | Road test + simulation |
| VV-08 | Effective simulation mileage for release (L3) | ≥ 100 million km | 13 platform |
| VV-09 | Effective road-test mileage for release (L3) | ≥ 3 million km | 14 fleet |
| VV-10 | Statistical confidence level (L3/L4) | ≥ 95% | Statistical analysis |
| VV-11 | Requirement-test-evidence traceability rate (RTM) | 100% | RTM audit |
| VV-12 | Key-KPI no-degradation gate trigger rate | 0 missed releases | CI gate |
| VV-13 | Proving-ground high-risk scenario (AEB/cut-in/MRM) pass rate | 100% | Proving ground testing |
| VV-14 | Release decision archive completeness (version/evidence/issuer) | 100% | Decision audit |
| VV-15 | Full regression execution duration (overnight) | ≤ 12 h | Pipeline |

---

## 6. Data/Evidence Requirements and Data Flow

| Evidence Category | Source | Use |
|---------|------|------|
| Massive simulation results + mileage | 13 simulation platform | Statistical-confidence mileage, extreme scenarios |
| Real takeover/collision/mileage | 14 shadow + fleet | Takeover-rate/collision-rate statistics, distribution calibration |
| Safety Case (GSN) | 15 functional safety / SOTIF | Residual-risk argumentation |
| Cybersecurity/OTA compliance evidence | 16 | Release prerequisite (does not weaken safety) |
| Proving-ground test reports | Proving ground | Physical validation of high-risk scenarios |
| Regression/CI results | Validation pipeline | Degradation gate |
| RTM traceability matrix | DOORS/test management | Responsibility and audit |
| Release decision records | VSRB | Regulatory filing, accident review |

**Data flow**: algorithm version → parallel validation across three pillars → evidence aggregation → merged with 15 Safety Case / 16 compliance into a Safety Case → quantitative release computation (confidence intervals) → VSRB decision (issuance + responsibility registration) → 16 canary rollout → 14 operational monitoring feedback → discover long tail → backfill into 13/scenario library → next validation round (closed loop).

---

## 7. Software/Hardware/Tool Dependencies

| Category | Tool/Platform | Use |
|------|----------|------|
| Simulation | 13 platform (scenario simulation + sensor simulation + parallel computing) | Massive mileage |
| Scenario management | OpenSCENARIO / OpenDRIVE + scenario library | Scenario description and organization |
| Test management | TestRail / Polarion + DOORS | Cases, RTM |
| CI/CD for AD | In-house pipeline + K8s scheduling | Regression automation |
| Statistical analysis | Python (SciPy/Bayesian) + dashboards | Confidence intervals, release decisions |
| Data lake | Interfaces with 11 data closed-loop | Evidence storage |
| Proving-ground equipment | Dummies/soft target vehicles/differential GNSS/data acquisition | Physical proving-ground testing |
| Safety Case | GSN tools (Astah GSN) | Safety Case |
| Tamper-proof archiving | WORM storage / audit logs | Decision traceability |

---

## 8. Development/Deployment Plan and Milestones

| Phase | Time | Key Activities | Milestone |
|------|------|---------|--------|
| P0 System design | 2025Q2 | Release process, VSRB charter, threshold definition | Release system baseline |
| P1 Scenario library + RTM | 2025Q2–Q3 | Scenario layering, golden library, traceability matrix | Scenario library v1 |
| P2 Multi-pillar integration | 2025Q3–Q4 | 13/14/proving-ground evidence aggregation, CI regression | Three-pillar integration |
| P3 Quantitative release engine | 2025Q4 | Statistical-confidence computation, gates, dashboards | L2++ NOA release system |
| P4 Safety Case | 2026Q1–Q3 | GSN argumentation, 15/16 evidence integration | L3 Safety Case |
| P5 L3 release | 2026Q4 | R157 audit + on-vehicle trial, VSRB | L3 release |
| P6 L4 release | 2027 | PRB argumentation, L4 access, Robotaxi release | L4 release |

---

## 9. Team Configuration and Division of Labor

| Role | Headcount | Responsibilities |
|------|------|------|
| Release Board Chair (independent) | 1 | Chair VSRB, final issuance, veto |
| Validation system architect | 2 | Multi-pillar system, thresholds, process design |
| Scenario engineer | 4 | Scenario library, ODD coverage, adversarial generation |
| Simulation validation engineer | 4 | 13 platform cases, massive-mileage execution |
| Proving-ground test engineer | 4 | Physical testing of proving-ground high-risk scenarios |
| Road-test / data analysis engineer | 4 | 14 takeover/collision-rate statistics, distribution calibration |
| Statistics / release-decision engineer | 3 | Confidence intervals, PRB, release computation |
| Safety Case engineer | 2 | GSN argumentation, 15/16 evidence integration |
| Test management / RTM engineer | 2 | Cases, traceability, CI gates |
| Compliance / access engineer | 2 | R157 / access-pilot release filing |
| **Total** | **28** | |

---

## 10. Test and Validation Plan

1. **Simulation pillar**: execute massive + extreme scenarios based on the scenario library, count effective mileage and failures, coverage ≥ 95% (VV-02/08), and validate sim2real error ≤ 10% with proving-ground data (VV-05).
2. **Proving-ground pillar**: high-risk controllable scenarios such as AEB, cut-in, crossing, construction detour, MRM/emergency braking, with physical validation using dummies/soft target vehicles, pass rate 100% (VV-13).
3. **Public-road pillar**: the fleet collects real mileage per the ODD, counts the safety-critical takeover rate and at-fault collision rate, and achieves the statistical-confidence thresholds (VV-06/07/09/10).
4. **Regression testing**: golden scenario library 100% pass before release (VV-04); each merge triggers a CI smoke test, overnight full regression ≤ 12h (VV-15); key-KPI no-degradation gate (VV-12).
5. **Safety Case review**: integrate evidence from 15 (FuSa/SOTIF) and 16 (cybersecurity/OTA), with closed GSN argumentation.
6. **Traceability audit**: RTM 100%, release decision records complete and tamper-proof (VV-11/14).
7. **Release review (VSRB)**: G0–G6 tiered gates passed in sequence; any unmet gate blocks; the board issues and registers responsibility.

---

## 11. Safety and Compliance (Standard Mapping, Certification Path)

| This Project's Activity | Standard Mapping |
|-----------|---------|
| Scenario validation/ODD/classification | ISO 34502 / 34503 / 34504, GB/T 41798 |
| Multi-pillar validation framework | ISO/TS 5083, NATM |
| SOTIF residual-risk validation | ISO 21448 §9–10 |
| Safety requirement verification | ISO 26262-4/-8 |
| L3 audit + on-vehicle trial | UNECE R157 |
| Safety Case | GSN (industry practice) + ISO/TS 5083 |
| Access release | Intelligent connected vehicle access and on-road pilot |

**Certification path**: ① internal G0–G6 gates + VSRB release; ② R157 type approval (document audit + test + on-vehicle trial); ③ domestic access-pilot release review (submit Safety Case + validation evidence + release decision records); ④ continuous post-launch monitoring, anomalies trigger re-review/rollback (interfaces with 16).

---

## 12. Risks and Mitigations

| Risk | Level | Impact | Mitigation |
|------|------|------|------|
| Pure road-test mileage insufficient for statistical confidence | High | No basis for release | Combined method: massive simulation mileage + road-test calibration |
| sim2real gap distorts simulation evidence | High | Erroneous release | Continuous proving-ground/road-test calibration, KL divergence gate |
| Long-tail unknown scenarios uncovered (SOTIF Area 3) | High | Residual risk | 14 shadow continuous injection, adversarial generation, coverage threshold |
| Release pressure causes thresholds to be bypassed | High | Safety incident | VSRB independence + veto + tamper-proof archiving |
| Insufficient regression, iteration regressions | Medium | Fixed bugs reappear | Mandatory golden scenario library + no-degradation gate |
| Broken traceability chain | Medium | Accidents cannot be reviewed / responsibility assigned | RTM 100% + decision registration |
| Regulatory release methods evolve | Medium | Rework | Track NATM/R157, forward-looking framework design |
| Post-launch long-tail failures | Medium | Operational risk | Operational monitoring feedback + rapid re-review/rollback |

---

## 13. Cost and Resource Budget

| Item | Budget (annualized, RMB) |
|------|---------------------|
| Team headcount (28 people) | ~56 million |
| Proving-ground rental/construction + test equipment (dummies/soft target vehicles/GNSS) | ~18 million |
| Simulation compute (interfaces with 13, dedicated release parallel cluster) | ~25 million |
| Test management/CI/statistics platform R&D | ~12 million |
| Road-test fleet validation (interfaces with 14, dedicated release mileage) | ~15 million |
| Safety Case/certification/access filing | ~5 million |
| **Total (first year)** | **~131 million** |

---

## 14. Deliverables

1. Release system design document + VSRB charter + tiered gate (G0–G6) definitions.
2. Layered scenario library (functional/logical/concrete) + golden regression scenario library + ODD coverage analysis.
3. Multi-pillar evidence aggregation platform + AD continuous validation pipeline (CI).
4. Quantitative release decision engine (statistical confidence, takeover rate / collision rate, PRB computation) + release dashboard.
5. Bidirectional Traceability Matrix (RTM) + tamper-proof archiving of release decisions.
6. Per-pillar validation reports (simulation/proving ground/road test).
7. **Safety Case (GSN)**—master safety argumentation document integrating 15/16 evidence.
8. R157 / access-pilot release filing materials.

---

## 15. Acceptance Criteria

- [ ] Scenario library ≥ 100,000 logical scenarios, ODD coverage ≥ 95%, sim-real distribution consistency met.
- [ ] Golden regression scenarios 100% pass before release, key-KPI no-degradation gate 0 missed releases, sim2real error ≤ 10%.
- [ ] Corresponding-level release thresholds achieved: takeover rate / collision rate better than threshold at ≥ 95% confidence level (L4 satisfies PRB).
- [ ] Effective simulation mileage and road-test mileage required for release achieved (L3: simulation ≥ 100 million km, road test ≥ 3 million km).
- [ ] Safety Case (GSN) evidence chain closed, integrating 15 (FuSa/SOTIF) and 16 (cybersecurity/OTA) compliance.
- [ ] RTM traceability rate 100%, release decision records (version/evidence/issuer) complete and tamper-proof.
- [ ] All G0–G6 tiered gates passed, VSRB independently issues release, with veto power and responsibility registration.
- [ ] Meets R157 / access-pilot release requirements, supporting 18/19/20 mass production launch.
