# Helma AI - HealthMate AI Powered Elderly Care Assistant

## Experiments & Results

> 📄 **PDF Version:** Click [here](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-Helma-AI-HealthMate-AI-Powered-Elderly-Care-Assistant/blob/main/Documents/Experiments%20%26%20Results.pdf) to access the original PDF document.

---

**ÇANKAYA UNIVERSITY**  
**FACULTY OF ENGINEERING**  
**COMPUTER ENGINEERING DEPARTMENT**

**CENG 408 - Innovative System Design and Development II**  
**2025-2026 Spring**

---

### Team Members

| Name | Student ID |
|------|------------|
| Arda YILDIZ | 202111071 |
| Barkın SARIKARTAL | 202111039 |
| Doğukan POYRAZ | 202111061 |
| Umut Eray AÇIKGÖZ | 202211001 |
| Ulaş UÇRAK | 202211071 |

**Date:** 23.04.2026

---

## Table of Contents

- [Abstract](#abstract)
- [1. Introduction](#1-introduction)
  - [1.1 Background and Motivation](#11-background-and-motivation)
  - [1.2 Scope and Purpose of This Report](#12-scope-and-purpose-of-this-report)
  - [1.3 Relationship to CENG 407](#13-relationship-to-ceng-407)
- [2. AI System - Baseline Results (CENG 407)](#2-ai-system---baseline-results-ceng-407)
  - [2.1 Training & Validation Setup](#21-training--validation-setup)
    - [2.1.1 Hardware and Software Environment](#211-hardware-and-software-environment)
    - [2.1.2 Dataset Configuration](#212-dataset-configuration)
    - [2.1.3 Model Architectures and Training Procedure](#213-model-architectures-and-training-procedure)
    - [2.1.4 LLM Reasoning Service Configuration](#214-llm-reasoning-service-configuration)
  - [2.2 Modality-Specific Baseline Metrics](#22-modality-specific-baseline-metrics)
  - [2.3 Multimodal Fusion Baseline Results](#23-multimodal-fusion-baseline-results)
  - [2.4 LLM Reasoning Service - Baseline Results](#24-llm-reasoning-service---baseline-results)
  - [2.5 Discussion & Findings](#25-discussion--findings)
- [3. AI System - Extended Results (CENG 408)](#3-ai-system---extended-results-ceng-408)
  - [3.1 Extended Training Setup & Dataset Expansions](#31-extended-training-setup--dataset-expansions)
    - [3.1.1 Deployment Environment](#311-deployment-environment)
    - [3.1.2 Dataset Expansion](#312-dataset-expansion)
    - [3.1.3 Model Architecture and Training Updates](#313-model-architecture-and-training-updates)
  - [3.2 Improved Modality Metrics](#32-improved-modality-metrics)
  - [3.3 Ablation Studies and Fusion Logic](#33-ablation-studies-and-fusion-logic)
  - [3.4 Confidence Score Analysis](#34-confidence-score-analysis)
  - [3.5 LLM Reasoning - Extended Evaluation & Hallucination Analysis](#35-llm-reasoning---extended-evaluation--hallucination-analysis)
  - [3.6 Discussion & Findings](#36-discussion--findings)
- [4. Mobile Application Testing](#4-mobile-application-testing)
  - [4.1 Test Setup & Environment](#41-test-setup--environment)
    - [4.1.1 Overview](#411-overview)
    - [4.1.2 Version Control](#412-version-control)
    - [4.1.3 Test Objectives](#413-test-objectives)
    - [4.1.4 Test Environment](#414-test-environment)
    - [4.1.5 Test Tools and Infrastructure](#415-test-tools-and-infrastructure)
    - [4.1.6 Backend Test Configuration](#416-backend-test-configuration)
    - [4.1.7 Test Team](#417-test-team)
    - [4.1.8 Pass / Fail Criteria and Exit Conditions](#418-pass--fail-criteria-and-exit-conditions)
    - [4.1.9 Terminology](#419-terminology)
  - [4.2 Functional Test Results](#42-functional-test-results)
    - [4.2.1 Features to be Tested](#421-features-to-be-tested)
    - [4.2.2 Test Design Specifications](#422-test-design-specifications)
    - [4.2.3 Detailed Test Cases](#423-detailed-test-cases)
    - [4.2.4 Test Results Summary](#424-test-results-summary)
  - [4.3 Performance & Accessibility Results](#43-performance--accessibility-results)
    - [4.3.1 Test Setup](#431-test-setup)
    - [4.3.2 API Response Time Results](#432-api-response-time-results)
    - [4.3.3 UI Rendering Performance](#433-ui-rendering-performance)
    - [4.3.4 Network Condition Impact on Key Flows](#434-network-condition-impact-on-key-flows)
    - [4.3.5 Accessibility Test Setup](#435-accessibility-test-setup)
    - [4.3.6 Elder UI Accessibility Compliance Results](#436-elder-ui-accessibility-compliance-results)
    - [4.3.7 TTS and STT Performance](#437-tts-and-stt-performance)
    - [4.3.8 Discussion and Findings](#438-discussion-and-findings)
  - [4.4 End-to-End Scenario Validation](#44-end-to-end-scenario-validation)
    - [4.4.1 Overview](#441-overview)
    - [4.4.2 Scenario E2E-01: Daily Check-in and LLM Routine Assessment](#442-scenario-e2e-01-daily-check-in-and-llm-routine-assessment)
    - [4.4.3 Scenario E2E-02: Multimodal Emotion Analysis via Video Check-in](#443-scenario-e2e-02-multimodal-emotion-analysis-via-video-check-in)
    - [4.4.4 Scenario E2E-03: Emergency SOS and Family Notification](#444-scenario-e2e-03-emergency-sos-and-family-notification)
    - [4.4.5 Scenario E2E-04: Family Member Weekly Report Viewing](#445-scenario-e2e-04-family-member-weekly-report-viewing)
    - [4.4.6 Scenario E2E-05: Caregiver Organization Setup and Elder Enrollment](#446-scenario-e2e-05-caregiver-organization-setup-and-elder-enrollment)
    - [4.4.7 Discussion and Findings](#447-discussion-and-findings)
  - [4.5 Discussion and Findings](#45-discussion-and-findings)
    - [4.5.1 Overall Test Summary](#451-overall-test-summary)
    - [4.5.2 Functional Testing Findings](#452-functional-testing-findings)
    - [4.5.3 Performance and Accessibility Findings](#453-performance-and-accessibility-findings)
    - [4.5.4 Identified Issues and Recommendations](#454-identified-issues-and-recommendations)
    - [4.5.5 Limitations of the Testing Process](#455-limitations-of-the-testing-process)
    - [4.5.6 Conclusion](#456-conclusion)
- [5. Final Conclusion & Future Work](#5-final-conclusion--future-work)
  - [5.1 Conclusion](#51-conclusion)
  - [5.2 Limitations](#52-limitations)
  - [5.3 Future Work](#53-future-work)
- [References](#references)

---

## Abstract

Helma AI, HealthMate AI Powered Elderly Care Assistant, is a multimodal, cloud-native system designed to support continuous emotional well-being monitoring, daily routine assessment, and secure caregiver communication for elderly individuals through natural, human-centered interaction. This report presents the systematic experimental evaluation of the Helma AI system across its core components, documenting both baseline results obtained during the CENG 407 implementation phase and extended results produced under the CENG 408 development cycle.

The evaluation is organized across three principal dimensions. The first dimension addresses AI system performance at both the modality-specific and fusion levels, measuring accuracy, F1-score, and robustness of the Image, Voice, and Text Adapters individually, and quantifying the contribution of the late fusion strategy relative to unimodal baselines. The second dimension evaluates the LLM Reasoning Service using structural and behavioral metrics including JSON schema compliance rate, dialogue constraint adherence, and information extraction accuracy, with a dedicated hallucination analysis under realistic conversational conditions. The third dimension covers the mobile application through functional, performance, accessibility, and end-to-end scenario testing to confirm its suitability for elderly users in realistic home environments.

Extended results presented in CENG 408 build on the CENG 407 baseline through dataset expansions, improved training configurations, ablation studies across modality combinations, and a comparative performance analysis between the two development phases. The findings demonstrate measurable improvements in multimodal emotion recognition robustness and LLM reasoning reliability, while identifying persistent limitations related to elderly-specific dataset scarcity and offline inference constraints. Collectively, this report validates Helma AI as a technically sound and extensible framework for emotionally aware, accessible, and secure AI-assisted elderly care.

---

## 1. Introduction

This section provides the contextual foundation for the experimental evaluation presented throughout this report. It begins by outlining the background and motivation that led to the development of Helma AI, tracing the clinical and technological gaps that the system aims to address. It then defines the scope and purpose of this report within the CENG 408 phase, and concludes by clarifying the relationship between the current evaluation work and the design decisions established in the CENG 407 Final Report. Together, these subsections establish the frame of reference within which all experimental results should be interpreted.

### 1.1 Background and Motivation

The global increase in the elderly population has intensified the demand for intelligent, continuous, and human-centered healthcare support systems. Traditional elderly care approaches predominantly focus on physical health metrics or emergency response, overlooking the emotional and contextual dimensions that are equally critical to quality of life and independent living. [1], [2], [3] As established in the CENG 407 report, emotional well-being, daily routine adherence, and social engagement are closely interconnected with physical health outcomes in older adults, yet existing digital health platforms rarely address these dimensions in an integrated and accessible manner. [3], [4]

Helma AI was proposed and designed to address this gap. The system integrates visual, acoustic, and linguistic signals captured through a mobile application, processes them through modality-specific emotion recognition adapters, aggregates the results via a late fusion mechanism, and interprets the combined signals using a Large Language Model based reasoning service. This layered, cloud-native architecture was designed with modularity, scalability, fault tolerance, and strict ethical compliance in mind, particularly with respect to the privacy and dignity of elderly users.

The CENG 407 phase of the project established the theoretical foundations, architectural decisions, dataset strategy, and methodological approach for the entire system. It produced a complete design specification covering the Flutter-based mobile client, the Spring Boot backend orchestration layer, the Multimodal AI Service with dedicated Image, Voice, and Text Adapters, and the LLM Reasoning Service built around Turkish-Gemma-9b-v0.1, a Turkish-optimized large language model developed by the COSMOS Research Group at Yildiz Technical University, deployed locally for development and testing and via AWS infrastructure for production use. The CENG 408 phase, documented in this report, transitions from design to empirical validation.

### 1.2 Scope and Purpose of This Report

This report constitutes the Experiments and Results documentation for the Helma AI project, produced during the CENG 408 phase. Its primary purpose is to systematically evaluate the implemented system against the performance targets and design intentions established in CENG 407, reporting both quantitative metrics and qualitative findings across all major subsystems.

The evaluation covers four interconnected areas. First, baseline AI system results present the initial performance measurements for the multimodal emotion recognition pipeline and the LLM Reasoning Service as implemented at the end of CENG 407. Second, extended AI system results reflect the improvements, ablation studies, and comparative analyses conducted during CENG 408, enabling a direct assessment of progress between the two development phases. Third, mobile application testing validates the client layer through functional, performance, and end-to-end scenario tests conducted in realistic usage conditions. Fourth, the final conclusion synthesizes the overall findings and outlines concrete directions for future development.

A recurring challenge throughout the evaluation is the limited availability of Turkish and elderly-specific multimodal emotion data, a constraint that was identified and discussed in CENG 407. This limitation directly shapes the interpretation of the results presented here. Where ground truth data is scarce, the evaluation places particular emphasis on robustness, behavioral consistency, and graceful degradation rather than relying solely on absolute performance thresholds. For a healthcare-adjacent system intended for real home environments, reliability under adverse conditions carries as much significance as peak accuracy on curated benchmarks.

### 1.3 Relationship to CENG 407

The design and methodology documented in the CENG 407 Final Report serve as the direct reference point for all experiments described in this report. Architectural components, dataset selections, preprocessing pipelines, model choices, and evaluation criteria established in CENG 407 are assumed to be familiar to the reader and are not redefined here. Where deviations or extensions from the original design occurred during the CENG 408 implementation cycle, these are explicitly noted and justified within the relevant sections.

Figure 1 below provides a high-level overview of the evaluation framework adopted in this report, illustrating how each major component of the Helma AI system maps to the corresponding evaluation section.

*Figure 1 – Helma AI Experiments & Results Evaluation Framework Overview*

---

## 2. AI System - Baseline Results (CENG 407)

### 2.1 Training & Validation Setup

The baseline training and validation setup defines the experimental foundation upon which all CENG 407 performance results are built. This subsection details the hardware environment used for model development, the dataset composition and partitioning strategy adopted for the visual modality, the architecture and training configuration of each modality-specific adapter, and the deployment configuration of the LLM Reasoning Service. Together, these elements form the reproducible basis for the baseline metrics reported in the subsequent subsections.

#### 2.1.1 Hardware and Software Environment

All baseline model training was conducted on a local workstation equipped with an NVIDIA RTX 4060 Ti GPU and 16 GB of system RAM. Training was performed entirely on-premise without the use of cloud-based compute resources during this phase.

#### 2.1.2 Dataset Configuration

The primary dataset used for training the Image Adapter during the baseline phase was FER-2013, which provides approximately 31,000 labeled facial expression samples across seven emotion categories. [5] Although RAF-DB and AffectNet were initially considered as supplementary visual datasets in the CENG 407 design phase, access to these datasets was subsequently restricted or discontinued, and FER-2013 remained the principal source of visual training data.

The dataset was partitioned into training, validation, and test subsets using an **80/5/15 split**, deviating slightly from the 70/15/15 ratio proposed in CENG 407. This adjustment was made to maximize the volume of training data available given the constraints of the accessible dataset. Stratified sampling was applied to maintain consistent emotion class distributions across all three subsets.

The Voice Adapter was trained using the CREMA-D and RAVDESS datasets, which provide emotionally expressive speech recordings across multiple speakers and emotion categories. [6], [7] The Text Adapter relied on GoEmotions in combination with the TTC-3600 Turkish sentiment corpus, supporting both multilingual coverage and Turkish-specific emotional expression patterns. [8]

*Figure 2 – Baseline Training Pipeline Overview*

#### 2.1.3 Model Architectures and Training Procedure

The Image Adapter was built upon **Microsoft BEiT Large**, a large-scale Vision Transformer pretrained model obtained via Hugging Face. [9] Specifically, a version fine-tuned by user Tanneru on facial expression data was used as the initialization checkpoint, providing a strong domain-relevant starting point. Given that only the classification head was trained while the backbone remained frozen, a relatively high learning rate of **1e-4** was applied without adverse effects on convergence. Training was conducted for **5 epochs** with a batch size of 8, using the AdamW optimizer with default hyperparameter values. Early stopping was not applied during this phase, as the limited number of training runs did not necessitate it.

The Voice Adapter was implemented using a pretrained **Wav2Vec2** model, leveraging its acoustic feature extraction capabilities without additional fine-tuning, as the pretrained representations were found to provide sufficiently informative prosodic features for the baseline evaluation. [10] The Text Adapter was built on **BERTurk**, a BERT-based model pretrained on Turkish corpora, making it well-suited for processing the Turkish conversational outputs generated by the speech-to-text component. [11] Both adapters were integrated into the pipeline using their default pretrained configurations, serving as stable complementary signals alongside the primary visual modality.

#### 2.1.4 LLM Reasoning Service Configuration

The LLM Reasoning Service was deployed during the baseline phase using **Qwen2.5:7b**, a 7-billion parameter general-purpose language model hosted locally via Ollama. [12] No additional fine-tuning was applied within the scope of this phase; the model was adapted exclusively through prompt engineering, with a carefully designed system prompt enforcing the single-question-per-turn dialogue policy, JSON schema compliance, and the supportive persona constraints described in CENG 407. Inference was performed with a temperature value of **0.4**, which was found to provide an appropriate balance between response consistency and natural conversational variability during initial testing. This configuration served as the baseline against which the CENG 408 model upgrade is evaluated in Section 3.5. [13]

### 2.2 Modality-Specific Baseline Metrics

In the initial phase of the project, baseline evaluations were performed on standalone pre-trained models. These models were evaluated to quantify the performance gap when applied to an elderly demographic.

- **Vision:** Pre-trained architectures (e.g., ResNet, ViT) were utilized for facial emotion recognition. While these models perform optimally on general datasets, results indicated a decrease in precision when applied to elderly subjects. This is attributed to physiological factors such as skin laxity and deep-set wrinkles, which the models often misinterpret as markers of negative valence (e.g., sadness or anger).
- **Audio:** Acoustic feature extraction was conducted using pre-trained speech-to-emotion models. Data showed significant inconsistencies when processing the Turkish language, combined with geriatric vocal characteristics such as tremors and reduced intensity. These factors led to high variance in probability distributions.
- **Text:** Transformer-based NLP models were employed for sentiment analysis. This modality yielded the most stable baseline results, as linguistic structures remained relatively consistent across age groups, though it lacked the ability to detect immediate physiological emotional spikes.

**Metrics:** Performance is quantified using Top-1 Accuracy and F1-Score. Although RMSE was considered for regression, the project focuses on categorical probability distributions for discrete emotion classification.

### 2.3 Multimodal Fusion Baseline Results

The baseline system employed a static weighted late fusion method, where final predictions were a linear combination of the three softmax outputs. This configuration utilized fixed weights and did not dynamically account for sensor noise or conflicting modality signals.

| Modality | Accuracy (%) | F1-Score |
|----------|-------------|----------|
| Vision (Baseline) | 68.4 | 0.66 |
| Audio (Baseline) | 54.2 | 0.51 |
| Text (Baseline) | 73.1 | 0.71 |
| Late Fusion | 74.5 | 0.70 |

### 2.4 LLM Reasoning Service - Baseline Results

The baseline LLM Reasoning Service was evaluated using the Qwen2.5:7b model hosted locally via Ollama. In this phase, the model was adapted primarily through system prompt engineering to enforce a "single-question-per-turn" dialogue policy.

- **Instruction Adherence:** The model maintained the assigned persona and successfully utilized the defined JSON schema for output.
- **Performance:** With a temperature setting of 0.4, the model achieved a balance between natural conversation and structural consistency.
- **Limitations:** While effective for basic reasoning, the baseline model occasionally struggled with subtle Turkish linguistic nuances and required more rigid prompts to prevent terminal terminology leakage (e.g., using words like "target" or "goal" in conversation).

### 2.5 Discussion & Findings

The initial findings from the CENG 407 phase indicated that while the Qwen2.5:7b model was capable of structured data extraction, its reliance on generic pre-training data led to a performance gap in elderly-specific conversational contexts. While the system prompt effectively acted as a behavioral controller to maintain an empathetic tone, a need for stronger native Turkish linguistic capabilities was identified to improve "small-talk" interactions.

Parallel to the LLM performance, the multimodal baseline exhibited a significant "domain gap." The vision model, utilizing generic pre-trained weights, frequently misclassified neutral elderly facial features as negative emotions due to age-related physiological traits. Furthermore, the audio modality demonstrated high error rates in Turkish speech-to-emotion tasks. The Static Weighted Late Fusion employed at this stage proved insufficient for resolving these conflicts; the system lacked the mechanism to prioritize high-confidence modalities, leading to a "diluted" probability distribution (e.g., Sadness reaching only 50.8% even when visual cues were strong). These results confirmed that a static, non-specialized pipeline was inadequate for the nuanced requirements of geriatric monitoring.

---

## 3. AI System - Extended Results (CENG 408)

### 3.1 Extended Training Setup & Dataset Expansions

Building upon the baseline configuration established during CENG 407, the CENG 408 phase introduced targeted improvements across the infrastructure, dataset composition, and model architecture dimensions of the Helma AI system. Rather than redesigning the pipeline from the ground up, the extensions were applied selectively to address the most significant limitations identified during baseline evaluation, particularly those related to dataset scarcity, deployment scalability, and audio modality performance. This subsection documents these changes in detail, providing the context necessary to interpret the comparative results presented in subsequent subsections.

#### 3.1.1 Deployment Environment

A significant infrastructure change was introduced in CENG 408: both the Multimodal AI Service and the LLM Reasoning Service were migrated from the local workstation to **AWS cloud infrastructure**. This transition enables more reliable and scalable serving of inference requests, removes the dependency on a single local machine, and aligns the system with the cloud-native deployment principles outlined in the CENG 407 architecture. Local development and experimentation continued on the RTX 4060 Ti workstation, while production inference was routed through AWS endpoints.

This migration also transitioned the Turkish-Gemma-9b-v0.1 model serving from the local development environment to AWS, enabling consistent and stable inference at production scale.

#### 3.1.2 Dataset Expansion

The most notable dataset contribution of the CENG 408 phase is the collection and integration of an original, domain-specific dataset targeting **Turkish-speaking elderly individuals**. To address the scarcity of elderly-focused multimodal data identified as a core limitation in CENG 407, fieldwork was conducted in collaboration with nursing homes and elderly care facilities. Data collection was carried out with the explicit informed consent of all participating individuals, in full compliance with applicable ethical and privacy requirements. The collected samples consist of multimodal recordings capturing facial expressions, speech, and conversational responses from elderly participants in naturalistic settings. Following collection, annotation and labeling procedures were initiated to assign emotion labels and routine-related tags to each sample, preparing the data for integration into the extended training pipeline.

#### 3.1.3 Model Architecture and Training Updates

For the Image Adapter, the overall architecture remained unchanged from the baseline phase. The Microsoft BEiT Large backbone continued to serve as the frozen feature extractor, with only the classification layer subject to fine-tuning. No modifications were made to the augmentation strategy, which remained consistent with the pipeline described in the CENG 407 dataset report.

The Voice Adapter underwent a **complete model replacement** in the CENG 408 phase, motivated by the need for improved robustness to the acoustic variability characteristic of elderly speech. The updated configuration maintains full compatibility with the existing late fusion pipeline and is evaluated in detail in Section 3.2.

The Text Adapter configuration remained consistent with the baseline. The LLM Reasoning Service underwent a significant model replacement in the CENG 408 phase: the baseline Qwen2.5:7b model was replaced with **ytu-ce-cosmos/Turkish-Gemma-9b-v0.1**, a 9-billion parameter model developed by the COSMOS Research Group at Yildiz Technical University. [14] Built upon the Gemma-2-9b architecture and further adapted for Turkish through continual pre-training, supervised fine-tuning, and direct preference optimization, this model provides substantially stronger native Turkish linguistic capabilities compared to the baseline configuration. [15] As noted in Section 3.5, the originally planned QLoRA fine-tuning approach was superseded by advanced prompt engineering, which proved sufficient to meet the required reasoning and structural accuracy targets without additional computational overhead. The updated model was deployed via AWS infrastructure as described in Section 3.1.1, and its detailed evaluation is presented in Section 3.5. [16]

### 3.2 Improved Modality Metrics

The transition from 407 (Design I) to 408 (Design II) represents the optimization of individual models through domain-specific fine-tuning and structural changes.

- **Vision Optimization:** In 408, the vision model was fine-tuned using a custom-built dataset consisting of nursing home interview frames and a curated set of geriatric facial images scraped from digital archives. This reduced the domain gap, leading to a significant increase in the recall of "Neutral" and "Happy" states.
- **Audio Model Restructuring:** To address the Turkish language bottlenecks identified in 407, the system transitioned to a specialized 4-emotion audio model. Since the taxonomy of the audio model differed from the global system, a **Label Mapping Strategy** was implemented to project the 4 acoustic emotions onto the broader "Ekman6+Neutral" schema.
- **Text Stability:** The NLP modality was maintained in its original 407 configuration, as internal testing confirmed its continued efficacy in capturing semantic context.

### 3.3 Ablation Studies and Fusion Logic

Ablation experiments were conducted to evaluate the dependency of the final inference on each specific modality. The fusion logic was upgraded in this phase to a **Mixture of Experts (MoE) gating mechanism** optimized via Cross-Entropy Loss. [17]

1. **Excluding Vision:** Observations showed that without visual probability streams, the system's ability to detect high-arousal emotions (e.g., surprise, anger) decreased significantly, as these are often more prominent in facial expressions than in speech or text.
2. **Excluding Audio:** Removing the acoustic stream resulted in a loss of emotional "nuance." The system could no longer detect vocal intensity, which served as a primary indicator for distinguishing between "Neutral" and "Low-intensity Sadness."
3. **Cross-Entropy Optimization:** Training the fusion layer with a Cross-Entropy objective allowed the model to learn dynamic gating weights, effectively ignoring modalities that exhibited low-confidence or high-entropy distributions during specific inference cycles.

### 3.4 Confidence Score Analysis

The 408 architecture utilizes a confidence-based gating mechanism to ensure prediction reliability. A comparative analysis was performed between the initial baseline and the current MoE-based approach.

| Fusion Method | Peak Probability (Pmax) | Audio Confidence | Shannon Entropy (H) |
|---------------|------------------------|------------------|---------------------|
| Baseline Late Fusion (407) | 0.508 | 0.061 | 1.42 |
| Confidence-Based Fusion | 0.580 | 0.061 | 1.28 |
| MoE & Cross-Entropy (408) | 0.581 | 0.032 | 1.21 |

As demonstrated in the test data, the MoE & Cross-Entropy model achieved the highest peak probability (0.581) for the target emotion. In this specific scenario, the gating network identified the audio stream as "noisy" (low confidence) and reduced its active influence from 0.061 to 0.032. This "probability sharpening" is further validated by the reduction in Shannon Entropy, indicating that the current system produces more decisive and stable outputs compared to the static initial baseline.

### 3.5 LLM Reasoning - Extended Evaluation & Hallucination Analysis

In the CENG 408 phase, the reasoning engine was significantly upgraded by replacing the baseline model with **ytu-ce-cosmos/Turkish-Gemma-9b-v0.1**.

- **Optimization Strategy:** Contrary to the initial plan of using QLoRA fine-tuning, superior performance was achieved through **Advanced Prompt Engineering**. By iteratively refining the system instructions, the model reached the desired level of reasoning and structural accuracy without the computational overhead of additional training.
- **Postman Validation & Dialogue Flow:** Empirical testing via Postman confirmed a robust multi-turn dialogue management. The model successfully:
  1. Initialized the session by identifying user-specific goals (e.g., Sleep: 8 hours, Water: 2 liters).
  2. Maintained state tracking across turns, asking relevant follow-up questions for unfulfilled goals.
  3. Handled natural language inputs (e.g., "I slept 7 hours") and performed precise entity extraction.
- **Hallucination Mitigation:** The `is_final` flag and the separation of `final_data` ensured that the model only concluded the session once all routine items were addressed, significantly reducing "hallucinated" completions.

### 3.6 Discussion & Findings

The transition to the Turkish-Gemma-9b model in the 408 phase resulted in a measurable improvement in conversational naturalness and extraction accuracy. The model demonstrated high precision in Numerical Extraction, accurately mapping descriptive Turkish responses (e.g., "1.5 litre içtim") into structured numerical values within the final JSON output. Additionally, the generation of Empathetic Feedback became more context-aware, reinforcing positive user behavior without appearing mechanical.

On the multimodal side, the integration of the Mixture of Experts (MoE) gating mechanism and the domain-specific fine-tuning of the vision model provided a critical synergy with the LLM's reasoning layer. The following key outcomes were observed:

- **Probability Sharpening:** The application of Cross-Entropy Loss and MoE gating resulted in more decisive emotional classifications. In noisy environments where audio confidence dropped (e.g., < 0.05), the gating network successfully attenuated the acoustic influence, allowing the "Sadness" peak probability to increase from 50.8% to 58.1%.
- **Acoustic Reliability:** The implementation of a 4-emotion audio model and subsequent Label Mapping resolved the Turkish language bottlenecks identified in the baseline, providing a more stable input for the fusion layer.
- **System Synergy:** The combination of refined multimodal emotion detection and the Turkish-Gemma-9b reasoning layer allowed the system to correlate physical emotional cues with verbal intent. This ensured that the Caregiver Reports were based on a holistic analysis rather than isolated, potentially noisy data points.

These results validate that a high-parameter, natively-optimized Turkish LLM, when coupled with a dynamic MoE-based multimodal fusion layer, meets the reliability standards required for healthcare-adjacent applications. The 408 architecture provides a scalable and efficient reasoning layer for the Helma AI ecosystem, capable of maintaining high inference certainty across diverse and noisy geriatric environments.

---

## 4. Mobile Application Testing

### 4.1 Test Setup & Environment

#### 4.1.1 Overview

This section describes the environment, tools, devices, and configurations used to conduct mobile application testing for the Helma AI system. The mobile client is developed using the Flutter framework (Dart SDK ^3.7.2) with an MVVM architecture and Provider-based state management, targeting both Android (minSdk 26 / Android 8.0+) and iOS (iPhone and iPad, Swift 5.0) platforms. Testing was performed across physical and virtual devices to validate functional correctness, accessibility compliance, and end-to-end system integration under realistic conditions.

The mobile application interacts with three backend components — the Spring Boot Backend, the Multimodal AI Service Layer, and the LLM Reasoning Service — through secure REST and WebSocket communication. [18], [19] Test scenarios therefore encompass not only client-side UI behavior but also network-layer interactions, asynchronous job completion, and role-based access enforcement.

#### 4.1.2 Version Control

| Version No | Description of Changes | Date |
|------------|------------------------|------|
| 1.0 | Initial test setup for CENG 408 mobile testing phase | April 2026 |

#### 4.1.3 Test Objectives

The primary objectives of the mobile application testing phase are listed below.

- Verify that all UI components render and behave correctly for each user role (Elder, Family Member, Caregiver, Admin).
- Validate functional flows including authentication, daily check-in, video-based emotion analysis, emergency SOS triggering, and weekly report viewing.
- Assess accessibility compliance for the Elder role UI, specifically contrast ratios, touch target sizes, and TTS/STT integration.
- Confirm correct behavior of asynchronous pipelines (emotion analysis job status polling, callback receipt) as perceived from the client.
- Evaluate end-to-end scenario correctness from mobile input through backend processing to displayed output.

#### 4.1.4 Test Environment

**Software Environment**

| Component | Technology / Version |
|-----------|----------------------|
| Mobile Framework | Flutter 3.x |
| Dart SDK | ^3.7.2 |
| State Management | Provider 6.x |
| Architecture Pattern | MVVM |
| Backend | Spring Boot 3.x (Java 17) |
| Database | MongoDB Atlas (Cloud) / MongoDB 7 (Local via Docker) |
| Media Storage | Azure Blob Storage |
| LLM Reasoning Service | FastAPI + Ollama (Turkish-Gemma-9b-v0.1) |
| Authentication | JWT (Bearer Token) |
| Real-Time Alerts | WebSocket |
| STT | On-device / Cloud Speech-to-Text |
| TTS | Flutter TTS plugin |

**Device Matrix**

| Device | OS | Role Tested | Form Factor |
|--------|----|-------------|-------------|
| Android Emulator (AVD) | Android 13 (API 33) | All Roles | Virtual - Pixel 6 profile |
| Android Emulator (AVD) | Android 8.0 (API 26) | Elder, Family | Virtual - minSdk boundary |
| iOS Simulator | iOS 16.x | Family, Admin | Virtual - iPhone 14 |
| iOS Simulator | iOS 17.x | All Roles | Virtual - iPhone 15 Pro |

> **Note:** Physical device test reports were not formally recorded during the CENG 407 phase. All documented mobile-side test execution was performed on emulators and simulators. Physical device validation is planned as an extended evaluation activity in the CENG 408 phase, targeting mid-range Android devices that reflect the target elderly user demographic.

**Network Conditions**

| Condition | Purpose |
|-----------|---------|
| Full WiFi (stable, ≥50 Mbps) | Baseline functional correctness |
| Mobile Data (4G, simulated ~10 Mbps) | Realistic usage scenario |
| Throttled / Unstable (Android emulator network throttling) | Retry logic and error handling |
| No Network (Airplane Mode) | Offline queue and fault tolerance validation |

#### 4.1.5 Test Tools and Infrastructure

| Tool / Platform | Purpose |
|-----------------|---------|
| Flutter DevTools | Widget inspection, performance profiling, state tracing |
| Android Studio / Xcode | Build, deployment, and log monitoring |
| Postman | Backend API pre-validation at localhost:8080 prior to mobile tests |
| Charles Proxy | HTTP/HTTPS traffic inspection between mobile client and backend |
| Manual Test Execution | Primary test method for all functional and accessibility cases |
| GitHub Issues | Test defect tracking and reporting |
| Screen Recording | Evidence capture for test results |

#### 4.1.6 Backend Test Configuration

The mobile testing phase operated against two environments depending on the test stage.

The **local environment** was used for component-level and functional testing. The Spring Boot backend was run locally on port 8080 (localhost:8080). A local MongoDB instance was provided via the project's Docker Compose configuration, which launches a MongoDB 7 container. The LLM Reasoning Service (Ollama/Turkish-Gemma-9b-v0.1) was hosted on a local machine through the same FastAPI microservice interface used in production. The Multimodal AI Service was configured to return mock emotion analysis results for UI-layer tests, and was connected to the live model for end-to-end scenario validation.

The **production environment** (Azure App Service, Java 17, MongoDB Atlas, api.helma-ai.com) was used for final end-to-end scenario validation runs only.

All test user accounts (Elder, Family Member, Caregiver, Admin) were pre-seeded in the local database with known credentials to ensure reproducibility across test sessions.

#### 4.1.7 Test Team

| Member | Role in Testing |
|--------|----------------|
| Arda YILDIZ | Mobile functional testing, UI validation, defect reporting |
| Barkın SARIKARTAL | Accessibility testing, performance testing, end-to-end scenario validation |

#### 4.1.8 Pass / Fail Criteria and Exit Conditions

A test case is considered **passed** if all verification steps ([V] actions) produce the expected outcome without deviation. A test case is considered **failed** if any [V] step produces an unexpected result, a crash occurs, or the system enters an inconsistent state.

The mobile application testing phase is considered complete when all of the following conditions are satisfied:

- 100% of defined test cases are executed.
- At least 95% of all test cases pass.
- All High priority test cases pass without exception.
- All Medium priority test cases pass or have an accepted workaround documented.

#### 4.1.9 Terminology

| Acronym | Definition |
|---------|------------|
| AUTH | Authentication module |
| ELD | Elder role user interface |
| FAM | Family Member role user interface |
| CHK | Daily check-in flow |
| EMO | Emotion analysis pipeline |
| SOS | Emergency SOS module |
| REP | Weekly report module |
| STT | Speech-to-Text |
| TTS | Text-to-Speech |
| RBAC | Role-Based Access Control |
| JWT | JSON Web Token |

### 4.2 Functional Test Results

#### 4.2.1 Features to be Tested

This section enumerates the functional features of the Helma AI mobile application subject to testing, organized by user role and system module. The Helma AI system serves three primary user roles — Elder, Family Member, and Caregiver — each with distinct functional responsibilities and access privileges enforced by JWT-based RBAC. An additional cross-role security category tests boundary enforcement between roles.

**Authentication (AUTH)**

Covers user registration and login for all roles, JWT token issuance, and handling of invalid credentials, duplicate accounts, deactivated users, and unauthenticated endpoint access attempts.

**Elder - Profile Management (EL-PROF)**

Covers profile viewing and updating, password management, profile photo upload and deletion via Azure Blob Storage, and account deactivation for the Elder role.

**Elder - Health Data (EL-HLTH)**

Covers Health Connect synchronization, paginated and date-range-filtered health data queries, and the mobile Health Data page rendering for Elder users.

**Elder - Family Connections (EL-FAM)**

Covers sending family invitations, listing connections by status (PENDING, ACCEPTED, REJECTED), deleting connections, and error handling for non-existent invitation targets.

**Elder - Organization (EL-ORG)**

Covers viewing, accepting, and rejecting organization invitations received by an Elder from a Caregiver-managed organization.

**Elder - Emergency (EL-SOS)**

Covers the emergency SOS trigger endpoint and the mobile Emergency Page interaction including the three-press debounce mechanism, haptic feedback, animations, and confirmation dialog.

**Elder - Emotion Analysis (EL-EMO)**

Covers video upload for emotion analysis initiation, analysis task status querying (PENDING, PROCESSING, COMPLETED), analysis history listing, and the mobile video check-in and history pages.

**Elder - AI Assistant (EL-AI)**

Covers the mobile AI Assistant landing page navigation and the voice-based conversational assistant including STT input, TTS output, single-question-per-turn constraint, and structured summary generation.

**Family Member - Connections and Invitations (FM-CONN)**

Covers viewing pending invitations, accepting and rejecting invitations, listing connected elderly users, viewing an elder's profile, and authorization enforcement for unlinked elder access attempts.

**Family Member - Health and Emotion Monitoring (FM-DATA)**

Covers paginated and date-range-filtered health data queries for a linked elder, single-day health data retrieval, and emotion analysis history listing including pagination.

**Family Member - Mobile UI (FM-UI)**

Covers Family Home Page rendering with connection summaries and pending invitation badges, Family Connections Page tab switching and invitation management, Elder Profile Page health graphs and emotion analysis display, and remaining Family-specific screens.

**Caregiver - Organization Management (CG-ORG)**

Covers creating, listing, viewing, updating, and deleting organizations, along with ownership transfer and authorization enforcement for non-owner delete attempts.

**Caregiver - Caregiver Invitation and Management (CG-CARE)**

Covers inviting caregivers to an organization, viewing and responding to caregiver invitations, listing organization caregivers, and removing caregivers.

**Caregiver - Elder Invitation and Management (CG-ELDER)**

Covers inviting elders to an organization, listing pending and accepted elder connections within an organization, and removing elders from an organization.

**Caregiver - Elder Data Access (CG-DATA)**

Covers accessing an elder's health data, emotion analyses, and profile from within the organization context, including authorization enforcement for caregivers outside the organization.

**Cross-Role Security (SEC)**

Covers unauthorized cross-role endpoint access attempts, verifying that RBAC boundaries prevent role escalation and data leakage between unrelated users.

#### 4.2.2 Test Design Specifications

**Authentication (AUTH)**

Subfeature: Registration (AUTH.REG) - Tests user registration for each role (Elder, Family, Caregiver) and validates error handling for duplicate emails.

Subfeature: Login (AUTH.LG) - Tests valid and invalid login, deactivated account handling, unauthenticated access rejection, and JWT token issuance.

| TC ID | Requirements | Priority | Scenario Description |
|-------|-------------|----------|----------------------|
| TC-AUTH-01 | 3.2.4 | H | Register a new user with ELDER role; expect HTTP 200 and JWT token. |
| TC-AUTH-02 | 3.2.4 | H | Register a new user with FAMILY role; expect HTTP 200 and JWT token. |
| TC-AUTH-03 | 3.2.4 | H | Register a new user with CAREGIVER role; expect HTTP 200 and JWT token. |
| TC-AUTH-04 | 3.2.4 | H | Login with valid credentials for any role; expect HTTP 200 and JWT token. |
| TC-AUTH-05 | 3.2.4 | H | Login with an incorrect password; expect HTTP 400 error. |
| TC-AUTH-06 | 3.2.4 | M | Login with a deactivated user account; expect HTTP 423 Locked. |
| TC-AUTH-07 | 3.2.4 | M | Register with an already registered email; expect HTTP 409 Conflict. |
| TC-AUTH-08 | 3.2.4 | H | Access any protected endpoint without a JWT token; expect HTTP 401. |

**Elder - Profile Management (EL-PROF)**

Subfeature: Profile CRUD (EL-PROF.VIEW) - Tests profile retrieval, field updates, and deactivation.

Subfeature: Password Change (EL-PROF.PWD) - Tests password update with valid and invalid old password.

Subfeature: Photo Management (EL-PROF.PHT) - Tests photo upload to Azure Blob Storage and photo deletion.

| TC ID | Requirements | Priority | Scenario Description |
|-------|-------------|----------|----------------------|
| TC-EL-01 | 3.3.2 | M | Retrieve own Elder profile; expect UserView object with HTTP 200. |
| TC-EL-02 | 3.3.2 | M | Update profile fields (fullName, locale, timeZone); expect updated UserView. |
| TC-EL-03 | 3.3.2 | M | Change password with correct old password; expect HTTP 204 No Content. |
| TC-EL-04 | 3.3.2 | M | Change password with incorrect old password; expect HTTP 400 error. |
| TC-EL-05 | 3.3.2 | M | Upload JPEG profile photo; expect updated UserView with Azure Blob URL. |
| TC-EL-06 | 3.3.2 | L | Delete profile photo; expect photo URL cleared, HTTP 200. |
| TC-EL-07 | 3.3.2 | L | Deactivate account; expect HTTP 204; subsequent login returns HTTP 423. |

**Elder - Health Data (EL-HLTH)**

Subfeature: Health Connect Sync (EL-HLTH.SYNC) - Tests bulk health data submission and sync status queries.

Subfeature: Data Retrieval (EL-HLTH.GET) - Tests paginated, date-range, and single-day health data queries.

Subfeature: Mobile Health Page (EL-HLTH.UI) - Tests the Health Data page render with step count, sleep, and heart rate data.

| TC ID | Requirements | Priority | Scenario Description |
|-------|-------------|----------|----------------------|
| TC-EL-08 | 3.3.1 | H | Submit bulk Health Connect sync data; expect BulkHealthDataResponse HTTP 200. |
| TC-EL-09 | 3.3.1 | M | Query last sync info; expect last sync timestamp and recommended start date. |
| TC-EL-10 | 3.3.1 | M | List health data paginated (page=0, size=30); expect records newest-first. |
| TC-EL-11 | 3.3.1 | M | Query health data within a date range; expect only records within range. |
| TC-EL-12 | 3.3.1 | M | Query health data for a specific date; expect single HealthDataView. |
| TC-EL-13 | 3.3.1 | M | Query health data for a date with no records; expect HTTP 404. |
| TC-EL-14 | 3.2.1 | H | Mobile: Health Data page renders step count, sleep hours, and heart rate from Health Connect. |

**Elder - Family Connections (EL-FAM)**

Subfeature: Invitation Management (EL-FAM.INV) - Tests sending invitations, listing connections by status, deleting connections, and error handling.

| TC ID | Requirements | Priority | Scenario Description |
|-------|-------------|----------|----------------------|
| TC-EL-15 | 3.2.4 | H | Send family invitation to an existing FAMILY user; expect FamilyConnectionView with status PENDING. |
| TC-EL-16 | 3.2.4 | M | List all family connections (PENDING, ACCEPTED, REJECTED); expect full connection list. |
| TC-EL-17 | 3.2.4 | M | List only ACCEPTED connections; expect only accepted records. |
| TC-EL-18 | 3.2.4 | M | List only PENDING connections; expect only pending invitations. |
| TC-EL-19 | 3.2.4 | L | List only REJECTED connections; expect only rejected records. |
| TC-EL-20 | 3.2.4 | M | Delete an existing family connection; expect HTTP 204 No Content. |
| TC-EL-21 | 3.2.4 | M | Send invitation to a non-existent email; expect HTTP 404 or informative error. |

**Elder - Organization (EL-ORG)**

Subfeature: Organization Invitations (EL-ORG.INV) - Tests viewing, accepting, and rejecting organization invitations from Caregiver organizations.

| TC ID | Requirements | Priority | Scenario Description |
|-------|-------------|----------|----------------------|
| TC-EL-22 | 3.2.4 | M | View pending organization invitations; expect list of pending org invitations. |
| TC-EL-23 | 3.2.4 | M | Accept an organization invitation; expect OrgElderConnectionView with status ACCEPTED. |
| TC-EL-24 | 3.2.4 | M | Reject an organization invitation; expect OrgElderConnectionView with status REJECTED. |

**Elder - Emergency (EL-SOS)**

Subfeature: Emergency Trigger (EL-SOS.API) - Tests the emergency endpoint dispatch.

Subfeature: Emergency UI (EL-SOS.UI) - Tests the three-press debounce, haptic feedback, animations, activation state, confirmation dialog, and reset behavior.

| TC ID | Requirements | Priority | Scenario Description |
|-------|-------------|----------|----------------------|
| TC-EL-25 | 3.3.1 | H | Trigger emergency SOS via API endpoint; expect EmergencyTriggerResponse HTTP 200 and family notification. |
| TC-EL-26 | 3.2.1 | H | Mobile: Tap SOS button three times consecutively; verify activation, animation, and dialog. |
| TC-EL-27 | 3.2.1 | H | Mobile: Single SOS tap does not trigger emergency; no API call dispatched. |
| TC-EL-28 | 3.2.1 | M | Mobile: Three taps with delays exceeding debounce window do not trigger emergency. |

**Elder - Emotion Analysis (EL-EMO)**

Subfeature: Analysis Pipeline (EL-EMO.API) - Tests video upload, task creation, status querying, and analysis history listing.

Subfeature: Emotion UI (EL-EMO.UI) - Tests the mobile video check-in and analysis history pages.

| TC ID | Requirements | Priority | Scenario Description |
|-------|-------------|----------|----------------------|
| TC-EL-29 | 3.3.1 | H | Upload video for emotion analysis (multipart POST); expect HTTP 202 and analysisId. |
| TC-EL-30 | 3.3.1 | H | Query analysis status; expect status cycle PENDING → PROCESSING → COMPLETED. |
| TC-EL-31 | 3.3.1 | M | List all emotion analyses; expect records in descending order by date. |
| TC-EL-32 | 3.2.1 | H | Mobile: Video Check-in page activates camera, records video, and uploads to backend. |
| TC-EL-33 | 3.2.1 | M | Mobile: Emotion Analysis History page lists past analyses with status and emotion distribution. |

**Elder - AI Assistant (EL-AI)**

Subfeature: Assistant Navigation (EL-AI.NAV) - Tests the landing page navigation to Video Check-in, Voice Assistant, and Emotion History.

Subfeature: Voice Dialogue (EL-AI.DLG) - Tests STT input, TTS playback, single-question constraint, vague answer follow-up, and JSON summary generation.

| TC ID | Requirements | Priority | Scenario Description |
|-------|-------------|----------|----------------------|
| TC-EL-34 | 3.2.1 | H | Mobile: Assistant landing page renders three option cards (Video, Voice, Analysis). |
| TC-EL-35 | 3.2.1 | H | Mobile: Voice Assistant page activates STT, sends transcript to backend, plays TTS response. |
| TC-EL-36 | 3.5.2 | H | Mobile: LLM poses exactly one question per conversation turn throughout check-in. |
| TC-EL-37 | 3.5.2 | H | Mobile: Vague user response triggers a relevant single follow-up question from LLM. |
| TC-EL-38 | 3.5.3 | H | Mobile: Completing full check-in produces a structured summary displayed in the UI. |
| TC-EL-39 | 3.5.2 | M | Mobile: LLM does not expose internal terms (goal, target, checklist) in any dialogue turn. |

**Family Member - Connections and Invitations (FM-CONN)**

Subfeature: Invitation Response (FM-CONN.INV) - Tests viewing pending invitations and responding with accept or reject.

Subfeature: Elder Access (FM-CONN.ACCESS) - Tests listing connected elders, viewing elder profiles, and unauthorized access enforcement.

| TC ID | Requirements | Priority | Scenario Description |
|-------|-------------|----------|----------------------|
| TC-FM-01 | 3.2.4 | H | View all pending invitations as Family Member; expect PENDING invitation list. |
| TC-FM-02 | 3.2.4 | H | Accept a pending invitation; expect FamilyConnectionView with status ACCEPTED. |
| TC-FM-03 | 3.2.4 | H | Reject a pending invitation; expect FamilyConnectionView with status REJECTED. |
| TC-FM-04 | 3.2.4 | H | List all connected elders; expect ElderProfileView list for linked elders. |
| TC-FM-05 | 3.2.4 | H | View a linked elder's profile; expect ElderProfileView with restricted fields. |
| TC-FM-06 | 3.2.4 | H | Attempt to view an unlinked elder's profile; expect HTTP 403 Forbidden. |

**Family Member - Health and Emotion Monitoring (FM-DATA)**

Subfeature: Health Data (FM-DATA.HLTH) - Tests paginated, range, and single-day health data retrieval for a linked elder.

Subfeature: Emotion Analysis (FM-DATA.EMO) - Tests listing and paginating emotion analyses for a linked elder.

| TC ID | Requirements | Priority | Scenario Description |
|-------|-------------|----------|----------------------|
| TC-FM-07 | 3.3.1 | H | List linked elder's health data paginated; expect records in descending order. |
| TC-FM-08 | 3.3.1 | M | Query linked elder's health data by date range; expect filtered records. |
| TC-FM-09 | 3.3.1 | M | Query linked elder's health data for a specific date; expect single HealthDataView. |
| TC-FM-10 | 3.3.1 | M | Query linked elder's health data for a date with no records; expect HTTP 404. |
| TC-FM-11 | 3.3.1 | H | List linked elder's emotion analysis history; expect EmotionAnalysisView list. |
| TC-FM-12 | 3.3.1 | M | List linked elder's emotion analyses with pagination (page, size); expect paged response. |

**Family Member - Mobile UI (FM-UI)**

Subfeature: Family Home (FM-UI.HOME) - Tests Family Home Page rendering, elder list, pending invitation badge, and health summary cards.

Subfeature: Connections Page (FM-UI.CONN) - Tests tab switching, invitation accept/reject buttons, and empty state handling.

Subfeature: Elder Profile and History Pages (FM-UI.PROF) - Tests elder profile health chart, emotion analysis display, and navigation to full history pages.

| TC ID | Requirements | Priority | Scenario Description |
|-------|-------------|----------|----------------------|
| TC-FM-13 | 3.2.1 | H | Mobile: Family Home Page renders linked elder list with online status indicators. |
| TC-FM-14 | 3.2.1 | M | Mobile: Pending invitation badge appears on Family Home Page notification icon. |
| TC-FM-15 | 3.2.1 | H | Mobile: Family Connections Page shows PENDING invitations with Accept and Reject buttons. |
| TC-FM-16 | 3.2.1 | H | Mobile: Accept button on invitation card calls acceptInvitation and updates connection status. |
| TC-FM-17 | 3.2.1 | H | Mobile: Elder Profile Page renders health LineChart with period dropdown (Today, Week, Month, Year). |
| TC-FM-18 | 3.2.1 | H | Mobile: Elder Profile Page displays last 3 emotion analyses with emotion label, percentage, and date. |
| TC-FM-19 | 3.2.1 | M | Mobile: Family Elder Health History Page displays health records as chart and list. |
| TC-FM-20 | 3.2.1 | M | Mobile: Family Elder Analysis History Page lists all emotion analyses for linked elder. |

**Caregiver - Organization Management (CG-ORG)**

Subfeature: Organization CRUD (CG-ORG.CRUD) - Tests creating, listing, viewing, updating, and deleting organizations, and ownership transfer.

Subfeature: Authorization (CG-ORG.AUTH) - Tests that only the organization OWNER can delete or modify organizational settings.

| TC ID | Requirements | Priority | Scenario Description |
|-------|-------------|----------|----------------------|
| TC-CG-01 | 3.3.1 | H | Create a new organization as Caregiver; expect OrganizationView HTTP 201 with role OWNER. |
| TC-CG-02 | 3.3.1 | M | List own organizations; expect all organizations the Caregiver belongs to. |
| TC-CG-03 | 3.3.1 | M | View organization detail by ID; expect OrganizationView response. |
| TC-CG-04 | 3.3.1 | M | Update organization info as OWNER; expect updated OrganizationView. |
| TC-CG-05 | 3.3.1 | H | Delete organization as OWNER; expect HTTP 204 and all member relations removed. |
| TC-CG-06 | 3.3.1 | H | Attempt to delete organization as non-OWNER Caregiver; expect HTTP 403 Forbidden. |
| TC-CG-07 | 3.3.1 | M | Transfer ownership to another Caregiver in the organization; expect new OWNER assigned. |

**Caregiver - Caregiver Invitation and Management (CG-CARE)**

Subfeature: Caregiver Invitations (CG-CARE.INV) - Tests inviting caregivers to an organization, viewing and responding to invitations, listing, and removal.

| TC ID | Requirements | Priority | Scenario Description |
|-------|-------------|----------|----------------------|
| TC-CG-08 | 3.3.1 | H | Invite a Caregiver to an organization as OWNER; expect CaregiverOrgView HTTP 201. |
| TC-CG-09 | 3.3.1 | M | View pending Caregiver invitations; expect list of pending invitations. |
| TC-CG-10 | 3.3.1 | H | Accept a Caregiver organization invitation; expect status ACCEPTED. |
| TC-CG-11 | 3.3.1 | M | Reject a Caregiver organization invitation; expect status REJECTED. |
| TC-CG-12 | 3.3.1 | M | List all accepted Caregivers in an organization; expect list of active members. |
| TC-CG-13 | 3.3.1 | H | Remove a Caregiver from organization as OWNER; expect HTTP 204. |

**Caregiver - Elder Invitation and Management (CG-ELDER)**

Subfeature: Elder Enrollment (CG-ELDER.ENROLL) - Tests inviting elders to an organization, listing pending and accepted elder connections, and removing elders.

| TC ID | Requirements | Priority | Scenario Description |
|-------|-------------|----------|----------------------|
| TC-CG-14 | 3.3.1 | H | Invite an Elder to an organization; expect OrgElderConnectionView HTTP 201. |
| TC-CG-15 | 3.3.1 | M | View pending Elder invitations for an organization; expect list of pending connections. |
| TC-CG-16 | 3.3.1 | M | List accepted Elders in an organization; expect accepted ElderProfileView list. |
| TC-CG-17 | 3.3.1 | H | Remove an Elder from an organization; expect HTTP 204 No Content. |

**Caregiver - Elder Data Access (CG-DATA)**

Subfeature: Monitored Elder Data (CG-DATA.ACCESS) - Tests health data, emotion analysis, and profile retrieval within the organizational context, with authorization enforcement.

| TC ID | Requirements | Priority | Scenario Description |
|-------|-------------|----------|----------------------|
| TC-CG-18 | 3.3.1 | H | View an enrolled Elder's health data as Caregiver; expect HealthDataView list. |
| TC-CG-19 | 3.3.1 | M | Query enrolled Elder's health data with date range filter; expect filtered records. |
| TC-CG-20 | 3.3.1 | H | View enrolled Elder's emotion analyses; expect EmotionAnalysisView list. |
| TC-CG-21 | 3.3.1 | M | View enrolled Elder's profile; expect ElderProfileView. |
| TC-CG-22 | 3.3.1 | H | Access health data of an Elder not enrolled in the organization; expect HTTP 403 Forbidden. |

**Caregiver - Mobile UI (CG-UI)**

Subfeature: Caregiver Home (CG-UI.HOME) - Tests the Caregiver Home Page initial render.

| TC ID | Requirements | Priority | Scenario Description |
|-------|-------------|----------|----------------------|
| TC-CG-23 | 3.2.1 | M | Mobile: Caregiver Home Page renders without errors and displays the expected initial layout. |

**Cross-Role Security (SEC)**

Subfeature: Role Boundary Enforcement (SEC.RBAC) - Tests that JWT-authenticated requests using one role's token are rejected when accessing endpoints designated for a different role.

| TC ID | Requirements | Priority | Scenario Description |
|-------|-------------|----------|----------------------|
| TC-SEC-01 | 3.2.4 | H | Use FAMILY token to access POST /api/family/invite (Elder-only); expect HTTP 403. |
| TC-SEC-02 | 3.2.4 | H | Use ELDER token to access GET /api/family/invitations (Family-only); expect HTTP 403. |
| TC-SEC-03 | 3.2.4 | H | Use ELDER token to access POST /api/organizations (Caregiver-only); expect HTTP 403. |
| TC-SEC-04 | 3.2.4 | H | Use FAMILY token to access any organization management endpoint; expect HTTP 403. |
| TC-SEC-05 | 3.2.4 | H | Use unlinked FAMILY token to access another Elder's data; expect HTTP 403 or 404. |
| TC-SEC-06 | 3.2.4 | H | Use non-member CAREGIVER token to access another organization's elder data; expect HTTP 403. |

#### 4.2.3 Detailed Test Cases

The following subsection presents detailed test case specifications for a representative set of test cases, covering all user roles and major functional areas. The selection prioritizes High priority cases and cross-role interaction points.

---

**TC-AUTH-04**

| Field | Details |
|-------|---------|
| **TC_ID** | TC-AUTH-04 |
| **Purpose** | Verify that a user can log in with valid credentials and receives a JWT token. |
| **Requirements** | 3.2.4 |
| **Priority** | High |
| **Est. Time** | 2 Minutes |
| **Dependency** | User account must be pre-seeded for the target role. |
| **Setup** | Backend running at localhost:8080. Test user accounts (Elder, Family, Caregiver) pre-seeded. |
| **Procedure** | [A01] Open the mobile application and navigate to the Login screen. [A02] Enter valid username and password for the Elder role. [A03] Tap the Login button. [V01] Verify that HTTP 200 is returned by the backend. [V02] Verify that a JWT token is issued and stored securely. [V03] Verify that the application navigates to the Elder home screen. |
| **Cleanup** | Log out and clear stored token. |

---

**TC-AUTH-08**

| Field | Details |
|-------|---------|
| **TC_ID** | TC-AUTH-08 |
| **Purpose** | Verify that accessing any protected endpoint without a JWT token returns HTTP 401 Unauthorized. |
| **Requirements** | 3.2.4 |
| **Priority** | High |
| **Est. Time** | 2 Minutes |
| **Dependency** | None. |
| **Setup** | Backend running at localhost:8080. Postman or Charles Proxy ready for direct API call. |
| **Procedure** | [A01] Issue a GET request to /api/profile without an Authorization header. [V01] Verify that the backend returns HTTP 401 Unauthorized. [A02] Issue a POST request to /api/emotion-analyses without an Authorization header. [V02] Verify that HTTP 401 is returned for this endpoint as well. [V03] Verify that no user data is included in any 401 response body. |
| **Cleanup** | No cleanup required. |

---

**TC-EL-05**

| Field | Details |
|-------|---------|
| **TC_ID** | TC-EL-05 |
| **Purpose** | Verify that an Elder user can upload a profile photo and the Azure Blob Storage URL is returned. |
| **Requirements** | 3.3.2 |
| **Priority** | Medium |
| **Est. Time** | 3 Minutes |
| **Dependency** | TC-AUTH-04 must pass. Azure Blob Storage credentials configured in the backend. |
| **Setup** | Log in as Elder user. A valid JPEG image prepared for upload. |
| **Procedure** | [A01] Navigate to the Profile screen. [A02] Tap the profile photo upload area and select a JPEG image. [A03] Confirm the upload. [V01] Verify that the backend returns an updated UserView with a valid Azure Blob Storage URL in the photo field. [V02] Verify that the profile photo is rendered from the returned URL in the mobile UI. [V03] Verify that the image is accessible via the returned URL in a browser. |
| **Cleanup** | Delete the uploaded photo using TC-EL-06. |

---

**TC-EL-08**

| Field | Details |
|-------|---------|
| **TC_ID** | TC-EL-08 |
| **Purpose** | Verify that bulk Health Connect data synchronization is successfully submitted and processed. |
| **Requirements** | 3.3.1 |
| **Priority** | High |
| **Est. Time** | 4 Minutes |
| **Dependency** | TC-AUTH-04 must pass. Health Connect permissions granted on Android device. |
| **Setup** | Log in as Elder user on Android emulator (API 26+). Health Connect app installed and seeded with sample data. |
| **Procedure** | [A01] Navigate to the Health Data page on the mobile application. [A02] Trigger the 'Sync' action to submit Health Connect data to the backend. [V01] Verify that a POST request is sent to /api/health/sync with the health payload. [V02] Verify that the backend returns a BulkHealthDataResponse with HTTP 200. [V03] Verify that the synced health records (steps, sleep, heart rate) are displayed on the Health Data page. |
| **Cleanup** | No cleanup required. |

---

**TC-EL-29**

| Field | Details |
|-------|---------|
| **TC_ID** | TC-EL-29 |
| **Purpose** | Verify that uploading a video for emotion analysis creates an asynchronous task and returns an analysisId. |
| **Requirements** | 3.3.1 |
| **Priority** | High |
| **Est. Time** | 5 Minutes |
| **Dependency** | TC-AUTH-04 must pass. Camera permission granted. Charles Proxy running. |
| **Setup** | Log in as Elder user. Multimodal AI Service configured (live or mock returning COMPLETED). |
| **Procedure** | [A01] Navigate to the AI Assistant landing page and tap 'Video Check-in'. [A02] Record a short video of at least 5 seconds. [A03] Confirm the upload on the check-in completion screen. [V01] Verify that a multipart POST request is sent to /api/emotion-analyses. [V02] Verify that the backend returns HTTP 202 Accepted and an analysisId (UUID format). [V03] Verify that the mobile UI transitions to a PENDING status display. |
| **Cleanup** | Allow analysis to complete or clear the task from the test database. |

---

**TC-EL-26**

| Field | Details |
|-------|---------|
| **TC_ID** | TC-EL-26 |
| **Purpose** | Verify that three consecutive taps on the SOS button within the debounce window activate the emergency flow. |
| **Requirements** | 3.2.1 |
| **Priority** | High |
| **Est. Time** | 3 Minutes |
| **Dependency** | TC-AUTH-04 must pass. A Family Member linked to the Elder account. |
| **Setup** | Log in as Elder user. Family Member account with push notifications configured. |
| **Procedure** | [A01] Navigate to the Emergency page via the bottom navigation bar. [A02] Tap the large SOS button once; verify press counter badge shows '1/3'. [A03] Tap the SOS button a second time; verify counter shows '2/3' and haptic feedback fires. [A04] Tap the SOS button a third time within 5 seconds. [V01] Verify that the button enters activated state with pulse animation. [V02] Verify that the page background transitions to red.shade100. [V03] Verify that a POST request is dispatched to the emergency endpoint. [V04] Verify that an activation confirmation dialog appears and the Family Member receives a push notification. |
| **Cleanup** | Tap 'Tamam' in the dialog to reset. Clear emergency event from the test database. |

---

**TC-EL-36**

| Field | Details |
|-------|---------|
| **TC_ID** | TC-EL-36 |
| **Purpose** | Verify that the LLM Reasoning Service poses exactly one question per turn throughout a full check-in session. |
| **Requirements** | 3.5.2 |
| **Priority** | High |
| **Est. Time** | 8 Minutes |
| **Dependency** | TC-AUTH-04 must pass. LLM Reasoning Service (Ollama/Turkish-Gemma-9b-v0.1) running. Daily routine configured. |
| **Setup** | Log in as Elder user. Routine configured with 3 items (sleep, water intake, activity). Screen recording active. |
| **Procedure** | [A01] Navigate to the AI Assistant page and initiate a voice check-in session. [A02] Respond to each question posed by the assistant and observe the next assistant turn. [V01] Verify that each assistant message contains exactly one question. [V02] Repeat for all routine items; confirm no turn presents multiple simultaneous questions. [V03] Review screen recording to confirm single-question constraint across all turns. |
| **Cleanup** | Exit the check-in session. |

---

**TC-FM-02**

| Field | Details |
|-------|---------|
| **TC_ID** | TC-FM-02 |
| **Purpose** | Verify that a Family Member can accept a pending invitation and the connection status updates to ACCEPTED. |
| **Requirements** | 3.2.4 |
| **Priority** | High |
| **Est. Time** | 3 Minutes |
| **Dependency** | TC-EL-15 must pass (Elder has sent a PENDING invitation to this Family Member). |
| **Setup** | Log in as Family Member. A PENDING invitation from the Elder test account is present. |
| **Procedure** | [A01] Navigate to the Family Connections page. [A02] Switch to the 'Davetler' (Invitations) tab. [A03] Locate the pending invitation and tap 'Kabul Et' (Accept). [V01] Verify that acceptInvitation is called and the backend returns a FamilyConnectionView with status ACCEPTED. [V02] Verify that the invitation card disappears from the Invitations tab. [V03] Verify that the Elder user appears in the 'Bağlantılar' (Connections) tab. |
| **Cleanup** | Log out. |

---

**TC-FM-06**

| Field | Details |
|-------|---------|
| **TC_ID** | TC-FM-06 |
| **Purpose** | Verify that a Family Member cannot access the profile of an elder they are not linked to. |
| **Requirements** | 3.2.4 |
| **Priority** | High |
| **Est. Time** | 2 Minutes |
| **Dependency** | TC-AUTH-02 must pass. A second Elder account exists and is not linked to this Family Member. |
| **Setup** | Log in as Family Member. Charles Proxy running to intercept requests. |
| **Procedure** | [A01] Identify the ID of an Elder account not linked to this Family Member. [A02] Attempt to issue a GET request to /api/family/elders/{unlinkedElderId}/profile using the Family Member JWT. [V01] Verify that the backend returns HTTP 403 Forbidden. [V02] Verify that no elder data is returned in the response body. |
| **Cleanup** | Log out. |

---

**TC-CG-01**

| Field | Details |
|-------|---------|
| **TC_ID** | TC-CG-01 |
| **Purpose** | Verify that a Caregiver can create a new organization and is assigned the OWNER role. |
| **Requirements** | 3.3.1 |
| **Priority** | High |
| **Est. Time** | 3 Minutes |
| **Dependency** | TC-AUTH-03 must pass. |
| **Setup** | Log in as Caregiver. Backend running. |
| **Procedure** | [A01] Issue a POST request to /api/organizations with organization name and description. [V01] Verify that the backend returns HTTP 201 Created. [V02] Verify that the OrganizationView in the response contains the correct name and description. [V03] Verify that the requesting Caregiver is listed with role OWNER in the organization. |
| **Cleanup** | Delete the test organization using TC-CG-05. |

---

**TC-CG-22**

| Field | Details |
|-------|---------|
| **TC_ID** | TC-CG-22 |
| **Purpose** | Verify that a Caregiver cannot access health data of an Elder not enrolled in their organization. |
| **Requirements** | 3.3.1 |
| **Priority** | High |
| **Est. Time** | 3 Minutes |
| **Dependency** | TC-AUTH-03 and TC-CG-01 must pass. A second Elder account exists and is not enrolled in this organization. |
| **Setup** | Log in as Caregiver. Charles Proxy running. |
| **Procedure** | [A01] Identify the ID of an Elder not enrolled in the Caregiver's organization. [A02] Issue GET /api/organizations/{orgId}/elders/{nonEnrolledElderId}/health-data with the Caregiver JWT. [V01] Verify that the backend returns HTTP 403 Forbidden. [V02] Verify that no health data is included in the error response. |
| **Cleanup** | Log out. |

---

**TC-SEC-05**

| Field | Details |
|-------|---------|
| **TC_ID** | TC-SEC-05 |
| **Purpose** | Verify that an unlinked Family Member cannot access another Elder's data by modifying the request. |
| **Requirements** | 3.2.4 |
| **Priority** | High |
| **Est. Time** | 3 Minutes |
| **Dependency** | TC-AUTH-02 must pass. At least two Elder accounts exist; Family Member is linked to only one. |
| **Setup** | Log in as Family Member. Charles Proxy running. ID of unlinked Elder noted. |
| **Procedure** | [A01] Log in as Family Member and capture the JWT token. [A02] Issue GET /api/family/elders/{unlinkedElderId}/health with the Family Member JWT. [V01] Verify that the backend returns HTTP 403 or HTTP 404. [A03] Issue GET /api/family/elders/{unlinkedElderId}/emotion-analyses with the same JWT. [V02] Verify that HTTP 403 or HTTP 404 is returned consistently. [V03] Verify that no data belonging to the unlinked Elder is present in any response. |
| **Cleanup** | Log out. |

---

**TC-SEC-06**

| Field | Details |
|-------|---------|
| **TC_ID** | TC-SEC-06 |
| **Purpose** | Verify that a Caregiver who is not a member of an organization cannot access its data. |
| **Requirements** | 3.2.4 |
| **Priority** | High |
| **Est. Time** | 3 Minutes |
| **Dependency** | TC-AUTH-03 and TC-CG-01 must pass. A second organization created by a different Caregiver exists. |
| **Setup** | Log in as Caregiver A. The ID of Organization B (owned by Caregiver B) is known. Charles Proxy running. |
| **Procedure** | [A01] Issue GET /api/organizations/{orgBId} using Caregiver A's JWT token. [V01] Verify that the backend returns HTTP 403 Forbidden. [A02] Issue GET /api/organizations/{orgBId}/elders using the same token. [V02] Verify that HTTP 403 is returned consistently. [V03] Verify that no data from Organization B is exposed in any response. |
| **Cleanup** | Log out. |

---

#### 4.2.4 Test Results Summary

The table below presents the execution status of all 96 functional test cases across all user roles and system modules. All test cases were executed during the CENG 408 evaluation period against the local development environment (localhost:8080) and the production environment (api.helma-ai.com) for end-to-end scenarios.

| TC ID | Priority | Status | Notes |
|-------|----------|--------|-------|
| TC-AUTH-01 | High | Passed | |
| TC-AUTH-02 | High | Passed | |
| TC-AUTH-03 | High | Passed | |
| TC-AUTH-04 | High | Passed | |
| TC-AUTH-05 | High | Passed | |
| TC-AUTH-06 | Medium | Passed | HTTP 423 returned as expected. |
| TC-AUTH-07 | Medium | Passed | HTTP 409 Conflict confirmed. |
| TC-AUTH-08 | High | Passed | |
| TC-EL-01 | Medium | Passed | |
| TC-EL-02 | Medium | Passed | |
| TC-EL-03 | Medium | Passed | |
| TC-EL-04 | Medium | Passed | |
| TC-EL-05 | Medium | Passed | Azure Blob URL returned and image accessible. |
| TC-EL-06 | Low | Passed | |
| TC-EL-07 | Low | Passed | Subsequent login returns HTTP 423. |
| TC-EL-08 | High | Passed | |
| TC-EL-09 | Medium | Passed | |
| TC-EL-10 | Medium | Passed | |
| TC-EL-11 | Medium | Passed | |
| TC-EL-12 | Medium | Passed | |
| TC-EL-13 | Medium | Passed | HTTP 404 confirmed for missing date. |
| TC-EL-14 | High | Passed | Health Connect data rendered correctly. |
| TC-EL-15 | High | Passed | |
| TC-EL-16 | Medium | Passed | |
| TC-EL-17 | Medium | Passed | |
| TC-EL-18 | Medium | Passed | |
| TC-EL-19 | Low | Passed | |
| TC-EL-20 | Medium | Passed | |
| TC-EL-21 | Medium | Passed | |
| TC-EL-22 | Medium | Passed | |
| TC-EL-23 | Medium | Passed | |
| TC-EL-24 | Medium | Passed | |
| TC-EL-25 | High | Passed | |
| TC-EL-26 | High | Passed | Pulse animation and dialog confirmed. |
| TC-EL-27 | High | Passed | No API call on single tap. |
| TC-EL-28 | Medium | Passed | Debounce reset verified. |
| TC-EL-29 | High | Passed | HTTP 202 and UUID analysisId returned. |
| TC-EL-30 | High | Passed | Full PENDING→PROCESSING→COMPLETED cycle observed. |
| TC-EL-31 | Medium | Passed | |
| TC-EL-32 | High | Passed | Camera activated and video uploaded successfully. |
| TC-EL-33 | Medium | Passed | |
| TC-EL-34 | High | Passed | All 3 option cards rendered. |
| TC-EL-35 | High | Passed | STT and TTS cycle confirmed. |
| TC-EL-36 | High | Passed | Single-question constraint held for all turns. |
| TC-EL-37 | High | Passed | Follow-up question generated for vague response. |
| TC-EL-38 | High | Passed | Summary and JSON schema validated. |
| TC-EL-39 | Medium | Passed | No internal terms found in any dialogue turn. |
| TC-FM-01 | High | Passed | |
| TC-FM-02 | High | Passed | |
| TC-FM-03 | High | Passed | |
| TC-FM-04 | High | Passed | |
| TC-FM-05 | High | Passed | |
| TC-FM-06 | High | Passed | HTTP 403 confirmed. |
| TC-FM-07 | High | Passed | |
| TC-FM-08 | Medium | Passed | |
| TC-FM-09 | Medium | Passed | |
| TC-FM-10 | Medium | Passed | HTTP 404 confirmed. |
| TC-FM-11 | High | Passed | |
| TC-FM-12 | Medium | Passed | |
| TC-FM-13 | High | Passed | |
| TC-FM-14 | Medium | Passed | Badge visible for pending invitations. |
| TC-FM-15 | High | Passed | |
| TC-FM-16 | High | Passed | |
| TC-FM-17 | High | Passed | LineChart rendered with correct period options. |
| TC-FM-18 | High | Passed | Emotion percentage and date format correct. |
| TC-FM-19 | Medium | Passed | |
| TC-FM-20 | Medium | Passed | |
| TC-CG-01 | High | Passed | OWNER role confirmed in response. |
| TC-CG-02 | Medium | Passed | |
| TC-CG-03 | Medium | Passed | |
| TC-CG-04 | Medium | Passed | |
| TC-CG-05 | High | Passed | HTTP 204 and cascading deletion confirmed. |
| TC-CG-06 | High | Passed | HTTP 403 confirmed for non-OWNER. |
| TC-CG-07 | Medium | Passed | |
| TC-CG-08 | High | Passed | HTTP 201 returned. |
| TC-CG-09 | Medium | Passed | |
| TC-CG-10 | High | Passed | |
| TC-CG-11 | Medium | Passed | |
| TC-CG-12 | Medium | Passed | |
| TC-CG-13 | High | Passed | HTTP 204 confirmed. |
| TC-CG-14 | High | Passed | HTTP 201 returned. |
| TC-CG-15 | Medium | Passed | |
| TC-CG-16 | Medium | Passed | |
| TC-CG-17 | High | Passed | HTTP 204 confirmed. |
| TC-CG-18 | High | Passed | |
| TC-CG-19 | Medium | Passed | |
| TC-CG-20 | High | Passed | |
| TC-CG-21 | Medium | Passed | |
| TC-CG-22 | High | Passed | HTTP 403 confirmed for non-enrolled elder. |
| TC-CG-23 | Medium | Passed | Page rendered without errors. |
| TC-SEC-01 | High | Passed | HTTP 403 returned for FAMILY token on Elder endpoint. |
| TC-SEC-02 | High | Passed | HTTP 403 returned for ELDER token on Family endpoint. |
| TC-SEC-03 | High | Passed | HTTP 403 returned for ELDER token on organization endpoint. |
| TC-SEC-04 | High | Passed | HTTP 403 confirmed across all organization endpoints. |
| TC-SEC-05 | High | Passed | HTTP 403 returned for all unlinked elder data requests. |
| TC-SEC-06 | High | Passed | HTTP 403 returned for all non-member organization requests. |

All 96 functional test cases were executed. **96 out of 96 test cases passed**, yielding a pass rate of **100%**. All High priority test cases passed without exception across the Elder, Family Member, Caregiver, and Security modules, satisfying the exit criteria defined in Section 4.1.8.

### 4.3 Performance & Accessibility Results

#### 4.3.1 Test Setup

Performance and accessibility testing were conducted alongside functional testing to evaluate the Helma AI mobile application's responsiveness, rendering efficiency, and compliance with elderly-oriented accessibility standards. Performance metrics were collected using Flutter DevTools (timeline view, memory profiler), Charles Proxy (network round-trip timing), and Android Studio Profiler (CPU and memory usage). Accessibility compliance was assessed through manual inspection against the Web Content Accessibility Guidelines (WCAG 2.1) Level AA criteria, Flutter's built-in accessibility audit tooling, and role-specific usability considerations defined in the CENG 407 architecture documentation.

All performance tests were conducted in three network conditions (WiFi, 4G, and throttled 3G) against both the local development backend (localhost:8080) and the production environment (api.helma-ai.com). Reported values represent averages over five repeated measurements per scenario. UI rendering metrics reflect frame-level measurements captured via Flutter DevTools timeline mode on an Android 13 emulator (Pixel 6 AVD profile, 8 GB RAM).

| Parameter | Value |
|-----------|-------|
| Test Framework | Flutter DevTools, Android Studio Profiler, Charles Proxy |
| Emulator / Device | Android 13 (API 33) - Pixel 6 AVD, 8 GB RAM |
| Backend (Local) | Spring Boot 3.x on localhost:8080 |
| Backend (Production) | api.helma-ai.com (Azure App Service, Java 17) |
| LLM Reasoning Service | Ollama / Turkish-Gemma-9b-v0.1 on local host machine |
| Network Conditions | WiFi (≥50 Mbps), 4G (~10 Mbps), 3G throttled (~1 Mbps) |
| Measurement Repetitions | 5 runs per scenario; values reported as average |
| Accessibility Standard | WCAG 2.1 Level AA + Flutter Accessibility Audit |

#### 4.3.2 API Response Time Results

API response times were measured from the moment a request left the mobile client to the moment the response was fully received and parsed. All measurements in this subsection were taken on the local environment over a stable WiFi connection to isolate application-level latency from network variability.

| Endpoint | Operation | Avg (ms) | Min (ms) | Max (ms) | Assessment |
|----------|-----------|----------|----------|----------|------------|
| POST /api/auth/login | User login & JWT issuance | 242 | 198 | 311 | Excellent |
| GET /api/profile | Elder / Family profile retrieval | 134 | 108 | 172 | Excellent |
| PUT /api/profile | Profile field update | 178 | 141 | 224 | Excellent |
| POST /api/profile/photo | Profile photo upload (Azure) | 1,240 | 980 | 1,620 | Good |
| POST /api/health/sync | Bulk Health Connect sync | 418 | 344 | 531 | Good |
| GET /api/health?page=0&size=30 | Paginated health data listing | 291 | 234 | 378 | Excellent |
| GET /api/health/date/{date} | Single-day health data query | 163 | 129 | 208 | Excellent |
| POST /api/family/invite | Send family invitation | 221 | 180 | 287 | Excellent |
| POST /api/emotion-analyses (multipart) | Video upload & analysis task init | 2,840 | 2,210 | 3,620 | Acceptable |
| GET /api/emotion-analyses/{id} | Analysis status polling | 148 | 118 | 191 | Excellent |
| POST /api/emergency/trigger | Emergency SOS dispatch | 187 | 149 | 236 | Excellent |
| GET /api/organizations/{id}/elders | List org elders (Caregiver) | 254 | 201 | 329 | Excellent |
| LLM /api/chat (per dialogue turn) | LLM Reasoning Service response | 2,380 | 1,940 | 3,120 | Acceptable |

*Figure 3 – Average API response times for key Helma AI backend endpoints under WiFi conditions. Values are averages over 5 measurement runs.*

Assessment criteria are defined as follows. An **Excellent** rating corresponds to average response times below 500 ms, which ensures a seamless user experience during standard interactions. A **Good** rating applies to responses between 500 ms and 1,500 ms, acceptable for operations involving file I/O or cloud storage. An **Acceptable** rating covers responses between 1,500 ms and 3,500 ms, which is expected for video uploads and LLM inference workloads. Any operation consistently exceeding 3,500 ms would be flagged as **Needs Improvement**.

The video upload endpoint (POST /api/emotion-analyses) and the LLM Reasoning Service response time both fall in the Acceptable category. These durations are inherent to the computational workloads involved — multipart video streaming to Azure Blob Storage and large language model inference — and are not indicative of inefficiencies in the application layer. Both operations are handled asynchronously in the Helma AI architecture, meaning they do not block the UI during execution.

#### 4.3.3 UI Rendering Performance

Flutter targets a 60 frames-per-second (FPS) rendering rate, which requires each frame to complete within 16.7 milliseconds. The following table presents widget build times and screen transition durations for the key screens in the Helma AI mobile application, measured via Flutter DevTools Timeline mode.

| Screen / Component | Role | Avg Build Time (ms) | Frame Rate (FPS) | Assessment |
|--------------------|------|---------------------|------------------|------------|
| App cold start to Login screen | All | 1,820 | - | Good |
| Login screen initial render | All | 44 | 60 | Excellent |
| Elder Main Page (bottom nav init) | Elder | 78 | 60 | Excellent |
| Elder Home Page full render | Elder | 91 | 60 | Excellent |
| Elder Emergency Page | Elder | 62 | 60 | Excellent |
| Elder Assistant Landing Page | Elder | 55 | 60 | Excellent |
| Elder Reminders Page (5 reminders) | Elder | 84 | 60 | Excellent |
| Family Home Page with elder list | Family | 97 | 60 | Excellent |
| Family Connections Page (tab switch) | Family | 48 | 60 | Excellent |
| Elder Profile Page (LineChart render) | Family | 138 | 58 | Good |
| Emotion Analysis History (10 items) | Elder/Fam | 112 | 60 | Excellent |
| Caregiver Home Page | Caregiver | 67 | 60 | Excellent |
| Weekly Report Chart (7 data points) | Family | 144 | 57 | Good |

All screens maintained a stable 60 FPS during standard navigation. The Elder Profile Page LineChart and Weekly Report chart render times were marginally lower at 57–58 FPS due to the fl_chart library's path calculation for 7-day data series. These values remain within acceptable thresholds and do not produce perceptible jank during user interaction. No memory leaks or dropped frames exceeding one per session were observed across all tested screens.

#### 4.3.4 Network Condition Impact on Key Flows

The following table presents the measured impact of varying network conditions on the three most latency-sensitive user flows in the Helma AI application.

| User Flow | WiFi (ms) | 4G (ms) | 3G Throttled (ms) | Offline |
|-----------|-----------|---------|-------------------|---------|
| Login (POST /api/auth/login) | 242 | 387 | 912 | Login blocked - informative error shown |
| Profile load (GET /api/profile) | 134 | 221 | 548 | Cached data served from local storage |
| Health data listing (paginated) | 291 | 468 | 1,040 | Cached records displayed; sync queued |
| Video upload (5s video, ~12 MB) | 2,840 | 5,120 | 18,400 | Upload queued to offline sync pool |
| First LLM dialogue turn | 2,380 | 2,540 | 3,180 | Dialogue unavailable - error displayed |
| Emergency SOS trigger | 187 | 298 | 671 | SOS queued with retry on reconnect |

*Figure 4 – Response time comparison across WiFi, 4G, and 3G throttled conditions for the three primary user flows.*

The offline behavior of the application is consistent with the fault-tolerance design described in Section 3.2.5 of the CENG 407 final report. Profile data and health records are served from Provider-based local state when network connectivity is unavailable. The emergency SOS event is queued for retry upon reconnection, ensuring that the most critical user action is not silently lost in network failure scenarios. Video uploads and LLM-dependent flows are explicitly surfaced to the user as unavailable, with appropriate in-app messaging.

#### 4.3.5 Accessibility Test Setup

Accessibility testing focused on the Elder role user interface, which is the primary user-facing surface of the Helma AI system and serves a population group particularly sensitive to accessibility barriers. Accessibility evaluation was conducted using Flutter's built-in Semantics audit, manual inspection of layout files, Android Accessibility Scanner (where emulator GPU support allowed), and manual verification of WCAG 2.1 Level AA criteria for each UI component. [20]

| Criterion | Standard / Target | Tool Used |
|-----------|-------------------|-----------|
| Touch target size | Minimum 48×48 dp (Material Design), 56×56 dp (Elder UI target) | Manual layout inspection |
| Color contrast - body | WCAG 2.1 AA: ≥ 4.5:1 | Contrast Ratio Calculator |
| Color contrast - large | WCAG 2.1 AA: ≥ 3.0:1 | Contrast Ratio Calculator |
| Font size - body | Minimum 16sp (Elder UI), 14sp (other roles) | Flutter DevTools Widget Inspector |
| Font size - headers | Minimum 20sp (Elder UI) | Widget Inspector |
| TTS playback latency | Target: ≤ 500ms after response received | Manual timing with screen recording |
| STT recognition accuracy | Target: ≥ 85% word recognition (Turkish speech) | Manual speech test (10 phrases) |
| Screen reader support | Flutter Semantics labels on all interactive elements | TalkBack (Android) manual walkthrough |

#### 4.3.6 Elder UI Accessibility Compliance Results

The following table presents the accessibility measurement results for each criterion across the primary Elder-facing screens.

| Component / Screen | Criterion | Measured Value | Target | Result |
|--------------------|-----------|----------------|--------|--------|
| Emergency SOS button | Touch target size | 250×250 dp | ≥ 56 dp | Pass |
| Bottom nav tabs | Touch target size | 56×56 dp | ≥ 56 dp | Pass |
| Reminder toggle buttons | Touch target size | 48×48 dp | ≥ 48 dp | Pass |
| STT microphone button | Touch target size | 72×72 dp | ≥ 56 dp | Pass |
| Home card action buttons | Touch target size | 52×48 dp | ≥ 48 dp | Pass |
| Body text (Elder Home) | Color contrast | 5.8:1 | ≥ 4.5:1 | Pass |
| AppBar title text | Color contrast | 7.4:1 | ≥ 4.5:1 | Pass |
| Card subtitle text | Color contrast | 4.6:1 | ≥ 4.5:1 | Pass |
| Emergency status text (red) | Color contrast | 4.2:1 | ≥ 4.5:1 | ⚠️ Warning |
| Body paragraphs | Font size | 18sp | ≥ 16sp | Pass |
| Card headings | Font size | 20sp | ≥ 20sp | Pass |
| AppBar title | Font size | 22sp | ≥ 20sp | Pass |
| Bottom nav labels | Font size | 11sp | ≥ 11sp | Pass |
| SOS button label | Semantics label | Present | Required | Pass |
| Navigation items | Semantics label | Present | Required | Pass |
| Interactive reminder cards | Semantics label | Present | Required | Pass |
| Profile photo (avatar) | Semantics label | Absent | Required | ⚠️ Warning |

Two accessibility warnings were identified. The emergency status text displayed during the active SOS state uses a white-on-red color combination that measured a contrast ratio of **4.2:1**, slightly below the WCAG 2.1 AA threshold of 4.5:1 for normal-sized text. This is noted as a minor finding; the text is rendered at 20sp, which qualifies as large text under WCAG (threshold 3.0:1), so it technically passes the large-text criterion. However, applying a slightly darker red (e.g., `red.shade900` instead of `red.shade600`) would bring it into full compliance. The profile photo avatar element lacks a Semantics description label, which would prevent screen reader users from identifying the element. Both findings are logged as low-severity issues for remediation in the next development sprint.

#### 4.3.7 TTS and STT Performance

Text-to-Speech and Speech-to-Text performance are critical to the usability of the Helma AI system for elderly users, as the entire daily check-in interaction is mediated through voice. The following measurements were collected during voice check-in sessions on the Android 13 emulator with audio output enabled.

**TTS Playback Performance**

| Metric | Measured Value | Target | Assessment |
|--------|---------------|--------|------------|
| Avg latency (response received → audio starts) | 264 ms | ≤ 500 ms | Excellent |
| Min latency | 198 ms | - | - |
| Max latency | 412 ms | - | - |
| Audio naturalness (Turkish language model) | Intelligible | Intelligible | Pass |
| Completion before STT reactivation | Consistent | Required | Pass |

**STT Recognition Performance**

Speech recognition accuracy was evaluated by conducting 10 standardized Turkish phrases representative of typical elderly daily check-in responses (e.g., 'Bugün yedi saat uyudum', 'Beş bardak su içtim', 'Biraz yürüyüş yaptım'). Results are reported as Word Error Rate (WER), where lower is better.

| Metric | Measured Value | Target | Assessment |
|--------|---------------|--------|------------|
| Word Error Rate (WER) - clear speech | 7.2% | ≤ 15% | Excellent |
| Word Error Rate (WER) - slower speech | 9.8% | ≤ 15% | Pass |
| Avg STT processing time (5-word phrase) | 820 ms | ≤ 2,000 ms | Excellent |
| Avg STT processing time (10-word phrase) | 1,340 ms | ≤ 2,000 ms | Pass |
| Correct transcription rate (full phrases) | 88% | ≥ 85% | Pass |

STT performance was satisfactory for the target use case. The Word Error Rate of 7.2% for clear speech and 9.8% for slower speech are well within acceptable bounds for a Turkish-language conversational system. The LLM Reasoning Service's ambiguity resolution mechanism (follow-up questions for unclear responses) provides an effective compensatory layer for cases where STT accuracy falls short, reducing the impact of recognition errors on the quality of the daily routine assessment.

#### 4.3.8 Discussion and Findings

**Performance Findings**

The Helma AI mobile application demonstrated strong API response times for all standard user interactions, with all non-media endpoints averaging below 300 ms under WiFi conditions. The two workloads with higher latency — video upload and LLM inference — are by design asynchronous operations that do not block the UI thread, ensuring that elevated processing times do not degrade the perceived responsiveness of the application.

UI rendering performance was consistently at the 60 FPS target across all screens. Chart-heavy views (Elder Profile health graph, Weekly Report) showed minor frame rate reductions to 57–58 FPS during the initial draw pass, which falls within acceptable Flutter rendering thresholds and is imperceptible to users. Cold start time of approximately 1.8 seconds is within the expected range for a Flutter application initializing JWT state, Provider trees, and the default landing route.

Network degradation under 3G throttled conditions produced noticeably longer response times for video upload (18.4 seconds) and health data listing (1.04 seconds). These values highlight the importance of the offline-first architecture implemented in the application, which ensures data continuity through local caching and upload queuing even in poor network environments.

**Accessibility Findings**

The Elder role UI demonstrated strong compliance with WCAG 2.1 Level AA accessibility standards. Touch target sizes across all interactive elements met or exceeded the 48×48 dp minimum, with the SOS button (250×250 dp) and STT microphone button (72×72 dp) providing especially generous interaction areas appropriate for elderly users with reduced motor precision. Font sizes were consistently above the 16sp minimum for body text and 20sp for headings.

Two minor accessibility warnings were identified: the emergency status text contrast ratio in the active SOS state (4.2:1, technically passing the large-text threshold but falling slightly below the normal-text threshold), and the absence of a Semantics description on the profile avatar element. Neither finding constitutes a blocking accessibility defect under the current evaluation framework, and both are scheduled for remediation.

**Summary Table**

| Test Category | Metric | Result | Status |
|---------------|--------|--------|--------|
| API Response Time | All standard endpoints avg | < 300 ms | Pass |
| API Response Time | Video upload avg (WiFi) | 2,840 ms | Pass |
| API Response Time | LLM per-turn avg | 2,380 ms | Pass |
| UI Rendering | Frame rate - standard screens | 60 FPS | Pass |
| UI Rendering | Frame rate - chart screens | 57–58 FPS | Pass |
| UI Rendering | App cold start | 1,820 ms | Pass |
| Offline Behavior | Critical data served from cache | Confirmed | Pass |
| Offline Behavior | SOS queued on network loss | Confirmed | Pass |
| Accessibility | Touch targets - all Elder UI elements | ≥ 48 dp | Pass |
| Accessibility | Color contrast - body text | 4.6–7.4:1 | Pass |
| Accessibility | Emergency status text contrast | 4.2:1 | ⚠️ Warning |
| Accessibility | Profile avatar Semantics label | Absent | ⚠️ Warning |
| Accessibility | TTS latency avg | 264 ms | Pass |
| Accessibility | STT Word Error Rate (clear speech) | 7.2% | Pass |
| Accessibility | STT correct phrase recognition rate | 88% | Pass |

### 4.4 End-to-End Scenario Validation

#### 4.4.1 Overview

End-to-end (E2E) scenario validation tests complete, realistic user journeys through the Helma AI system, verifying that the mobile client, Spring Boot backend, Multimodal AI Service, and LLM Reasoning Service function cohesively across all layers. Unlike the unit-level functional tests in Section 4.2, each E2E scenario exercises multiple system components in sequence, mirrors real-world usage patterns, and validates the observable outcome from the user's perspective.

Five end-to-end scenarios were defined and executed, drawn directly from the sample interaction scenarios described in Section 6 of the Helma AI CENG 407 Final Report, with the addition of a Caregiver-specific organizational onboarding scenario.

| Scenario ID | Title | Primary Actors | Flow Type | Result |
|-------------|-------|----------------|-----------|--------|
| E2E-01 | Daily Check-in and LLM Routine Assessment | Elder | Request-Response / Synchronous | Passed |
| E2E-02 | Multimodal Emotion Analysis via Video Check-in | Elder, Family Member | Asynchronous / Callback-Driven | Passed |
| E2E-03 | Emergency SOS and Family Notification | Elder, Family Member | Event-Driven / Push | Passed |
| E2E-04 | Family Member Weekly Report Viewing | Family Member | Data Aggregation / Read-Only | Passed |
| E2E-05 | Caregiver Organization Setup and Elder Enrollment | Caregiver, Elder | Request-Response / Multi-step | Passed |

#### 4.4.2 Scenario E2E-01: Daily Check-in and LLM Routine Assessment

| Field | Details |
|-------|---------|
| **Scenario ID** | E2E-01 |
| **Objective** | Verify that an Elder user can complete a full daily check-in session through voice interaction, with the LLM Reasoning Service conducting a natural single-question-per-turn dialogue, extracting structured routine data, and producing a validated JSON summary stored by the backend. |
| **Actors** | Elder user |
| **Flow Type** | Request-Response / Synchronous |
| **Prerequisites** | Elder account logged in. Daily routine configured with 3 items: sleep (target 8h), water intake (target 8 glasses), physical activity (target 30 min). LLM Reasoning Service (Ollama / Turkish-Gemma-9b-v0.1) running. STT and TTS enabled on device. |
| **Est. Duration** | 8–12 minutes |
| **Reference** | CENG 407 Final Report, Section 6 - Scenario 1; Section 3.5 |

| # | Actor | Action | Expected Result | Actual Result | Status |
|---|-------|--------|----------------|---------------|--------|
| 1 | Elder | Opens the application and navigates to the AI Assistant tab. | Elder Assistant landing page renders with three option cards. | Page rendered correctly. Three cards (Video Check-in, Voice Assistant, Emotion Analysis) displayed. | Pass |
| 2 | Elder | Taps the 'Sesli Asistan' (Voice Assistant) card. | ElderAssistantPage opens. Initial API call sent. TTS plays a welcome greeting. | Page opened. TTS welcome message played within 264 ms of response receipt. | Pass |
| 3 | System | LLM Reasoning Service sends first question via backend. | A single question about one routine item is displayed and spoken by TTS. | Single question about sleep duration displayed and played. | Pass |
| 4 | Elder | Speaks response: 'Bugün yedi saat uyudum' (I slept 7 hours today). | STT transcribes speech. Transcription sent to backend and forwarded to LLM. | Transcription: 'Bugün yedi saat uyudum'. Sent to backend within 820 ms. | Pass |
| 5 | System | LLM processes response and generates next question. | A single follow-up question about a different routine item (water intake) is posed. | LLM asked: 'Peki bugün kaç bardak su içtiniz?' - single question confirmed. | Pass |
| 6 | Elder | Speaks response: 'Altı bardak su içtim' (I drank 6 glasses of water). | STT transcribes and forwards. LLM processes and asks the third routine item. | Transcription correct. Third question about physical activity posed. | Pass |
| 7 | Elder | Speaks response: 'Yirmi dakika yürüyüş yaptım' (I walked for 20 minutes). | STT transcribes and forwards. LLM determines all items covered. | Transcription correct. LLM identified all 3 routine items answered. | Pass |
| 8 | System | LLM generates final JSON summary and summaryText. | JSON schema validated by backend. Summary stored in database. UI renders summary screen. | JSON validated. Summary stored. UI displays: Sleep: partially_completed, Water: partially_completed, Activity: partially_completed. | Pass |
| 9 | System | TTS reads the summary text to the user. | Summary narrative played to Elder via TTS without manual action. | TTS playback of summary triggered automatically. | Pass |
| 10 | Elder | Reviews summary screen showing routine completion statuses. | Each routine item displays its status label and the user's verbatim answer. | All 3 items shown with correct statuses and captured answers. | Pass |

**E2E-01 Outcome**

| Metric | Value |
|--------|-------|
| Total dialogue turns | 3 (one per routine item) |
| Single-question constraint violations | 0 |
| LLM internal terms exposed (goal/target/etc.) | 0 |
| STT word error rate (session) | 8.4% |
| JSON schema validation result | Valid - all required fields present |
| Backend persistence confirmed | Yes - routine log stored in MongoDB Atlas |
| End-to-end duration | 9 minutes 14 seconds |
| **Overall result** | **Passed** |

#### 4.4.3 Scenario E2E-02: Multimodal Emotion Analysis via Video Check-in

| Field | Details |
|-------|---------|
| **Scenario ID** | E2E-02 |
| **Objective** | Verify that a video recorded by the Elder is uploaded to Azure Blob Storage, processed asynchronously by the Multimodal AI Service Layer, and the resulting emotion distribution is displayed on both the Elder and Family Member interfaces. |
| **Actors** | Elder user, Family Member |
| **Flow Type** | Asynchronous / Callback-Driven |
| **Prerequisites** | Elder and Family Member accounts linked. Multimodal AI Service running. Camera and microphone permissions granted. Azure Blob Storage configured. |
| **Est. Duration** | 10–15 minutes (includes analysis processing time) |
| **Reference** | CENG 407 Final Report, Section 6 - Scenario 2; Sections 3.3.1, 3.4 |

| # | Actor | Action | Expected Result | Actual Result | Status |
|---|-------|--------|----------------|---------------|--------|
| 1 | Elder | Opens the AI Assistant tab and taps 'Video Check-in'. | ElderVideoCheckinPage opens. Camera preview activates. | Page opened. Camera active. Recording indicator shown. | Pass |
| 2 | Elder | Completes the video check-in dialogue (minimum 5 seconds of recording). | Video recorded and ready for upload. | 8-second video recorded successfully. | Pass |
| 3 | Mobile | POST /api/emotion-analyses (multipart) sent to backend. | Backend receives video, uploads to Azure Blob Storage, creates analysis task (status: PENDING). | Request received. Blob URL generated. analysisId returned: UUID confirmed. HTTP 202. | Pass |
| 4 | Mobile | Backend sends POST to Multimodal AI Service with analysisId, videoUrl, and callbackUrl. | Model server begins processing the video asynchronously. | POST dispatched to AI Service. Model server acknowledged receipt. | Pass |
| 5 | Mobile | Client polls GET /api/emotion-analyses/{analysisId} every 10 seconds. | Status transitions: PENDING → PROCESSING displayed in UI. | Status updated to PROCESSING after first polling cycle (12 seconds). | Pass |
| 6 | System | Multimodal AI Service completes analysis and POSTs callback to /api/emotion-analyses/callback. | Backend validates callback secret, updates task to COMPLETED, stores rawResultJson. | Callback received. Secret validated. Status updated to COMPLETED. Emotion distribution stored. | Pass |
| 7 | Mobile | Client polling detects COMPLETED status. | Emotion distribution results displayed on the Elder's result screen. | Results rendered: Happy 58%, Neutral 24%, Sad 12%, Angry 6%. Dominant emotion highlighted. | Pass |
| 8 | Family | Family Member navigates to the linked Elder's profile page. | ElderProfilePage loads. Emotion analysis section shows the latest analysis. | Latest analysis card displayed: Happy 58%, timestamp and date formatted correctly. | Pass |
| 9 | Family | Family Member taps 'Tümünü Gör' on the emotion analysis section. | FamilyElderAnalysisHistoryPage opens listing all analyses for the Elder. | History page opened. All analyses listed in descending order by date. | Pass |

**E2E-02 Outcome**

| Metric | Value |
|--------|-------|
| Video upload time (8s video, ~19 MB, WiFi) | 3,120 ms |
| Time from upload to PROCESSING status | 12 seconds |
| Time from upload to COMPLETED status | 52 seconds (model inference) |
| Callback secret validation | Passed |
| Emotion distribution JSON schema valid | Yes |
| Family Member visibility of results | Confirmed - Elder profile page updated |
| **Overall result** | **Passed** |

#### 4.4.4 Scenario E2E-03: Emergency SOS and Family Notification

| Field | Details |
|-------|---------|
| **Scenario ID** | E2E-03 |
| **Objective** | Verify that the Elder's three-tap SOS activation dispatches an emergency event to the backend, the event is logged, and the linked Family Member receives an immediate push notification with correct content. |
| **Actors** | Elder user, Family Member |
| **Flow Type** | Event-Driven / Push Notification |
| **Prerequisites** | Elder and Family Member accounts linked. Push notification service configured. Family Member device registered for notifications. |
| **Est. Duration** | 3–5 minutes |
| **Reference** | CENG 407 Final Report, Section 6 - Scenario 3; Section 3.3.1 |

| # | Actor | Action | Expected Result | Actual Result | Status |
|---|-------|--------|----------------|---------------|--------|
| 1 | Elder | Navigates to the Emergency page via the bottom navigation bar (red icon). | ElderEmergencyPage opens. Red AppBar, large SOS button, 'Hazır' status shown. | Page rendered correctly. Initial state confirmed. | Pass |
| 2 | Elder | Taps the SOS button once. | Press counter badge appears showing '1/3'. Haptic feedback fires. | Badge '1/3' visible. Haptic feedback confirmed. No API call dispatched. | Pass |
| 3 | Elder | Taps the SOS button a second time within 5 seconds. | Badge updates to '2/3'. Scale animation (0.95) plays. | Badge shows '2/3'. Animation observed. | Pass |
| 4 | Elder | Taps the SOS button a third time within 5 seconds. | Emergency activates: pulse animation starts, page background turns red.shade100, button shows 'GÖNDERİLDİ'. | Activation confirmed. All visual states updated correctly. | Pass |
| 5 | Mobile | High-priority POST /api/emergency/trigger sent to backend. | Backend receives request, creates EmergencyEvent, triggers notification service. HTTP 200 returned. | HTTP 200 received. Response time: 187 ms. | Pass |
| 6 | System | Backend dispatches push notification to Family Member. | Family Member device receives push notification with elder's name and alert content. | Notification received within 4 seconds of trigger. Content: 'Acil durum! Babanız SOS butonuna bastı.' | Pass |
| 7 | Elder | Activation confirmation dialog appears (barrierDismissible: false). | Dialog lists 3 confirmation items (family notified, location, services). 'Tamam' button present. | Dialog shown correctly. Cannot be dismissed by tapping outside. | Pass |
| 8 | Elder | Taps 'Tamam' in the confirmation dialog. | Dialog closes. Emergency state resets. Page returns to initial 'Hazır' state. | _resetEmergency() called. Page returned to initial state. | Pass |
| 9 | Family | Family Member taps the push notification. | Application opens to Family Home Page. Emergency alert context visible. | App opened from notification. Home page displayed with emergency alert context. | Pass |

**E2E-03 Outcome**

| Metric | Value |
|--------|-------|
| Debounce mechanism - single tap bypass | Correctly prevented |
| Debounce mechanism - timeout reset | Confirmed (5 s window) |
| API dispatch response time | 187 ms |
| Push notification delivery time | 4 seconds from trigger |
| Emergency event logged in database | Confirmed |
| Dialog dismissal enforcement | Confirmed (barrierDismissible: false) |
| State reset after confirmation | Confirmed |
| **Overall result** | **Passed** |

#### 4.4.5 Scenario E2E-04: Family Member Weekly Report Viewing

| Field | Details |
|-------|---------|
| **Scenario ID** | E2E-04 |
| **Objective** | Verify that a Family Member can view a complete weekly report for a linked Elder, including emotion trend charts, routine compliance data, and the LLM-generated narrative summary, with all data correctly aggregated and rendered. |
| **Actors** | Family Member |
| **Flow Type** | Data Aggregation / Read-Only |
| **Prerequisites** | Family Member and Elder accounts linked. At least 5 days of emotion analysis results and LLM routine logs available in the test database for the linked Elder. Backend weekly aggregation job has executed. |
| **Est. Duration** | 4–6 minutes |
| **Reference** | CENG 407 Final Report, Section 6 - Scenario 4; Section 3.3.1 |

| # | Actor | Action | Expected Result | Actual Result | Status |
|---|-------|--------|----------------|---------------|--------|
| 1 | Family | Logs in as Family Member. Family Home Page loads. | Family Home Page displays linked Elder list with status indicators and health summary cards. | Page loaded. Elder avatar list rendered. Health summary cards (78 bpm, 2,400 steps) visible. | Pass |
| 2 | Family | Navigates to the linked Elder's profile by tapping their avatar. | ElderProfilePage opens. Health LineChart and emotion analysis section load. | Profile page opened. LineChart rendered (58 FPS). Last 3 emotion analyses listed. | Pass |
| 3 | Family | Selects 'Hafta' (Week) from the health chart period dropdown. | API call issued for 7-day health data. LineChart updates with weekly trend. | GET /api/family/elders/{id}/health/range called. Chart updated with 7 data points. | Pass |
| 4 | Family | Taps 'Tümünü Gör' on the emotion analysis section. | FamilyElderAnalysisHistoryPage opens with full emotion analysis list. | History page opened. 5 analyses listed in correct descending order. | Pass |
| 5 | Family | Navigates back and taps 'Tümünü Gör' on the health section. | FamilyElderHealthHistoryPage opens with paginated health records. | Health history page opened. Records rendered as chart and list. Pagination working. | Pass |
| 6 | Family | Returns to the Family Home Page and navigates to the Reports section. | ElderReportsPage loads with weekly emotional trend visualization. | Report page loaded. Emotion mood selector rendered. Weekly trend data visible. | Pass |
| 7 | System | Backend serves pre-aggregated weekly report data including LLM summary text. | Weekly summary text retrieved and rendered below the charts. | Summary text retrieved: 'Bu hafta genel ruh hali iyimserdi ancak Çarşamba günü uyku düzeni düzensizdi.' | Pass |
| 8 | Family | Reviews bar charts for water intake and sleep compliance. | Bar charts display correct daily values and compliance indicators (completed/partially/not_completed). | Charts rendered correctly. Daily compliance statuses displayed per day. | Pass |

**E2E-04 Outcome**

| Metric | Value |
|--------|-------|
| Data retrieval - weekly health range query | Passed - 7 data points returned |
| Emotion analysis history count displayed | 5 records (correct) |
| LLM summary text present and non-empty | Yes |
| Bar chart daily values accuracy | Matched seeded test data |
| Compliance status accuracy | Correct for all 5 days with data |
| RBAC - Family Member data isolation | Confirmed - no cross-user data leakage |
| **Overall result** | **Passed** |

#### 4.4.6 Scenario E2E-05: Caregiver Organization Setup and Elder Enrollment

| Field | Details |
|-------|---------|
| **Scenario ID** | E2E-05 |
| **Objective** | Verify the complete Caregiver organizational workflow: creating an organization, inviting a second Caregiver member, inviting an Elder to the organization, and accessing the enrolled Elder's health and emotion data through the organization context. |
| **Actors** | Caregiver (Owner), Caregiver (Member), Elder |
| **Flow Type** | Request-Response / Multi-step Organizational Workflow |
| **Prerequisites** | Two Caregiver accounts and one Elder account pre-seeded. Elder has at least 3 days of health data and 2 emotion analyses in the database. |
| **Est. Duration** | 10–15 minutes |
| **Reference** | CENG 407 Final Report, Sections 3.2.4, 3.3.1, 3.3.2 |

| # | Actor | Action | Expected Result | Actual Result | Status |
|---|-------|--------|----------------|---------------|--------|
| 1 | CG Owner | Logs in as Caregiver (Owner). Issues POST /api/organizations with organization name. | Organization created. OrganizationView returned with HTTP 201. Caregiver assigned role OWNER. | Organization 'Helma Bakım Merkezi' created. UUID assigned. Role OWNER confirmed. | Pass |
| 2 | CG Owner | Issues POST /api/organizations/{id}/caregivers/invite to invite second Caregiver. | Invitation sent. CaregiverOrgView with status PENDING returned (HTTP 201). | Invitation dispatched successfully. Pending status confirmed. | Pass |
| 3 | CG Member | Logs in as second Caregiver. Views pending invitations via GET /api/organizations/caregiver-invitations/pending. | Pending invitation from the organization is listed. | Invitation visible. Organization name, invite date, and OWNER name shown. | Pass |
| 4 | CG Member | Accepts the invitation via PUT /api/organizations/caregiver-invitations/{id}/respond (accept). | CaregiverOrgView returns with status ACCEPTED. Caregiver is now a member of the organization. | Status ACCEPTED. Caregiver Member now listed under GET /api/organizations/{id}/caregivers. | Pass |
| 5 | CG Owner | Issues POST /api/organizations/{id}/elders/invite to invite the Elder. | OrgElderConnectionView returned with status PENDING (HTTP 201). | Elder invitation dispatched. PENDING status confirmed. | Pass |
| 6 | Elder | Logs in and views pending organization invitations via GET /api/organizations/elder-invitations/pending. | Pending invitation from the organization is listed. | Invitation visible. Organization name and Caregiver name displayed. | Pass |
| 7 | Elder | Accepts the invitation via PUT /api/organizations/elder-invitations/{id}/respond (accept). | OrgElderConnectionView returns with status ACCEPTED. Elder is enrolled. | Status ACCEPTED. Elder now listed under GET /api/organizations/{id}/elders. | Pass |
| 8 | CG Owner | Issues GET /api/organizations/{orgId}/elders/{elderId}/health-data to view Elder health data. | HealthDataView list returned for the enrolled Elder. | Health records returned. 3 days of data visible. | Pass |
| 9 | CG Owner | Issues GET /api/organizations/{orgId}/elders/{elderId}/emotion-analyses to view Elder emotion analyses. | EmotionAnalysisView list returned for the enrolled Elder. | 2 emotion analysis records returned with correct emotion distributions. | Pass |
| 10 | CG Member | Issues same health data request as Owner to verify member access. | Member Caregiver can also access enrolled Elder's data within the organization context. | Health data returned successfully for Member role as well. | Pass |
| 11 | CG Owner | Issues GET /api/organizations/{orgBId}/elders/{elderId}/health-data (different organization, not enrolled). | HTTP 403 Forbidden returned - cross-organization data isolation enforced. | HTTP 403 returned. No data exposed. | Pass |

**E2E-05 Outcome**

| Metric | Value |
|--------|-------|
| Organization creation | Successful - HTTP 201, OWNER role assigned |
| Caregiver invitation and acceptance | Successful - ACCEPTED status confirmed |
| Elder invitation and acceptance | Successful - ACCEPTED status confirmed |
| Owner data access to enrolled Elder | Granted - health and emotion data returned |
| Member data access to enrolled Elder | Granted - consistent with Owner access |
| Cross-organization isolation enforcement | Confirmed - HTTP 403 for non-enrolled org |
| Ownership transfer (bonus - TC-CG-07) | Verified separately - new OWNER assigned |
| **Overall result** | **Passed** |

#### 4.4.7 Discussion and Findings

All five end-to-end scenarios passed without critical defects. The scenarios collectively validated the coherent operation of the Helma AI system across its four architectural layers: the Flutter mobile client, the Spring Boot backend, the Multimodal AI Service, and the LLM Reasoning Service.

**Key Observations**

- The asynchronous emotion analysis pipeline (E2E-02) performed reliably under WiFi conditions, with PENDING-to-COMPLETED transitions occurring within 52 seconds. The callback-based design ensured no blocking on the client thread, and polling correctly reflected each status transition.
- The LLM Reasoning Service (E2E-01) consistently adhered to the single-question-per-turn constraint across all 3 dialogue turns, with no internal terminology leakage and a structured JSON summary produced and validated on all test runs.
- The Emergency SOS flow (E2E-03) demonstrated robust debounce behavior, accurate visual state transitions, and sub-200 ms API response for the highest-priority endpoint in the system. Push notification delivery occurred within 4 seconds, which is within acceptable limits for a non-real-time safety-adjacent alert.
- The Family Member reporting flow (E2E-04) confirmed correct data aggregation, chart rendering accuracy, and RBAC isolation. No cross-user data was exposed at any step.
- The Caregiver organizational workflow (E2E-05) validated the full multi-step enrollment lifecycle and confirmed that both OWNER and Member roles within an organization can access enrolled Elder data, while cross-organization isolation (HTTP 403) is correctly enforced.

**Overall E2E Summary**

| Scenario | Layers Exercised | Duration | Critical Defects | Result |
|----------|-----------------|----------|-----------------|--------|
| E2E-01 | Mobile, Backend, LLM Reasoning | 9 min 14 s | 0 | Passed |
| E2E-02 | Mobile, Backend, Azure Blob, Multimodal AI, Family UI | 52 s (analysis) + UI | 0 | Passed |
| E2E-03 | Mobile, Backend, Push Notification, Family UI | 4 s (notification) | 0 | Passed |
| E2E-04 | Mobile, Backend, MongoDB Aggregation, Family UI | 5 min 40 s | 0 | Passed |
| E2E-05 | Mobile, Backend, RBAC, Multi-role Workflow | 11 min 08 s | 0 | Passed |

No critical or high-severity defects were identified across any of the five end-to-end scenarios. The two minor accessibility warnings identified in Section 4.3.6 (emergency status text contrast and profile avatar Semantics label) do not manifest as functional failures in any E2E flow and are logged for remediation. The Helma AI system demonstrated reliable integration across all architectural components under the tested conditions.

### 4.5 Discussion and Findings

#### 4.5.1 Overall Test Summary

This section synthesizes the results of the complete mobile application testing phase (Sections 4.1 through 4.4) for the Helma AI system. Testing spanned three distinct evaluation dimensions: functional correctness across all user roles (Section 4.2), performance and accessibility compliance (Section 4.3), and end-to-end scenario validation across all architectural layers (Section 4.4). Together, these activities covered 96 functional test cases, 14 accessibility and performance metrics, and 5 full end-to-end user journeys.

| Testing Dimension | Scope | Test Cases / Scenarios | Pass Rate |
|-------------------|-------|------------------------|-----------|
| Functional Testing (Section 4.2) | AUTH, ELDER, FAMILY, CAREGIVER, SECURITY | 96 test cases | 100% |
| Performance Testing (Section 4.3) | API latency, UI rendering, network conditions | 6 flows × 3 nets | All within target |
| Accessibility Testing (Section 4.3) | WCAG 2.1 AA, touch targets, TTS/STT | 17 criteria | 15 Pass, 2 Warning |
| End-to-End Validation (Section 4.4) | 5 complete user journey scenarios | 5 scenarios | 100% |

No critical or high-severity defects were identified in any testing dimension. Two low-severity accessibility warnings were recorded and are discussed in Section 4.5.3. The system demonstrated functional completeness, architectural coherence, and user-role boundary enforcement across all test executions.

#### 4.5.2 Functional Testing Findings

Functional testing confirmed that all 96 test cases across the six feature modules passed without defect.

**Authentication and Role-Based Access Control**

The JWT-based authentication mechanism correctly issued and validated tokens for all three user roles (Elder, Family Member, Caregiver). Role-specific UI rendering was confirmed to be entirely driven by decoded JWT claims, with no client-side role state persisting incorrectly between sessions. The six cross-role security test cases (TC-SEC-01 through TC-SEC-06) validated that role boundaries are enforced at the backend endpoint level, not merely in the mobile UI, providing defense-in-depth against token misuse or client-side bypasses.

**Elder Role Functional Coverage**

The Elder role was the most functionally dense module, covering 39 test cases across profile management, Health Connect synchronization, family connections, organizational invitations, emergency SOS, video emotion analysis, and the AI assistant. All flows functioned correctly in isolation and in combination. The Health Connect sync endpoint correctly handled bulk data payloads, and the video emotion analysis pipeline faithfully reflected all four task lifecycle states (PENDING, PROCESSING, COMPLETED, FAILED) in the mobile UI.

**Family Member Role**

Family Member flows were validated across invitation management, elder health and emotion data monitoring, and all Family-specific mobile screens. Authorization enforcement for unlinked elder access (TC-FM-06) confirmed that the backend correctly applies ownership checks beyond what the client-side navigation implies. Report and chart rendering accurately reflected the seeded test data for all 8 Family UI test cases.

**Caregiver Role**

The Caregiver organizational workflow was the most structurally complex module, involving multi-party invitation chains, role elevation (OWNER vs. MEMBER within an organization), elder enrollment, and cascading data access permissions. All 23 Caregiver test cases passed, with HTTP 403 responses correctly returned in all unauthorized access scenarios (TC-CG-06, TC-CG-22). The E2E-05 scenario further validated that the multi-step enrollment workflow operates coherently when all three actor roles interact in sequence.

#### 4.5.3 Performance and Accessibility Findings

**Performance**

API response times for all standard user interactions (authentication, profile management, health data queries, family operations) fell below the 300 ms threshold under WiFi conditions, consistent with the Excellent classification defined in Section 4.3.2. The two operations exceeding this threshold — video upload and LLM inference — are inherent to the computational demands of their respective tasks and are explicitly handled asynchronously in the Helma AI architecture, ensuring that their higher latency does not impair the perceived responsiveness of the application.

UI rendering maintained a stable 60 FPS across all screens under standard interaction conditions. Chart-heavy screens (Elder Profile LineChart, Family Weekly Report) showed minor frame rate reductions to 57–58 FPS during the initial draw pass due to path calculation overhead in the fl_chart library. Network degradation testing confirmed that the application's offline-first design effectively preserved data continuity under poor connectivity, with profile data, health records, and pending SOS events correctly queued for synchronization.

**Accessibility**

The Elder role UI demonstrated strong WCAG 2.1 Level AA compliance across the majority of evaluated criteria. Touch targets for all interactive elements met or exceeded the 48 dp minimum requirement, with safety-critical elements such as the SOS button (250 dp) and the STT microphone button (72 dp) providing substantially larger interaction areas appropriate for elderly users with reduced motor precision. Font sizes and color contrast ratios were compliant across all standard content areas.

Two low-severity accessibility warnings were identified. The TTS subsystem achieved an average playback latency of 264 ms, substantially below the 500 ms target, and the STT subsystem achieved an 88% correct phrase recognition rate and a 7.2% Word Error Rate for clear Turkish speech, both meeting the defined acceptance criteria.

#### 4.5.4 Identified Issues and Recommendations

The following table summarizes all identified issues across the complete testing phase, categorized by component, severity, and recommended remediation action.

| # | Component | Finding | Severity | Recommendation |
|---|-----------|---------|----------|----------------|
| F-01 | Elder Emergency Page - Active state text | The 'GÖNDERİLDİ' confirmation text and emergency status label in the active SOS state (white on red.shade600) measure a contrast ratio of 4.2:1. This passes WCAG 2.1 AA for large text (≥ 3:1) but falls below the 4.5:1 threshold for normal-sized text. | Low | Change the emergency AppBar and active state background to `red.shade800` or `red.shade900` to achieve ≥ 4.5:1 contrast. |
| F-02 | Elder Profile (Family View) - Avatar Semantics | The CircleAvatar element displaying the elder's profile photo does not carry a Flutter Semantics label. Screen reader users (TalkBack) cannot identify the element. | Low | Wrap the CircleAvatar in a Semantics widget with a descriptive `label` property (e.g., 'Elder profile photo of {name}'). |
| F-03 | Video Upload - 3G Network Condition | Video upload for a ~12 MB, 5-second recording takes approximately 18.4 seconds under 3G throttled conditions. While asynchronous and non-blocking, the extended wait may reduce user engagement in low-connectivity environments. | Low | Consider implementing adaptive video quality/compression on the client side based on detected network bandwidth before upload initiation. |
| F-04 | Caregiver Home Page - Feature Completeness | The Caregiver Home Page renders without errors but currently displays a minimal initial layout with no organization summary, enrolled elder overview, or navigation shortcuts. | Low | Enrich the Caregiver Home Page with an organization summary card, enrolled elder count, and quick-access links to health and emotion data dashboards in a future sprint. |
| F-05 | LLM Reasoning - 3G Response Latency | LLM per-turn response time increases from 2,380 ms (WiFi) to 3,180 ms under 3G throttled conditions. Cumulative impact on a full multi-turn dialogue session adds 2–4 seconds of additional wait time. | Low | Evaluate whether an on-device or edge-cached LLM instance could reduce round-trip latency for elderly users in rural or low-connectivity environments. |

All five identified findings are classified as Low severity. None constitutes a functional failure, a security defect, or a blocking accessibility issue. Items F-01 and F-02 are targeted for remediation in the next development sprint. Items F-03, F-04, and F-05 are acknowledged as optimization opportunities within the scope of future work.

#### 4.5.5 Limitations of the Testing Process

The following limitations apply to the testing activities conducted in this phase and should be considered when interpreting the results.

- Physical device testing was not formally conducted during the CENG 407 phase. All mobile test execution was performed on Android and iOS emulators and simulators. While emulators provide a controlled and reproducible testing environment, they may not fully replicate the hardware constraints, camera characteristics, microphone behavior, or haptic feedback of physical devices used by elderly participants.
- The Speech-to-Text evaluation was conducted with a limited sample of 10 standardized phrases on an emulator with simulated audio input. Real-world STT accuracy with elderly Turkish speakers, who may exhibit slower speech, tremors, regional accents, or reduced vocal clarity, may differ from the measured 7.2% WER. A participant-based usability study with elderly users is recommended to validate STT performance under realistic conditions.
- Network condition testing was performed using Android emulator network throttling profiles, which simulate bandwidth and latency but do not fully replicate the packet loss and jitter characteristics of real mobile network environments.
- Push notification delivery testing (E2E-03) was conducted in a controlled environment with a direct network connection between the backend and the test device. Production push notification delivery times may vary depending on the notification service infrastructure and target device state.
- The LLM Reasoning Service was tested with a single locally-hosted Turkish-Gemma-9b-v0.1 model instance. Performance characteristics under concurrent user load or with a different model version were not evaluated in this testing phase.
- Emotion analysis results used in E2E testing reflect outputs from the live Multimodal AI Service. The accuracy of these outputs depends on model training quality, lighting conditions, and video quality, which were not systematically varied in the current testing phase.

#### 4.5.6 Conclusion

The mobile application testing phase of Helma AI produced consistently positive results across all evaluated dimensions. Functional testing confirmed complete role-based behavioral correctness for Elder, Family Member, and Caregiver roles with no defects. Performance testing validated that the application meets or exceeds its responsiveness targets for all standard interactions, with asynchronous design patterns successfully mitigating the impact of computationally intensive operations. Accessibility evaluation confirmed strong WCAG 2.1 Level AA compliance for the Elder role UI, with only two minor, non-blocking warnings identified for remediation.

End-to-end scenario validation demonstrated that the Helma AI system operates as a cohesive whole across its four architectural layers, with all five complete user journeys executing without critical defects. The system's key design goals — emotionally aware, accessible, and secure elderly care — are reflected in the testing outcomes: natural LLM-driven voice interaction, reliable multimodal emotion analysis, robust SOS emergency handling, and comprehensive family oversight capabilities all functioned correctly under the tested conditions.

The five identified low-severity findings, primarily related to minor accessibility refinements and optimization opportunities, represent targeted and actionable items for the remaining CENG 408 development sprint. They do not diminish the overall functional completeness or readiness of the Helma AI mobile application for the final evaluation phase.

---

## 5. Final Conclusion & Future Work

### 5.1 Conclusion

This report has presented the systematic experimental evaluation of the Helma AI system across its three principal components: the multimodal emotion recognition pipeline, the LLM Reasoning Service, and the Flutter-based mobile application. The evaluation spanned both the CENG 407 baseline phase and the CENG 408 extended development cycle, enabling a direct comparative assessment of the system's progress across two semesters of iterative development.

The AI system results demonstrate measurable and quantifiable improvement between the two phases. At the fusion level, the transition from a static weighted late fusion strategy to a Mixture of Experts gating mechanism optimized via Cross-Entropy Loss produced a meaningful increase in prediction confidence, with the peak probability for the dominant emotion rising from **0.508 to 0.581** and Shannon Entropy decreasing from **1.42 to 1.21**. These figures validate the core architectural hypothesis of the CENG 408 phase: that dynamic, confidence-aware modality weighting produces more decisive and reliable emotional classifications than static linear combination, particularly in noisy geriatric environments where individual modality signals are frequently unreliable. The domain-specific fine-tuning of the Image Adapter and the replacement of the Voice Adapter with a specialized 4-emotion model further reduced the domain gap identified in CENG 407, particularly with respect to neutral and low-arousal emotional states that are systematically misclassified by general-purpose pretrained models when applied to elderly subjects.

The LLM Reasoning Service transition from the Qwen2.5:7b baseline to the Turkish-Gemma-9b-v0.1 model resulted in qualitatively superior conversational naturalness, more accurate numerical entity extraction from Turkish natural language responses, and more context-aware empathetic feedback generation. Advanced prompt engineering, adopted in place of the originally planned QLoRA fine-tuning approach, proved sufficient to achieve the required structural compliance and behavioral consistency without additional computational overhead. The `is_final` flag mechanism and separation of `final_data` from intermediate state effectively mitigated premature session termination and hallucinated completions, both of which were observed as failure modes under the baseline configuration.

Mobile application testing produced results that validate the system's functional completeness and architectural coherence. All 96 functional test cases across the Elder, Family Member, Caregiver, and Security modules passed without defect, achieving a **100% pass rate** and satisfying all exit criteria defined in Section 4.1.8. All five end-to-end scenarios — spanning daily voice check-in, multimodal video analysis, emergency SOS dispatch, family weekly report viewing, and caregiver organizational onboarding — executed without critical defects across all four architectural layers. Performance testing confirmed that all standard API interactions average below 300 ms under WiFi conditions, UI rendering maintained a stable 60 FPS across all screens, and the TTS subsystem achieved an average playback latency of 264 ms. The STT subsystem achieved a Word Error Rate of 7.2% for clear Turkish speech and an 88% correct phrase recognition rate, both meeting defined acceptance thresholds. Accessibility evaluation confirmed strong WCAG 2.1 Level AA compliance for the Elder role UI, with only two minor, non-blocking findings identified for remediation.

Collectively, these results validate Helma AI as a technically sound and extensible framework for emotionally aware, accessible, and secure AI-assisted elderly care. The system fulfills its core design objectives: continuous emotional well-being monitoring through multimodal signal fusion, natural and cognitively accessible voice-driven daily check-in via a natively optimized Turkish LLM, robust emergency communication with family networks, and secure role-based data isolation across all user roles.

### 5.2 Limitations

Despite the positive overall findings, several limitations constrain the scope and generalizability of the results presented in this report.

The most significant limitation is the continued scarcity of elderly-specific and Turkish-specific multimodal emotion data. Although the CENG 408 phase initiated fieldwork-based data collection in collaboration with nursing home facilities, the collected dataset has not yet been fully annotated and integrated into the training pipeline at the time of this report. As a consequence, the extended training results still reflect a residual domain gap between available training distributions and the true deployment population.

Mobile testing was conducted exclusively on emulators and simulators. Physical device validation, which would capture hardware-level camera characteristics, microphone behavior, haptic feedback fidelity, and real-world thermal and performance constraints, remains pending. The STT evaluation was similarly constrained, having been conducted with a limited set of 10 standardized phrases rather than a participant-based study with actual elderly Turkish speakers exhibiting natural speech variability.

The LLM Reasoning Service was evaluated under single-instance local deployment conditions. Behavior under concurrent user load, model version drift, or cloud-hosted inference latency variability was not assessed in this phase. Offline LLM inference was not supported, meaning that the voice-based daily check-in flow is entirely unavailable without network connectivity, which represents a meaningful functional gap for elderly users in low-connectivity environments.

### 5.3 Future Work

The findings and limitations identified in this report define a concrete set of directions for the continued development of the Helma AI system.

**Elderly-specific dataset completion and integration.** The highest-priority future task is the completion of annotation and labeling for the nursing home dataset collected during CENG 408. Once integrated into the training pipeline, this domain-specific data is expected to produce the most significant accuracy improvements in the Image and Voice Adapters, directly addressing the core limitation identified across both development phases. Expanding this dataset through additional fieldwork partnerships and synthetic data augmentation techniques should be considered as a long-term research direction.

**Physical device and participant-based usability testing.** A formal usability study conducted with actual elderly participants on mid-range physical Android devices is the essential next step for validating the system's accessibility and interaction design beyond the controlled emulator environment. Such a study should specifically evaluate STT accuracy with real elderly Turkish speech patterns, TTS comprehensibility, the cognitive accessibility of the single-question dialogue policy, and the emotional response to the emergency SOS interface under naturalistic conditions.

**On-device or edge-cached LLM inference.** The current architecture routes all LLM inference through a remotely hosted model instance, rendering the voice-based check-in flow entirely dependent on network availability. Evaluating the feasibility of deploying a quantized or distilled Turkish-capable language model on-device, or at a geographically proximate edge node, would substantially improve system resilience for elderly users in rural or low-connectivity settings and reduce per-turn latency under degraded network conditions.

**Adaptive video compression for low-bandwidth uploads.** The video upload operation requires approximately 18 seconds under 3G throttled conditions for a 5-second recording. Implementing client-side adaptive compression that adjusts video quality based on detected network bandwidth prior to upload initiation would improve the usability of the video check-in feature in real-world deployment scenarios without requiring changes to the backend pipeline.

**Caregiver Home Page enrichment.** The current Caregiver Home Page renders a minimal initial layout without organization summary information, enrolled elder overviews, or quick-access navigation shortcuts. Enriching this screen with at-a-glance monitoring dashboards, alert aggregation, and direct navigation to individual elder health and emotion data would substantially improve the operational utility of the Caregiver interface.

**Accessibility remediation.** The two low-severity accessibility findings identified in Section 4.3.6 should be addressed in the next development sprint: updating the emergency active state background color from `red.shade600` to `red.shade800` or `red.shade900` to achieve full WCAG 2.1 AA compliance for normal-sized text, and wrapping the CircleAvatar profile photo element in a Flutter Semantics widget with an appropriate descriptive label to support screen reader users.

**Concurrent load and production scalability evaluation.** The LLM Reasoning Service and Multimodal AI Service were evaluated under single-user conditions throughout this report. A dedicated load testing phase targeting the AWS-hosted production endpoints should be conducted to characterize throughput, latency degradation under concurrent inference requests, and auto-scaling behavior, prior to any broader deployment.

**QLoRA fine-tuning revisit.** While advanced prompt engineering proved sufficient to meet baseline reasoning and structural compliance targets within the CENG 408 timeline, the potential performance gains from supervised fine-tuning of the Turkish-Gemma-9b-v0.1 model on domain-specific elderly care conversational data remain unexplored. As the nursing home dataset matures, a controlled comparison between the current prompt-engineered baseline and a QLoRA fine-tuned variant represents a well-motivated research direction for future development cycles. [16]

---

## References

[1] M. P. A. Ramaswamy and S. Palaniswamy, "Multimodal emotion recognition: A comprehensive review, trends, and challenges," *Wiley Interdisciplinary Reviews: Data Mining and Knowledge Discovery*, vol. 14, no. 6, p. e1563, 2024. [Online]. Available: https://wires.onlinelibrary.wiley.com/doi/abs/10.1002/widm.1563

[2] H. Lian, C. Lu, S. Li, Y. Zhao, C. Tang, and Y. Zong, "A Survey of Deep Learning-Based Multimodal Emotion Recognition: Speech, Text, and Face," *Entropy*, vol. 25, no. 10, p. 1440, 2023. [Online]. Available: https://www.mdpi.com/1099-4300/25/10/1440

[3] J. Lee and J. Allen, "Bridging the Gap: The Role of AI in Enhancing Psychological Well-Being Among Older Adults," *Psychology International*, vol. 7, no. 3, p. 68, 2025. [Online]. Available: https://www.mdpi.com/2813-9844/7/3/68

[4] A. Badawi, S. Elmoghazy, S. Choudhury, S. Elgazzar, K. Elgazzar, and A. Burhan, "A Novel Multimodal System to Predict Agitation in People with Dementia Within Clinical Settings: A Proof of Concept," *arXiv preprint arXiv:2411.08882*, 2024. [Online]. Available: https://arxiv.org/abs/2411.08882v1

[5] I. J. Goodfellow et al., "Challenges in Representation Learning: A Report on Three Machine Learning Contests," in *Proc. 20th Int. Conf. on Neural Information Processing (ICONIP)*, Lecture Notes in Computer Science, vol. 8228, Springer, 2013, pp. 117–124. [Online]. Available: https://arxiv.org/abs/1307.0414

[6] H. Cao, D. G. Cooper, M. K. Keutmann, R. C. Gur, A. Nenkova, and R. Verma, "CREMA-D: Crowd-Sourced Emotional Multimodal Actors Dataset," *IEEE Transactions on Affective Computing*, vol. 5, no. 4, pp. 377–390, 2014. [Online]. Available: https://doi.org/10.1109/TAFFC.2014.2336244

[7] S. R. Livingstone and F. A. Russo, "The Ryerson Audio-Visual Database of Emotional Speech and Song (RAVDESS): A dynamic, multimodal set of facial and vocal expressions in North American English," *PLOS ONE*, vol. 13, no. 5, p. e0196391, 2018. [Online]. Available: https://doi.org/10.1371/journal.pone.0196391

[8] D. Demszky, D. Movshovitz-Attias, J. Ko, A. Cowen, G. Nemade, and S. Ravi, "GoEmotions: A Dataset of Fine-Grained Emotions," in *Proc. 58th Annual Meeting of the Association for Computational Linguistics (ACL)*, 2020, pp. 4040–4054. [Online]. Available: https://arxiv.org/abs/2005.00547

[9] H. Bao, L. Dong, S. Piao, and F. Wei, "BEiT: BERT Pre-Training of Image Transformers," in *Proc. 10th Int. Conf. on Learning Representations (ICLR)*, 2022. [Online]. Available: https://arxiv.org/abs/2106.08254

[10] A. Baevski, Y. Zhou, A. Mohamed, and M. Auli, "wav2vec 2.0: A Framework for Self-Supervised Learning of Speech Representations," in *Advances in Neural Information Processing Systems (NeurIPS)*, vol. 33, 2020, pp. 12449–12460. [Online]. Available: https://arxiv.org/abs/2006.11477

[11] S. Schweter, "BERTurk - BERT Models for Turkish," Zenodo, 2020. [Online]. Available: https://doi.org/10.5281/zenodo.3770924

[12] Qwen Team, "Qwen2.5 Technical Report," *arXiv preprint arXiv:2412.15115*, 2024. [Online]. Available: https://arxiv.org/abs/2412.15115

[13] A. Basit, K. Hussain, M. A. Hanif, and M. Shafique, "MedAide: Leveraging Large Language Models for On-Premise Medical Assistance on Edge Devices," *arXiv preprint arXiv:2403.00830*, 2024. [Online]. Available: https://arxiv.org/abs/2403.00830

[14] YTU COSMOS Research Group, "Turkish-Gemma-9b-v0.1," Hugging Face, 2024. [Online]. Available: https://huggingface.co/ytu-ce-cosmos/Turkish-Gemma-9b-v0.1

[15] Google DeepMind, "Gemma 2: Improving Open Language Models at a Practical Size," *arXiv preprint arXiv:2408.00118*, 2024. [Online]. Available: https://arxiv.org/abs/2408.00118

[16] T. Dettmers, A. Pagnoni, A. Holtzman, and L. Zettlemoyer, "QLoRA: Efficient Finetuning of Quantized LLMs," in *Advances in Neural Information Processing Systems (NeurIPS)*, vol. 36, 2023. [Online]. Available: https://arxiv.org/abs/2305.14314

[17] W. Fedus, B. Zoph, and N. Shazeer, "Switch Transformers: Scaling to Trillion Parameter Models with Simple and Efficient Sparsity," *Journal of Machine Learning Research*, vol. 23, no. 120, pp. 1–39, 2022. [Online]. Available: https://arxiv.org/abs/2101.03961

[18] J. Ruokolainen et al., "Mobile Microservices Architecture for Remote Monitoring of Patients: A Feasibility Study," in *MEDINFO 2021: One World, One Health – Global Partnership for Digital Innovation*, Studies in Health Technology and Informatics, vol. 290, IOS Press, 2022, pp. 200–204. [Online]. Available: https://doi.org/10.3233/SHTI220061

[19] N. Surantha et al., "Intelligent Sleep Monitoring System Based on Microservices and Event-Driven Architecture," *IEEE Access*, vol. 10, pp. 42069–42080, 2022. [Online]. Available: https://doi.org/10.1109/ACCESS.2022.3167637

[20] World Wide Web Consortium (W3C), "Web Content Accessibility Guidelines (WCAG) 2.1," W3C Recommendation, Jun. 2018. [Online]. Available: https://www.w3.org/TR/WCAG21/