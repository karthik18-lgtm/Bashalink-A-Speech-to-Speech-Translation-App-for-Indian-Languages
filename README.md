# Bashalink-A-Speech-to-Speech-Translation-App-for-Indian-Languages

This is a real-time, speech-to-speech translation application for Android, designed to break down linguistic barriers between Indian languages.

This project showcases an advanced system designed with a state-of-the-art, self-hosted NLP pipeline. For the publicly available version, a practical, API-driven approach was implemented to ensure accessibility and performance without requiring dedicated GPU servers. This README details both the original architecture and the final deployed solution.

🏗️ Architecture: Ideal vs. Deployed
This project was designed with two architectures in mind: an ideal, self-hosted pipeline and a practical, API-based deployment.

1. The Ideal Architecture (Self-Hosted Models)
The original design uses a pipeline of powerful, open-source models for maximum control and quality:

Speech-to-Text: Whisper Large for highly accurate transcription.

Machine Translation: NLLB 1.3B model for high-quality text translation.

Text-to-Speech: gTTS to generate a clear audio output.

Challenge: This approach offers incredible performance but requires significant computational resources, specifically high-end GPU servers, to run efficiently in real-time.

2. The Deployed Architecture (API-Based)
To create a lightweight and accessible app that anyone can use, the deployed version makes a smart trade-off. It offloads the heavy processing to a specialized AI service:

The Solution: The app uses the Sarvam AI API to handle the entire speech-to-speech pipeline.

Benefit: This provides fast and accurate translations without the need for me to manage and pay for expensive GPU infrastructure, making the project feasible and scalable.

✨ Key Features
Dual-Architecture Design: Showcases both a sophisticated self-hosted pipeline design (Whisper, NLLB) and a practical, API-driven deployment (Sarvam AI).

Real-Time Translation: Translates speech across multiple Indian languages with minimal latency.

Seamless Communication: Built with a FastAPI backend and WebSockets for continuous two-way voice conversation.

Intuitive UI: A clean user interface with simple mic control, live transcription, and speech playback.

🛠️ Tech Stack
Frontend: React Native

Backend: Python, FastAPI, WebSockets

Ideal NLP Pipeline: Whisper Large, NLLB 1.3B, gTTS

Deployed AI Service: Sarvam AI API

Deployment: Hugging Face Spaces, Docker

📲 Download the App
You can download and install the APK, which uses the deployed Sarvam AI API for a fast and reliable experience. The APK is available directly from the Releases section of this repository.
