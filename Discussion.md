# Helma AI - HealthMate AI Powered Elderly Care Assistant

## Discussion

> 📄 **PDF Version:** Click [here](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-Helma-AI-HealthMate-AI-Powered-Elderly-Care-Assistant/blob/main/Documents/Discussion.pdf) to access the original PDF document.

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

**Date:** 24.04.2026

---

## Table of Contents

- [1. Introduction](#1-introduction)
- [2. Interpretation of Results](#2-interpretation-of-results)
  - [2.1 Multimodal Emotion Recognition and Mixture of Experts Performance](#21-multimodal-emotion-recognition-and-mixture-of-experts-performance)
  - [2.2 LLM Reasoning Service and Advanced Prompt Engineering](#22-llm-reasoning-service-and-advanced-prompt-engineering)
  - [2.3 End-to-End Mobile Integration Success](#23-end-to-end-mobile-integration-success)
- [3. Analysis of System Limitations](#3-analysis-of-system-limitations)
  - [3.1 Elderly-Focused and Turkish Multimodal Dataset Scarcity](#31-elderly-focused-and-turkish-multimodal-dataset-scarcity)
  - [3.2 Offline Operation and Network Dependency Constraints](#32-offline-operation-and-network-dependency-constraints)
  - [3.3 Speech-to-Text Recognition Variability](#33-speech-to-text-recognition-variability)
- [4. Ethical Concerns](#4-ethical-concerns)
  - [4.1 Continuous Surveillance and Privacy Concerns](#41-continuous-surveillance-and-privacy-concerns)
  - [4.2 AI Hallucinations and Medical Boundaries](#42-ai-hallucinations-and-medical-boundaries)
- [5. Scalability](#5-scalability)
  - [5.1 Deployment of Cloud Based Microservice Architecture](#51-deployment-of-cloud-based-microservice-architecture)
  - [5.2 Asynchronous Processing Pipelines and Concurrent Load](#52-asynchronous-processing-pipelines-and-concurrent-load)
  - [5.3 Future Vision - Edge Computing](#53-future-vision---edge-computing)
- [6. Conclusion](#6-conclusion)

---

## 1. Introduction

This report presents the discussion of the experimental results obtained during the CENG 408 development phase of Helma AI, a multimodal AI-powered elderly care assistant. Building upon the baseline implementation established in CENG 407, this document interprets the findings across three core system components: the multimodal emotion recognition pipeline, the LLM Reasoning Service, and the Flutter-based mobile application. The discussion addresses the significance of the architectural transitions made between the two development phases, critically evaluates the system's performance in the context of its design objectives, and examines the limitations and ethical considerations that arise from deploying an AI-assisted monitoring system in real-world elderly care environments. Finally, the scalability of the current architecture and the future directions required to bring the system to production readiness are analyzed.

---

## 2. Interpretation of Results

### 2.1 Multimodal Emotion Recognition and Mixture of Experts Performance

The transition from the static weighted late fusion architecture implemented in CENG 407 to the **Mixture of Experts (MoE) gating mechanism** optimized via Cross-Entropy Loss in CENG 408 represents an architecturally significant advancement in the Helma AI multimodal pipeline. In the CENG 407 baseline, the late fusion strategy combined the softmax outputs of the Image, Voice, and Text Adapters using fixed linear weights, without any mechanism to account for the reliability of individual modality signals at inference time. This design, while straightforward, produced a diluted probability distribution: even when visual cues strongly indicated a particular emotional state such as sadness, the static weighting allowed a low-confidence or noisy audio stream to attenuate the overall prediction, yielding a peak probability of only **0.508** and a Shannon Entropy of **1.42**.

The CENG 408 MoE architecture directly addresses this limitation by learning dynamic gating weights through Cross-Entropy Loss optimization. The gating network evaluates the confidence and entropy of each modality's output distribution at runtime and adjusts the contribution of each expert accordingly. In scenarios where the audio modality exhibits high uncertainty — a condition frequently encountered with elderly speakers whose vocal characteristics introduce wide variance in acoustic emotion classifiers — the gating network attenuates the acoustic stream's influence rather than allowing it to corrupt the final prediction. The quantitative impact of this mechanism is evident in the confidence score comparison: the MoE model reduced the audio confidence weight from **0.061** in the baseline to **0.032** in the final configuration, simultaneously raising the dominant emotion's peak probability to **0.581** and reducing Shannon Entropy to **1.21**. These results confirm that the MoE architecture produces more decisive, more stable, and more trustworthy emotional classifications by filtering unreliable modality signals rather than passively averaging them. For a healthcare-adjacent system monitoring the emotional well-being of elderly individuals, this improvement in prediction sharpness directly translates to more reliable inputs for the caregiver reporting and LLM reasoning layers.

### 2.2 LLM Reasoning Service and Advanced Prompt Engineering

The LLM Reasoning Service forms the conversational core of the Helma AI system, mediating the daily check-in interaction between elderly users and the backend through natural language. In the CENG 407 baseline, this service was implemented using **Qwen2.5:7b**, a general-purpose 7-billion parameter model hosted locally via Ollama. While the Qwen model was capable of maintaining JSON schema compliance and adhering to the single-question-per-turn dialogue policy through system prompt engineering, its performance in nuanced Turkish conversational contexts was limited. The model occasionally required unusually rigid prompt constraints to prevent the leakage of internal system terminology into user-facing dialogue, and its generation of empathetic, contextually appropriate feedback in Turkish was inconsistent.

The CENG 408 phase replaced this baseline with **ytu-ce-cosmos/Turkish-Gemma-9b-v0.1**, a 9-billion parameter model developed by the COSMOS Research Group at Yildiz Technical University. Built upon the Gemma-2-9b architecture and further adapted through continual pre-training, supervised fine-tuning, and direct preference optimization on Turkish corpora, this model provides substantially stronger native Turkish linguistic capabilities. The practical impact of this upgrade was immediately observable in empirical testing: the model demonstrated higher precision in numerical entity extraction from natural Turkish responses, correctly mapping phrases such as "1.5 litre içtim" to structured numerical values within the required JSON schema, and generated empathetic feedback that was more context-aware and conversationally natural compared to the baseline.

Critically, the originally planned QLoRA fine-tuning approach was **superseded by advanced prompt engineering**, which proved sufficient to achieve all required reasoning and structural accuracy targets without additional computational overhead. The iterative refinement of system instructions enabled the model to consistently enforce the single-question-per-turn constraint across all tested dialogue sessions, as validated in TC-EL-36 and E2E-01, where zero single-question constraint violations and zero internal terminology leakage events were recorded across the full check-in session. The `is_final` flag mechanism and the explicit separation of `final_data` from intermediate conversational state further mitigated the hallucinated completion behaviors observed in the baseline configuration, ensuring that the model does not prematurely terminate a session before all routine items have been addressed. In a system designed for elderly users who may communicate in indirect, non-linear, or abbreviated ways, this behavioral reliability is of particular clinical significance.

### 2.3 End-to-End Mobile Integration Success

The mobile application testing phase produced results that validate the functional completeness and architectural coherence of the Helma AI system. All **96 functional test cases** across the Elder, Family Member, Caregiver, and Security modules passed without defect, yielding a **100% pass rate** and satisfying all exit criteria defined in the testing protocol. This outcome confirms that the system fulfills its role-based behavioral specifications across the full spectrum of user interactions, from profile management and Health Connect synchronization to voice-based AI assistant dialogue and multimodal video emotion analysis.

A particularly notable aspect of the mobile integration results is the successful handling of asynchronous operations without disrupting user experience continuity. Computationally intensive workflows — specifically video upload for emotion analysis (E2E-02) and LLM inference during voice check-in (E2E-01) — are fully decoupled from the UI thread through callback-based asynchronous architectures. In the case of the emotion analysis pipeline, the mobile client dispatches a multipart video upload, receives an HTTP 202 Accepted response with an analysis identifier, and subsequently polls the analysis status endpoint at regular intervals until the Multimodal AI Service completes processing and posts the result via callback. The full PENDING-to-PROCESSING-to-COMPLETED lifecycle was observed to complete within **52 seconds** under WiFi conditions, with all state transitions correctly reflected in the mobile UI. The Family Member interface was confirmed to display the updated emotion distribution immediately upon accessing the Elder's profile page following analysis completion. This non-blocking architecture ensures that neither video upload nor AI inference imposes perceptible latency on standard navigation or interaction flows, a design requirement of particular importance for elderly users whose tolerance for unresponsive interfaces is lower than that of the general mobile application user population.

---

## 3. Analysis of System Limitations

### 3.1 Elderly-Focused and Turkish Multimodal Dataset Scarcity

The most persistent and consequential limitation of the Helma AI system is the scarcity of multimodal emotion datasets that are simultaneously elderly-specific and Turkish-language-oriented. This constraint was identified during the CENG 407 design phase and remained a limiting factor throughout the CENG 408 experimental cycle. The primary training datasets employed across both phases — FER-2013 for the Image Adapter, CREMA-D and RAVDESS for the Voice Adapter, and GoEmotions combined with TTC-3600 for the Text Adapter — were collected from general-population subjects under controlled recording conditions. These datasets do not capture the distinctive physiological and prosodic characteristics of elderly individuals, including:

- Skin laxity and deep-set wrinkles that alter the geometry of facial expressions
- Reduced vocal intensity and increased tremor in speech
- Slower, less syntactically complex conversational patterns characteristic of elderly Turkish speakers

The practical consequence of this domain gap was directly observable in the CENG 407 baseline evaluation: the vision model systematically misclassified neutral elderly facial expressions as negative emotional states, and the audio model exhibited high variance when processing Turkish geriatric speech. While the CENG 408 phase initiated fieldwork-based data collection in collaboration with nursing home and elderly care facilities — with all data collected under informed consent in full compliance with ethical requirements — the resulting dataset had not been fully annotated and integrated into the training pipeline at the time of this report. This means that the extended training results presented in this report still reflect a residual domain gap between the training distribution and the true deployment population. Until a sufficiently large, properly annotated, elderly-specific Turkish multimodal corpus is available for training, the system's emotion recognition performance on real elderly users will remain bounded by the generalization limits of general-population pretrained weights, and evaluation claims based on benchmark datasets will incompletely characterize real-world accuracy.

### 3.2 Offline Operation and Network Dependency Constraints

The Helma AI system's architecture is fundamentally dependent on network connectivity for its two highest-value user-facing features: the LLM-driven voice assistant daily check-in and the multimodal video emotion analysis pipeline. Both services route inference through remotely hosted model instances — the Turkish-Gemma-9b-v0.1 model served via AWS infrastructure for the LLM Reasoning Service, and the Multimodal AI Service deployed on AWS for video analysis — meaning that neither capability is available when the user's device lacks a stable internet connection.

This dependency represents a meaningful functional gap for the intended deployment population. Elderly users in rural regions of Turkey, in assisted living facilities with poor WiFi coverage, or in domestic environments where mobile data connectivity is limited to 3G or below, may find the system's most distinctive features consistently unavailable. Network condition testing confirmed that:

- LLM dialogue response times increase from **2,380 ms** under WiFi to **3,180 ms** under 3G throttled conditions, adding cumulative latency across a multi-turn check-in session
- Video upload for a typical 5-second recording extends to approximately **18.4 seconds** under 3G, a duration that may discourage regular engagement with the video check-in feature
- In complete offline conditions, both the voice assistant and video analysis flows are entirely unavailable, with the system surfacing informative error messages but offering no functional fallback

For a system designed to serve as a continuous elderly care assistant, rather than a conditionally available application, this network dependency constitutes the primary barrier to full-time deployment in real-world home environments.

### 3.3 Speech-to-Text Recognition Variability

The speech recognition component of the Helma AI voice assistant pipeline introduces a source of variability that is particularly pronounced when applied to elderly Turkish speakers. The STT evaluation conducted during the CENG 408 testing phase — which measured a Word Error Rate of **7.2%** for clear speech and **9.8%** for slower speech using 10 standardized Turkish phrases — was performed with simulated audio input on an emulator rather than with actual elderly participants under naturalistic conditions. This testing protocol, while providing reproducible baseline measurements, does not capture the full range of acoustic variability characteristic of the target user population.

Elderly speakers commonly exhibit a set of vocal characteristics that degrade STT accuracy beyond what is captured by standardized phrase testing. These include:

- **Slower speech rates** that may not align with the silence detection and segmentation thresholds of standard speech recognition models
- **Tremor in the voice** caused by age-related changes in vocal cord tension
- **Reduced articulatory precision** resulting in unclear consonant boundaries
- **Regional Turkish accents** that may differ substantially from the acoustic models on which the STT system was trained
- **Non-standard conversational patterns**, including incomplete sentences and colloquial or archaic Turkish vocabulary, that increase the likelihood of recognition errors and transcription ambiguity

The LLM Reasoning Service's follow-up question mechanism provides a compensatory layer for handling vague or unclear transcriptions, as confirmed in TC-EL-37, but cannot fully recover from severely erroneous transcriptions where the semantic intent of the user's response is distorted by multiple recognition errors. A participant-based STT evaluation study with actual elderly Turkish speakers is needed to characterize the true error rate profile of the system and identify the specific acoustic conditions that require targeted mitigation.

---

## 4. Ethical Concerns

### 4.1 Continuous Surveillance and Privacy Concerns

The Helma AI system's core monitoring functionality — which involves capturing video recordings of elderly individuals in their home environment for multimodal emotion analysis, and audio recordings through the voice assistant interface — raises substantive concerns regarding privacy, autonomy, and the potential for surveillance-related discomfort. Elderly individuals who are the primary subjects of the system's monitoring have a legitimate interest in controlling when they are observed, by whom their data is accessible, and how long it is retained. A system that operates through continuous or frequent video and audio capture in a domestic setting may generate feelings of being watched that undermine the sense of privacy and personal agency that is central to dignified independent living.

The Helma AI architecture incorporates several measures to mitigate these concerns:

- All video and audio data is stored on **Azure Blob Storage** in anonymized form in compliance with **KVKK**, the Turkish Personal Data Protection Law, which governs the collection, processing, and retention of personal data in Turkey
- The system's **role-based access control** architecture ensures that raw video recordings and emotion analysis results are accessible only to explicitly authorized family members and caregivers who have been enrolled through a consent-based invitation workflow, rather than being broadly visible to institutional administrators or third parties
- The **video check-in interaction is user-initiated** rather than continuous, meaning that the system does not passively record the home environment but processes video only when the elderly user actively engages with the check-in feature

These design choices represent a deliberate effort to balance the clinical utility of multimodal monitoring with the privacy expectations of elderly users. However, as the system evolves toward more frequent or passive monitoring scenarios, a formal privacy impact assessment conducted in consultation with the target user population and relevant ethics oversight bodies will be necessary to ensure that mitigations remain proportionate to the data collection activities involved.

### 4.2 AI Hallucinations and Medical Boundaries

The Helma AI system operates in proximity to clinical care contexts, as it monitors the emotional well-being of elderly individuals and generates reports that are reviewed by family members and caregivers. This proximity creates an ethical obligation to clearly define and enforce the system's boundaries as a supportive monitoring tool rather than a diagnostic or clinical decision-making instrument. The LLM Reasoning Service, despite its strong performance in structured daily routine assessment tasks, is subject to the **hallucination behaviors** that affect all large language model systems: the generation of plausible but factually incorrect or contextually inappropriate outputs that may mislead users who are not trained to evaluate the reliability of AI-generated content.

In the context of elderly care, the most consequential manifestation of hallucination risk is the potential for the LLM to generate responses that imply a medical assessment, provide health-related guidance, or suggest clinical interpretations of emotional state data that exceed the system's validated capabilities. To mitigate this risk, the Helma AI architecture enforces several structural safeguards:

- The **`is_final` flag mechanism** ensures that the model concludes a daily check-in session only when all defined routine items have been addressed through explicit user responses, preventing premature session closure that might result in incomplete or inferred data being stored as a completed routine log
- **JSON schema validation** at the backend layer ensures that the model's structured output conforms to the defined data contract before persistence, preventing malformed or semantically anomalous outputs from propagating to family and caregiver interfaces
- **System prompt engineering** applied to the Turkish-Gemma-9b-v0.1 model explicitly constrains the model's conversational domain to daily routine assessment and emotional check-in, and prohibits the generation of medical advice, diagnostic language, or clinical recommendations

These constraints were confirmed to be effective in testing, with TC-EL-39 verifying that no internal system terminology or clinical language appeared in any dialogue turn. Nevertheless, the system documentation and user interfaces should clearly communicate to all user roles that Helma AI provides supportive contextual data rather than clinical diagnoses, and that any concerns identified through the system's monitoring outputs should be directed to qualified healthcare professionals.

---

## 5. Scalability

### 5.1 Deployment of Cloud Based Microservice Architecture

The transition from local development environments to **AWS cloud infrastructure** undertaken in the CENG 408 phase is the foundational step in the Helma AI system's path toward real-world scalability. During the CENG 407 phase, both the Multimodal AI Service and the LLM Reasoning Service were hosted on a single local workstation equipped with an NVIDIA RTX 4060 Ti GPU — a configuration that provided sufficient capacity for development and internal testing but imposed hard limits on concurrent request handling, availability, and geographic accessibility. The migration of both services to AWS endpoints in CENG 408 decouples inference capacity from local hardware constraints and aligns the system with the cloud-native architectural principles established in the original CENG 407 design specification.

The microservice decomposition of the Helma AI backend — with the Spring Boot orchestration layer, the Multimodal AI Service, and the LLM Reasoning Service operating as independent, independently deployable services communicating through well-defined REST interfaces — provides the structural foundation for horizontal scaling. Each service can be scaled independently based on its specific load profile:

- The **Spring Boot backend**, which handles authentication, profile management, health data operations, and role-based access control, has a substantially different throughput requirement than the Multimodal AI Service, which performs computationally intensive video analysis on demand
- **AWS infrastructure** enables the application of auto-scaling policies calibrated to each service's resource utilization patterns, ensuring that capacity is allocated proportionally to actual demand rather than being statically provisioned for peak load
- The production deployment of the Spring Boot backend on **Azure App Service** with **MongoDB Atlas** as the managed database layer further removes the operational overhead of database administration from the development team, allowing engineering effort to be focused on application-layer improvements

This cloud-native deployment model positions the Helma AI system to accommodate a growing user base without requiring proportional increases in operational complexity.

### 5.2 Asynchronous Processing Pipelines and Concurrent Load

The scalability of the Helma AI system under concurrent multi-user load is significantly supported by the **callback-based asynchronous architecture** that governs the two most computationally intensive operations in the system: video-based multimodal emotion analysis and LLM inference during daily check-in sessions. In a deployment scenario serving multiple simultaneous users — including multiple Elder users initiating video check-ins, Family Members retrieving historical data, and Caregiver organizations accessing enrolled elder dashboards — a synchronous request-response architecture for video analysis and LLM inference would create severe bottlenecks, as the Spring Boot API would be forced to hold open HTTP connections for the duration of model inference, exhausting connection pool capacity and degrading response times for all concurrent users.

The Helma AI architecture resolves this problem through explicit asynchronous decoupling:

1. When an Elder uploads a video for emotion analysis, the Spring Boot backend immediately returns an **HTTP 202 Accepted** response with an analysis identifier and dispatches the processing request to the Multimodal AI Service as a background task
2. The mobile client **polls the analysis status endpoint** independently, and the Multimodal AI Service posts the completed result to a callback URL upon inference completion
3. This design ensures that the API's request-handling threads are **never occupied waiting** for model inference to complete, preserving throughput capacity for concurrent users

The end-to-end scenario testing confirmed the correct operation of this callback pipeline, with the PENDING-to-COMPLETED lifecycle completing within **52 seconds** under WiFi conditions and all intermediate status transitions correctly propagated to the mobile client. As the user base grows, this architecture allows the Multimodal AI Service to be scaled horizontally by increasing the number of inference worker instances without modifying the API layer, and task queuing mechanisms such as **AWS SQS** can be introduced to buffer demand spikes without dropping requests during periods of elevated concurrent load.

### 5.3 Future Vision - Edge Computing

The most significant scalability opportunity identified for the future evolution of the Helma AI system is the deployment of **language model inference at the network edge or directly on device**, rather than exclusively through centralized cloud endpoints. The current architecture routes all LLM dialogue requests through a remotely hosted model instance, introducing round-trip network latency on every dialogue turn and rendering the voice assistant feature entirely unavailable in offline or low-connectivity conditions. For elderly users in rural settings, in residential care facilities with unreliable connectivity, or in any environment where network quality is variable, this dependency represents both a usability barrier and a service reliability risk.

Advances in model quantization, knowledge distillation, and mobile-optimized inference runtimes have made the deployment of capable language models on edge hardware increasingly feasible. A quantized variant of the Turkish-Gemma-9b-v0.1 model, or a smaller distilled model trained specifically for the Helma AI daily check-in task, could plausibly be deployed on a mid-range Android device or a low-power edge node co-located with the user's home network. Such a deployment would:

- **Eliminate the network latency component** of LLM response time, currently averaging 2,380 ms under WiFi and increasing to 3,180 ms under 3G conditions, reducing the perceived conversational delay to the inference computation time alone
- **Allow the voice assistant to operate in fully offline conditions**, removing the connectivity dependency that currently represents the system's primary availability limitation
- **Reduce per-session inference costs** associated with cloud-hosted model serving, improving the economic sustainability of the system at scale

Edge computing integration represents the most architecturally impactful future direction for the Helma AI system's scalability roadmap, directly addressing the offline constraint limitation while simultaneously improving response time and reducing operational cost.

---

## 6. Conclusion

The discussion presented in this report demonstrates that the Helma AI system has achieved meaningful and measurable progress between the CENG 407 and CENG 408 development phases. The transition to a Mixture of Experts fusion architecture, the adoption of a natively Turkish-optimized large language model, and the successful end-to-end integration of all system components into a fully functional mobile application collectively validate the core design objectives of the project.

At the same time, the discussion identifies **dataset scarcity**, **network dependency**, and **STT variability** as the most consequential limitations that must be addressed before the system can be deployed in real-world elderly care settings. Ethical safeguards around privacy and AI boundaries are in place but require ongoing evaluation as the system scales. The cloud-native microservice architecture and the asynchronous processing pipeline provide a solid foundation for scalability, with edge computing representing the most impactful direction for future development.

Overall, Helma AI stands as a technically sound and ethically considered framework, with a clearly defined roadmap for the improvements necessary to realize its full potential as a continuous, accessible, and trustworthy elderly care assistant.
