# Helma AI - HealthMate AI Powered Elderly Care Assistant

## Project Poster

> 📄 **PDF Version:** Click [here](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-Helma-AI-HealthMate-AI-Powered-Elderly-Care-Assistant/blob/main/Documents/Project%20Poster.pdf) to access the original PDF document.

---

**ÇANKAYA UNIVERSITY**  
**FACULTY OF ENGINEERING**  
**COMPUTER ENGINEERING DEPARTMENT**

🌐 **Website:** [helma-ai.com](https://helma-ai.com)

---

### Team Members

| Name | Role |
|------|------|
| Arda YILDIZ | Team Member |
| Barkın SARIKARTAL | Team Member |
| Doğukan POYRAZ | Team Member |
| Ulaş UÇRAK | Team Member |
| Umut Eray AÇIKGÖZ | Team Member |

**Advisor:** Assist. Prof. Dr. Serdar ARSLAN

---

## Table of Contents

- [Project Overview](#project-overview)
- [Problem](#problem)
- [Motivation](#motivation)
- [System Overview / How It Works](#system-overview--how-it-works)
- [Key Features](#key-features)
  - [Video Check-in](#video-check-in)
  - [AI Assistant](#ai-assistant)
  - [Emotion Analysis](#emotion-analysis)
  - [Health Tracking](#health-tracking)
  - [Smart Alerts & SOS](#smart-alerts--sos)
  - [Family & Caregiver Reports](#family--caregiver-reports)
- [Tech Stack](#tech-stack)

---

## Project Overview

**Helma AI** is an AI-powered elderly care assistant designed to support independent living through natural interaction and continuous monitoring.

The system combines multimodal emotion recognition (video, audio, text) with LLM-based reasoning to understand both the emotional state and daily routines of elderly users.

Through a mobile application, Helma AI enables elderly individuals to interact naturally via voice, video calls, and chat, while generating structured insights and reports for family members and caregivers.

The platform aims to improve quality of life by providing accessible, secure, and intelligent care support with minimal cognitive load.

---

## Problem

Elderly individuals living alone often struggle to maintain daily routines such as medication, hydration, sleep, and physical activity.

Existing solutions mainly focus on physical health or emergency response, while emotional well-being is not continuously monitored.

As a result, families and caregivers lack real-time, meaningful insight into the elder's overall condition.

---

## Motivation

Emotional state, daily habits, and social interaction are key factors affecting the quality of life of elderly individuals.

However, current systems rely on limited data sources and lack natural interaction capabilities.

There is a strong need for an accessible, intelligent, and human-centered solution that can understand users through natural communication and provide continuous support.

---

## System Overview / How It Works

The Helma AI system operates through a five-stage pipeline that transforms elder interactions into structured health insights for families and caregivers.

| Step | Stage | Description |
|------|-------|-------------|
| 1️⃣ | **Elder Interaction** | The elderly user engages with the mobile application through voice, video, or text. |
| 2️⃣ | **Data Capture** | Multimodal data — video, audio, and text — is captured from the interaction. |
| 3️⃣ | **Multimodal AI + LLM Analysis** | The captured data is processed by the Image, Voice, and Text Adapters, and interpreted by the LLM Reasoning Service. |
| 4️⃣ | **Structured Report & Alerts** | AI analysis outputs are transformed into structured reports and, when necessary, real-time alerts. |
| 5️⃣ | **Family / Caregiver Dashboard** | Reports and alerts are delivered to authorized family members and caregivers through their dashboard. |

---

## Key Features

### Video Check-in

Daily video check-ins for emotional monitoring. The elder engages through a guided video session, and the multimodal AI pipeline analyzes facial expressions, vocal tone, and conversational content to assess emotional state.

### AI Assistant

Natural dialogue for routine assessment and support. The LLM-powered voice assistant conducts empathetic, single-question-per-turn daily check-ins, extracting structured routine data from natural Turkish conversation.

> *"How are you today?"*  
> *"I feel a bit tired today."*

### Emotion Analysis

Vision + Voice + Text multimodal emotion recognition. The system fuses the outputs of three modality-specific adapters — Image, Voice, and Text — through a Mixture of Experts gating mechanism to produce a reliable, decisive emotional classification.

### Health Tracking

Monitor sleep, heart rate, and activity summary. Health Connect integration enables continuous synchronization of key biometric indicators.

| Metric | Sample Value |
|--------|-------------|
| ❤️ Heart Rate | 72 bpm |
| 🚶 Steps | 4,350 |
| 🌙 Sleep | 7h 30m |

### Smart Alerts & SOS

Risk alerts and emergency support for caregivers. The three-tap debounce SOS mechanism dispatches an immediate push notification to all linked family members and logs the emergency event for caregiver review.

### Family & Caregiver Reports

Structured insights for family members and caregivers. Weekly aggregated reports include emotional trend charts, routine compliance data, and LLM-generated narrative summaries, all accessible through the role-based family and caregiver dashboards.

---

## Tech Stack

| Technology | Role |
|------------|------|
| **OpenCV** | Computer vision and image processing for the Image Adapter |
| **FastAPI** | Multimodal AI Service and LLM Reasoning Service microservice layer |
| **Java / Spring Boot** | Backend orchestration, authentication, and REST API |
| **Flutter** | Cross-platform mobile application (Android & iOS) |
| **Microsoft Azure** | Blob Storage for media files; App Service for backend deployment |
| **AWS** | Cloud infrastructure for AI model serving and scalability |
| **Python** | Model training, data preprocessing, and inference pipelines |
