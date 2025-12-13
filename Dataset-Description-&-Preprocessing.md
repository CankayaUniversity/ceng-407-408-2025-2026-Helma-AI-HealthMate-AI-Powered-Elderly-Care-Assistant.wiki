# Helma AI - HealthMate AI Powered Elderly Care Assistant

## Dataset Description & Preprocessing

> 📄 **PDF Version:** Click [here](https://github.com/CankayaUniversity/ceng-407-408-2025-2026-Helma-AI-HealthMate-AI-Powered-Elderly-Care-Assistant/blob/main/Documents/Dataset%20Description%20%26%20Preprocessing.pdf) to access the original PDF document.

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

**Date:** 12.12.2025

---

## Table of Contents

- [Abstract](#abstract)
- [1. Introduction](#1-introduction)
- [2. Dataset Selection](#2-dataset-selection)
  - [2.1 Visual Emotion Datasets](#21-visual-emotion-datasets)
  - [2.2 Audio Emotion Datasets](#22-audio-emotion-datasets)
  - [2.3 Textual Emotion Datasets and Turkish Adaptation](#23-textual-emotion-datasets-and-turkish-adaptation)
- [3. Data Preprocessing](#3-data-preprocessing)
  - [3.1 Image Preprocessing](#31-image-preprocessing)
  - [3.2 Audio Preprocessing](#32-audio-preprocessing)
  - [3.3 Text Preprocessing](#33-text-preprocessing)
- [4. Data Augmentation](#4-data-augmentation)
  - [4.1 Visual Data Augmentation](#41-visual-data-augmentation)
  - [4.2 Audio Data Augmentation](#42-audio-data-augmentation)
  - [4.3 Textual Data Augmentation](#43-textual-data-augmentation)
  - [4.4 Multimodal Consistency and Label Preservation](#44-multimodal-consistency-and-label-preservation)
  - [4.5 Impact on Model Robustness](#45-impact-on-model-robustness)
- [5. LLM Reasoning Data Preparation](#5-llm-reasoning-data-preparation)
  - [5.1 Scenario-Based Dialogue Datasets](#51-scenario-based-dialogue-datasets)
  - [5.2 System Prompt and Behavioral Constraints](#52-system-prompt-and-behavioral-constraints)
  - [5.3 Few-Shot Learning for Report Generation](#53-few-shot-learning-for-report-generation)
  - [5.4 Structured JSON Output Schema](#54-structured-json-output-schema)
  - [5.5 Separation of Checklist Evaluation and Reasoning](#55-separation-of-checklist-evaluation-and-reasoning)
  - [5.6 Safety and Hallucination Mitigation](#56-safety-and-hallucination-mitigation)
  - [5.7 Primary Data Collection](#57-primary-data-collection)
  - [5.8 Synthetic Dataset Expansion](#58-synthetic-dataset-expansion)
  - [5.9 Cross-Lingual Dataset Adaptation](#59-cross-lingual-dataset-adaptation)
  - [5.10 Integrated Dataset Strategy](#510-integrated-dataset-strategy)
- [6. Data Splitting](#6-data-splitting)
  - [6.1 Partitioning Ratio and Stratification](#61-partitioning-ratio-and-stratification)
  - [6.2 Subject-Independent Splitting](#62-subject-independent-splitting)
  - [6.3 LLM Scenario Partitioning](#63-llm-scenario-partitioning)
- [7. Conclusion](#7-conclusion)
- [References](#references)

---

## Abstract

Helma AI is a multimodal elderly-care assistant designed to perform emotion-aware interaction and daily routine interpretation through visual, audio, and textual inputs. To support this architecture, the system requires carefully selected datasets and a robust data preparation pipeline that addresses modality-specific requirements, domain constraints, and real-world deployment challenges.

This report presents the dataset selection rationale, preprocessing strategies, and data augmentation design developed for the Image Adapter, Voice Adapter, Text Adapter, and the LLM Reasoning Service of Helma AI. Due to the limited availability of Turkish and elderly-focused multimodal emotion datasets, the proposed approach leverages well-established public datasets and adapts them to the target domain using transfer learning, cross-lingual adaptation, and structured data augmentation techniques.

The preprocessing pipeline is designed to ensure modality consistency, robustness to environmental variability, and compatibility with transformer-based models, while the augmentation strategy aims to enhance data diversity without compromising emotional label integrity or cross-modal alignment. In addition, the report outlines the data preparation strategy for the LLM Reasoning Service, including scenario-based dialogue datasets, system prompt constraints, few-shot learning examples, and structured JSON output schemas, establishing a scalable and extensible data foundation for reliable emotion recognition and safe language-based reasoning in realistic home environments.

---

## 1. Introduction

To enable reliable multimodal emotion understanding and daily routine interpretation, Helma AI requires carefully selected and preprocessed datasets aligned with its modular architecture. As described in the previous report, the system is composed of three primary modality-specific components—Image Adapter, Voice Adapter, and Text Adapter—supported by an LLM Reasoning Service responsible for contextual interpretation and structured output generation.

Each adapter imposes distinct data requirements. The Image Adapter relies on facial-expression-related visual data, the Voice Adapter processes acoustic and prosodic speech signals, and the Text Adapter analyzes transcribed conversational content. Consequently, the dataset design strategy must ensure that each modality is supported by representative, well-annotated data suitable for training and evaluation.

In addition to multimodal emotion recognition, Helma AI incorporates an LLM-based reasoning layer that interprets daily routines through natural language dialogue. Although this component is not fine-tuned during training, it requires carefully designed prompt datasets, including system instructions and few-shot conversational examples, to ensure consistent and safe behavior.

A key challenge addressed in this report is the limited availability of Turkish and elderly-focused multimodal emotion datasets. To overcome this limitation, the project adopts a combination of transfer learning, cross-lingual adaptation, and data augmentation techniques [1], [11]. This section presents the dataset selection rationale and the preprocessing pipeline designed to ensure compatibility with the Helma AI architecture and real-world elderly-care scenarios.

---

## 2. Dataset Selection

Due to the lack of large-scale, Turkish, and elderly-focused multimodal emotion datasets, the dataset selection strategy for Helma AI is designed with flexibility and transferability in mind. Rather than relying on a single domain-specific dataset, the project plans to leverage well-established public datasets for each modality and adapt them to the target domain using transfer learning, cross-lingual techniques, and data augmentation. This approach allows the system to benefit from existing large-scale annotations while remaining adaptable to real-world elderly-care scenarios.

### 2.1 Visual Emotion Datasets

For visual emotion recognition, publicly available facial-expression datasets such as FER-2013, RAF-DB, and AffectNet are considered as primary candidates [2], [3], [4]. These datasets provide large-scale, labeled facial images covering fundamental emotional categories such as happiness, sadness, anger, fear, surprise, and neutral.

The Image Adapter in Helma AI is designed to analyze facial cues and Action Unit (AU)-related expression patterns extracted from video frames. However, collecting and annotating elderly-specific facial emotion datasets, particularly in Turkish contexts, is highly costly and ethically sensitive. For this reason, the project plans to adopt a transfer learning strategy [1], where models are first trained on large, diverse facial-expression datasets to learn generalizable facial representation features.

These pretrained representations are expected to capture low-level and mid-level facial characteristics (e.g., muscle movements, expression dynamics) that are largely invariant across age groups. Fine-tuning or adaptation can then be applied using limited domain-specific samples in later stages. The selected emotion categories are aligned with the system's internal rawResultJson schema, ensuring consistency between the visual modality and other emotion outputs within the multimodal fusion pipeline.

### 2.2 Audio Emotion Datasets

For speech-based emotion recognition, benchmark datasets such as CREMA-D, RAVDESS, and TESS are planned to be used [6], [7]. These datasets contain emotionally expressive speech samples recorded by multiple speakers under controlled conditions and provide balanced emotion annotations suitable for supervised learning.

The Voice Adapter is designed to extract acoustic and prosodic features such as pitch, energy, jitter, and spectral characteristics. Although these datasets do not specifically target elderly speakers, they offer a strong foundation for learning emotion-relevant acoustic patterns. To improve generalization to elderly home environments, the preprocessing pipeline is planned to include noise simulation techniques that mimic real-world background sounds (e.g., television audio or household noise). This strategy aims to enhance robustness against recording variability commonly encountered in home-based elderly monitoring scenarios.

### 2.3 Textual Emotion Datasets and Turkish Adaptation

For text-based emotion recognition, a hybrid dataset strategy is planned, combining large-scale English emotion datasets (e.g., GoEmotions) with Turkish-specific sentiment and emotion datasets such as TTC-3600 and Turkish Twitter emotion corpora [8], [10].

The Text Adapter employs a transformer-based emotion classifier [9], [11] and must process Turkish conversational language generated by the Speech-to-Text (STT) module. Since most high-quality emotion datasets are English-centric, the project plans to use cross-lingual transfer learning and translation-based augmentation techniques to adapt these resources to Turkish. Special attention is given to conversational and informal language styles, as STT outputs from elderly users are expected to reflect spontaneous speech rather than grammatically structured written text. This alignment is critical for ensuring reliable emotion inference in real-world daily interactions.

### Dataset Summary Table

| Modality | Dataset | Type | Sample Size | Key Features |
|----------|---------|------|-------------|--------------|
| Visual | RAF-DB | Real-world | ~30k images | Wild variations, aligned faces |
| Visual | FER-2013 | Web-crawled | ~35k images | Low resolution, grayscale |
| Audio | RAVDESS | Studio | 1440 files | Speech & Song, emotional intensity |
| Audio | CREMA-D | Studio | 7442 files | Diverse actors, multimodality |
| Text | GoEmotions | English (Reddit) | ~58k comments | Fine-grained emotion labels |
| Text | TTC-3600 | Turkish (News/Social) | 3600 docs | Native Turkish sentiment baseline |

---

## 3. Data Preprocessing

This section describes the data preprocessing pipeline designed in accordance with the proposed multimodal system architecture. The defined steps correspond to the preprocessing procedures that are intended to be applied to the inputs of the Image Adapter, Voice Adapter, and Text Adapter components during the system's implementation phase [1].

### 3.1 Image Preprocessing

The image preprocessing pipeline is designed to convert video-based inputs into representations compatible with the Image Adapter component. Video data is first processed using a frame sampling strategy, where a fixed number of frames per second is extracted. In this work, the frame extraction rate is set to **5 FPS** in order to capture relevant facial expression dynamics while reducing redundant visual information.

Face detection is intended to be performed on each extracted frame using **MTCNN** or **MediaPipe Face Detection** methods. Detected faces are then planned to be aligned based on eye landmarks, which helps reduce the impact of pose and orientation variations on model performance.

Following face detection and alignment, pixel values of the facial images are normalized to either the **[0, 1]** or **[-1, 1]** range to support stable model optimization. Finally, all face images are resized to a fixed resolution of **224 × 224 pixels**, ensuring compatibility with the Image Adapter input requirements.

### 3.2 Audio Preprocessing

The audio preprocessing pipeline is designed to generate consistent and informative acoustic representations suitable for the Voice Adapter component. To ensure consistency across different audio sources, all audio signals are intended to be resampled to a standard sampling rate of **16 kHz**.

Non-speech segments are planned to be identified using **Voice Activity Detection (VAD)** techniques. Detected silence regions are intended to be removed in order to focus the model on speech-related content and reduce irrelevant acoustic information.

From the processed audio signals, **Log-Mel Spectrogram** representations are intended to be extracted. This representation captures both temporal and spectral characteristics of speech and serves as an effective input format for neural network–based audio processing.

Finally, the extracted audio features are planned to be segmented into fixed-length windows of **1.5 seconds**. This segmentation strategy is intended to facilitate batch-based training and inference while maintaining temporal consistency across samples.

### 3.3 Text Preprocessing

Text preprocessing steps are defined to prepare textual inputs for the Text Adapter component.

**Cleaning:**
- Special characters and unnecessary punctuation marks are intended to be removed from the text
- However, punctuation marks that may convey emotional cues (e.g., exclamation marks) are planned to be preserved

**Lower Casing:**
- All text is intended to be converted to lowercase using Turkish language–aware rules
- Special attention is given to the correct handling of:
  - `I → ı`
  - `İ → i`

**Tokenization:**
- Text is planned to be tokenized using the tokenizer associated with the selected transformer-based model (e.g., BERT or Qwen2.5)
- This step converts raw text into token sequences suitable for model input

**Stop-word Filtering:**
- Certain stop-words with low semantic contribution are intended to be filtered
- However, contrastive conjunctions such as "but", "however", and "although" are preserved due to their potential importance in sentiment and emotion analysis

---

## 4. Data Augmentation

Multimodal emotion recognition systems, particularly those targeting elderly users and non-English languages, suffer from limited dataset availability, class imbalance, and modality-specific noise. In the context of Helma AI, these challenges are further amplified by age-related facial expressiveness variations, speech prosody changes, and conversational diversity in Turkish. To mitigate these limitations and improve generalization, a structured data augmentation strategy is designed and considered across visual, audio, and textual modalities [1]. This section details the augmentation techniques employed to enhance model robustness while preserving affective integrity.

### 4.1 Visual Data Augmentation

Visual augmentation is critical in elderly-focused emotion recognition due to reduced muscle activation, subtle expressions, and environmental variability (lighting, camera angle, device quality). Rather than aggressive transformations that may distort facial action units (AUs), emotion-preserving augmentations were prioritized.

**The proposed techniques include:**
- **Random horizontal flipping** to simulate left–right facial asymmetry
- **Mild rotation (±10°)** to account for head pose variation during mobile usage
- **Brightness and contrast jittering** to simulate different indoor lighting conditions
- **Gaussian noise injection** to improve robustness against low-resolution cameras
- **Random cropping with face re-centering** to emulate framing inconsistencies

Each video sample is planned to be decomposed into uniformly sampled frames, and augmentations are intended to be applied probabilistically per frame to avoid temporal distortion. This approach ensures that AU-level emotional cues remain semantically consistent while increasing visual diversity.

<img width="599" height="420" alt="figure 1" src="https://github.com/user-attachments/assets/0d85cd8f-09d0-4720-bf74-30d027b26207" />

*Figure 1 – Visual Augmentation Strategies Applied to Facial Emotion Frames*

Figure 2 provides a concrete illustration of the rotation-based augmentation applied to facial frames, demonstrating how controlled angular variations preserve emotional cues while increasing pose diversity.

<img width="599" height="420" alt="figure 2" src="https://github.com/user-attachments/assets/768ba8ea-00f5-47d6-a111-31efc562fffe" />

*Figure 2 – Illustrating Rotation*

### 4.2 Audio Data Augmentation

Elderly speech exhibits higher variability in pitch stability, speaking rate, and articulation clarity. To address acoustic domain shifts and microphone heterogeneity, audio augmentation focused on prosodic and environmental simulation rather than semantic alteration.

**The following transformations are designed to be applied to raw audio signals:**
- **Time stretching (0.9×–1.1×)** to simulate slow or fast speech patterns
- **Pitch shifting (±2 semitones)** to capture age- and gender-related vocal differences
- **Background noise mixing** using low-level household noise profiles
- **Random silence padding and truncation** to model conversational pauses
- **Dynamic range compression** to simulate device-dependent recording artifacts

Augmentations are planned to be applied prior to feature extraction (log-Mel spectrogram generation), ensuring consistency across training and inference pipelines. These augmentations are particularly important for Helma AI, as elderly users may speak with varying pace, volume, and clarity depending on health condition and daily context.

<img width="599" height="420" alt="figure 3" src="https://github.com/user-attachments/assets/6a3f3bce-66b8-4f67-90fe-b9473615c66d" />

*Figure 3 – Illustration of Audio Augmentation Effects on log-Mel Spectrograms*

### 4.3 Textual Data Augmentation

Textual augmentation is particularly challenging in healthcare contexts due to semantic sensitivity. In Helma AI, augmentation is intentionally constrained to emotion-neutral paraphrasing and lexical variability without altering intent or affective polarity.

**Applied methods include:**
- **Back-translation** (Turkish → English → Turkish) to generate paraphrases while preserving meaning [11]
- **Synonym substitution** using Turkish language resources for non-emotional tokens
- **Sentence reordering** for compound routine descriptions
- **Context-preserving prompt variation** to diversify LLM reasoning inputs

Crucially, emotionally charged terms (e.g., sadness, fear indicators) were excluded from substitution to prevent label noise. This strategy improves linguistic robustness while maintaining emotional ground truth integrity, which is essential for downstream emotion classification and reliable LLM-driven reasoning.

<img width="599" height="420" alt="figure 4" src="https://github.com/user-attachments/assets/548c21b9-493d-4a75-b050-ad0ef7a5e87e" />

*Figure 4 – Workflow of the proposed text data augmentation approach for conversational text, illustrating preprocessing, polarity-based corpus splitting, trigram and keyword extraction, and sentiment-aware augmentation to generate a balanced and expanded corpus.*

### 4.4 Multimodal Consistency and Label Preservation

Unlike unimodal systems, multimodal augmentation requires strict cross-modal alignment. Therefore, all augmentation operations are designed to be applied independently within modalities while maintaining a shared emotion label per sample. Temporal synchronization between audio, video frames, and transcripts was preserved through deterministic indexing.

**Augmented samples were validated using:**
- Label consistency checks across modalities
- Emotion distribution stability analysis
- Manual inspection of a stratified subset

This ensures that augmentation increases data diversity without introducing affective ambiguity or cross-modal contradiction.

### 4.5 Impact on Model Robustness

**The proposed augmentation strategies are expected to contribute to:**
- Improved generalization across recording conditions
- Reduced overfitting to limited elderly-specific datasets
- Increased resilience to modality degradation or partial signal loss

These benefits align with the late-fusion architecture adopted in Helma AI, where each modality contributes independently before final aggregation.

In summary, data augmentation in Helma AI is not treated as a generic dataset expansion technique but as a domain-aware robustness mechanism. By tailoring augmentation strategies to elderly characteristics, Turkish language constraints, and multimodal synchronization requirements, the system achieves improved emotional inference reliability under real-world usage conditions. Overall, these augmentation strategies are expected to enable Helma AI to operate more reliably under real-world conditions where data quality and modality availability may vary significantly.

---

## 5. LLM Reasoning Data Preparation

This section details the data preparation strategy for the LLM Reasoning Service, the central cognitive component of the Helma AI architecture. This service is responsible for synthesizing multimodal inputs (from Image, Voice, and Text Adapters), conducting natural language interactions with elderly users, and generating structured health reports.

Unlike traditional supervised learning pipelines that require massive datasets for full model training, the LLM Reasoning Service adopts a hybrid adaptation strategy. It leverages the generalization capabilities of pre-trained Large Language Models (LLMs) while adapting them to the geriatric care domain through **Parameter-Efficient Fine-Tuning (PEFT/QLoRA)** [14], **Prompt Engineering**, and **Few-Shot Learning** [11], [15]. This approach ensures controllability and safety in a healthcare-adjacent context where hallucination risks must be minimized.

### 5.1 Scenario-Based Dialogue Datasets

The primary input consists of daily conversational interactions designed to assess the user's condition. To reduce cognitive load and ensure empathy, these dialogues replace rigid questionnaires with natural conversation flows. The dataset relies on the following design principles:

- **Daily Routine Focus:** Conversations target key health metrics: hydration, physical activity, sleep quality, medication adherence, and social interaction
- **Cognitive Load Management (Single-Question Principle):** The model is constrained to ask only one question per interaction turn to prevent confusion
- **Non-Technical Language:** Clinical terms (e.g., "target", "checklist") are replaced with conversational language to avoid inducing stress
- **Ambiguity Resolution:** The dataset includes multi-turn examples where the model asks clarifying questions if user responses are vague, limited to one follow-up per topic

### 5.2 System Prompt and Behavioral Constraints

To ensure consistent behavior, the dataset preparation includes the design of a robust System Prompt. This prompt acts as a behavioral guardrail, enforcing the following rules:

1. **Persona:** The model adopts a calm, patient, and supportive persona suitable for elderly interaction
2. **Scope Limitation:** It strictly refrains from medical diagnosis or treatment recommendations
3. **Escalation Protocol:** Upon detecting critical conditions, the model suggests consulting a healthcare professional rather than offering medical advice
4. **Dual Output Requirement:** The interaction must conclude with both a human-readable summary and a machine-readable JSON object

### 5.3 Few-Shot Learning for Report Generation

To steer the model towards the desired reporting format without extensive retraining, a Few-Shot Learning dataset is constructed [13]. Each example in this dataset contains:

- **Input:** A short multi-turn dialogue transcript
- **Target A (Natural Language):** An ideal summary report tailored for caregivers
- **Target B (Structured Data):** A valid JSON representation of the extracted metrics

These examples teach the model to quantify subjective inputs (e.g., converting "my back hurts a lot" to `pain_level: 8`) and identify psychological markers (e.g., loneliness) via in-context learning.

### 5.4 Structured JSON Output Schema

To enable automated backend processing, a strict JSON Schema is defined. The dataset preparation involves creating valid and invalid JSON examples to test the model's adherence to this schema.

**Key fields include:**
- `date_timestamp`
- `overall_condition` (Categorical: Good, Moderate, Attention, Critical)
- `physical_metrics` (Walking duration, sedentary time)
- `health_indicators` (Pain score, sleep hours, medication status)
- `psych_indicators` (Mood score, social contact)

> **Note:** A post-processing validation layer checks the generated JSON against this schema to trigger re-generation if syntax errors occur.

### 5.5 Separation of Checklist Evaluation and Reasoning

A critical architectural decision is separating qualitative reasoning from quantitative evaluation:

- **LLM Role:** Extracts raw data (e.g., "drank 3 glasses of water")
- **Rule-Based Engine Role:** Evaluates completion (e.g., `IF water < 5 THEN status = incomplete`)

This separation mitigates LLMs' known weakness in consistent arithmetic reasoning and ensures deterministic logic for health thresholds.

### 5.6 Safety and Hallucination Mitigation

Given the sensitive nature of eldercare, the dataset and model design incorporate specific safety measures:

- **Hallucination Control:** Output generation is constrained by schema validation
- **Ethical Boundaries:** The training data explicitly excludes medical advice-giving scenarios
- **Transparency:** All reports include disclaimers stating they are AI-generated

### 5.7 Primary Data Collection

Due to the scarcity of Turkish elderly-caregiver datasets, a primary data collection phase is executed. Inspired by the protocols of the CAREgiver Conversation Dataset, this phase involves:

- **Participants:** Individuals aged 65+ living semi-independently without severe cognitive impairment
- **Methodology:** Semi-structured interviews covering daily routines, emotional well-being, and mobility
- **Ecological Validity:** The data aims to capture the specific nuances of Turkish elderly speech patterns, including idioms and cultural mannerisms

### 5.8 Synthetic Dataset Expansion

To scale the dataset, Synthetic Data Augmentation is performed using advanced LLMs (e.g., GPT-4 or similar) [15].

- **Motivation:** Overcomes the high cost and ethical constraints of large-scale manual collection
- **Control Mechanisms:** Synthetic generation uses strict prompts to define specific personas (e.g., "reluctant user", "cheerful user") and prohibits medical advice generation
- **Quality Assurance:** A "Human-in-the-loop" review process filters out unrealistic or culturally inappropriate samples

### 5.9 Cross-Lingual Dataset Adaptation

To further enrich the training corpus, high-quality English datasets (e.g., emotion-focused dialogue corpora) are adapted into Turkish.

**Cultural Adaptation Strategy:** Instead of literal translation, a semantic adaptation pipeline is used:

1. **NMT Translation:** Initial translation via Transformer-based models
2. **Cultural Refinement:** Adjusting phrasing to match respectful Turkish elderly address forms (e.g., using "Teyze/Amca" where appropriate)
3. **Back-Translation:** Verifying semantic integrity by translating back to English

### 5.10 Integrated Dataset Strategy

The final training corpus for the LLM Reasoning Service follows a three-tier strategy:

1. **Real-World Data:** High-fidelity primary data from Turkish elderly participants
2. **Synthetic Data:** Large-scale, diverse scenarios generated by LLMs
3. **Adapted Data:** Cross-lingual transfer from established datasets

This diverse corpus allows the model to generalize effectively across different conversational styles while remaining culturally grounded and safe.

---

## 6. Data Splitting

To ensure the generalization capability of the multimodal models and to prevent overfitting (a risk highlighted in the project's risk assessment matrix regarding model accuracy and bias), a rigorous data partitioning strategy is planned to be adopted. The splitting protocol is designed to differ by modality to address the specific characteristics of visual, acoustic, and linguistic data.

### 6.1 Partitioning Ratio and Stratification

Across all supervised learning tasks (Image, Voice, and Text Adapters), the datasets are intended to be divided into three disjoint subsets:

- **Training Set (70%):** Planned to be used to learn model parameters and feature representations
- **Validation Set (15%):** Intended to be used for hyperparameter tuning, monitoring convergence, and early stopping to prevent overfitting
- **Test Set (15%):** Reserved strictly for the final performance evaluation on unseen data

Given the potential for class imbalance in datasets like FER-2013 and GoEmotions, **Stratified Sampling** is planned to be applied during the split. This approach aims to ensure that the distribution of emotion classes (e.g., the ratio of "Happiness" to "Sadness") remains consistent across the training, validation, and test sets, preventing the model from becoming biased toward majority classes.

### 6.2 Subject-Independent Splitting

For the audio and visual modalities, random splitting is considered insufficient because frames or audio clips from the same individual often share high similarity. If samples from the same actor appear in both the training and test sets, the model might learn to recognize the person rather than the emotion.

To mitigate this, a **Subject-Independent Split** strategy is intended to be employed:

- **Audio:** For the RAVDESS and CREMA-D datasets, the split is planned to be performed based on "Actor ID" rather than file ID. This is designed to ensure that the voice of an actor present in the training set never appears in the test set, forcing the Voice Adapter to learn generalized acoustic features of emotion.

- **Visual:** Similarly, for the RAF-DB dataset, images are planned to be grouped by subject identity before partitioning. This aims to enable the Image Adapter to generalize to new faces, which is specifically crucial for the elderly demographic where facial topology varies.

### 6.3 LLM Scenario Partitioning

To effectively adapt the Large Language Model using **QLoRA (Quantized Low-Rank Adaptation)** while ensuring generalization and preventing overfitting, a rigorous data partitioning strategy is employed. The consolidated dataset (comprising real, synthetic, and adapted data) is stratified into three distinct subsets:

**1. Training Set:**
This is the largest subset, used specifically to update the model's adapter weights during the QLoRA fine-tuning process.

- **Purpose:** To enable the model to internalize the specific "Helma AI" persona, learn the strict JSON output schema, and master the domain-specific logic required for elderly care dialogues
- **Usage:** Direct input for gradient descent and weight updates

**2. Validation Set:**
A separate subset used iteratively during the training process.

- **Purpose:** To tune hyperparameters (e.g., learning rate, LoRA rank/alpha) and monitor convergence
- **Early Stopping:** This set is crucial for detecting overfitting; if the validation loss stops decreasing while training loss continues to drop, training is halted to preserve generalization capability. It is also used to refine the system prompts used alongside the fine-tuned model

**3. Test Set:**
A strictly held-out set of scenarios that is never seen by the model during the training or validation phases.

- **Purpose:** To provide an unbiased evaluation of the final model's performance
- **Metrics:** It is used to calculate final accuracy scores, check for hallucinations on unseen data, and verify that the generated JSON outputs are syntactically correct in novel scenarios

---

## 7. Conclusion

This report presented the dataset selection strategy and preprocessing pipeline designed to support Helma AI's multimodal architecture. Due to the scarcity of Turkish and elderly-specific emotion datasets, the project adopts a transfer-learning-driven approach that leverages well-established visual, audio, and textual datasets while adapting them to real-world elderly-care contexts.

The proposed preprocessing steps ensure modality consistency, robustness to environmental noise, and compatibility with transformer-based models used across the system. By aligning dataset design with the Image, Voice, and Text Adapters, as well as the LLM Reasoning Service, Helma AI establishes a reliable data foundation for accurate emotion recognition and contextual daily routine interpretation.

Overall, this structured and extensible data pipeline plays a central role in enabling Helma AI to operate effectively in realistic home environments, supporting emotionally aware, secure, and scalable elderly-care assistance.

---

## References

[1] I. J. Goodfellow, Y. Bengio, and A. Courville, *Deep Learning*. MIT Press, 2016.

[2] M. Mollahosseini, B. Hasani, and M. H. Mahoor, "AffectNet: A Database for Facial Expression, Valence, and Arousal Computing in the Wild," *IEEE Transactions on Affective Computing*, vol. 10, no. 1, pp. 18–31, 2019. [Online]. Available: https://doi.org/10.1109/TAFFC.2017.2740923

[3] S. Li, W. Deng, and J. Du, "Reliable Crowdsourcing and Deep Locality-Preserving Learning for Unconstrained Facial Expression Recognition," *IEEE Transactions on Image Processing*, vol. 28, no. 1, pp. 356–370, 2019. [Online]. Available: https://ieeexplore.ieee.org/document/8453893

[4] I. Barsoum, C. Zhang, F. Ferrer, and Z. Zhang, "Training Deep Networks for Facial Expression Recognition with Crowd-Sourced Label Distribution," *ACM International Conference on Multimodal Interaction*, pp. 279–283, 2016. [Online]. Available: https://arxiv.org/abs/1608.01041

[5] C. Busso, M. Bulut, C. C. Lee, et al., "IEMOCAP: Interactive Emotional Dyadic Motion Capture Database," *Language Resources and Evaluation*, vol. 42, no. 4, pp. 335–359, 2008. [Online]. Available: https://doi.org/10.1007/s10579-008-9076-6

[6] D. Livingstone and F. Russo, "The Ryerson Audio-Visual Database of Emotional Speech and Song (RAVDESS)," *PLoS ONE*, vol. 13, no. 5, e0196391, 2018. [Online]. Available: https://doi.org/10.1371/journal.pone.0196391

[7] J. Cao, R. Zhang, and M. Hasan, "CREMA-D: Crowd-Sourced Emotional Multimodal Actors Dataset," *IEEE Transactions on Affective Computing*, vol. 13, no. 4, pp. 1974–1986, 2022. [Online]. Available: https://ieeexplore.ieee.org/document/6849440

[8] E. Demirtas and B. Pehlivan, "TTC-3600: A Turkish Text Corpus for Sentiment Analysis," *Computer Science & Engineering*, pp. 1–6, 2019.

[9] J. Devlin, M. Chang, K. Lee, and K. Toutanova, "BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding," *NAACL-HLT*, pp. 4171–4186, 2019. [Online]. Available: https://doi.org/10.18653/v1/N19-1423

[10] A. Demszky, D. Movshovitz-Attias, J. Ko, et al., "GoEmotions: A Dataset of Fine-Grained Emotions," *ACL*, pp. 4040–4054, 2020. [Online]. Available: https://doi.org/10.18653/v1/2020.acl-main.372

[11] T. Wolf, L. Debut, V. Sanh, et al., "Transformers: State-of-the-Art Natural Language Processing," *EMNLP: System Demonstrations*, pp. 38–45, 2020. [Online]. Available: https://doi.org/10.18653/v1/2020.emnlp-demos.6

[12] E. Shortliffe and J. Cimino, *Biomedical Informatics: Computer Applications in Health Care and Biomedicine*, 5th ed. Springer, 2021.

[13] J. Wei, X. Wang, D. Schuurmans, et al., "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models," *Advances in Neural Information Processing Systems (NeurIPS)*, vol. 35, pp. 24824–24837, 2022. [Online]. Available: https://arxiv.org/abs/2201.11903

[14] E. J. Hu, Y. Shen, P. Wallis, et al., "LoRA: Low-Rank Adaptation of Large Language Models," *International Conference on Learning Representations (ICLR)*, 2022. [Online]. Available: https://arxiv.org/abs/2106.09685

[15] A. Basit, K. Hussain, M. A. Hanif, and M. Shafique, "MedAide: Leveraging Large Language Models for On-Premise Medical Assistance on Edge Devices," *arXiv preprint arXiv:2403.00830*, 2024. [Online]. Available: https://arxiv.org/abs/2403.00830
