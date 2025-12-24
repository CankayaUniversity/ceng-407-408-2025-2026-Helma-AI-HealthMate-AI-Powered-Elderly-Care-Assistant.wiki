# Helma AI - HealthMate AI Powered Elderly Care Assistant

## Methodology

> 📄 **PDF Version:** Click [here](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-Helma-AI-HealthMate-AI-Powered-Elderly-Care-Assistant/blob/main/Documents/Methodology.pdf) to access the original PDF document.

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

**Date:** 24.12.2025

---

## Table of Contents

- [Abstract](#abstract)
- [1. Introduction](#1-introduction)
- [2. Model Architectures](#2-model-architectures)
  - [2.1 Vision-based Emotion Recognition](#21-vision-based-emotion-recognition)
  - [2.2 Audio-based Emotion Recognition](#22-audio-based-emotion-recognition)
  - [2.3 Text-based Emotion Recognition](#23-text-based-emotion-recognition)
- [3. Multimodal Fusion Strategy](#3-multimodal-fusion-strategy)
- [4. LLM Adaptation and QLoRA](#4-llm-adaptation-and-qlora)
  - [4.1 Role of the LLM Reasoning Service and Input Signals](#41-role-of-the-llm-reasoning-service-and-input-signals)
  - [4.2 Dialogue Design and Behavioral Constraints (System Prompt)](#42-dialogue-design-and-behavioral-constraints-system-prompt)
  - [4.3 Few-Shot Learning for Reporting Style and Domain Adaptation](#43-few-shot-learning-for-reporting-style-and-domain-adaptation)
  - [4.4 Fine-Tuning Strategy with QLoRA and PEFT](#44-fine-tuning-strategy-with-qlora-and-peft)
  - [4.5 Structured JSON Output Schema and Validation](#45-structured-json-output-schema-and-validation)
  - [4.6 Separation of Reasoning and Evaluation (Deterministic Rule Engine)](#46-separation-of-reasoning-and-evaluation-deterministic-rule-engine)
  - [4.7 Safety Considerations and Hallucination Mitigation](#47-safety-considerations-and-hallucination-mitigation)
  - [4.8 System Implementation](#48-system-implementation)
- [5. Training Procedure](#5-training-procedure)
  - [5.1 Training of Modality-specific Emotion Models](#51-training-of-modality-specific-emotion-models)
  - [5.2 Multimodal Fusion Training Strategy](#52-multimodal-fusion-training-strategy)
  - [5.3 Language Model Training and Adaptation](#53-language-model-training-and-adaptation)
  - [5.4 Overall Workflow](#54-overall-workflow)
- [6. Evaluation Metrics](#6-evaluation-metrics)
  - [6.1 Evaluation of Modality-specific Emotion Models](#61-evaluation-of-modality-specific-emotion-models)
  - [6.2 Multimodal Fusion Evaluation](#62-multimodal-fusion-evaluation)
  - [6.3 Language Model (LLM) Evaluation Metrics](#63-language-model-llm-evaluation-metrics)
  - [6.4 End-to-End System Evaluation](#64-end-to-end-system-evaluation)
- [References](#references)

---

## Abstract

This study presents the technical methodology for Helma AI - HealthMate AI Powered Elderly Care Assistant, a project developed to enhance the quality of life and monitor the emotional well-being of elderly individuals. The system consists of three independent, modality-specific emotion recognition models that extract features from visual, audio, and textual inputs [1], [2]. These multimodal outputs are aggregated using a late fusion strategy and provided as semantically enriched signals to a high-level Large Language Model (LLM) Reasoning Service [1], [2]. Optimized through QLoRA and Parameter-Efficient Fine-Tuning (PEFT), the LLM maintains an empathetic persona while adhering to a deterministic single-question-per-turn dialogue pattern [3]. Upon session completion, the system generates both human-readable summaries and structured JSON reports for backend integration. This approach aims to deliver a safe, reliable, and user-centric technological intervention in the domain of elderly care.

---

## 1. Introduction

In modern elderly care, the continuous monitoring of emotional and cognitive needs is as vital as physical health tracking. Helma AI is an innovative system designed to address these needs by integrating multimodal emotion analysis with advanced AI-based reasoning [1], [2]. The primary objective of the project is to accurately detect a user's emotional state by capturing facial expressions, acoustic prosody, and semantic cues from speech. These emotional insights are processed by a language model specifically adapted to reduce the cognitive load on elderly users through supportive, non-technical interactions [6]. This document provides a comprehensive overview of the system's architectural components, the modular training procedures for each modality, and the metrics used for end-to-end evaluation.

---

## 2. Model Architectures

The overall system consists of three modality-specific emotion recognition models, each responsible for extracting emotion-related features and producing probability distributions over a shared set of emotion classes. All models are designed to operate independently, enabling flexible deployment and modular development [1], [2].

### 2.1 Vision-based Emotion Recognition

The visual emotion recognition module processes video input by extracting frames at fixed temporal intervals. Face detection and cropping are applied to isolate facial regions, reducing background noise and improving model focus. The resulting face images are passed to a convolutional or transformer-based vision model pre-trained on large-scale facial expression datasets [2].

Due to the limited availability of labeled elderly facial emotion data, transfer learning is considered as a key strategy for adapting the visual emotion recognition model to the target domain [1], [2]. Fine-tuning on a curated dataset containing elderly faces is planned in order to improve the model's sensitivity to age-related facial characteristics, such as wrinkles, changes in skin texture, and reduced facial muscle activity. The vision model is designed to output an emotion probability vector representing the likelihood of each predefined emotion class, which can be directly integrated into the multimodal fusion pipeline.

### 2.2 Audio-based Emotion Recognition

The audio-based emotion recognition module analyzes speech signals extracted from video or standalone audio recordings. Acoustic and prosodic features are captured through a pre-trained speech emotion recognition model [2]. This module is responsible for identifying emotional cues conveyed through tone, pitch, rhythm, and energy variations.

In the current stage of the project, the audio model is used as a voice adapter without additional fine-tuning. This design choice prioritizes the stabilization of the visual modality while still leveraging audio information as a complementary emotional signal. The audio model produces an emotion probability distribution aligned with the shared emotion label space.

### 2.3 Text-based Emotion Recognition

The text-based emotion recognition module operates on transcribed speech data. Automatic speech recognition is used to generate textual transcripts, which are then processed by a pre-trained language model for emotion classification. This module captures semantic and contextual emotional cues that may not be evident in facial expressions or vocal characteristics alone [2].

Similar to the audio module, the text model functions as an adapter in the current system and is not fine-tuned specifically on elderly language data. Despite this, it provides valuable complementary information, particularly in cases where explicit emotional expressions are present in spoken content. The output is an emotion probability vector compatible with the multimodal fusion process.

---

## 3. Multimodal Fusion Strategy

The multimodal fusion strategy is designed to combine the outputs of the vision, audio, and text models into a single, coherent emotion prediction. Rather than merging raw features, the system employs a late fusion approach, in which each modality independently produces an emotion probability distribution [1], [2].

These modality-specific outputs are aggregated using a weighted combination scheme, where higher importance is assigned to the visual modality due to its primary role in the project's target scenarios. Audio and text modalities act as supporting signals, enhancing robustness when visual information is ambiguous or unreliable.

The fusion mechanism is resilient to missing or noisy modalities. If one or more modalities are unavailable or produce low-confidence outputs, the system dynamically adjusts the fusion process to rely on the remaining modalities. This design ensures graceful degradation rather than complete failure [1].

The current late fusion framework enables clear analysis of modality contributions and supports ablation studies to evaluate the impact of each modality. In future stages, the fusion strategy may be extended with learnable weights or cross-modal interaction mechanisms once sufficient stability and data availability are achieved.

---

## 4. LLM Adaptation and QLoRA

To transform the insights derived from multimodal analysis into a coherent interaction strategy and structured clinical data, a customized Large Language Model (LLM) Reasoning Service serves as the central cognitive engine of the architecture [3].

### 4.1 Role of the LLM Reasoning Service and Input Signals

The LLM Reasoning Service functions as the high-level cognitive component of the Helma AI system and has been fully integrated into the architecture. Rather than processing raw sensory inputs, the LLM operates on semantically enriched signals produced by upstream components, enabling contextual reasoning and structured dialogue generation.

**The LLM receives the following inputs during inference:**
- **Speech-to-Text (STT) Transcripts**, obtained from user utterances
- **Daily Routine Configuration**, represented as a structured list of predefined goals
- **Multimodal Emotion Distributions**, aggregated probability vectors derived from visual, audio, and text-based emotion classifiers

This design allows the LLM to reason jointly about emotional state, conversational context, and routine adherence, while remaining decoupled from low-level perception modules.

### 4.2 Dialogue Design and Behavioral Constraints (System Prompt)

A deterministic dialogue policy has been enforced through a carefully designed system prompt. The LLM is constrained to follow a single-question-per-turn interaction pattern, where only one daily routine item is addressed in each conversational step. This constraint has been successfully implemented and validated during system testing.

To improve accessibility and reduce cognitive load for elderly users, the model is explicitly instructed to avoid technical terminology such as goal, target, or checklist. Instead, all interactions are phrased in a conversational and supportive manner.

**The system prompt additionally enforces:**
- a calm, empathetic, and supportive assistant persona
- strict prohibition of medical diagnosis or treatment advice
- escalation guidelines encouraging professional help when required
- mandatory generation of both human-readable summaries and structured JSON outputs at session completion

This prompt-level constraint layer effectively acts as a deterministic behavioral controller superimposed on the generative capabilities of the LLM.

### 4.3 Few-Shot Learning for Reporting Style and Domain Adaptation

Few-Shot Learning has been employed to adapt the LLM to the desired reporting style and output structure without requiring extensive domain-specific retraining. A curated set of example interactions, consisting of short dialogue excerpts paired with ideal session summaries and corresponding JSON outputs, has been incorporated into the prompt.

This approach has improved consistency in mapping subjective user expressions (e.g., "I didn't sleep well last night") into standardized report fields and has enhanced the model's ability to extract psychosocial indicators relevant to elderly care scenarios.

### 4.4 Fine-Tuning Strategy with QLoRA and PEFT

To efficiently adapt the language model while minimizing computational overhead, Parameter-Efficient Fine-Tuning (PEFT) using QLoRA (Quantized Low-Rank Adaptation) has been applied. Instead of updating all model parameters, low-rank adapter layers were trained on top of a quantized base model [3].

**This fine-tuning strategy resulted in:**
- significantly reduced GPU memory usage
- faster convergence during adaptation
- feasibility of local and edge deployment

A base model in the 7B–8B parameter range with strong Turkish language support (e.g., LLaMA-3, Qwen-2.5, or Mistral) was selected. The fine-tuning process focused on reinforcing behavioral constraints, persona consistency, JSON schema compliance, and deterministic dialogue flow rather than factual knowledge acquisition.

### 4.5 Structured JSON Output Schema and Validation

The LLM has been trained and evaluated to consistently produce outputs conforming to a predefined JSON schema. The schema includes a global summary and per-goal evaluation entries, enabling seamless backend integration.

During development, the model was exposed to both valid and invalid JSON examples, improving its robustness to formatting constraints. Post-generation, the system extracts the first valid JSON block and validates it against the schema. In case of validation failure, regeneration is automatically triggered.

**The enforced schema is defined as:**

```json
{
  "summaryText": "...",
  "goals": [
    {
      "id": "...",
      "title": "...",
      "status": "completed | partially_completed | not_completed",
      "userAnswer": "...",
      "notes": "..."
    }
  ]
}
```

### 4.6 Separation of Reasoning and Evaluation (Deterministic Rule Engine)

A strict separation has been implemented between information extraction and goal evaluation. The LLM is responsible only for extracting factual statements from user responses, while a deterministic rule-based engine performs numerical comparisons and threshold-based evaluations.

This design choice improves reliability in health-related contexts and mitigates known limitations of LLMs in precise numerical reasoning [3].

### 4.7 Safety Considerations and Hallucination Mitigation

Multiple safeguards have been integrated to reduce hallucinations and unsafe outputs. These include strict schema validation, prompt-level exclusion of medical advice, and explicit labeling of generated reports as AI-assisted summaries. Together, these measures improve transparency, trustworthiness, and user safety [3], [6], [7].

### 4.8 System Implementation

The LLM Reasoning Service has been implemented as a **FastAPI-based microservice** [4], [5]. It interfaces with a locally hosted language model via the Ollama `/api/chat` endpoint. The system prompt is loaded at initialization from a configuration file, and a warm-up request ensures model readiness.

Low-temperature decoding (`temperature = 0.1`) is used to promote deterministic and schema-compliant outputs. After inference, only validated JSON responses are returned to downstream components, while free-form text is suppressed.

---

## 5. Training Procedure

The training procedure of the system is designed in a modular manner, reflecting the independent nature of each component within the overall architecture. Visual, audio, text, and language model components are trained or adapted separately, allowing controlled development and evaluation at each stage.

### 5.1 Training of Modality-specific Emotion Models

Each modality-specific emotion recognition model follows its own training or adaptation strategy based on data availability and project priorities.

The **vision-based emotion recognition model** is the primary focus of the training process. Given the domain-specific challenges of elderly facial emotion recognition, training is planned to leverage transfer learning techniques. A pre-trained visual backbone serves as the initialization point, with fine-tuning on elderly face data envisaged as labeled or pseudo-labeled samples become available. Training is conducted on frame-level face crops extracted from video data, and the model is optimized to produce stable emotion probability distributions.

The **audio-based and text-based emotion recognition models** are currently integrated as adapters using pre-trained weights. At this stage, these models are not further fine-tuned, and are instead used to provide complementary emotional signals within the multimodal pipeline. This design choice allows the project to prioritize stabilization of the visual modality while still benefiting from multimodal information.

All modality-specific models are trained or configured to output predictions over a shared emotion label space to ensure compatibility during the fusion stage.

### 5.2 Multimodal Fusion Training Strategy

The multimodal fusion mechanism does not require joint end-to-end training in the current implementation. Instead, fusion operates on the probability outputs of independently trained modality-specific models. Fusion weights are predefined based on domain knowledge and empirical observations, with higher emphasis placed on the visual modality.

This late fusion strategy enables incremental system development and simplifies debugging, while also allowing future extensions toward learnable fusion parameters once sufficient training data and system stability are achieved.

### 5.3 Language Model Training and Adaptation

The language model component has undergone task-specific adaptation using a combination of prompt engineering, few-shot learning, and QLoRA-based fine-tuning. Training data consisted of synthetic and curated dialogue samples reflecting realistic elderly-care interactions, daily routine reporting, and structured summary generation.

**The training objective focused on:**
- adherence to the single-question dialogue constraint
- consistent persona and tone
- reliable extraction of factual information
- strict compliance with the predefined JSON schema

No end-to-end multimodal fine-tuning was performed; instead, the LLM was trained to operate on structured emotion distributions and textual inputs provided by upstream modules.

### 5.4 Overall Workflow

The overall training workflow follows an incremental approach:

1. Stabilization and adaptation of the vision-based emotion recognition model
2. Integration of pre-trained audio and text adapters
3. Validation of multimodal fusion behavior under different modality availability conditions
4. Integration of the language model component for higher-level reasoning and system outputs

This staged strategy ensures that each component can be evaluated independently while contributing to a coherent end-to-end system.

---

## 6. Evaluation Metrics

Evaluation of the proposed system is conducted at both the unimodal and multimodal levels to ensure reliable assessment of individual components as well as the overall pipeline.

### 6.1 Evaluation of Modality-specific Emotion Models

Each modality-specific emotion recognition model is evaluated using standard classification metrics appropriate for multi-class emotion recognition tasks. These include **accuracy**, **precision**, **recall**, and **F1-score** computed on emotion classes. Class-wise performance analysis is considered to identify potential biases toward specific emotions.

For the vision-based model, evaluation focuses on robustness across varying facial expressions, lighting conditions, and face visibility. Audio and text models are evaluated primarily as supporting modalities, with emphasis on consistency rather than standalone performance.

### 6.2 Multimodal Fusion Evaluation

The multimodal system is evaluated by comparing unimodal and multimodal prediction performance [1], [2]. This includes:

- Vision-only performance
- Vision combined with audio
- Vision combined with text
- Full multimodal fusion

Such comparisons enable assessment of the contribution of each modality and validation of the effectiveness of the fusion strategy.

Additionally, system behavior under missing or noisy modality conditions is analyzed to verify graceful degradation and robustness.

### 6.3 Language Model (LLM) Evaluation Metrics

The LLM component has been evaluated using a combination of qualitative and structural metrics rather than traditional language modeling scores. Evaluation criteria include:

- **Schema Compliance Rate:** percentage of outputs producing valid JSON
- **Dialogue Constraint Adherence:** compliance with the single-question-per-turn rule
- **Information Extraction Accuracy:** correctness of extracted factual statements
- **Persona Consistency:** qualitative assessment of tone and appropriateness for elderly users

These metrics collectively assess the practical reliability of the LLM within the system context.

### 6.4 End-to-End System Evaluation

End-to-end evaluation focuses on the coherence and stability of system outputs when combining multimodal emotion signals with LLM reasoning. The evaluation examines consistency across sessions, robustness under missing modalities, and usability of generated summaries for downstream processing.

---

## References

[1] M. P. A. Ramaswamy and S. Palaniswamy, "Multimodal emotion recognition: A comprehensive review, trends, and challenges," *Wiley Interdisciplinary Reviews: Data Mining and Knowledge Discovery*, vol. 14, no. 6, p. e1563, 2024. [Online]. Available: https://wires.onlinelibrary.wiley.com/doi/abs/10.1002/widm.1563

[2] H. Lian, C. Lu, S. Li, Y. Zhao, C. Tang, and Y. Zong, "A Survey of Deep Learning-Based Multimodal Emotion Recognition: Speech, Text, and Face," *Entropy*, vol. 25, no. 10, p. 1440, 2023. [Online]. Available: https://www.mdpi.com/1099-4300/25/10/1440

[3] A. Basit, K. Hussain, M. A. Hanif, and M. Shafique, "MedAide: Leveraging Large Language Models for On-Premise Medical Assistance on Edge Devices," *arXiv preprint arXiv:2403.00830*, 2024. [Online]. Available: https://arxiv.org/abs/2403.00830

[4] J. Ruokolainen, J. Haladijan, M. Juutinen, J. Puustinen, A. Holm, A. Vehkaoja, and H. Nieminen, "Mobilemicroservices Architecture for Remote Monitoring of Patients: A Feasibility Study," in *MEDINFO 2021: One World, One Health – Global Partnership for Digital Innovation*, Studies in Health Technology and Informatics, vol. 290, IOS Press, 2022, pp. 200–204. [Online]. Available: https://doi.org/10.3233/SHTI220061

[5] N. Surantha, O. K. Utomo, E. M. Lionel, I. D. Gozali, and S. M. Isa, "Intelligent Sleep Monitoring System Based on Microservices and Event-Driven Architecture," *IEEE Access*, vol. 10, pp. 42069–42080, 2022. [Online]. Available: https://doi.org/10.1109/ACCESS.2022.3167637

[6] J. Lee and J. Allen, "Bridging the Gap: The Role of AI in Enhancing Psychological Well-Being Among Older Adults," *Psychology International*, 7(3), 68, 2025. [Online]. Available: https://www.mdpi.com/2813-9844/7/3/68

[7] A. Badawi, S. Elmoghazy, S. Choudhury, S. Elgazzar, K. Elgazzar, and A. Burhan, "A Novel Multimodal System to Predict Agitation in People with Dementia Within Clinical Settings: A Proof of Concept," *arXiv*. [Online]. Available: https://arxiv.org/abs/2411.08882v1