# Helma AI - HealthMate AI Powered Elderly Care Assistant

## Conclusion & Future Work

> 📄 **PDF Version:** Click [here](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-Helma-AI-HealthMate-AI-Powered-Elderly-Care-Assistant/blob/main/Documents/Conclusion%20%26%20Future%20Work.pdf) to access the original PDF document.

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

**Date:** 15.05.2026

---

## Table of Contents

- [Abstract](#abstract)
- [1. Introduction](#1-introduction)
- [2. Conclusion](#2-conclusion)
  - [2.1 Contributions](#21-contributions)
    - [2.1.1 Mixture of Experts Multimodal Fusion Architecture](#211-mixture-of-experts-multimodal-fusion-architecture)
    - [2.1.2 Turkish-Optimized LLM Reasoning Service](#212-turkish-optimized-llm-reasoning-service)
    - [2.1.3 Cloud-Native Microservice Deployment](#213-cloud-native-microservice-deployment)
    - [2.1.4 Fully Integrated Elderly Care Mobile Application](#214-fully-integrated-elderly-care-mobile-application)
  - [2.2 Lessons Learned](#22-lessons-learned)
    - [2.2.1 Domain Gap in Elderly-Specific Multimodal Data](#221-domain-gap-in-elderly-specific-multimodal-data)
    - [2.2.2 Prompt Engineering vs. Fine-Tuning Trade-offs](#222-prompt-engineering-vs-fine-tuning-trade-offs)
    - [2.2.3 Asynchronous Architecture for AI-Heavy Mobile Systems](#223-asynchronous-architecture-for-ai-heavy-mobile-systems)
    - [2.2.4 Ethical and Privacy Considerations in Elderly Monitoring](#224-ethical-and-privacy-considerations-in-elderly-monitoring)
  - [2.3 Applications](#23-applications)
    - [2.3.1 Periodic Emotion and Wellness Monitoring](#231-periodic-emotion-and-wellness-monitoring)
    - [2.3.2 Structured Data Summaries for Family and Caregiver Support](#232-structured-data-summaries-for-family-and-caregiver-support)
    - [2.3.3 Voice-Activated Virtual Assistant for Accessibility-Challenged Users](#233-voice-activated-virtual-assistant-for-accessibility-challenged-users)
- [3. Future Work](#3-future-work)
  - [3.1 Elderly-Specific Dataset Completion and Integration](#31-elderly-specific-dataset-completion-and-integration)
  - [3.2 On-Device and Edge LLM Inference](#32-on-device-and-edge-llm-inference)
  - [3.3 Participant-Based Usability Testing with Elderly Users](#33-participant-based-usability-testing-with-elderly-users)
  - [3.4 STT Enhancement for Elderly Turkish Speech](#34-stt-enhancement-for-elderly-turkish-speech)
  - [3.5 Concurrent Load and Production Scalability Evaluation](#35-concurrent-load-and-production-scalability-evaluation)
  - [3.6 QLoRA Fine-Tuning as a Research Direction](#36-qlora-fine-tuning-as-a-research-direction)
- [References](#references)

---

## Abstract

Helma AI is an artificial intelligence-based mobile assistant designed to support elderly care by integrating multimodal data processing and large language model capabilities. This report presents the concluding evaluation of the system's evolution from the CENG 407 design phase to the CENG 408 development phase, focusing on the Mixture of Experts MoE-based emotion recognition pipeline, the Turkish-optimized LLM reasoning service, and the successful end-to-end integration of the cloud-native microservice architecture with the asynchronous mobile application. In addition, current limitations such as offline operation constraints, Speech-to-Text variability, and elderly-specific Turkish multimodal dataset scarcity are discussed. These limitations define a strategic roadmap for future work, including domain-specific model fine-tuning, participant-based usability testing, production scalability evaluation, and edge computing solutions. Overall, Helma AI demonstrates a scalable and accessible foundation for AI-assisted elderly care by combining multimodal emotion analysis, natural Turkish interaction, and caregiver-oriented reporting.

---

## 1. Introduction

Helma AI is a comprehensive artificial intelligence-based elderly care assistant designed to address the growing need for accessible, supportive, and emotionally aware care technologies for older adults [3]. By integrating multimodal data processing with large language model capabilities, the system aims to support elderly individuals, family members, and caregivers through emotional well-being monitoring, daily routine assessment, and structured caregiver-oriented reporting [1], [2].

The conceptual design and foundational architecture established during the CENG 407 phase were transformed into a functional ecosystem during the CENG 408 development phase through technical implementation, system integration, and optimization efforts. In this process, the project evolved from an architectural and methodological design into an end-to-end mobile healthcare assistant supported by a cloud-native microservice infrastructure.

This report provides a final synthesis of the project from the initial design stage to final delivery. The main focus is placed on the Mixture of Experts MoE-based emotion analysis pipeline, the Turkish-optimized Large Language Model reasoning service, and the successful mobile integration of asynchronous AI workflows. In the following sections, the project's technical contributions are summarized, current limitations such as elderly-specific dataset scarcity and network dependency are evaluated, and a strategic roadmap for future work is presented to improve the long-term reliability, scalability, and usability of Helma AI.

---

## 2. Conclusion

The Helma AI project has successfully realized its fundamental objective: developing a robust, emotionally aware, and multimodal artificial intelligence assistant tailored for elderly care. Throughout the CENG 408 development phase, the system transitioned from the conceptual and architectural baseline established in CENG 407 into a fully functional, end-to-end integrated cloud-native ecosystem. This evolution validates the technical feasibility and practical applicability of combining advanced multimodal emotion recognition with specialized natural language processing for elderly care support.

A major technical milestone of this study is the implementation of the Mixture of Experts gating mechanism for multimodal fusion [14]. By dynamically weighting visual, audio, and textual inputs based on their reliability, the MoE architecture effectively mitigated the negative impact of noisy or uncertain modality signals, particularly the variability observed in elderly speech and acoustic emotion recognition. Furthermore, transitioning the LLM Reasoning Service to the Turkish-Gemma-9b-v0.1 model marked a significant improvement in the system's linguistic naturalness, Turkish understanding, and empathetic engagement [11], [12]. Through advanced prompt engineering, the system successfully adhered to strict conversational constraints, such as the single-question-per-turn rule, and reliably generated schema-compliant structured JSON outputs for caregiver-oriented reporting without requiring immediate QLoRA fine-tuning.

From a software engineering perspective, the project demonstrated strong integration success. The cloud-native microservice backend, built with Spring Boot, communicated effectively with the Flutter-based mobile client, the multimodal AI service, and the LLM reasoning service. The implementation of asynchronous processing pipelines ensured that computationally intensive AI tasks, such as video upload and emotion analysis, were handled efficiently without blocking the user interface. This design decision is especially important for elderly users, for whom responsiveness, simplicity, and low cognitive load are critical usability requirements.

In conclusion, the successful execution of the functional testing process confirms that Helma AI meets its designated accessibility, security, and performance criteria. While current limitations remain, particularly elderly-specific Turkish dataset scarcity, Speech-to-Text variability, and offline operation constraints, the current state of Helma AI establishes a scalable, ethically aware, and technically rigorous foundation for future AI-assisted gerontechnology applications.

### 2.1 Contributions

This section details the core technical contributions and architectural milestones achieved during the development of Helma AI. Building on the foundational design from CENG 407, the project's evolution in CENG 408 focused on three primary pillars: enhancing multimodal decision-making, optimizing linguistic naturalness for Turkish interactions, and establishing a robust cloud-native infrastructure. The following sub-sections elaborate on how these contributions collectively transform Helma AI into a functional healthcare assistant, starting with the implementation of the Mixture of Experts fusion architecture.

#### 2.1.1 Mixture of Experts Multimodal Fusion Architecture

The most architecturally significant contribution of the CENG 408 phase to the multimodal AI pipeline is the replacement of the static weighted late fusion strategy with a Mixture of Experts gating mechanism optimized via Cross-Entropy Loss [14]. In the CENG 407 baseline, the final prediction was computed as a fixed linear combination of the softmax outputs from the Image, Voice, and Text Adapters, without any mechanism to account for the varying reliability of each modality at inference time [1], [2]. This design produced a diluted probability distribution: even when visual cues strongly indicated a particular emotional state, a noisy or low-confidence audio stream could attenuate the dominant prediction, yielding a peak probability of only 0.508 and a Shannon Entropy of 1.42.

The MoE architecture directly addresses this limitation by learning dynamic gating weights through Cross-Entropy Loss optimization. The gating network evaluates the confidence and entropy of each modality's output distribution at runtime, adjusting each expert's contribution accordingly. In the context of elderly users, whose vocal characteristics introduce wide variance in acoustic emotion classifiers, this mechanism is particularly impactful: when the audio modality exhibits high uncertainty, the gating network attenuates its influence rather than passively averaging it into the final prediction. Quantitatively, the MoE model reduced the audio confidence weight from 0.061 in the baseline to 0.032 in the final CENG 408 configuration, raising the dominant emotion's peak probability to 0.581 and reducing Shannon Entropy to 1.21. These results confirm that the MoE architecture produces more decisive, stable, and clinically trustworthy emotional classifications by filtering unreliable modality signals rather than diluting high-confidence predictions with noisy ones.

In parallel with the fusion architecture upgrade, the Voice Adapter underwent a complete model replacement to address the Turkish language and geriatric acoustic bottlenecks identified during CENG 407 baseline evaluation. The updated configuration employs a specialized 4-emotion audio model with a Label Mapping Strategy to project the reduced acoustic emotion taxonomy onto the broader Ekman6+Neutral schema used throughout the system. This change substantially improved the stability of the audio modality's contribution to the fusion layer, reducing the frequency of high-entropy audio distributions that previously triggered unnecessary confidence attenuation.

At the data level, the CENG 408 phase initiated the collection of an original domain-specific dataset targeting Turkish-speaking elderly individuals, conducted in collaboration with nursing home and elderly care facilities. All data was collected under explicit informed consent and in full compliance with applicable ethical and privacy requirements. Although the annotation and integration of this dataset into the training pipeline was not fully completed within the CENG 408 timeline, its collection represents a foundational contribution toward closing the domain gap that has been the most persistent limitation of the Helma AI multimodal pipeline since its inception.

#### 2.1.2 Turkish-Optimized LLM Reasoning Service

The LLM Reasoning Service of the Helma AI system underwent a significant architectural upgrade during the CENG 408 phase. The baseline model employed in CENG 407, Qwen2.5:7b, was replaced by Turkish-Gemma-9b-v0.1, developed by the COSMOS Research Group at Yıldız Technical University [11]. This 9-billion parameter model is built upon the Gemma-2-9b architecture and was specifically adapted for Turkish through a multi-stage training pipeline encompassing continual pre-training, supervised fine-tuning (SFT), and direct preference optimization (DPO) [12], [13].

This model transition addressed several critical deficiencies identified during the CENG 407 evaluation phase and introduced measurable improvements across four dimensions of reasoning service performance.

**Native Linguistic Capabilities:** The multi-stage Turkish adaptation pipeline of Turkish-Gemma-9b-v0.1 produced substantially superior conversational naturalness compared to the general-purpose Qwen2.5:7b baseline. The model demonstrated greater sensitivity to colloquial Turkish expressions, indirect sentence structures, and the abbreviated response patterns characteristic of elderly speakers, reducing the frequency of contextually inappropriate outputs that were observed during CENG 407 evaluations.

**Precise Entity Extraction:** The updated model demonstrated high precision in numerical and categorical entity extraction from Turkish natural language inputs. Wellness-relevant responses such as "1.5 litre içtim" were accurately mapped to structured numerical values within the JSON output schema, improving the reliability of downstream wellness report generation without requiring additional post-processing correction layers.

**Hallucination Mitigation:** A structured session termination mechanism was implemented through the introduction of an `is_final` flag and the separation of `final_data` fields within the output schema. This design ensured that the model concluded check-in sessions only after all routine wellness items had been explicitly addressed, substantially reducing the rate of premature or hallucinated session completions that had been observed with the CENG 407 baseline configuration.

**Empathetic Feedback Generation:** The generation of supportive conversational responses became more contextually aware under the updated model. Positive user behaviors were acknowledged and reinforced through responses that reflected genuine conversational continuity rather than templated outputs, improving the naturalness and perceived quality of the assistant interaction from the perspective of elderly users.

#### 2.1.3 Cloud-Native Microservice Deployment

Helma AI adopts a cloud-native microservice deployment architecture to ensure scalability, modularity, fault isolation, and maintainability across all system components [15]. Rather than deploying the entire system as a monolithic application, the project separates critical functionalities into independently deployable services, including the Backend Server, Multimodal AI Service Layer, and LLM Reasoning Service. This architectural decision aligns with modern healthcare-oriented distributed systems that require asynchronous processing, real-time responsiveness, and high service reliability [15].

The backend infrastructure was containerized using Docker-based deployment strategies, allowing reproducible environments across development and staging systems. Each service exposes isolated RESTful APIs and communicates through secure HTTP-based interfaces. MongoDB Atlas was selected as the centralized cloud database due to its scalability, flexible document structure, and support for distributed access patterns. Azure Blob Storage was integrated for secure storage of multimedia files such as uploaded emotion-analysis videos and profile images.

To support AI-intensive workloads without blocking user interactions, asynchronous communication mechanisms were employed throughout the system. Long-running multimodal emotion analysis tasks operate through a callback-driven pipeline in which the backend creates an analysis task, forwards metadata to the AI server, and receives results asynchronously after processing completion. This design minimizes API blocking time and improves responsiveness under concurrent workloads.

The microservice-oriented deployment also improves extensibility. Since the Multimodal AI Service and LLM Reasoning Service operate independently from the backend, future upgrades to AI models or reasoning pipelines can be deployed without requiring changes to the mobile application or database layer. This modularity significantly reduces maintenance complexity and supports iterative experimentation during research and development stages.

Furthermore, observability and reliability mechanisms were integrated into the deployment architecture. Health-check endpoints, structured logging, analysis identifiers, and centralized audit trails were incorporated to simplify debugging and monitor service health during runtime. The architecture is also compatible with future orchestration technologies such as Kubernetes and distributed monitoring stacks including Prometheus and Grafana.

### Cloud-Native Deployment Components Table

| Component | Technology Used | Responsibility |
|-----------|----------------|----------------|
| Mobile Client | Flutter | User interaction and multimedia capture |
| Backend Server | Spring Boot | Authentication, orchestration, reporting |
| Database | MongoDB Atlas | Distributed NoSQL data persistence |
| Multimedia Storage | Azure Blob Storage | Secure video/image storage |
| Multimodal AI Service | Python-based AI Service | Emotion recognition and fusion |
| LLM Reasoning Service | Turkish-Gemma-9b-v0.1 (via Ollama) | Conversational reasoning and summaries |
| Containerization | Docker | Portable deployment environment |

#### 2.1.4 Fully Integrated Elderly Care Mobile Application

One of the major contributions of Helma AI is the development of a fully integrated mobile application specifically designed for elderly-centered interaction and multimodal healthcare support. The mobile application functions not only as a user interface but also as the primary data acquisition and communication layer of the overall ecosystem.

The application was developed using Flutter, enabling cross-platform compatibility and consistent user experience across Android devices. The architecture follows a layered MVVM-based design supported by Provider-driven state management. This structure improves maintainability, modularity, and reactive UI synchronization throughout the application lifecycle.

Special emphasis was placed on accessibility-oriented interface design. Since elderly individuals often experience difficulties related to vision, motor control, and digital literacy, the interface was intentionally simplified using large touch targets, high-contrast visual elements, and reduced navigation complexity [3]. The Elder role interface focuses on minimal interaction steps and natural communication patterns, while the Family role interface provides monitoring dashboards, emotional trend reports, and alert notifications.

The mobile application integrates multiple subsystems within a single unified platform:

- Secure JWT-based authentication
- Video and audio recording for multimodal emotion analysis
- Video-based emotion analysis initiation and status tracking
- Speech-to-Text interaction
- Emotion-analysis request management
- Health routine tracking
- Family reporting interfaces
- Emergency alert triggering
- Text-to-Speech feedback generation

One of the most significant engineering achievements of the mobile system is the integration of asynchronous AI-driven workflows without disrupting user experience. Video uploads, emotion-analysis tasks, and LLM-generated summaries operate independently from the UI thread, ensuring responsive interaction even during long-running AI processes.

Additionally, the application incorporates partial offline resilience for non-AI operations. Pending multimedia uploads and temporary data are cached locally and synchronized when connectivity becomes available again. However, it is important to note that AI-dependent features including the LLM voice assistant and the multimodal emotion analysis pipeline require active internet connectivity, as both services are currently hosted on remote cloud infrastructure. Offline functionality for these core features remains a planned future enhancement through on-device and edge-based inference.

The final result is a human-centered mobile healthcare assistant that successfully combines accessibility, AI integration, emotional monitoring, and family communication within a unified and scalable mobile ecosystem.

### Mobile Application Features Table

| Feature | Description |
|---------|-------------|
| Authentication System | JWT-based secure login and RBAC |
| Emotion Analysis Upload | Video-based multimodal emotion analysis initiation |
| Video-Based Emotion Analysis | Multimodal affective assessment via recorded video sessions |
| Speech-to-Text | Natural conversational interaction |
| Text-to-Speech | Audio feedback generation |
| Health Routine Tracking | Daily wellness monitoring |
| Family Dashboard | Emotional and routine reports |
| Emergency System | SOS-based urgent notification pipeline |
| Offline Synchronization | Local caching and deferred uploads for non-AI operations |

### 2.2 Lessons Learned

The transition from the conceptual framework of CENG 407 to the full-scale implementation in CENG 408 provided significant insights into the practical challenges of developing AI-driven healthcare technologies. Beyond the successful integration of system components, the development process revealed critical lessons regarding data characteristics, model limitations, architectural trade-offs, and the unique requirements of elderly users. This section reflects on the key technical and methodological lessons learned during the project, beginning with the challenges created by the domain gap in elderly-specific multimodal datasets.

#### 2.2.1 Domain Gap in Elderly-Specific Multimodal Data

The most consequential and recurring lesson of both development phases is that the domain gap between publicly available multimodal emotion datasets and the true deployment population of elderly Turkish speakers is not a peripheral limitation but the central constraint on system performance. The pretrained models employed across the CENG 407 and CENG 408 phases, a FER-2013-trained Vision Transformer for the Image Adapter [4], [8], Wav2Vec2 pretrained on CREMA-D and RAVDESS for the Voice Adapter [5], [6], [9], and BERTurk fine-tuned using GoEmotions and TTC-3600 for the Text Adapter [7], [10], were originally trained on general-population subjects under controlled recording conditions. These models do not capture the distinctive physiological and prosodic characteristics of elderly individuals: skin laxity and deep-set wrinkles that alter the geometry of facial expressions, reduced vocal intensity and increased tremor in speech, and the slower, less syntactically complex conversational patterns characteristic of elderly Turkish speakers [3].

The practical consequence of this domain gap was directly observable from the earliest CENG 407 evaluations: the vision model systematically misclassified neutral elderly facial expressions as negative emotional states, and the audio model exhibited high variance when processing Turkish geriatric speech. While the MoE gating mechanism introduced in CENG 408 substantially mitigates the impact of noisy audio modality signals by dynamically reducing their contribution to the final prediction, it does not eliminate the underlying source of the noise. The lesson learned is that architectural improvements to the fusion layer can compensate for dataset limitations to a meaningful degree, but they cannot substitute for representative training data. Any future performance ceiling for the Helma AI multimodal pipeline will be determined primarily by the quality and coverage of elderly-specific Turkish training data, not by further refinements to model architecture or fusion strategy.

A secondary lesson from this experience is that fieldwork-based data collection in healthcare-adjacent settings requires substantially more lead time than was anticipated during project planning. Obtaining institutional approvals, establishing research partnerships with nursing home facilities, negotiating informed consent procedures, and conducting ethically compliant recording sessions are all time-intensive activities that cannot be parallelized with model development. Future projects of this type should treat dataset acquisition as a critical path activity from the earliest design phase, rather than as a contribution that can be initiated mid-project.

#### 2.2.2 Prompt Engineering vs. Fine-Tuning Trade-offs

A significant technical lesson of the CENG 408 phase was the demonstrated efficacy of advanced prompt engineering as a primary LLM adaptation strategy. Although QLoRA-based fine-tuning was initially considered as the principal mechanism for aligning the model's behavior with elderly-care domain requirements, the performance and structural accuracy targets established for the reasoning service were met entirely through iterative refinement of system instructions, without any additional model training [13].

The trade-offs identified through this experience are summarized as follows.

**Computational Efficiency:** Structured prompt engineering satisfied all established reasoning quality and output compliance targets without incurring the computational overhead, hardware requirements, or training pipeline complexity associated with parameter-efficient fine-tuning. This allowed the team to allocate development resources toward other critical system components, including the MoE fusion architecture and mobile application integration.

**Behavioral Control:** Carefully constructed system prompts successfully enforced strict dialogue policies throughout the reasoning service. Constraints such as the single-question-per-turn interaction model and mandatory JSON schema compliance were reliably maintained across diverse conversational inputs, demonstrating that prompt-level behavioral specification can substitute for fine-tuning when the target behavioral space is well-defined and bounded.

**Terminology Leakage Prevention:** One of the more nuanced challenges addressed through iterative prompt refinement was the elimination of terminal terminology leakage, a failure mode in which internal technical terms such as "target" or "goal", present within the system prompt schema definitions, were inadvertently surfaced in model-generated responses visible to the user. Systematic prompt revision resolved this issue without requiring architectural changes to the output parsing pipeline.

The overarching lesson is that prompt engineering and fine-tuning should be understood as complementary strategies rather than alternatives. Prompt engineering is the appropriate primary approach when representative domain data is unavailable or insufficient; fine-tuning becomes the more powerful tool once a well-annotated domain corpus has been established. For Helma AI, this implies that the QLoRA fine-tuning direction outlined in Section 3.6 should be pursued in conjunction with the dataset completion effort described in Section 3.1.

#### 2.2.3 Asynchronous Architecture for AI-Heavy Mobile Systems

One of the most important technical lessons learned during the development of Helma AI was the necessity of asynchronous architecture patterns when integrating AI-intensive workloads into mobile healthcare applications.

Early design analysis established that synchronous processing approaches would cause significant responsiveness problems during video uploads, multimodal analysis requests, and LLM-based reasoning operations. Since emotion recognition and language-model inference are computationally expensive tasks, directly coupling them to user-interface flows would introduce unacceptable delays and degrade user experience. This motivated the adoption of a fully asynchronous event-driven architecture from the outset of system design [15].

Rather than waiting for AI tasks to complete during a request-response cycle, the backend creates independent processing tasks identified by unique analysis IDs. Multimedia data is uploaded to cloud storage, and external AI services process the content independently before returning results through secure callback endpoints.

**This asynchronous architecture produced several important advantages:**

- Reduced UI blocking and improved responsiveness
- Better scalability under concurrent user workloads
- Improved fault isolation between services
- More stable handling of long-running AI tasks
- Easier retry and recovery mechanisms

Another critical lesson involved the management of AI-generated outputs within mobile workflows. Since LLM responses and multimodal analysis outputs may arrive at different times, synchronization between services required careful orchestration and state management. Provider-based reactive state containers and backend-side task tracking mechanisms proved essential for maintaining consistency across the system.

The development process also demonstrated that asynchronous systems significantly improve extensibility. New AI services can be integrated into the pipeline without redesigning the mobile client architecture, allowing future experimentation with additional multimodal models or edge inference systems.

Ultimately, this experience reinforced that modern AI-heavy healthcare applications must prioritize asynchronous processing, decoupled service communication, and event-driven orchestration in order to maintain usability, scalability, and reliability under real-world conditions.

### Synchronous vs. Asynchronous Processing Comparison Table

| Aspect | Synchronous Architecture | Asynchronous Architecture |
|--------|--------------------------|---------------------------|
| UI Responsiveness | Lower | Higher |
| Scalability | Limited | High |
| Fault Isolation | Weak | Strong |
| Long-running AI Tasks | Blocking | Non-blocking |
| Retry Mechanisms | Difficult | Easier |
| User Experience | Delayed interactions | Smooth interactions |

#### 2.2.4 Ethical and Privacy Considerations in Elderly Monitoring

Another important lesson learned during the development of Helma AI is that ethical and privacy considerations are not secondary requirements, but core design constraints in elderly monitoring systems. Since Helma AI processes sensitive information such as facial expressions, voice recordings, emotional states, daily routines, and caregiver-related reports, the system must be designed with strong attention to user consent, data minimization, access control, and transparency.

Elderly users represent a particularly vulnerable user group in digital healthcare environments [3]. Therefore, emotional monitoring should not be implemented as a passive surveillance mechanism. In Helma AI, video-based emotion analysis and voice-based daily check-ins are designed as user-initiated interactions rather than continuous background recording. This design choice helps preserve user autonomy and reduces the risk of discomfort caused by the feeling of being constantly observed.

Privacy protection also requires strict control over who can access elderly users' data. The role-based access control structure of the system ensures that family members, caregivers, and other user roles can only access the information that is relevant to their permissions. In addition, secure authentication, JWT-based authorization, cloud storage separation, and structured backend validation contribute to protecting sensitive health-related and emotional data throughout the system.

A further ethical consideration is the non-clinical nature of Helma AI outputs. Although the system can detect emotional tendencies and generate structured wellness summaries, these outputs should be interpreted as supportive monitoring information rather than medical diagnosis. This distinction is especially important because AI-generated emotional interpretations may influence caregiver decisions. Therefore, the system should clearly communicate that any serious concern must be evaluated by qualified healthcare professionals.

The main lesson learned is that technical accuracy alone is not sufficient for elderly-care AI systems. Trust, dignity, consent, explainability, and privacy preservation must be treated as fundamental parts of the system architecture. Future versions of Helma AI should continue to strengthen these safeguards through more explicit consent workflows, privacy impact assessments, user-controlled data deletion mechanisms, and transparent explanations of how emotional and wellness data are processed.

### 2.3 Applications

The technical contributions and lessons learned throughout the Helma AI project demonstrate that the system is not limited to model-level experimentation, but can also be applied to practical elderly-care scenarios. By combining multimodal emotion recognition, Turkish conversational reasoning, asynchronous mobile workflows, and caregiver-oriented reporting, Helma AI supports several real-world application areas. These applications focus on periodic emotional and wellness monitoring, structured data summaries for family members and caregivers, and voice-activated assistance for elderly users with accessibility challenges.

#### 2.3.1 Periodic Emotion and Wellness Monitoring

One of the primary application domains of Helma AI is periodic and context-aware monitoring of emotional and daily wellness conditions in elderly individuals. By integrating multimodal affective computing with conversational AI, the system provides meaningful insights into both emotional state and routine adherence through structured interaction sessions [1], [2].

The monitoring workflow combines visual, acoustic, and textual signals collected during user-initiated check-in sessions. Facial expressions extracted from video recordings, speech prosody derived from audio streams, and semantic information obtained from transcribed conversations are processed independently through dedicated adapters before being fused into a unified emotional interpretation. Since multimodal analysis is a computationally intensive process, results are delivered asynchronously following each session rather than instantaneously, ensuring that the monitoring pipeline remains stable and non-blocking under all operating conditions.

Unlike traditional monitoring systems that rely solely on numerical sensor values or rigid questionnaires, Helma AI enables emotionally enriched assessment through natural interaction. The system evaluates emotional tendencies such as sadness, anxiety, stress, or happiness while simultaneously tracking wellness-related indicators including hydration, sleep quality, medication adherence, and physical activity.

Periodic monitoring is particularly important for detecting gradual behavioral changes that may indicate emotional decline, social isolation, or deteriorating daily habits [3]. By combining emotional signals with contextual wellness data across sessions, the platform can provide more meaningful interpretations than isolated sensor measurements alone.

The generated outputs are transformed into structured reports and visual summaries accessible to family members and caregivers through the mobile application. Emotional distributions, routine completion trends, and anomaly indicators allow caregivers to observe long-term behavioral patterns without requiring continuous direct supervision.

This application demonstrates the practical value of multimodal AI systems in transforming elderly care from passive observation into proactive and emotionally aware support.

> **Monitoring Pipeline Overview:**  
> Mobile App → Video/Audio/STT → Multimodal AI → LLM Reasoning → Backend → Family Dashboard

#### 2.3.2 Structured Data Summaries for Family and Caregiver Support

Another important application of Helma AI is the generation of structured wellness summaries designed to support family members and caregivers in understanding the daily condition of elderly individuals. It should be emphasized that these summaries serve as assistive monitoring outputs rather than clinical diagnoses; any concerns identified through the system should be referred to qualified healthcare professionals [3].

The system transforms unstructured conversational interactions and multimodal emotion-analysis outputs into machine-readable and human-readable reports. This structured reporting mechanism reduces caregiver workload while improving visibility into long-term emotional and behavioral trends.

**The generated summaries include:**

- Emotional tendency distributions
- Daily routine completion status
- Sleep and hydration observations
- Activity-level interpretations
- Conversational wellness summaries
- Risk or anomaly indicators

Rather than presenting raw AI outputs directly, the backend aggregates emotional signals and LLM-generated interpretations into simplified summaries suitable for non-technical users. Family members can therefore monitor overall well-being without needing expertise in AI systems or emotional analysis methodologies.

The structured JSON-based reporting format also improves interoperability with future healthcare integrations [15]. Since outputs follow predefined schemas, they can later be connected to external analytics systems, hospital dashboards, or long-term wellness monitoring platforms.

Another advantage of structured reporting is longitudinal analysis capability. Daily summaries can be aggregated into weekly or monthly reports to identify persistent behavioral changes, irregular sleep patterns, or emotional instability trends over time.

This application highlights the importance of explainable and interpretable AI outputs in healthcare-oriented systems. Instead of functioning as a black-box prediction engine, Helma AI acts as an assistive monitoring platform that provides understandable and actionable insights to caregivers and support networks.

### Example Structured Wellness Report Fields Table

| Field | Description |
|-------|-------------|
| Emotion Distribution | Happiness, sadness, anxiety probabilities |
| Sleep Status | Estimated sleep quality and duration |
| Hydration Tracking | Water intake completion |
| Activity Summary | Physical movement and exercise observations |
| Emotional Notes | LLM-generated conversational interpretation |
| Risk Indicators | Potential anomaly or distress warnings |

#### 2.3.3 Voice-Activated Virtual Assistant for Accessibility-Challenged Users

The voice-activated daily check-in assistant represents the primary accessibility contribution of the Helma AI system and its most directly impactful application for elderly users with limited fine motor control, reduced visual acuity, or low digital literacy. The assistant interaction model, in which the system poses a single question per turn, listens to the user's spoken response via Speech-to-Text, and responds through Text-to-Speech synthesis, eliminates the need for any touchscreen interaction beyond the initial session activation. This interaction paradigm is particularly well-suited to elderly users who may find touchscreen keyboards inaccessible, who are unfamiliar with mobile application navigation conventions, or who experience anxiety around the use of digital devices.

The Turkish-Gemma-9b-v0.1 model's native Turkish linguistic capabilities are central to making this assistant application viable for the target population [11]. Elderly Turkish speakers, who may use regional vocabulary, colloquial expressions, indirect sentence structures, or abbreviated responses, require a reasoning layer that can interpret natural language input without requiring the user to conform to rigid phrasing patterns. The ambiguity resolution mechanism, in which the LLM poses a clarifying follow-up question when a response is vague or unclear rather than rejecting or misinterpreting it, further lowers the cognitive barrier to interaction. Combined with the STT subsystem's 88% correct phrase recognition rate and the TTS subsystem's 264 ms average playback latency, the assistant provides a responsive and natural conversational experience that does not impose the pacing constraints typical of form-based digital health data entry. This application domain positions Helma AI as a meaningful contribution to the broader challenge of making AI-powered health monitoring accessible to populations for whom conventional mobile interaction models are prohibitive [3].

---

## 3. Future Work

Although Helma AI reached a functional and experimentally validated state during the CENG 408 phase, several important directions remain for improving its real-world reliability, scalability, and usability. The future work roadmap focuses on addressing the limitations identified during development and evaluation, particularly elderly-specific dataset scarcity, cloud dependency, Speech-to-Text variability, real-user usability validation, and production-level scalability. The following subsections present the key next steps required to strengthen Helma AI as a more robust, accessible, and deployable AI-assisted elderly care system.

### 3.1 Elderly-Specific Dataset Completion and Integration

The highest-priority future task for the Helma AI multimodal AI pipeline is the completion of annotation and labeling for the nursing home dataset initiated during CENG 408. The collected samples consist of multimodal recordings capturing facial expressions, speech, and conversational responses from Turkish-speaking elderly participants in naturalistic care settings, all obtained under explicit informed consent and in full ethical compliance. At the time of this report, annotation and labeling procedures have been initiated but not completed, meaning the dataset has not yet been integrated into the training pipeline.

Once fully annotated and integrated, this domain-specific dataset is expected to produce the most significant accuracy improvements to date for both the Image Adapter and the Voice Adapter, directly addressing the core domain gap that has bounded system performance across both development phases. The Image Adapter, built upon a pretrained Vision Transformer checkpoint originally trained on FER-2013 general-population facial expression data [4], [8], is particularly likely to benefit from elderly-specific training samples that capture the physiological characteristics of aging faces under naturalistic lighting and in conversational interaction contexts. The Voice Adapter, which was updated in CENG 408 to a specialized 4-emotion pretrained audio model with label mapping, would benefit from Turkish geriatric speech recordings that capture the tremor, reduced intensity, and regional accent variability characteristic of the target user population.

Beyond completing the existing dataset, expanding the corpus through additional fieldwork partnerships and evaluating synthetic data augmentation techniques such as voice conversion and facial expression manipulation represents a long-term research direction that could substantially extend the effective size and diversity of the training distribution without requiring proportional increases in fieldwork effort [1], [2].

### 3.2 On-Device and Edge LLM Inference

Currently, the LLM Reasoning Service in Helma AI operates through cloud-connected infrastructure due to the computational demands of transformer-based language models. However, one of the most important future development directions involves migrating selected reasoning capabilities toward on-device and edge-based inference systems.

Cloud-based inference provides flexibility and scalability but introduces several limitations, including increased latency, internet dependency, operational cost, and potential privacy concerns related to continuous data transmission. For healthcare-oriented applications handling sensitive emotional and conversational data, minimizing external data exposure is particularly important.

Recent advances in lightweight language models, quantization techniques, and parameter-efficient architectures have demonstrated that compact models can perform domain-specific reasoning tasks directly on edge devices with acceptable performance [13]. Therefore, future work may investigate deploying smaller Turkish-capable LLMs on mobile or edge hardware using optimized inference frameworks.

**Potential technologies include:**

- Quantized transformer models
- GGUF/GGML optimized inference formats
- Mobile GPU/NPU acceleration
- Edge TPU-compatible architectures
- On-device speech and emotion processing pipelines

**Edge-based reasoning could significantly improve:**

- Privacy preservation
- Offline functionality
- Response latency
- Reliability under unstable network conditions
- User trust regarding sensitive healthcare data

However, several technical challenges remain unresolved, including memory constraints, thermal limitations, battery consumption, and reduced inference quality compared to larger cloud-hosted models.

Future experiments are planned to evaluate the trade-offs between cloud-based and edge-based inference architectures in terms of latency, usability, energy efficiency, and reasoning quality within elderly-care scenarios.

### 3.3 Participant-Based Usability Testing with Elderly Users

Although the current system architecture and interface design were developed according to accessibility principles and existing elderly-care literature, large-scale usability validation with real elderly participants remains an essential future research direction [3].

The next stage of the project aims to conduct participant-based usability evaluations involving elderly individuals from different age groups, digital literacy levels, and health conditions. The primary objective is to assess how effectively elderly users can interact with multimodal AI systems during real-world daily usage scenarios.

**The planned usability studies will evaluate several dimensions:**

- Ease of navigation
- Readability and visual accessibility
- Voice interaction comfort
- Cognitive load during conversations
- User trust toward AI-generated outputs
- Perceived emotional support quality
- Emergency feature usability

Both quantitative and qualitative methodologies are expected to be used. Quantitative metrics may include task completion time, interaction success rate, and usability scores such as the System Usability Scale. Qualitative feedback will focus on emotional comfort, confusion points, perceived usefulness, and acceptance of AI-assisted monitoring technologies.

Another important goal of participant-based evaluation is identifying age-specific interaction difficulties that cannot be fully predicted during development. Elderly users may respond differently to conversational pacing, speech-recognition errors, emotional feedback styles, or notification mechanisms.

The findings from these usability studies are expected to guide future iterations of the mobile interface, conversational prompting strategies, and accessibility-oriented interaction models.

### Planned Elderly Usability Evaluation Metrics Table

| Metric | Purpose |
|--------|---------|
| Task Completion Rate | Measure interaction success |
| SUS Score | Standard usability evaluation |
| Interaction Time | Measure navigation efficiency |
| Error Frequency | Detect usability difficulties |
| User Satisfaction | Evaluate perceived usefulness |
| Cognitive Load Feedback | Assess conversational comfort |

### 3.4 STT Enhancement for Elderly Turkish Speech

Speech-to-Text performance is a critical dependency within the Helma AI pipeline because conversational reasoning, emotion analysis, and structured wellness extraction all rely on accurate transcription of elderly user speech.

However, elderly speech introduces unique challenges for automatic speech recognition systems [9]. Age-related vocal changes, slower speaking pace, articulation variability, regional accents, tremors, and inconsistent volume levels can significantly reduce transcription accuracy, particularly for Turkish conversational speech.

During the CENG 408 evaluation phase, STT performance was assessed under controlled laboratory conditions using standardized Turkish phrases on an emulated device, yielding a Word Error Rate of 7.2% for clear speech and 9.8% for slower speech patterns. However, this evaluation was conducted with simulated audio input rather than with actual elderly participants under naturalistic home conditions. Consequently, the true error rate profile of the system when applied to spontaneous elderly Turkish speech remains uncharacterized and is expected to be higher than laboratory measurements suggest.

**Future work therefore includes improving Turkish STT performance specifically for elderly-oriented conversational scenarios. Planned research directions include:**

- Fine-tuning Turkish ASR models on elderly speech samples
- Noise-robust speech preprocessing
- Accent and dialect adaptation
- Context-aware transcription correction
- Integration of domain-specific vocabulary
- Real-time streaming transcription optimization

Another important area involves reducing error propagation across the multimodal pipeline. Since incorrect transcripts may negatively affect text-based emotion recognition and LLM interpretation quality, future architectures may incorporate confidence scoring and transcript validation mechanisms before reasoning stages.

Improving elderly Turkish STT performance is expected to substantially increase overall system reliability, conversational naturalness, and emotional understanding accuracy in real-world home environments.

### 3.5 Concurrent Load and Production Scalability Evaluation

The current deployment of Helma AI demonstrated stable performance throughout the CENG 408 evaluation phase; however, the LLM Reasoning Service and Multimodal AI Service were assessed primarily under single-user and local deployment conditions. Systematic characterization of system behavior under concurrent multi-user workloads remains an essential direction for future development prior to any production-scale rollout.

**AWS Throughput Evaluation:** A dedicated load testing phase targeting the AWS-hosted production endpoints is required to characterize inference throughput under realistic concurrent request volumes. This evaluation will establish the empirical capacity limits of the current deployment configuration and identify the service components most susceptible to throughput degradation under peak load conditions.

**Latency Degradation Profiling:** Future evaluations must measure the impact of increasing traffic on end-to-end response latency to verify that the established acceptable latency range of 1,500 ms to 3,500 ms is maintained as concurrent user load increases. Latency profiling across the LLM Reasoning Service, Multimodal AI Service, and backend orchestration layer will enable targeted optimization of the highest-impact bottlenecks.

**Auto-Scaling Policy Optimization:** Research is required to develop and validate auto-scaling policies within the cloud infrastructure that appropriately balance operational cost against real-time responsiveness as the user base grows. Optimal scaling configurations for elderly-care usage patterns, which are characterized by predictable daily activity peaks rather than uniformly distributed load, are expected to differ from general-purpose web application scaling strategies and warrant dedicated empirical investigation.

### 3.6 QLoRA Fine-Tuning as a Research Direction

Although structured prompt engineering satisfied the baseline reasoning quality requirements established for the CENG 408 phase, parameter-efficient fine-tuning via QLoRA remains a well-motivated research direction for subsequent development cycles [13]. The performance ceiling achievable through prompt-level behavioral specification is inherently bounded by the pretrained model's existing knowledge distribution; fine-tuning on representative domain data offers the potential to internalize elderly-care conversational conventions and wellness domain knowledge directly into model weights, yielding improvements that prompt engineering alone cannot replicate.

**Domain-Specific Optimization:** The nursing home conversational dataset initiated during the CENG 408 fieldwork phase constitutes the foundational resource for this research direction. As annotation and labeling procedures are completed, the resulting corpus of Turkish elderly-care interaction transcripts will be suitable for constructing a supervised fine-tuning dataset of input-output pairs reflecting realistic check-in dialogues, wellness extraction scenarios, and ambiguity resolution exchanges. Fine-tuning Turkish-Gemma-9b-v0.1 on this domain-specific corpus is expected to improve response appropriateness, reduce hallucination on health-related queries, and enhance structured JSON output compliance beyond what is currently achieved through prompt constraints [11], [13].

**Comparative Evaluation Framework:** Future development cycles will involve a controlled comparative evaluation between the current prompt-engineered baseline and a QLoRA fine-tuned model variant. This comparison will assess hallucination rate, structured output compliance, conversational naturalness, and emotional assessment reliability across matched test scenarios, providing empirical grounding for the decision of whether to adopt fine-tuning as the primary adaptation strategy in subsequent system versions. The outcome of this evaluation is expected to define the longer-term LLM adaptation roadmap for the Helma AI reasoning service.

---

## References

[1] M. P. A. Ramaswamy and S. Palaniswamy, "Multimodal emotion recognition: A comprehensive review, trends, and challenges," *Wiley Interdisciplinary Reviews: Data Mining and Knowledge Discovery*, vol. 14, no. 6, p. e1563, 2024. [Online]. Available: https://wires.onlinelibrary.wiley.com/doi/abs/10.1002/widm.1563

[2] H. Lian, C. Lu, S. Li, Y. Zhao, C. Tang, and Y. Zong, "A Survey of Deep Learning-Based Multimodal Emotion Recognition: Speech, Text, and Face," *Entropy*, vol. 25, no. 10, p. 1440, 2023. [Online]. Available: https://www.mdpi.com/1099-4300/25/10/1440

[3] J. Lee and J. Allen, "Bridging the Gap: The Role of AI in Enhancing Psychological Well-Being Among Older Adults," *Psychology International*, vol. 7, no. 3, p. 68, 2025. [Online]. Available: https://www.mdpi.com/2813-9844/7/3/68

[4] I. J. Goodfellow, D. Erhan, P. L. Carrier, A. Courville, M. Mirza, B. Hamner, W. Cukierski, Y. Tang, D. Thaler, D.-H. Lee, Y. Zhou, C. Ramaiah, F. Feng, R. Li, X. Wang, D. Athanasakis, J. Shawe-Taylor, M. Milakov, J. Park, R. Ionescu, M. Popescu, C. Grozea, J. Bergstra, J. Xie, L. Romaszko, B. Xu, Z. Chumerin, and D. D. Cox, "Challenges in Representation Learning: A Report on Three Machine Learning Contests," in *Proc. 20th Int. Conf. on Neural Information Processing (ICONIP)*, Lecture Notes in Computer Science, vol. 8228, Springer, 2013, pp. 117–124. [Online]. Available: https://arxiv.org/abs/1307.0414

[5] H. Cao, D. G. Cooper, M. K. Keutmann, R. C. Gur, A. Nenkova, and R. Verma, "CREMA-D: Crowd-Sourced Emotional Multimodal Actors Dataset," *IEEE Transactions on Affective Computing*, vol. 5, no. 4, pp. 377–390, 2014. [Online]. Available: https://doi.org/10.1109/TAFFC.2014.2336244

[6] S. R. Livingstone and F. A. Russo, "The Ryerson Audio-Visual Database of Emotional Speech and Song (RAVDESS): A dynamic, multimodal set of facial and vocal expressions in North American English," *PLOS ONE*, vol. 13, no. 5, p. e0196391, 2018. [Online]. Available: https://doi.org/10.1371/journal.pone.0196391

[7] D. Demszky, D. Movshovitz-Attias, J. Ko, A. Cowen, G. Nemade, and S. Ravi, "GoEmotions: A Dataset of Fine-Grained Emotions," in *Proc. 58th Annual Meeting of the Association for Computational Linguistics (ACL)*, 2020, pp. 4040–4054. [Online]. Available: https://arxiv.org/abs/2005.00547

[8] A. Dosovitskiy, L. Beyer, A. Kolesnikov, D. Weissenborn, X. Zhai, T. Unterthiner, M. Dehghani, M. Minderer, G. Heigold, S. Gelly, J. Uszkoreit, and N. Houlsby, "An Image is Worth 16x16 Words: Transformers for Image Recognition at Scale," in *Proc. 9th Int. Conf. on Learning Representations (ICLR)*, 2021. [Online]. Available: https://arxiv.org/abs/2010.11929

[9] A. Baevski, Y. Zhou, A. Mohamed, and M. Auli, "wav2vec 2.0: A Framework for Self-Supervised Learning of Speech Representations," in *Advances in Neural Information Processing Systems (NeurIPS)*, vol. 33, 2020, pp. 12449–12460. [Online]. Available: https://arxiv.org/abs/2006.11477

[10] S. Schweter, "BERTurk - BERT Models for Turkish," *Zenodo*, 2020. [Online]. Available: https://doi.org/10.5281/zenodo.3770924

[11] YTU COSMOS Research Group, "Turkish-Gemma-9b-v0.1," *Hugging Face*, 2024. [Online]. Available: https://huggingface.co/ytu-ce-cosmos/Turkish-Gemma-9b-v0.1

[12] Google DeepMind, "Gemma 2: Improving Open Language Models at a Practical Size," *arXiv preprint arXiv:2408.00118*, 2024. [Online]. Available: https://arxiv.org/abs/2408.00118

[13] T. Dettmers, A. Pagnoni, A. Holtzman, and L. Zettlemoyer, "QLoRA: Efficient Finetuning of Quantized LLMs," in *Advances in Neural Information Processing Systems (NeurIPS)*, vol. 36, 2023. [Online]. Available: https://arxiv.org/abs/2305.14314

[14] R. A. Jacobs, M. I. Jordan, S. J. Nowlan, and G. E. Hinton, "Adaptive Mixtures of Local Experts," *Neural Computation*, vol. 3, no. 1, pp. 79–87, 1991. [Online]. Available: https://doi.org/10.1162/neco.1991.3.1.79

[15] J. Ruokolainen, J. Haladijan, M. Juutinen, J. Puustinen, A. Holm, A. Vehkaoja, and H. Nieminen, "Mobile Microservices Architecture for Remote Monitoring of Patients: A Feasibility Study," in *MEDINFO 2021: One World, One Health – Global Partnership for Digital Innovation*, Studies in Health Technology and Informatics, vol. 290, IOS Press, 2022, pp. 200–204. [Online]. Available: https://doi.org/10.3233/SHTI220061
