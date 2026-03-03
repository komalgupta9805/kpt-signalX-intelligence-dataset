# KPT Signal Intelligence Dataset (Synthetic)

This repository contains a **synthetic dataset** created for the problem statement:

**“Improving Kitchen Prep Time (KPT) Prediction to Optimize Rider Assignment and Customer ETA at Zomato.”**

Since real production data is confidential, this dataset simulates realistic marketplace dynamics including:

- Merchant FOR marking bias
- Hidden kitchen rush (dine-in + competitor orders)
- Rider arrival and waiting behavior
- Signal enrichment layers (MBI, EchoSense, PrepToken, DuoSense, Smart Sequencing)

---

## Dataset Structure

This dataset contains 1000 simulated orders across multiple merchants and riders.

---

## 1️⃣ A_orders_1000.csv (Core Order Lifecycle Data)

This is the main table representing the end-to-end lifecycle of each order.

Key components:
- Order timestamp
- True prep completion time (ground truth)
- Merchant-marked FOR time (biased)
- Hidden kitchen load
- ETA promised vs actual
- Rider wait time

This file allows evaluation of:
- ETA prediction error (P50 / P90)
- Rider waiting time
- Downstream operational impact

---

## 2️⃣ B_mbi_1000.csv (Merchant Behaviour Index)

This file contains merchant-level trust scores.

It is derived from:
- Average discrepancy between merchant-marked FOR and true prep completion
- Frequency of rider-influenced marking
- Batch marking behavior

Higher MBI score → More reliable merchant signals.

MBI is used to weight or correct KPT inputs.

---

## 3️⃣ C_echosense_1000.csv (EchoSense Rush Signal)

This file simulates passive acoustic rush detection.

It contains:
- Acoustic intensity proxy
- Rush index (0–1 scale)

This represents hidden kitchen load including:
- Dine-in orders
- Competitor platform orders

Used to adjust KPT prediction dynamically.

---

## 4️⃣ D_preptoken_1000.csv (Incentive Ledger Simulation)

This file models a token-based incentive system.

It contains:
- Discrepancy score per order
- Tokens awarded or penalized
- Cumulative token balance per merchant

The goal is to incentivize truthful FOR marking.

---

## 5️⃣ E_duosense_1000.csv (Handshake Ground Truth)

This file simulates a QR/NFC rider-merchant handshake.

It provides:
- Verified food handover timestamp
- Ground-truth proxy for prep completion

Used to de-noise biased FOR timestamps.

---

## 6️⃣ F_smartsequencing_1000.csv (Kitchen Sequencing Optimization)

This file simulates intelligent order sequencing.

It contains:
- Scheduled start time
- Optimized prep completion time
- Congestion reduction effect

Demonstrates operational improvements beyond signal correction.

---

## 7️⃣ G_riderlogistics_1000.csv (Rider Movement Data)

This file contains rider lifecycle information.

Includes:
- Dispatch time
- Arrival time
- Rider wait time
- Travel duration

Used to measure:
- Rider idle time
- Pickup efficiency
- Operational cost impact

---

## Simulation Assumptions

- 30% honest merchants
- 40% rider-influenced FOR marking
- 20% batch marking behavior
- 10% noisy/random marking
- Hidden kitchen load modeled using Poisson distribution
- True prep time increases with total kitchen load

---

## Evaluation Metrics Supported

This dataset enables computation of:

- Average rider wait time
- ETA prediction error (P50 / P90)
- Rider idle time
- Order delay proxy

---

## Purpose

This dataset supports evaluation of a multi-layer signal correction ecosystem combining:

- Merchant Behaviour Index (MBI)
- EchoSense passive rush detection
- PrepToken incentive alignment
- DuoSense handshake validation
- Smart Sequencing optimization
- Rider logistics modeling

It demonstrates how improving signal quality and operational coordination can reduce ETA error and rider idle time at scale.

---

## Note

This is a structured synthetic dataset built specifically for hackathon evaluation and conceptual validation of the proposed system architecture.

---

## Metric Computation Framework

To ensure transparency and reproducibility of results, all performance metrics in this dataset are computed using the following deterministic formulas based on the simulated ground truth values.

### 1️⃣ Rider Wait Time

Rider wait time measures idle time at pickup.
rider_wait_time = max(0, true_prep_completion_time - rider_arrival_time)

Average rider wait time:
avg_wait = mean(rider_wait_time)

---

### 2️⃣ ETA Prediction Error

Promised ETA (baseline):
eta_promised = order_time + predicted_kpt + travel_time

Actual ETA:
eta_actual = true_prep_completion_time + travel_time

Absolute ETA error:
eta_error = |eta_actual - eta_promised|


Performance percentiles:

P50 = 50th percentile of eta_error
P90 = 90th percentile of eta_error

---

### 3️⃣ Merchant Behaviour Index (MBI)

Merchant reliability is calculated using the discrepancy between marked and true completion times:
discrepancy = |merchant_marked_FOR_time - true_prep_completion_time|

Merchant Behaviour Index:
MBI_score = 1 / (1 + avg_discrepancy)

Higher MBI score indicates more trustworthy merchant signals.

---

### 4️⃣ EchoSense Rush Index

Acoustic rush proxy:
rush_index = acoustic_intensity / max_acoustic_intensity

Rush-adjusted prep inflation:
rush_adjustment = baseline_kpt × rush_index_weight

---

### 5️⃣ Signal Fusion for Corrected KPT

The corrected KPT used for improved ETA simulation is computed as:
Corrected_KPT =
(MBI_weight × FOR_based_KPT)

((1 - MBI_weight) × Handshake_KPT)

rush_adjustment

This fusion model reduces FOR bias, incorporates verified handshake timestamps, and adjusts dynamically for hidden kitchen rush.

---

These formulas ensure that downstream operational metrics (ETA error, rider wait time, idle time) are directly traceable to improvements in signal quality and behavioral correction mechanisms.
---

## AI / Model APIs Used

The proposed system is structured around modular AI components that enrich signals before feeding them into the existing KPT model. The following logical APIs represent the model interactions used in this simulation:

### 1️⃣ KPT Prediction API (`/predict_kpt`)
Consumes enriched signals and outputs corrected Kitchen Prep Time.

**Inputs:**
- Merchant-marked FOR time
- Merchant Behaviour Index (MBI)
- EchoSense rush index
- DuoSense handshake timestamp (if available)

**Output:**
- Corrected KPT prediction
- Confidence score

---

### 2️⃣ Merchant Behaviour Index API (`/compute_mbi`)
Computes merchant reliability based on historical discrepancy patterns.

**Input:**
- Historical FOR timestamps
- True prep completion times

**Output:**
- MBI trust score (0–1)

---

### 3️⃣ EchoSense Rush API (`/compute_rush_index`)
Generates real-time rush intensity proxy.

**Input:**
- Acoustic intensity signal

**Output:**
- Rush index (0–1 scale)

---

### 4️⃣ PrepToken Incentive Engine (`/update_tokens`)
Evaluates discrepancy and assigns rewards/penalties.

**Input:**
- Merchant-marked FOR
- Verified completion timestamp

**Output:**
- Tokens awarded
- Updated cumulative balance

---

### 5️⃣ DuoSense Handshake API (`/verify_handoff`)
Provides ground-truth proxy for food readiness.

**Input:**
- Order ID
- Handshake timestamp

**Output:**
- Verified prep completion time

---

These APIs together form a Signal Intelligence Layer that improves KPT prediction accuracy without modifying the core KPT model architecture.
