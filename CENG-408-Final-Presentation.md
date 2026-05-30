# Helma AI - HealthMate AI Powered Elderly Care Assistant

## CENG 408 Final Presentation

> 📄 **PDF Version:** Click [here](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-Helma-AI-HealthMate-AI-Powered-Elderly-Care-Assistant/blob/main/Documents/CENG%20408%20Final%20Presentation.pdf) to access the original PDF document.

---

**ÇANKAYA UNIVERSITY**  
**FACULTY OF ENGINEERING**  
**COMPUTER ENGINEERING DEPARTMENT**

**CENG 408 - Innovative System Design and Development II**  
**2025-2026 Spring**

---

### Team Members

| Name | Role |
|------|------|
| Doğukan POYRAZ | Team Lead & Backend Developer |
| Arda YILDIZ | Mobile Developer |
| Barkın SARIKARTAL | Research & Integration |
| Ulaş UÇRAK | AI Developer |
| Umut Eray AÇIKGÖZ | AI Developer |

**Advisor:** Asst. Prof. Dr. Serdar Arslan

---

## Table of Contents

- [Problem & Motivation](#problem--motivation)
- [CENG 407: Where We Left Off](#ceng-407-where-we-left-off)
  - [Mobile Application Baseline](#mobile-application-baseline)
  - [Backend & Database Baseline](#backend--database-baseline)
  - [Async Contract: Fire-and-Callback](#async-contract-fire-and-callback)
  - [LLM Reasoning Service Baseline](#llm-reasoning-service-baseline)
  - [Multimodal Fusion Development I](#multimodal-fusion-development-i)
  - [Multimodal Fusion Development II](#multimodal-fusion-development-ii)
- [System Architecture Overview](#system-architecture-overview)
  - [Mobile Application](#mobile-application)
  - [Architecture Overview: 4 Layers, One Contract](#architecture-overview-4-layers-one-contract)
  - [Backend Is More Than CRUD](#backend-is-more-than-crud)
- [LLM Service Improvements](#llm-service-improvements)
  - [Model Migration: Qwen2.5:7b to Turkish-Gemma-9b-v0.1](#model-migration-qwen257b-to-turkish-gemma-9b-v01)
  - [Session Control](#session-control)
  - [Prompt Engineering vs Fine-Tuning](#prompt-engineering-vs-fine-tuning)
- [The Core of Helma AI: Multimodal Intelligence](#the-core-of-helma-ai-multimodal-intelligence)
  - [Multimodal Architecture](#multimodal-architecture)
  - [Original Dataset Collection: Nursing Home Process](#original-dataset-collection-nursing-home-process)
  - [Voice Model Change: Audio Adapter](#voice-model-change-audio-adapter)
  - [Text Model: A Deliberate Decision to Stay Stable](#text-model-a-deliberate-decision-to-stay-stable)
  - [Not Rewriting Is Also an Engineering Decision](#not-rewriting-is-also-an-engineering-decision)
  - [Domain Shift of Vision Model](#domain-shift-of-vision-model)
  - [Confidence-Based Dynamic Weight Fusion](#confidence-based-dynamic-weight-fusion)
  - [Mixture of Experts (MoE)](#mixture-of-experts-moe)
  - [Summary of Multimodal Development](#summary-of-multimodal-development)
- [Technology Stack](#technology-stack)
- [Demo](#demo)
- [Summary: What Did We Solve?](#summary-what-did-we-solve)
- [Project Website](#project-website)

---

## Problem & Motivation

Supporting elderly individuals living alone with continuous, accessible care.

### Problem

- Living alone without daily support
- Struggling to remember medications and self-care
- No one checking in consistently

### Motivation

- Millions of elderly need accessible support
- AI can provide continuous, compassionate assistance
- Voice, video, and text for natural, familiar interaction

---

## CENG 407: Where We Left Off

Before presenting the improvements completed in CENG 408, we first summarize the baseline system developed during CENG 407.

### Mobile Application Baseline

The CENG 407 mobile application established the foundational user experience across three core screens:

| Screen | Purpose |
|--------|---------|
| **Home Page** | Daily health summary, medication reminders, water tracking, exercise routines, weather, and health data overview |
| **Voice Assistant** | Conversational interface in Turkish for natural daily check-ins with the AI companion |
| **Video Check-In** | Live camera session for emotion analysis with privacy-preserving design (no recording) |

### Backend & Database Baseline

The backend was built on five core pillars:

| Pillar | Implementation |
|--------|---------------|
| **Identity** | JWT + BCrypt with RBAC (4 roles) |
| **Data** | Spring Boot 3 with MongoDB Atlas |
| **Orchestration** | Async emotion analysis pipeline |
| **Media** | Azure Blob Storage |
| **Documentation** | Swagger / OpenAPI |

> **Core Decision:** Before the model was ready, the API it would connect to was already in place.

### Async Contract: Fire-and-Callback

A scalable integration pattern was established for long-running video analysis.

| Aspect | Description |
|--------|-------------|
| **Problem** | Video analysis takes seconds to minutes; users cannot wait due to timeout risk |
| **Solution** | 202 Accepted returns analysisId instantly; the model writes back via shared-secret callback |

**Pipeline flow:** Mobile (Send video) → Backend (PENDING + 202) → Azure + DB (Store) → Multimodal AI (Async analyze) → Callback (COMPLETED)

This pattern was built right and remained stable throughout CENG 408. Both UX (instant response) and scalability (callback) were solved in a single pattern.

### LLM Reasoning Service Baseline

| Component | Choice |
|-----------|--------|
| **Base Model** | Qwen2.5:7b |
| **Adaptation Method** | Prompt Engineering |

**What Worked:**
- Followed the defined JSON output schema
- Entity extraction from natural language
- Single-question-per-turn dialogue policy enforced reliably

**Limitations Identified:**
- Turkish linguistic nuance
- Terminology leakage
- Rigid prompt dependency

These limitations directly motivated all LLM-related decisions made in CENG 408.

### Multimodal Fusion Development I

Our objective was to leverage Vision + Audio + Text signals together to mitigate single-modality errors.

| Modality | Function |
|----------|----------|
| **Vision** | Facial expressions analysis |
| **Audio** | Prosody, tone, stress detection |
| **Text** | Semantic cue extraction |
| **Fusion** | Integrated emotional output |

**CENG 407 Models:**
- Tanneru/Facial-Emotion-Detection-BEIT-Large
- jihedjabnoun/wavlm-base-emotion
- maymuni/bert-base-turkish-cased-emotion-analysis

### Multimodal Fusion Development II

The CENG 407 fusion employed **Late Fusion with Fixed Heuristic Weights** combining the three modality probability vectors:

| Modality | Weight |
|----------|--------|
| Vision (PV_v) | 0.35 |
| Text (PV_t) | 0.35 |
| Audio (PV_a) | 0.30 |

The final emotion prediction used the Ekman6 + Neutral taxonomy (Anger, Disgust, Fear, Happy, Neutral, Sad, Surprise), producing a single classified output from the weighted average of modality vectors.

---

## System Architecture Overview

### Mobile Application

The CENG 408 mobile application delivers role-based interfaces tailored to each user type:

| Role | Home Page Features |
|------|-------------------|
| **Elder Role** | Talk with Helma (voice assistant), Video Call, Emotion Analysis, Health Data, Settings |
| **Family Role** | Connected Elders list, Recent Health Status with heart rate and step tracking, Private and Secure Connection |
| **Caregiver Role** | Statistics dashboard (Total Organizations, Active Caregivers, Registered Elders), Quick Actions (Add New, View All, Reports) |

### Architecture Overview: 4 Layers, One Contract

The backend is not just a database; it is the brainstem of the system.

**Client Layer:**
- Flutter (Elder, Family, Caregiver)

**Backend Layer (Spring Boot 3.5.6, Java 21):**

| Component | Responsibility |
|-----------|---------------|
| **Gatekeeper** | JWT + RBAC security gate |
| **Orchestrator** | Async AI orchestration |
| **Persistence** | Domain services and storage |

**Data & Storage Layer:**
- MongoDB Atlas
- Azure Blob Storage

**AI Services Layer:**
- Multimodal (PyTorch)
- Turkish-Gemma-9B

> No client talks to AI services directly. A single secure entry point is enforced.

### Backend Is More Than CRUD

The right data model combined with an original module that powers research.

#### Why MongoDB?

| Reason | Description |
|--------|-------------|
| **Nested JSON** | Emotion report: 7 classes + timeline + per-modality confidence |
| **Sparse fields** | Health data where not every device reports every metric |
| **Schema flexibility** | No migrations needed as the model output evolved |
| **Performance** | Compound indexes with average API latency under 300 ms |

#### Original Contribution: Survey Module

A dedicated survey module was built into the backend to power both the live product and the dataset that trained the vision model.

**Pipeline:** Nursing Home Images → Survey Module (Backend) → Labelers → Vision Model Fine-tuning

End-to-end and self-sufficient: Eray's original dataset came directly from this infrastructure.

---

## LLM Service Improvements

### Model Migration: Qwen2.5:7b to Turkish-Gemma-9b-v0.1

Replacing the baseline model with a Turkish-optimized architecture.

| Before | After (CENG 408) |
|--------|------------------|
| Qwen2.5:7b | Turkish-Gemma-9b-v0.1 |

**Improvements gained from migration:**

1. Native Turkish linguistic capability
2. Precise entity extraction
3. Hallucination mitigation
4. Empathetic feedback generation

### Session Control

Preventing premature and fabricated session completions through structured output design.

| Aspect | Description |
|--------|-------------|
| **The Problem** | The model would sometimes conclude the check-in session before all wellness items had been addressed |
| **The Solution** | New fields added to the output schema: `is_final` flag can only be set true once ALL routine wellness items are explicitly addressed |

**Session Flow:** Session Init → Multi-Turn Dialogue → State Tracking → `is_final` Check

### Prompt Engineering vs Fine-Tuning

**Decision:** QLoRA fine-tuning was originally planned as the primary adaptation strategy. Through iterative prompt refinement, all reasoning quality and structural accuracy targets were achieved entirely at the prompt level, with no training required.

**Trade-offs & Lessons Learned:**

| Pillar | Outcome |
|--------|---------|
| **Computational Efficiency** | All performance targets met without GPU training overhead |
| **Behavioral Control** | Strict dialogue policies enforced purely at the prompt level |
| **No Drift** | QLoRA fine-tuning becomes the next step for the LLM service |

---

## The Core of Helma AI: Multimodal Intelligence

### Multimodal Architecture

The CENG 408 multimodal pipeline introduces a Mixture of Experts (MoE) dynamic fusion stage with learned expert weights.

**Pipeline Flow:**

1. **Mobile Video Input** is received from the Flutter client
2. **Input Decomposition** splits the stream into frames, audio, and text
3. **Three Expert Models** (Vision, Audio, Text) each produce an emotion probability vector
4. **Context / Gating Signal** derived from input features is passed to the MoE gating network
5. **Mixture of Experts Dynamic Fusion** combines expert outputs with dynamically learned weights (W_vision, W_audio, W_text)
6. **Final Emotion Output** is produced (example: JOY)

### Original Dataset Collection: Nursing Home Process

A custom dataset was created through nursing home visits and labeled via the backend Survey Module.

| Metric | Value |
|--------|-------|
| Total Sessions | 312 |
| Completed Sessions | 287 |
| Total Responses | 14,662 |
| Photos Labeled | 3,174 / 3,174 |
| Photos Per Session | 50 |
| Survey Status | Active |

Each photo received multiple labeler responses, with the dominant emotion determined by aggregated voting (for example, data991.jpg labeled 100% Surprise; data993.jpg labeled 60% Happy, 40% Neutral).

### Voice Model Change: Audio Adapter

#### Why Wav2Vec2 Had to Go

| Issue | Detail |
|-------|--------|
| **Non-English Use** | Documentation explicitly recommends English only |
| **Zero Turkish Accuracy** | Near-uniform probability distributions on Turkish input |
| **Dataset Mismatch** | CREMA-D and RAVDESS contain English studio speech only |

#### What We Replaced It With

| Component | Purpose |
|-----------|---------|
| **4-Emotion Model** | Trained for varied linguistic conditions |
| **Label Mapping** | 4 classes mapped to the Ekman6+Neutral full schema |
| **MoE Safety Net** | Attenuates audio weight when confidence is low |

**Label Mapping:** Anger, Happy, Sad, Neutral (4-Emotion Output) → Anger, Happy, Sad, Neutral, Surprise, Fear, Disgust (Ekman6 + Neutral System-wide Schema)

### Text Model: A Deliberate Decision to Stay Stable

Choosing not to change a component is also an engineering decision.

| Modality | Status | Reason |
|----------|--------|--------|
| **Vision** | Retrained | Domain shift (elderly faces) |
| **Audio** | Model Changed | Turkish inadequacy and SNR sensitivity |
| **Text** | Preserved | BERTurk not needed to change |

**Key Insight:** Domain shift existed only in vision.
- Vision: elderly face ≠ young face → model fails → fine-tune required
- Text: "I'm happy" = "I'm happy" (age-independent) → no domain shift

### Not Rewriting Is Also an Engineering Decision

Three pillars behind preserving the text model:

| Pillar | Rationale |
|--------|-----------|
| **1. Science** | No domain shift. The emotion signal in text is age-independent. BERTurk was already trained on a broad Turkish corpus |
| **2. Economy** | Bigger is not better. BERTurk ~110M vs Qwen 7B, which is 60× smaller with millisecond latency and equivalent accuracy |
| **3. System** | Fusion already compensates. If ASR confidence drops, text weight is reduced. Perfecting one modality has diminishing returns |

We directed our effort where it would make a difference: Vision + Fusion. This represents mature engineering by investing based on evidence, not on what's flashy.

### Domain Shift of Vision Model

The vision model was fine-tuned on the in-house elder dataset, with the BEiT backbone frozen and only the classification head trained.

**Training Configuration:**
- Backbone: Frozen
- Trained: Classification head only
- Optimizer: AdamW
- Learning Rate: 1e-4
- Epochs: 5
- Batch Size: 8

#### FER-2013 Performance

| Metric | Baseline | Fine-Tuned | Change |
|--------|----------|-----------|--------|
| Accuracy | 65.5% | 58.1% | ▼ -7.4 |
| Happy Recall | 84% | 96% | ▲ +12 |
| Neutral Recall | 79% | 76% | ▼ -3 |
| Sad Recall | 65% | 37% | ▼ -28 |

#### Elder Dataset Performance

| Metric | Baseline | Fine-Tuned | Change |
|--------|----------|-----------|--------|
| Accuracy | 42.9% | 46.4% | ▲ +3.5 |
| Happy Recall | 0% | 60% | ▲ +60 |
| Neutral Recall | 44% | 44% | → 0 |
| Anger Recall | 100% | 100% | → 0 |

**Trade-off Analysis:** Our model targets elderly individuals, so FER-2013 regression is off target. This is an intentional trade-off in favor of the production domain.

### Confidence-Based Dynamic Weight Fusion

Each modality produces a confidence score. Low-confidence channels receive less weight dynamically. No learning is involved, and weights are derived from domain knowledge.

| What Changed | Limitations |
|--------------|-------------|
| Weights are no longer static | Confidence scores were hand-crafted, not learned |
| Each modality's confidence gates its contribution | No gating network, no backpropagation through fusion |
| Noisy audio receives lower weight automatically | Still brittle under simultaneous multi-modal noise |
| Vision and text compensate when audio degrades | Led us to: Mixture of Experts |

### Mixture of Experts (MoE)

Mixture of Experts is an architecture where multiple specialized models (experts) each process the same input, and a gating network decides how much to trust each one. Not every expert is equally reliable for every input; the gating network learns this during training.

#### The Three Components

| Component | Description |
|-----------|-------------|
| **The Experts** | Vision model → Expert 1, Audio model → Expert 2, Text model → Expert 3. Each produces its own emotion probability distribution |
| **The Gating Network** | A learned function asking "Given this input, how much should I trust each expert's output?" Outputs a weight for each expert. Trained with Cross-Entropy Loss |
| **The Output** | Weighted combination of all experts. Noisy audio → less weight; Clear face → more weight. No manual thresholds, no hand-crafted rules |

#### Problem with Confidence-Based Fusion

Confidence scores were hand-crafted and the fusion layer had no learnable parameters.

#### Solution with MoE

A gating network learns which modality to trust for each input, dynamically, during training.

#### Quantitative Comparison

| Metric | CENG 407 | Confidence-Based | MoE |
|--------|----------|-----------------|-----|
| Peak Probability | 0.508 | 0.53 | 0.581 |
| Audio Weight | 0.061 | 0.05 | 0.032 |
| Shannon Entropy | — | 1.5 | 1.21 |
| Fusion Type | Static | Hand-crafted | Learned Gating |

#### Key Observations

| Observation | Detail |
|-------------|--------|
| **Gating Suppressed Noisy Audio** | Audio weight: 0.061 → 0.032. The gating network identified audio as unreliable and redistributed trust to vision and text |
| **Probability Sharpening** | Peak probability: 50.8% → 58.1%. The system became more decisive with less probability mass on wrong classes |
| **Lower Entropy = More Confident** | Shannon Entropy: ~1.5 → 1.21. Fewer uncertain predictions and sharper emotion detection overall |

### Summary of Multimodal Development

The evolution of fusion architecture progressed through three distinct stages.

#### Stage 1: Static Weighted Late Fusion (Baseline 407)

- Fixed weights (w_v=0.4, w_a=0.3, w_t=0.3)
- Fixed weighted average
- Sensitive to noise

#### Stage 2: Confidence-Based Dynamic Weighted Late Fusion

- Confidence score analysis (analyzes the data reliability from three inputs)
- Example: w_noise=0.05, w_clean=0.75
- Weighted average with real-time noise attenuation

#### Stage 3: Mixture of Experts (MoE) Gating Architecture (Design II 408)

- Expert models with dynamic weights
- Gating network with learned parameters
- Multimodal fusion layer with learned parameters
- Fusion loss (Cross-Entropy)
- Result: Learned interactions with maximum certainty and probability sharpening

#### Dataset & Models Summary

| Modality | Action Taken |
|----------|-------------|
| **Vision Model** | Created a dataset by visiting nursing homes. Fine-tuned the model with our own dataset, producing a domain shift for the target individuals |
| **Audio Model** | Replaced with a 4-emotion model to improve sensitivity for the Turkish language. Outputs mapped to the Ekman+Neutral taxonomy to maintain architectural consistency |
| **Text Model** | The initial model is retained due to its stable and satisfactory performance |

---

## Technology Stack

| Category | Technologies |
|----------|-------------|
| **Backend** | Java, Spring Boot 3.5.6 |
| **Mobile** | Flutter |
| **Cloud** | Microsoft Azure, AWS |
| **AI/ML** | Python, PyTorch, OpenCV |
| **LLM Service** | FastAPI, Ollama (Turkish-Gemma-9b-v0.1) |

---

## Demo

A live demonstration of the integrated Helma AI system was presented, showcasing:
- Real-time multimodal emotion analysis
- Voice-based check-in conversation in Turkish
- Role-based mobile interfaces for Elder, Family, and Caregiver users
- End-to-end pipeline from mobile capture through MoE fusion to structured emotion output

---

## Summary: What Did We Solve?

We built an AI-powered care companion that reduces loneliness, monitors emotional well-being, and keeps families informed through natural conversation.

### Four Core Components

1. **Flutter Mobile App**
2. **Spring Boot Backend**
3. **Multimodal AI Service**
4. **LLM Reasoning Service**

### Key Outcomes

| Outcome | Description |
|---------|-------------|
| **AI Companion for Elders** | Daily voice check-ins with natural Turkish conversation so no elder feels alone |
| **Emotion & Wellness Tracking** | Mood, sleep, hydration, and activity automatically detected via multimodal AI |
| **Family Peace of Mind** | Structured emotional trend reports and real-time health dashboards for loved ones |

---

## Project Website

**[https://helma-ai.com/](https://helma-ai.com/)**

---

[← Back to Wiki Home](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-Helma-AI-HealthMate-AI-Powered-Elderly-Care-Assistant/wiki)
