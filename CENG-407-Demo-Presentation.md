# Helma AI - HealthMate AI Powered Elderly Care Assistant

## CENG 407 Demo Presentation

> 📄 **PDF Version:** Click [here](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-Helma-AI-HealthMate-AI-Powered-Elderly-Care-Assistant/blob/main/Documents/CENG%20407%20Demo%20Presentation.pdf) to access the original PDF document.

---

**ÇANKAYA UNIVERSITY**  
**FACULTY OF ENGINEERING**  
**COMPUTER ENGINEERING DEPARTMENT**

**CENG 407 - Innovative System Design and Development I**  
**2025-2026 Fall**

---

### Team Members

| Name | Role |
|------|------|
| Doğukan POYRAZ | Team Lead & Backend Developer |
| Arda YILDIZ | Mobile Developer |
| Barkın SARIKARTAL | Research & Integration |
| Ulaş UÇRAK | AI Developer |
| Umut Eray AÇIKGÖZ | AI Developer |

---

## Table of Contents

- [Problem & Motivation](#problem--motivation)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Use Cases](#use-cases)
- [Technology Stack](#technology-stack)
- [Development Process](#development-process)
  - [Mobile Application](#mobile-application)
  - [Backend Development](#backend-development)
  - [LLM Reasoning Service](#llm-reasoning-service)
  - [Multimodal AI Development](#multimodal-ai-development)
- [Current Deliverables](#current-deliverables)
- [Future Work](#future-work)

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

## Key Features

| Feature | Description |
|---------|-------------|
| **Multimodal Emotion Recognition** | Combines vision, audio, and text analysis for comprehensive emotional understanding |
| **Natural Language Routine Monitoring** | Daily conversation-based assessment of goal completion |
| **Emergency (SOS) System** | Quick access emergency alerts with automatic family notification |
| **Role-Based User Interfaces (RBAC)** | Separate interfaces for elderly users, family members, and caregivers |

---

## System Architecture

Helma AI follows a layered architectural approach with clear separation of concerns:

### Core Architectural Layers

| Layer | Component | Description |
|-------|-----------|-------------|
| **Layer 1** | Client Layer | Flutter Mobile App with UI/UX, ViewModel, Data Repository, and Sensors |
| **Layer 2** | Backend Server Layer | Spring Boot Orchestrator with API Gateway, Security, Emergency Management |
| **Layer 3** | Multimodal AI Service Layer | Image, Voice, and Text Adapters with Fusion Engine |
| **Layer 4** | LLM Reasoning Service | FastAPI & Ollama with Dialogue Manager and Structured Parser |

### Key Architectural Principles

1. **Isolation** - Each layer operates independently
2. **Safe Handling** - Secure data flow between components
3. **Flexibility** - Modular design for easy updates and scaling

---

## Use Cases

The system supports four distinct user roles:

### System Administrator (Admin)
Export Reports, Manage System Settings, View Statistics, View System Logs, Assign Role, Delete User, Add User, Login

### Elderly User (Elder)
Update Profile, Send Emergency Alert, Perform Emotion Analysis, Chat with AI Assistant, Receive Exercise Reminder, Receive Hydration Reminder, Receive Medication Reminder, Login

### Family Member (Family)
Update Profile, Suggest Reminder, Link Elderly Account, View Alert History, Receive Emergency Alert, View Activity Report, View Health Summary, Login

### Caregiver
View Statistics, Add Care Note, Respond to Emergency, Receive Emergency Alert, View Health Summary, Define Routine, Create Reminder, Login

---

## Technology Stack

### Core Technologies

| Category | Technologies |
|----------|-------------|
| **Backend** | Java, Spring Boot 3 |
| **Mobile** | Flutter |
| **Cloud** | Microsoft Azure, AWS |
| **AI/ML** | Python, PyTorch, OpenCV |
| **LLM** | FastAPI, Ollama (Qwen2.5:7b) |

---

## Development Process

### Mobile Application

#### State & Providers
- Centralized state management
- Authentication & profile state
- Global app state control
- Clear separation of business logic

#### UI Pages
- Elder, Family, and Caregiver pages
- Modular screen structure
- Simple and clear navigation

#### UI/UX Design Decisions
Designing for elderly users:
1. Large buttons and readable typography
2. Simple layouts with low cognitive load
3. Clear feedback for user actions

#### Mobile Application Development Lifecycle
- **User Connection:** Daily alerts and feature visibility
- **Accessible Design:** Simple interfaces with clear navigation and accessibility features
- **Digital Resources:** User-centered mobile resources and continuous support
- **Age-Focused Design:** User-centered systems designed for elderly users
- **Simplified Coding:** Clean code and design patterns for maintainable development
- **User-Centered Design:** Driven by positive user feedback and personalized experiences

---

### Backend Development

#### Architecture & Core Responsibilities

Our backend is designed for secure and scalable health data management, acting as the central orchestrator of our entire system.

| Component | Description |
|-----------|-------------|
| Cloud-Native Backend | Spring Boot 3 |
| Central Orchestrator Role | Service coordination and business logic |
| JWT & Role-Based Access Control | Secure authentication and authorization |
| MongoDB Atlas | Scalable data storage |
| Azure Blob Storage | Media file management |

#### Asynchronous Processing & Multimodal Integration

**Emotion Analysis Task Lifecycle:**

1. **Video Upload** - Users upload raw video footage for analysis through our secure frontend
2. **Azure Blob Storage** - Uploaded videos are securely stored in Azure Blob Storage, optimized for large media files
3. **AI Service Processing** - Our advanced AI models process the stored video data to extract and analyze emotions
4. **Callback-based Pipeline** - Results are delivered efficiently and reliably via a callback mechanism upon task completion

Tasks progress through **PENDING**, **PROCESSING**, and **COMPLETED/FAILED** states.

#### Security, Reliability & Future Scalability

| Feature | Description |
|---------|-------------|
| **Endpoint-Level Security** | All data interactions are protected by robust security measures at every endpoint |
| **Audit Logs & Traceability** | Comprehensive audit logs ensure full transparency and accountability for all system actions |
| **Soft Delete & Data Auditing** | Data can be soft-deleted and recovered, with all changes meticulously audited for integrity |
| **Family Reporting Logic** | Advanced logic enables generation of nuanced reports based on family and group structures |
| **Future-Ready Extensibility** | The architecture is designed for seamless integration of new features and scaling capabilities |

---

### LLM Reasoning Service

#### Role in the System Pipeline

| Step | Component | Description |
|------|-----------|-------------|
| 1 | Goal Context | Predefined goals provided by backend |
| 2 | User Dialogue | Natural, daily conversation to assess goal completion |
| 3 | LLM Processing | Interprets what is completed vs missing |
| 4 | Structured Report | Final status for backend |

#### Why a Separate LLM Microservice?

The LLM is deployed as a separate FastAPI microservice to ensure:
- Isolation and control
- Flexibility

#### Conversation Flow Control

| Feature | Description |
|---------|-------------|
| **Tracking Goals** | Backend monitors completed and remaining goals |
| **Forced Output** | LLM switches to JSON after all goals are met |
| **No Drift** | Prevents additional conversation or text |

#### Safety & Reliability Measures

Designed for healthcare adjacent use. To reduce risk and hallucinations, our system incorporates several safety measures:

1. **Strict JSON Schema** - Ensures predictable and valid output format
2. **Invalid Output Rejection** - Prevents malformed data from entering the system
3. **Medical Advice Blocked** - Explicitly prevents diagnostic or medical recommendations
4. **Deterministic Decoding** - Favors consistent responses over creative ones

---

### Multimodal AI Development

#### Goal & Scope

Our objective is to leverage Vision + Audio + Text signals together to mitigate single-modality errors.

| Modality | Function |
|----------|----------|
| **Vision** | Facial expressions analysis |
| **Audio** | Prosody, tone, stress detection |
| **Text** | Semantic cue extraction |
| **Fusion** | Integrated emotional output |

#### Per-Modality Emotion Inference

Each modality produces an emotion probability vector. We standardize outputs to enable plug-and-play fusion, logging, and ablation.

**Fusion Formula:** `p_fused = Σ w_m · p_m (Vision / Audio / Text)`

#### Current Status

- ✅ End-to-end pipeline deployed on server and integrated with the app
- ⏳ Models are currently untrained
- ⏳ Vision model requires task-specific fine-tuning
- ⏳ Text model is currently placeholder

---

## Current Deliverables

We have a working Minimum Viable Product (MVP) that successfully demonstrates multimodal inference and fused decision-making.

| Deliverable | Status |
|-------------|--------|
| End-to-End Pipeline | Fully operational and integrated |
| Emotion Distribution Output | Per-modality probability vectors generated |
| Fused Single Result | Combined emotion classification |
| Validated System Outputs | Inference results logged and verified |

### Work Done So Far

- ✅ Architectural Design & Cloud Infrastructure
- ✅ Mobile Application Development
- ✅ AI Integration & LLM Reasoning
- ✅ Dataset Preparation & Preprocessing Pipelines

---

## Future Work

- Advanced multimodal fusion strategies will be explored to improve model accuracy and overall performance
- The LLM will be fine-tuned with long-term memory support, along with an additional aggregation layer that combines LLM and multimodal outputs to generate structured reports
- Dedicated user interfaces for family members and caregivers will be designed to enable monitoring, reporting, and remote support
- Datasets will be expanded, and improved preprocessing techniques will be applied to enhance data quality and model robustness

---

## Project Website

**[https://helma-ai.com/](https://helma-ai.com/)**

---

[← Back to Wiki Home](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-Helma-AI-HealthMate-AI-Powered-Elderly-Care-Assistant/wiki)
