# Helma AI - HealthMate AI Powered Elderly Care Assistant

## Literature & Related Work

> 📄 **PDF Version:** Click [here](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-Helma-AI-HealthMate-AI-Powered-Elderly-Care-Assistant/blob/main/Documents/Literature%20%26%20Related%20Work.pdf) to access the original PDF document.

---

**ÇANKAYA UNIVERSITY**  
**FACULTY OF ENGINEERING**  
**COMPUTER ENGINEERING DEPARTMENT**

**CENG 407 - Innovative System Design and Development I**  
**2025-2026 Fall**

---

### Team Members

| Name | Student ID |
|------|------------|
| Arda YILDIZ | 202111071 |
| Barkın SARIKARTAL | 202111039 |
| Doğukan POYRAZ | 202111061 |
| Umut Eray AÇIKGÖZ | 202211001 |
| Ulaş UÇRAK | 202211071 |

**Date:** 29.11.2025

---

## Table of Contents

- [Abstract](#abstract)
- [1. Introduction](#1-introduction)
- [2. Definitions](#2-definitions)
- [3. System Organization](#3-system-organization)
  - [3.1 System Architecture Overview](#31-system-architecture-overview)
  - [3.2 Client Layer (Mobile App)](#32-client-layer-mobile-app)
  - [3.3 Backend Server Layer](#33-backend-server-layer)
  - [3.4 Multimodal AI Service Layer](#34-multimodal-ai-service-layer)
  - [3.5 LLM Reasoning Service](#35-llm-reasoning-service)
- [4. Risks & Limitations](#4-risks--limitations)
- [5. Related Papers](#5-related-papers)
- [6. Sample Scenario](#6-sample-scenario)
- [7. Conclusion](#7-conclusion)
- [References](#references)

---

## Abstract

As the global elderly population continues to rise, the need for intelligent, accessible, and emotionally aware support systems has grown significantly. Helma AI addresses this challenge through a multimodal mobile assistant that integrates video, audio, and text streams to perform real-time emotion analysis, daily routine monitoring, and secure communication between elderly individuals and their families. 

The system adopts a layered and abstracted architecture in which:
- The **Flutter-based mobile client** provides an accessible, elderly-friendly interface optimized for simplicity and usability
- The **backend server**, implemented using scalable Spring Boot microservices, manages authentication, role-based access, secure data persistence, and asynchronous interaction through callback mechanisms
- The **AI layer** functions as an external multimodal processing pipeline, combining acoustic feature extraction, facial action unit analysis, and transformer-based linguistic embeddings within a unified fusion framework

By leveraging distributed MongoDB Atlas storage and cloud-integrated microservices, Helma AI overcomes the limitations of traditional unimodal health monitoring systems and enables context-aware reasoning through a large language model tailored for affective understanding. This literature review synthesizes the theoretical foundations of multimodal AI, surveys related works in healthcare-focused affective computing, identifies key gaps—particularly in language-specific emotion modeling—and presents the architectural rationale, risks, limitations, and practical use case scenarios that position Helma AI as a clinically relevant, end-to-end solution for elderly well-being monitoring.

---

## 1. Introduction

The rapid growth of the global elderly population has increased the need for intelligent, continuous, and human-centered healthcare support systems. Although digital health technologies have evolved, many existing solutions remain limited in perceiving emotional states, understanding contextual well-being, and adapting to the complex needs of elderly individuals. Unimodal and rigid monitoring tools often fail to capture subtle affective cues, resulting in insufficient caregiver awareness and reduced user engagement. This motivates the development of multimodal, accessible assistants capable of providing real-time emotional understanding and personalized support.

**Helma AI** is designed in response to this need. It is a multimodal, elderly-centered mobile assistant that integrates video, audio, and text inputs to perform real-time emotion recognition, routine monitoring, and secure communication with caregivers. Its design relies on the idea that affective understanding becomes more reliable when facial cues, vocal signals, and linguistic content are processed together through a unified AI pipeline.

The system adopts a layered architecture:
- A **Flutter mobile client** optimized for accessibility
- A **Spring Boot backend** responsible for authentication, role-based access control, and secure data handling
- An independent **multimodal AI layer** that performs facial action unit extraction, acoustic analysis, and transformer-based text embedding

These outputs are combined through a fusion mechanism that generates emotion distributions and contextual insights.

Supported by cloud-native deployment, distributed MongoDB Atlas storage, and modular microservices, Helma AI offers low-latency inference, secure synchronization, and extensibility for future multimodal strategies. The project also addresses the broader research challenge of limited language-specific multimodal emotion datasets, motivating adaptable fusion techniques and LLM-based reasoning.

This work reviews the theoretical background of multimodal affective computing, surveys related systems in healthcare-focused emotion recognition, identifies key limitations in current approaches, and presents the architectural rationale and use-case relevance of Helma AI as a comprehensive solution for elderly well-being monitoring.

---

## 2. Definitions

| Term | Definition |
|------|------------|
| **Multimodal Emotion Recognition (MER)** | The process of analyzing emotional state by combining multiple data modalities such as facial expressions, speech prosody, and linguistic content. MER improves accuracy compared to unimodal techniques by leveraging complementary affective signals. |
| **Facial Action Units (AUs)** | A standardized representation of facial muscle movements defined by the Facial Action Coding System (FACS). AUs allow machine-learning models to infer expressions such as smiling, frowning, or raising eyebrows. |
| **Speech-to-Text (STT)** | A technology that converts spoken audio into machine-readable text. In Helma AI, STT enables elderly users to speak naturally during daily check-ins while allowing the backend and LLM module to process their responses. |
| **Large Language Model (LLM)** | A transformer-based model capable of understanding natural language, generating responses, performing reasoning tasks, and producing structured outputs. Helma AI uses an LLM to interpret daily routine conversations and generate JSON summaries. |
| **Late Fusion** | A multimodal learning strategy where each modality (text, audio, video) is processed independently, and predictions are combined at the final stage to generate a unified emotion distribution. Late fusion is chosen for modularity and robustness. |
| **Transformer Architecture** | A neural network architecture using self-attention mechanisms to capture long-range dependencies. It is used in Helma AI both for multimodal emotion fusion and LLM-based reasoning. |
| **Callback-Based Asynchronous Processing** | A pattern in which a service sends a job request to an external server and receives the result via an HTTP callback at a later time. Helma AI uses this model for emotion analysis tasks initiated after video upload. |
| **Blob Storage** | A cloud storage service (Azure Blob Storage) optimized for large unstructured data such as images and videos. In Helma AI, user profile photos and analysis videos are stored privately, and only secure URLs are kept in the database. |
| **MongoDB Atlas** | A distributed NoSQL cloud database used for storing user accounts, emotion analysis tasks, daily routines, and emergency logs. It supports auto-scaling, indexing, soft deletion, and auditing. |
| **JWT (JSON Web Token)** | A stateless authentication token used to securely verify user identity and enforce role-based access control for Elder, Family, Caregiver, and Admin roles. |
| **Role-Based Access Control (RBAC)** | A security model that restricts access based on assigned user roles. In Helma AI, different roles access different screens and backend endpoints. |
| **Microservices Architecture** | A software design pattern where system components are decoupled into independently deployable modules. Helma AI's Backend, Multimodal AI Engine, and LLM Reasoning Service are separate microservices. |
| **Soft Delete** | A technique in which records are marked as deleted (using deletedAt) instead of being permanently removed. The backend uses soft-delete for auditability and recovery. |
| **Asynchronous Job Pipeline** | A workflow in which long-running operations (e.g., emotion analysis) are executed without blocking the main application thread. Helma AI schedules emotion-analysis tasks and processes results upon completion. |
| **TTS (Text-to-Speech)** | Converts text responses from the backend or LLM into spoken audio for elderly accessibility. Used to ensure natural, hands-free interaction. |

---

## 3. System Organization

Helma AI is built upon a multi-layered, cloud-native architecture designed to support continuous health monitoring, emotion understanding, and seamless interaction between elderly users, caregivers, and family members. The system is organized into four primary layers:

1. **Client Layer** (Flutter Mobile App)
2. **Backend Server Layer** (Spring Boot)
3. **Multimodal AI Service Layer**
4. **LLM Reasoning Service**

This layered organization enables independent development, maintenance, and scaling of each subsystem, while ensuring coordinated and secure communication across the platform. The architecture is purposefully modular—daily routine tracking, emotional analysis, emergency detection, and report generation each operate as independent components, yet are orchestrated cohesively through the backend.

This design aligns with the multimodal and distributed-system requirements highlighted in earlier sections of the report, ensuring reliability, real-time performance, and strong data governance.

### 3.1 System Architecture Overview

The overall architecture of Helma AI follows a distributed, service-oriented model in which dedicated system layers perform specialized tasks while exchanging only the necessary information. This approach maintains scalability, isolation of concerns, and transparency across the entire health-monitoring pipeline.

#### 1. Client Layer (Flutter Mobile Application)

The mobile application serves as the primary interaction point for elderly users and family members.

**Responsibilities:**
- Managing camera, microphone, and sensor access
- Converting speech to text (STT) for daily check-ins
- Recording and uploading videos for emotion analysis
- Displaying TTS-generated responses
- Presenting health and emotional reports for family members

The UI is dynamically adapted based on user roles (Elder, Family) extracted from JWT claims. The app uses an MVVM architecture to ensure low-latency state management and smooth user experience.

#### 2. Backend Server Layer (Spring Boot, MongoDB Atlas, Azure Blob Storage)

The backend operates as the central orchestrator of the entire ecosystem.

**Responsibilities:**
- JWT authentication and role-based authorization
- Profile and account management
- Daily routine processing logic
- Secure uploading and retrieval of videos/images via Azure Blob Storage
- Initialization and tracking of asynchronous emotion-analysis tasks
- Callback-based ingestion of multimodal analysis results
- Weekly aggregation and reporting for family members
- Emergency-event handling and notification triggering

The backend ensures stateful coordination across the multimodal AI engines, LLM reasoning service, and the client application.

#### 3. Multimodal AI Service Layer

This layer processes the video referenced by the backend via a secure blob URL and performs:
- Visual analysis (facial action units)
- Acoustic analysis (pitch, jitter, spectral energy)
- Textual sentiment and emotion extraction (via STT)

The outputs are combined through a late-fusion transformer model to generate an emotional distribution and intensity score.

**Interaction Model:**
The backend interacts with this service using an asynchronous job model:
`create task → upload video → send job metadata → receive results via callback`

#### 4. LLM Reasoning Service

The LLM module is responsible for interpreting daily routines expressed through natural speech.

**Capabilities:**
- Processes STT text from the elderly user
- Generates follow-up questions when needed
- Produces structured JSON outputs (e.g., water intake, sleep hours, activity levels)
- Provides summary interpretations for family reports

The backend validates and stores these structured outputs, enabling consistent tracking and cross-referencing with emotional data.

---

### 3.2 Client Layer (Mobile App)

The Client Layer of the Helma AI system is implemented as a cross-platform mobile application developed using **Flutter**, structured according to a layered MVVM architecture that separates user interface components, view models, and service repositories. This approach ensures maintainability, scalability, and a clear separation of concerns, which is essential for a system that handles continuous data flow, role-based rendering, and real-time emotional monitoring.

State management within the mobile client is handled using the **Provider** package, enabling reactive UI updates, dependency injection, and efficient state propagation across the widget tree without introducing unnecessary rebuild overhead.

#### 3.2.1 Architectural Structure and Provider-Based Data Flow

The application adopts a three-layer architecture consisting of:

1. **Presentation Layer (Widgets):** Responsible for rendering UI components using Flutter's declarative rendering pipeline.
2. **ViewModel Layer (ChangeNotifiers / Providers):** Manages application logic, exposes immutable UI states, and notifies listeners upon state changes.
3. **Data Layer (Repositories and API Services):** Encapsulates backend communication, secure storage, and device-level data acquisition.

Flutter's Provider is used to inject ViewModels throughout the widget tree using `ChangeNotifierProvider`, while `Consumer` and `Selector` widgets ensure fine-grained and efficient rebuilds for emotional states, alerts, and user role information. This unidirectional data flow guarantees deterministic, reproducible behavior across all interactions, including real-time updates from the backend.

#### 3.2.2 Role-Based Interface Rendering

Upon successful authentication, the application decodes the JWT claims to determine the authenticated user role (Elderly User or Family Member).

- **Elderly Role UI** is optimized for large touch targets, simplified navigation, high-contrast themes, and minimal interaction steps for audio/video capture.
- **Family Member UI** provides emotional history graphs, anomaly charts, notification feeds, and routine compliance reports.

Provider-based state containers dynamically switch UI branches by listening for changes in the authentication model, allowing runtime-safe rendering of role-restricted interfaces.

#### 3.2.3 Backend Communication and Service Abstractions

Backend communication is managed through a structured **Repository → API Service → Provider** pipeline. Each repository handles high-level domain logic, while API services are responsible for:

- Secure TLS-based REST communication
- JSON-based serialization/deserialization
- Retry policies, throttling, and error handling
- Asynchronous I/O operations with non-blocking futures

Provider-based ViewModels expose asynchronous methods, which update the UI reactively upon completion. Real-time server alerts, such as distress signals or medication reminders, are delivered through WebSockets, with Provider-driven listeners ensuring immediate UI updates.

#### 3.2.4 Security, Authentication, and RBAC Enforcement

Security mechanisms are integrated at both the client and backend levels:

- JWT tokens are stored securely using platform-native secure storage (Keychain / Keystore)
- Role-based access control determines visibility and availability of UI screens, enforced locally within ViewModels
- Permission handling for camera, microphone, and notifications is implemented using strict Android/iOS scopes aligned with privacy regulations

#### 3.2.5 Offline Support and Fault Tolerance

The app incorporates offline-first logic, enabling temporary usage when network connectivity is weak or unavailable. Pending uploads (audio/video/text) are queued in local storage and synchronized once connectivity is restored. State restoration is handled through Provider-based hydration mechanisms, ensuring continuity and preventing data loss.

---

### 3.3 Backend Server Layer

The Backend Server Layer of Helma AI is implemented using **Spring Boot 3**, following a modular, cloud-native architecture that provides secure data handling, authentication, role-based access control, and coordinated interaction between the mobile client, multimodal AI services, and the LLM reasoning module. This layer operates as the central orchestrator of the system, ensuring reliable communication between distributed microservices while maintaining strong security guarantees and scalability.

#### 3.3.1 Architecture and Core Responsibilities

The backend adopts a REST-based microservice design, deployed in a cloud environment with containerized services. It acts as the authoritative source of truth for user management, emotional-analysis tasks, and structured daily-routine records. This microservice-oriented backend architecture aligns with modern remote health-monitoring systems, which emphasize secure data storage, isolated services, and scalable asynchronous pipelines [7].

**Major Responsibilities:**

##### 1. Authentication & Authorization
- A custom JWT-based security module issues and validates access tokens
- Spring Security enforces role-based access control (RBAC) for Elder, Family, Caregiver, and Admin roles
- Sensitive endpoints (profile management, analysis results, emergency events) require stateless authentication using bearer tokens

##### 2. Data Persistence & Auditing (MongoDB Atlas)
- All system data—including user accounts, daily routine logs, emotion analysis tasks, emergency alerts, and family reports—are stored in MongoDB Atlas, chosen for its scalability and schema flexibility
- Collections implement soft deletion, field-level validation, and automatic timestamps (createdAt / updatedAt)
- Indexing is enabled for frequently queried fields such as userId, analysisId, and event timestamps

##### 3. Profile Management & Secure Media Storage
- User profile photos and video-based analysis inputs are stored in **Azure Blob Storage**, not inside the database
- Only the publicly inaccessible blob URL (private access) is stored in MongoDB, ensuring compliance with privacy regulations
- The backend uses the Azure SDK to manage uploads, blob naming conventions, and content-type metadata

##### 4. Asynchronous Emotion Analysis Pipeline (Callback-Driven Design)

<img width="599" height="420" alt="figure 3" src="https://github.com/user-attachments/assets/021ec924-ba61-4610-8ab9-92dab24a3513" />

*Figure 1 – Asynchronous Emotion Analysis Sequence Diagram*

The backend implements a non-blocking pipeline for multimodal video emotion analysis:

1. The elderly user records a video on mobile
2. The backend uploads it to Azure Blob Storage and creates an **analysis task** with a UUID
3. A POST request is sent to the **external Multimodal Model Server**, including:
   - analysisId
   - videoUrl
   - callbackUrl (exposed by backend)
4. The model server processes the video asynchronously
5. Upon completion, it sends a callback to `/api/emotion-analyses/callback`
6. Backend verifies the callback secret, updates MongoDB entry, and marks the task as COMPLETED or FAILED

This design allows Helma AI to scale emotion analysis without blocking API requests, aligning with cloud-native asynchronous principles.

**Emotion analysis tasks include fields such as:**
- status (PENDING → PROCESSING → COMPLETED/FAILED)
- rawResultJson (Ekman6+Neutral distribution)
- modelVersion
- blob metadata

##### 5. LLM Reasoning Request Handling

For daily-routine check-ins, the backend:
- Receives STT text from the client
- Sends it to the LLM Reasoning Service along with historical context
- Validates the model's JSON-structured output
- Persists water-intake, sleep, activity, or medication-compliance logs
- Merges these with emotional signals for weekly reporting

This reflects the backend's role as a stateful orchestrator, enabling the LLM and AI components to work together coherently.

##### 6. Emergency Service & Real-Time Notification Integration
- The backend exposes a priority endpoint used by the emergency button trigger
- Upon receiving an SOS request, it stores the event, triggers a notification service, and ensures the responsible family members receive an immediate alert

#### 3.3.2 Security Model and Compliance

The backend enforces multiple layers of protection:

- CORS whitelisting of trusted Flutter web and mobile origins
- TLS 1.3 encryption for all transport-level communication
- Callback secret validation for model server interactions
- Least-privilege RBAC and endpoint-level permission checks
- Disabling default Spring Security login mechanisms (only JWT is permitted)

These measures align with the project's emphasis on protecting sensitive emotional, health, and audiovisual data, a risk area noted in Section 4.1 of the report.

#### 3.3.3 Scalability and Deployment

- The backend is deployed using Docker containers with production scalability in mind
- All services expose health-check endpoints compatible with cloud orchestration
- MongoDB Atlas enables horizontal scaling for high-volume emotional-analysis tasks
- External services (Multimodal AI Server, LLM Reasoning Service) remain decoupled, enabling independent upgrades without backend changes

These deployment and scaling strategies are consistent with cloud-based healthcare backends that rely on microservice decomposition, containerization, and secure NoSQL storage for continuous monitoring workloads [7].

#### 3.3.4 Observability, Monitoring and Reliability

To ensure continuous availability and reliability in a healthcare-oriented system, the backend incorporates an observability stack:

- **Health & readiness probes:** Exposed through Spring Boot Actuator for container orchestrators
- **Structured logging:** All authentication events, emergency triggers, and model server callbacks are recorded through a unified AuditLog service
- **Error tracing:** Each emotion analysis task is traced with a unique analysisId that simplifies debugging across the backend, model server, and client
- **Metrics collection (future integration):** The architecture supports adding Prometheus/Grafana-based dashboards for latency, request throughput, and analysis processing times

This visibility enables rapid detection of faults and supports long-term system evaluation. Similar event-driven microservice environments in healthcare rely on distributed logging, traceability identifiers, and asynchronous event handling to maintain system robustness [8].

#### 3.3.5 Extensibility and Future Work

The backend layer is intentionally designed to support future expansions without architectural changes. Planned extensions include:

- **Real-time video streaming analysis:** Transition from upload-based analysis to chunk-based or WebRTC-based real-time emotional processing
- **Advanced LLM-driven routines:** Integration of memory-based personalized health recommendations
- **Caregiver communication features:** Secure messaging, task delegation, and remote monitoring dashboards
- **Automated risk-detection triggers:** Automatically activating the emergency pipeline when multimodal signals indicate high uncertainty, depression, or anxiety
- **Push notification infrastructure:** Integrating Firebase Cloud Messaging or APNs for reliable alert delivery
- **Expanded reporting layer:** Generating monthly trends, anomaly detection, and family-accessible summaries

These enhancements will build upon the stable, modular core already implemented in the Helma AI backend.

---

### 3.4 Multimodal AI Service Layer

The Multimodal AI Service Layer is responsible for transforming raw video input into a unified multimodal emotion prediction. The system extracts visual, acoustic, and linguistic data from the input video, performs modality-specific emotion classification through dedicated adapters, and then consolidates these outputs through a late fusion mechanism. The final result is a single multimodal emotion distribution delivered in JSON format.

#### 3.4.1 Image Adapter

The Image Adapter analyzes the visual component of the video. Sampled frames undergo face detection, normalization, and transformation before being processed by a vision-based emotion classifier (e.g., CNN or Vision Transformer) [4]. The adapter outputs an image-based emotion classification, representing the affective state inferred solely from facial expressions and action-unit patterns.

#### 3.4.2 Text Adapter

The Text Adapter receives transcriptions generated by the speech-to-text module and processes them with a transformer-based text emotion classifier [4]. This component evaluates linguistic sentiment, emotional tone, and contextual cues present in the spoken content. The output is a text-based emotion classification that captures effects derived from language.

#### 3.4.3 Voice Adapter

The Voice Adapter processes the audio track of the video. Through log-Mel spectrogram extraction and an acoustic emotion classification model (e.g., Wav2Vec2, Whisper Encoder, or CNN-based classifier) [4], it identifies prosodic and paralinguistic markers such as pitch, energy, and rhythm. The result is a voice-based emotion classification.

#### 3.4.4 Late Fusion Strategy

The three independent emotion classification outputs (image-based, voice-based, and text-based) are integrated using a late fusion mechanism [3]. This fusion module aggregates the modality-specific predictions, weights them appropriately, and resolves inconsistencies to generate a single, consolidated multimodal emotion prediction.

#### 3.4.5 Task-Specific Output Layer

The fused multimodal emotion prediction is formatted into a structured JSON distribution, representing the system's final assessment of emotional states (e.g., probability scores for happiness, sadness, anger, and other categories). This JSON output becomes the primary affective signal used by downstream mobile and backend services.

#### 3.4.6 Future Fusion Strategies

Although the current system employs a late fusion approach due to its modularity, interpretability, and robustness to missing modalities, the architecture is designed to support more advanced fusion techniques as part of future development. If additional project time becomes available, the system may incorporate:

- **Early Fusion:** Concatenating raw or low-level modality features before encoding, allowing the model to learn cross-modal correlations from early stages
- **Intermediate (Hybrid) Fusion:** Combining partially encoded features with shared intermediate representation layers for deeper multimodal interaction
- **Attention-Based Fusion:** Applying cross-modal or self-attention to dynamically weight modality contributions based on contextual relevance
- **Transformer-Based Joint Models:** Replacing separate encoders with a unified multimodal transformer capable of jointly modeling visual, acoustic, and linguistic sequences
- **Gated or Mixture-of-Experts Fusion:** Learning modality-specific and combined expert pathways to improve generalization across diverse affective conditions

These extensions would allow the system to progress beyond late fusion and potentially achieve higher emotion recognition accuracy, greater modality synergy, and improved robustness in real-world elderly monitoring scenarios [3].

<img width="585" height="194" alt="figure 2" src="https://github.com/user-attachments/assets/e3b6bb47-cfca-45ed-8c83-0cea80b49567" />

*Figure 2 – Multimodal AI Service Layer Architecture*

---

### 3.5 LLM Reasoning Service

The LLM Reasoning Service acts as the conversational and interpretive layer of Helma AI. While the Multimodal AI Service Layer produces low-level affective signals from video, audio, and text, the LLM Reasoning Service turns these signals and the user's daily context into an understandable narrative and structured summary for downstream reporting. It is implemented as an external microservice that communicates with a locally hosted large language model through an HTTP-based chat API.

#### 3.5.1 Input Signals and Role in the Pipeline

At the beginning of each routine video session, the backend forwards three types of information to the LLM Reasoning Service:

1. **Transcribed speech:** The user's spoken utterances are converted to text by the speech-to-text component and appended to a running conversation history.
2. **Daily routine configuration:** A JSON structure describing the day's expectations (e.g., amount of sleep, water intake, medication schedule, physical activity) with fields such as id, title, description, target, and unit.
3. **Multimodal emotion output:** The fused emotion classification from the Multimodal AI Service Layer, delivered as a structured JSON distribution over affective categories (e.g., happiness, sadness, neutrality).

The LLM Reasoning Service is intentionally decoupled from the raw feature extraction and classification stages. It does not operate on pixels or spectrograms; instead, it reasons over textual representations (transcripts, goal descriptions, and emotion labels) and generates high-level insights that can be consumed by the mobile client and family dashboards.

#### 3.5.2 Conversational Checklist Inference

A key design goal is that the user must not feel that they are filling out a rigid checklist. To achieve this, the service uses a carefully engineered system prompt that instructs the LLM to conduct a natural, small-talk-style conversation in Turkish while implicitly querying each configured routine item.

Instead of explicitly mentioning "goals" or "targets", the assistant asks everyday questions guided by the JSON description field. For example:
- For a sleep item: *"How many hours did you sleep in total today?"*
- For water intake: *"Approximately how many glasses of water did you drink?"*
- For activity: *"Were you able to walk or exercise a bit today?"*

**The service enforces several constraints:**
- It asks only one question at a time, waits for the user's reply, and then decides which routine item to ask about next
- It never exposes internal terminology such as goal, aim, or mission even if the user asks about the underlying structure. Instead, it responds with neutral explanations like "Just trying to figure out how your day was."
- Internally, for each routine item it keeps track of the associated id, the short textual summary of the user's answer, and a discrete completion label: "completed", "partially_completed", or "not_completed"

The dialogue loop is orchestrated, which repeatedly sends the current message history to the LLM, prints the assistant's question to the console, records the user's reply, and appends both to the conversation context until a final JSON summary is detected.

#### 3.5.3 Structured Output and Aggregation

Once the assistant has gathered enough information for all configured routine items, it stops asking questions and returns a single JSON object in a strict schema:

```json
{
  "summaryText": "...",
  "goals": [
    {
      "id": "...",
      "title": "...",
      "status": "completed | not_completed | partially_completed",
      "userAnswer": "...",
      "notes": "..."
    }
  ]
}
```

*Listing 1 – LLM Structured Output Schema Returned by the Assistant*

The controller validates and cleans this output by:
- Extracting the first valid `{ ... }` block from the model response
- Ensuring that summaryText is non-empty (otherwise filling in a safe default)
- Overwriting any modified titles with the canonical titles from the original configuration, so that downstream components can rely on stable identifiers

This JSON summary is then combined with the emotion distribution from the Multimodal AI Service Layer to produce a daily report. In this report, routine completion (e.g., "water: partially completed") is interpreted together with affective signals (e.g., elevated sadness or anxiety) and the free-form dialogue history to generate short, human-readable narratives for family members and clinicians (e.g., *"User slept less than planned and felt more tired and irritable than usual."*).

#### 3.5.4 Deployment and Reliability

Technically, the LLM Reasoning Service communicates with a local Ollama instance that hosts a compact Turkish-capable model (qwen2.5:7b) via a RESTful `/api/chat` endpoint. By encapsulating all conversation logic and JSON generation inside this service, the rest of the system can treat it as a black-box reasoning microservice. The mobile client and reporting tools only interact with well-defined JSON schemas and do not depend on prompt details or model internals.

This modular design allows future upgrades—such as swapping in a more advanced reasoning model, adding medication-specific reasoning templates, or generating longitudinal weekly summaries—without changing the surrounding system architecture.

---

## 4. Risks & Limitations

As Helma AI integrates multimodal affective computing, cloud-based microservices, and LLM-driven conversational reasoning in a single elderly-focused mobile system, several risks and inherent limitations emerge across technical, ethical, and user-centered dimensions. This section summarizes the key challenges aligned with the system architecture described in Section 3 and synthesizes risk considerations highlighted in the risk matrix presented in the document.

### 4.1 Risks

#### R1: Data Privacy and Security Risks (High Likelihood, High Impact)

Helma AI processes highly sensitive multimodal data, including facial expressions, vocal characteristics, emotional states, and daily health-related behaviors. These data types fall under strict privacy regulations such as KVKK/GDPR, and any unauthorized access or insecure transmission may lead to severe confidentiality violations. Given the system's reliance on cloud-backed microservices and distributed MongoDB Atlas storage (Section 3.3), security misconfigurations or weak encryption could expose personal information.

**Mitigations:**
- End-to-end encryption (TLS 1.3), JWT-based authorization
- Periodic penetration testing
- Strict RBAC and audit logs
- Data minimization and anonymization pipelines

#### R2: Multimodal Model Accuracy, Bias, and Misclassification (Medium–High Likelihood, High Impact)

The multimodal AI pipeline integrates visual (facial action units), acoustic (prosodic features), and linguistic embeddings to infer emotional states (Section 3.4). However, emotion recognition accuracy may degrade due to:
- Low-quality video/audio (lighting, noise, device variation)
- Age-specific facial differences (reduced expressiveness in older adults)
- Limited Turkish datasets
- Unbalanced class distributions, which may introduce demographic or cultural bias

**Mitigations:**
- Collecting and annotating age-specific Turkish affective data
- Cross-validation and augmented training
- Outlier detection for extracted features

#### R3: System Integration and Reliability Risks (Medium–High Likelihood)

Helma AI depends on tightly coupled interaction between the Flutter client, Spring Boot backend, multimodal AI services, and the LLM Reasoning Service (Section 3.2–3.5). Failures in any microservice—API unavailability, latency spikes, network instability, model inference delays—may interrupt real-time monitoring or cause incomplete daily reports.

**Mitigations:**
- Docker-based modular deployment
- Retry and fallback mechanisms
- Distributed logging and health checks
- Caching for transient feature unavailability

#### R4: User Adoption and Accessibility Risks (Medium Likelihood, Medium–High Impact)

The primary user group—elderly individuals—may experience difficulties related to vision, hearing, cognitive load, or digital literacy. Despite the simplified UI and accessibility-optimized client layer described in Section 3.2, users may still struggle to follow instructions, complete daily routines, or maintain consistent engagement. Weak user adoption directly reduces the system's ability to gather valid multimodal data.

**Mitigations:**
- High-contrast interfaces and large touch targets
- Voice-based interaction modes
- Periodic usability evaluations

#### R5: Ethical and Legal Compliance Risks (Low Likelihood, High Impact)

Emotional monitoring, daily routine tracking, and continuous video/audio recording raise ethical considerations regarding consent, autonomy, and user comfort. Non-compliance with privacy regulations could lead to legal liabilities.

**Mitigations:**
- Explicit informed consent workflows
- Clear privacy notices and data deletion rights
- Ethics board approval before deployment
- Minimization of stored raw audiovisual data

#### R6: LLM Hallucination and Interpretation Risk

The LLM Reasoning Service conducts natural conversational inference and produces structured summaries using user transcripts and multimodal emotion scores (Section 3.5). However, language models may:
- Misinterpret user statements
- Generate hallucinated routine outcomes
- Mis-align tasks with earlier context
- Over-express emotional judgments

**Mitigations:**
- Strict JSON schema validation
- Low-temperature sampling
- Rule-based consistency checks
- Model confidence scoring

<img width="599" height="420" alt="figure 3" src="https://github.com/user-attachments/assets/07755383-ebae-44c5-bd7c-6edcac74c6a1" />

*Figure 3 – Project Risk Assessment Matrix*

---

### 4.2 Limitations

#### L1. Limited Availability of Elderly-Specific Turkish Multimodal Datasets

A recurring theme in the Literature Review is the absence of domain-specific Turkish datasets containing spontaneous facial expressions, speech prosody, and conversational patterns of elderly individuals. The Introduction highlights this gap as a core motivation of the project. This limitation may restrict the model's generalizability and accuracy.

#### L2. Computational Cost and Dependency on Cloud Infrastructure

Because multimodal fusion and LLM reasoning require computationally intensive transformers, real-time inference depends on stable internet connectivity and cloud processing. Local execution on mobile devices is currently infeasible, limiting offline capability.

#### L3. Real-Time Synchronization Constraints

Synchronizing video frames, audio streams, and STT transcripts poses technical challenges. Variability in device performance, lighting, and microphone quality may introduce misalignment, reducing emotion detection accuracy.

#### L4. Variability in Elderly Communication Patterns

Age-related changes—reduced facial expressiveness, slower speech, tremors, or inconsistent verbal clarity—may limit the robustness of multimodal representations and reduce emotion classification reliability.

#### L5. LLM Conversational Naturalness vs. Authentic Human Interaction

While the LLM Reasoning Service employs small-talk prompting to simulate natural interaction, it cannot fully replicate human warmth or therapeutic communication. Certain users may perceive responses as overly mechanical or repetitive.

#### L6. Ethical Limitations Related to Continuous Monitoring

Prolonged audiovisual monitoring may lead to discomfort or decreased trust among elderly individuals, regardless of the intended benefit. Limitations in societal acceptance and cultural perceptions must be acknowledged.

#### L7. Non-clinical Nature of Psychological Insights

Although the system performs emotional understanding, Helma AI is not designed as a diagnostic tool. Its outputs serve as supportive indicators rather than clinical assessments, limiting their use in medical decision-making.

---

## 5. Related Papers

### 1. Cross-Platform Innovation: The Rise and Impact of Flutter in Modern App Development
**Authors:** Arjun Santhosh, Anoop A., Varghese T., Thomas N., Tiji A., T.R. A.

This paper analyzes Flutter's architecture, performance, and adoption trends. It highlights the framework's widget-based UI, hot reload feature, and suitability for scalable mobile apps. Compared to alternatives like React Native, Flutter provides near-native speed and high customizability. Its limitations, such as the Dart language learning curve, are also acknowledged. [1]

### 2. Evaluation of the Cross-Platform Framework Flutter Using the Example of a Cancer Counselling App
**Authors:** Leon Lovrić, Michael Fischer, Norbert Röderer, Alexander Wünsch

The authors assess Flutter's performance in a health application context. They develop a cancer counseling app prototype and evaluate it using software quality metrics. Flutter outperforms native and cross-platform alternatives in usability, maintainability, and development speed. The results confirm its viability for health-tech applications. [2]

### 3. Multimodal emotion recognition: A comprehensive review, trends, and challenges
**Authors:** Manju Priya Arthanarisamy Ramaswamy, Suja Palaniswamy

This is a comprehensive review of Multimodal Emotion Recognition (MER). It integrates psychological, physiological, and AI perspectives, covering emotion theories, datasets, and various modalities. The paper details recent advances in fusion strategies and outlines current challenges and future directions in the field. [3]

### 4. A Survey of Deep Learning-Based Multimodal Emotion Recognition: Speech, Text, and Face
**Authors:** Hailun Lian, Cheng Lu, Sunan Li, Yan Zhao, Chuangao Tang & Yuan Zong

This survey focuses on deep learning methods for Multimodal Emotion Recognition (MER) using Speech, Text, and Face modalities. It reviews popular datasets and key techniques for feature extraction and multimodal fusion. The paper identifies major challenges such as data annotation, temporal misalignment, and model generalization. [4]

### 5. Talk2Care: An LLM-Based Voice Assistant for Communication Between Healthcare Providers and Older Adults
**Authors:** Zhenpeng Yang, Xinying Xu, Da Wang et al.

This paper presents Talk2Care, an LLM-powered voice assistant designed specifically for older adults living at home. The system captures user speech, manages health-related dialogues, and forwards structured summaries to healthcare providers. Through real-world deployment, the study shows that older adults successfully engage with the assistant, providing richer and more complete health information compared to traditional reporting methods. The findings validate that LLM-driven conversational systems can support daily routine tracking, enhance communication efficiency, and reduce clinical workload—aligning closely with the goals of Helma AI's LLM Reasoning Service. [5]

### 6. MedAide: Leveraging Large Language Models for On-Premise Medical Assistance on Edge Devices
**Authors:** Ali Basit, Khalid Hussain, Muhammad Ahsan Hanif, Muhammad Shafique

This study introduces MedAide, an on-premise medical dialogue assistant that runs small-to-medium LLMs directly on edge devices using LoRA fine-tuning and RLHF adaptation. By eliminating cloud dependency, MedAide preserves patient privacy while maintaining strong performance in medical consultation and clinical Q&A tasks. Experiments show that compact LLMs can achieve reliable accuracy on domain-specific tasks, demonstrating that lightweight models are suitable for privacy-sensitive healthcare applications. This supports Helma AI's architectural choice to deploy a local, privacy-preserving LLM Reasoning Service for daily health monitoring. [6]

### 7. Mobilemicroservices Architecture for Remote Monitoring of Patients: A Feasibility Study
**Authors:** J. Ruokolainen, J. Haladijan, M. Juutinen, J. Puustinen, A. Holm, A. Vehkaoja, H. Nieminen

This study presents a mobile-microservices architecture designed specifically for remote patient monitoring applications. The authors demonstrate how a modular backend composed of lightweight microservices improves system scalability, maintainability, and real-time responsiveness in healthcare environments. The architecture leverages containerized services, REST communication, and distributed data flows to support continuous monitoring of patient vital signs. Their results highlight the effectiveness of microservices in reducing latency, improving fault isolation, and enabling flexible feature updates—principles that strongly align with Helma AI’s backend infrastructure. The paper validates that microservice-oriented designs are well-suited for health-monitoring ecosystems requiring reliability and rapid development cycles. [7]

### 8. Intelligent Sleep Monitoring System Based on Microservices and Event-Driven Architecture
**Authors:** N. Surantha, O. K. Utomo, E. M. Lionel, I. D. Gozali, S. M. Isa

This paper introduces an intelligent sleep-monitoring system built on a combination of microservices and event-driven architecture (EDA). The backend design centers on asynchronous event processing, message passing, and decoupled service interaction—allowing the system to react instantly to physiological signals and anomaly detections. The authors demonstrate that EDA significantly enhances throughput and responsiveness in continuous health analysis workflows. These architectural insights closely mirror Helma AI’s backend implementations, including callback-based emotion-analysis results, asynchronous video-processing tasks, and real-time emergency-event handling. The study confirms that event-driven microservices provide a robust foundation for scalable, intelligent healthcare platforms. [8]

### 9. Bridging the Gap: The Role of AI in Enhancing Psychological Well-Being Among Older Adults
**Authors:** Jaewon Lee, Jennifer Allen

This review examines the potential of Artificial Intelligence to support the psychological health of the aging population. It explores how AI companions, chatbots, and assistants can mitigate loneliness and social isolation. The paper also identifies critical barriers to adoption, such as digital literacy and complex interfaces, emphasizing the need for age-inclusive design strategies to effectively bridge the gap between older adults and digital mental health resources. [9]

### 10. A Novel Multimodal System to Predict Agitation in People with Dementia Within Clinical Settings: A Proof of Concept
**Authors:** Abeer Badawi, Somayya Elmoghazy, Samira Choudhury, Sara Elgazzar, Khalid Elgazzar, Amer Burhan

This proof-of-concept study introduces a multimodal AI system designed to predict agitation in dementia patients. By fusing data from wearable sensors (physiological signals) and masked computer vision (privacy-preserving behavioral analysis), the system aims to provide early warnings for agitation episodes. The research demonstrates the technical feasibility of using deep learning for real-time monitoring in clinical settings, highlighting its potential to improve patient safety and care management while respecting privacy. [10]

---

## 6. Sample Scenario

### Scenario 1: LLM-Supported Daily Physical Activity Tracking

**Objective:** To record the elderly user's daily routines (water intake, sleep, exercise) via natural voice interaction.

**Flow Type:** Request-Response / Synchronous Communication

**Mobile Application (Elderly User Role):**
- **Trigger:** The user opens the "Daily Check-in" screen, or the app is triggered by a scheduled notification (Cron Job)
- **Process:** Captures the user's speech and converts it to text using the on-device or cloud-based STT (Speech-to-Text) engine
- **Output:** Sends the user response in JSON format (e.g., "I drank 5 glasses of water today") to the backend

**Backend (Spring Boot):**
- **Process:** Receives the text payload, authenticates the user (JWT), and forwards the request to the LLM Service
- **Role:** Manages the data flow

**LLM Service (Q&A Module):**
- **Input:** User text + Conversation Context
- **Process:** Analyzes the text via NLP. If information is missing, it generates a follow-up question. If complete, it performs Entity Extraction (e.g., Water=5 glasses)
- **Output:** Returns structured data or a new question prompt

**Backend (Spring Boot):**
- **Process:** Saves the structured data returned by the LLM (Water: 5, Sleep: 7 hours) into the MongoDB Atlas database

**Mobile Application:**
- **Process:** Converts the system's text response into audio using TTS (Text-to-Speech): *"Great, you are close to your daily goal"*

---

### Scenario 2: Multimodal Video Call & Well-being Analysis

**Objective:** To analyze emotional state and health status in real-time during a video interaction.

**Flow Type:** Asynchronous Data Processing / Streaming

**Mobile Application (Elderly User Role):**
- **Process:** Activates the camera and microphone. Packages audio and video data into chunks
- **Action:** Streams the data to the Backend in real-time or immediately after the session

**Backend (Spring Boot):**
- **Process:** Receives data packets, creates a temporary buffer, and routes the stream to the Multimodal Analysis Service

**Multimodal Server (Analysis Engine):**
- **Adapter 1 (Visual):** Extracts Facial Action Units (AUs) (e.g., smiling, frowning)
- **Adapter 2 (Audio):** Analyzes acoustic features such as pitch, energy, and jitter
- **Adapter 3 (Text):** Processes textual input (ASR transcripts) and performs sentiment/emotion classification using a transformer-based text model
- **Fusion:** Integrates all three modalities using a Transformer-based architecture
- **Output:** Generates a "Well-being Score" (e.g., Emotion: Anxious, Intensity: 70%) and a summary log

**Backend (Spring Boot):**
- **Process:** Receives the analysis result. If the score indicates "High Risk," it triggers the "Emergency Service." Otherwise, it logs the result in the database for trend analysis.

---

### Scenario 3: Emergency Button & Family Notification

**Objective:** To notify family members immediately via a physical trigger in critical situations.

**Flow Type:** Event-Driven / Push Notification

**Mobile Application (Elderly User Role):**
- **Trigger:** The user taps the on-screen emergency button or physical key 3 consecutive times
- **Logic:** Uses a "debounce" algorithm to filter accidental clicks; generates an "SOS Event" upon the confirmed third click
- **Output:** Sends a High-Priority API request to the backend

**Backend (Spring Boot):**
- **Process:** Intercepts the request and immediately activates the "Notification Service." Logs the "Emergency Event" in the database
- **Integration:** Dispatches a push notification via a service

**Mobile Application (Family Member Role):**
- **Process:** Displays a notification with a system-level "Critical Alert" sound
- **Content:** *"Emergency Alert: Your father used the SOS button! Location: Home."*

---

### Scenario 4: Family Member Weekly Report Viewing

**Objective:** To visualize aggregated health and emotion data for the family member.

**Flow Type:** Data Aggregation / Read-Only

**Mobile Application (Family Member Role):**
- **Process:** The family member logs in. The system verifies the "Family" role. The user navigates to the "Reports" tab
- **Request:** Sends a GET request to backend to retrieve weekly report of the elder

**Backend (Spring Boot):**
- **Security:** Checks Authorization to ensure the requester has permission to view the specific elderly user's data
- **Query:** Retrieves the last 7 days of Multimodal Analysis Results and LLM Physical Activity Logs from MongoDB Atlas
- **Processing:** Transforms raw data into a JSON format suitable for graphing (e.g., Mon: Happy, Tue: Anxious, Avg Water: 1.5L)

**Mobile Application (Family Member Role):**
- **Visualization:** Renders the JSON data using Flutter charting libraries as line graphs (Emotional Trends) and bar charts (Hydration/Sleep)
- **Insight:** Displays the summary text generated by the backend: *"General mood was cheerful this week, but sleep patterns were irregular on Wednesday"*

---

## 7. Conclusion

In conclusion, the review of existing literature and current technological standards highlights a critical gap in holistic monitoring systems for the elderly, particularly in the domain of non-English multimodal emotion recognition. While traditional approaches often rely on unimodal data sources such as isolated audio or text analysis, Helma AI addresses these limitations by implementing a novel fusion architecture that integrates Turkish speech prosody, facial expressions, and semantic content via a Transformer-based model.

This study demonstrates that combining health tracking, such as medication and hydration adherence, with deep emotional analysis significantly enhances the context awareness of digital assistants. Furthermore, by establishing a secure, cloud-based infrastructure that facilitates seamless information flow to family members, Helma AI not only offers a technically scalable solution but also aligns with the broader societal goal of strengthening intergenerational care bonds.

Ultimately, this project validates the potential of multimodal AI to transform elderly care from passive monitoring into an active, empathetic, and data-driven support system.

---

## References

[1] A. Santhosh, T. A., A. T.R., N. Thomas, A. Anoop, and T. Varghese, "Cross-Platform Innovation: The Rise and Impact of Flutter in Modern App Development," *International Research Journal on Advanced Engineering and Management*, vol. 2, no. 12, pp. 3560–3569, 2024. [Online]. Available: https://doi.org/10.47392/IRJAEM.2024.0525

[2] L. Lovrić, M. Fischer, N. Röderer, and A. Wünsch, "Evaluation of the Cross-Platform Framework Flutter Using the Example of a Cancer Counselling App," in *Proc. of the 9th Int. Conf. on ICT4AWE*, pp. 135–142, 2023. [Online]. Available: https://doi.org/10.5220/0011824500003476

[3] M. P. A. Ramaswamy and S. Palaniswamy, "Multimodal emotion recognition: A comprehensive review, trends, and challenges," *Wiley Interdisciplinary Reviews: Data Mining and Knowledge Discovery*, vol. 14, no. 6, p. e1563, 2024. [Online]. Available: https://wires.onlinelibrary.wiley.com/doi/abs/10.1002/widm.1563

[4] H. Lian, C. Lu, S. Li, Y. Zhao, C. Tang, and Y. Zong, "A Survey of Deep Learning-Based Multimodal Emotion Recognition: Speech, Text, and Face," *Entropy*, vol. 25, no. 10, p. 1440, 2023. [Online]. Available: https://www.mdpi.com/1099-4300/25/10/1440

[5] Z. Yang, X. Xu, D. Wang, et al., "Talk2Care: An LLM-Based Voice Assistant for Communication Between Healthcare Providers and Older Adults," *Proc. ACM IMWUT*, vol. 8, no. 3, pp. 1–24, 2024. [Online]. Available: https://dl.acm.org/doi/10.1145/3665583

[6] A. Basit, K. Hussain, M. A. Hanif, and M. Shafique, "MedAide: Leveraging Large Language Models for On-Premise Medical Assistance on Edge Devices," *arXiv preprint arXiv:2403.00830*, 2024. [Online]. Available: https://arxiv.org/abs/2403.00830

[7] J. Ruokolainen, J. Haladijan, M. Juutinen, J. Puustinen, A. Holm, A. Vehkaoja, and H. Nieminen, “Mobilemicroservices Architecture for Remote Monitoring of Patients: A Feasibility Study,” in MEDINFO 2021: One World, One Health – Global Partnership for Digital Innovation, Studies in Health Technology and Informatics, vol. 290, IOS Press, 2022, pp. 200–204. [Online]. Available: https://doi.org/10.3233/SHTI220061. Accessed: Nov. 29, 2025.

[8] N. Surantha, O. K. Utomo, E. M. Lionel, I. D. Gozali, and S. M. Isa, “Intelligent Sleep Monitoring System Based on Microservices and Event-Driven Architecture,” IEEE Access, vol. 10, pp. 42069–42080, 2022. [Online]. Available: https://doi.org/10.1109/ACCESS.2022.3167637. Accessed: Nov. 29, 2025.

[9] J. Lee and J. Allen, "Bridging the Gap: The Role of AI in Enhancing Psychological Well-Being Among Older Adults," *Psychology International*, 7(3), 68, 2025. [Online]. Available: https://www.mdpi.com/2813-9844/7/3/68

[10] A. Badawi, S. Elmoghazy, S. Choudhury, S. Elgazzar, K. Elgazzar, and A. Burhan, "A Novel Multimodal System to Predict Agitation in People with Dementia Within Clinical Settings: A Proof of Concept," *arXiv*. [Online]. Available: https://arxiv.org/abs/2411.08882v1
