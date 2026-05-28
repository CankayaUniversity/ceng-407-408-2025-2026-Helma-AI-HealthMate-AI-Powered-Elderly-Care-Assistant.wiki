# Helma AI - HealthMate AI Powered Elderly Care Assistant

Welcome to the **CENG-407-408-2025-2026 Helma AI – HealthMate Project Wiki**.

---

## Project Description

Helma AI (HealthMate) is a comprehensive, AI-enhanced elderly care ecosystem designed to support independent living, improve the quality of daily routines, and provide continuous health and emotional awareness for both elderly individuals and their families. The system addresses key challenges faced by aging populations, such as medication adherence, low hydration, inactivity, emotional isolation, and delayed emergency response.

Helma AI is built as a layered, cloud-native platform composed of four cooperating layers:

- **Mobile Interaction Layer (Flutter):**
  Provides an accessible, elderly-friendly interface with simplified navigation, personalized reminders, voice and video check-ins, Health Connect synchronization, in-app video calling, and a three-tap emergency SOS flow.

- **Backend & Data Layer (Spring Boot + MongoDB Atlas):**
  Manages all core functionalities including JWT authentication, role-based authorization, user and routine management, family and caregiver/organization connections, real-time alerting, asynchronous AI job orchestration, and data persistence. The cloud-based structure enables secure, scalable, and continuous service availability.

- **Multimodal AI Service (Python + PyTorch):**
  Performs continuous emotional well-being monitoring by combining vision, audio, and text emotion recognition over a unified seven-class taxonomy (Ekman6 + Neutral). Modality-specific adapters are aggregated through a confidence-aware Mixture-of-Experts fusion mechanism, producing semantically enriched emotion signals that gracefully degrade when individual modalities are noisy or unavailable.

- **LLM Reasoning Service (Turkish-Gemma-9b-v0.1):**
  Conducts natural, low-cognitive-load Turkish daily check-in dialogues, interprets the multimodal signals, and generates both human-readable summaries and machine-readable structured reports for backend integration. The service enforces a single-question-per-turn dialogue policy with built-in schema validation and hallucination mitigation.

A **Family & Caregiver Portal** sits on top of these layers, providing authorized users with summarized reports, emergency notifications, and routine insights through a strict role-based access model (`ADMIN > CAREGIVER > FAMILY > ELDER`).

By combining mobile accessibility, robust backend services, and advanced AI-driven perception and reasoning, Helma AI enhances safety, companionship, and daily autonomy for elderly individuals while offering peace of mind to families and caregivers. The modular architecture supports future expansions including on-device/edge LLM inference, completion and integration of the elderly-specific dataset, and adaptive behavioral modeling.

---

## Team Members

| Name               | Student ID |
|--------------------|-----------:|
| Doğukan POYRAZ     | 202111061  |
| Arda YILDIZ        | 202111071  |
| Barkın SARIKARTAL  | 202111039  |
| Ulaş UÇRAK         | 202211071  |
| Umut Eray AÇIKGÖZ  | 202211001  |

---

## Advisor

- **Asst. Prof. Dr. Serdar ARSLAN**

---

## Documents

- [Literature & Related Work](./Literature-&-Related-Work)
- [Dataset Description & Preprocessing](./Dataset-Description-&-Preprocessing)
- [Methodology](./Methodology)
- [CENG 407 Final Report](./CENG-407-Final-Report)
- [CENG 407 Demo Presentation](./CENG-407-Demo-Presentation)
- [Project Timeline](./Project-Timeline)
- [Experiments & Results](./Experiments-&-Results)
- [Discussion](./Discussion)
- [Project Poster](./Project-Poster)
- [Conclusion & Future Work](./Conclusion-&-Future-Work)
- [CENG 408 Final Report](./CENG-408-Final-Report)
- [Project Video](./Project-Video)
- [CENG 408 Final Presentation](./CENG-408-Final-Presentation)

---

## Project Website

- **https://helma-ai.com/**

---

## Notes

This Wiki provides structured documentation for all architectural, design, implementation, and evaluation aspects of the Helma AI project across the CENG 407 and CENG 408 phases.
