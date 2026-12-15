Voice-Guided Banking Interface

Overview

Voice-enabled banking interfaces translate spoken user requests into structured banking actions such as checking balances or initiating transfers. Spoken inputs in everyday environments frequently contain background noise, filler words, or ambiguous phrasing that can misroute sensitive financial intents if handled without confidence checks.

This system pairs a React frontend with a Python backend to support speech-to-text transcription, intent classification, confidence-based routing, and confirmation prompts. It focuses on reliable intent disambiguation and safe action handling across varied spoken commands.

System Architecture and Pipeline Flow

1. Speech Capture and Transcription
Audio input captured from the React interface is converted into text via a speech-to-text stage and passed to the backend intent processing pipeline.

2. Text Normalization and TF-IDF Feature Extraction
Transcribed utterances are normalized and transformed into numerical representations using TF-IDF n-gram features so lexical patterns and short command phrases are captured consistently.

3. Intent Classification and Error Analysis
A Logistic Regression classifier predicts the target banking intent (such as balance inquiry or fund transfer). Model features and decision boundaries are refined through utterance error analysis on noisy transcripts to reduce confusion between similar commands.

4. Confidence Thresholding and Confirmation Routing
Predicted class probabilities from predict_proba are evaluated against a confidence threshold. High-confidence predictions route to the corresponding banking workflow, while lower-confidence or ambiguous predictions trigger a spoken confirmation prompt or clarification step before executing state changes.

5. UI and Voice Feedback
The backend returns structured intent and response payloads to the React interface to update the user view and deliver spoken guidance.

Tech Stack

- Frontend: React
- Backend and Machine Learning: Python, Scikit-learn, TF-IDF, Logistic Regression
- Speech Interface: Speech-to-Text integration

Key Capabilities

- End-to-end voice-to-intent flow from speech transcription to structured banking actions
- TF-IDF n-gram and Logistic Regression intent classification informed by noisy-transcript error analysis
- Probability-thresholded routing (predict_proba) paired with confirmation prompts before action execution
