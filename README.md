---
title: Image Preference API
emoji: 🖼️
colorFrom: blue
colorTo: green
sdk: fastapi
app_file: main.py
---

# Mind Match – Image Preference Backend

**An AI-powered backend for modeling human preferences through sequential image selection.**

## Project Overview

Mind Match is an AI-driven application designed to study and predict human aesthetic preferences through an interactive image-selection experience.

Users are presented with pairs of images and select the image they prefer. The system processes these interactions to analyze user preferences and predict human choices using machine learning and deep learning techniques.

This repository contains the **FastAPI backend** developed for the Mind Match application. It forms part of a larger system integrating an Android frontend, machine learning models, and cloud-based services.

## Project Objectives

- Develop an API for image preference analysis.
- Support communication between the Android application and AI backend.
- Predict user preferences from image feature representations.
- Record and analyze user selection patterns.
- Explore sequential image selection and narrative-driven experiences.
- Build a foundation for AI-based behavioral modeling.

## System Architecture

The overall Mind Match system incorporates three major machine learning stages.

### 1. Image Feature Extraction

- **Model:** Pretrained ConvNeXt model based on ImageNet.
- Extracts deep feature representations (embeddings) from images.
- Captures semantic and visual characteristics of image content.
- Provides feature representations for subsequent preference analysis.

### 2. Sequential Image Generation

- **Model:** Long Short-Term Memory (LSTM).
- Learns temporal relationships between image classes.
- Uses an initial image class as a seed to generate a sequence of subsequent image classes.
- Supports the generation of a 10-step visual sequence.

### 3. Preference Prediction

- **Model:** Custom Siamese-style neural network called PreferenceNet.
- Compares feature representations of two images.
- Uses absolute differences between image embeddings to identify visual distinctions.
- Predicts which image a user is more likely to prefer.

## Backend Development

The backend was developed using **Python and FastAPI**.

Its role within the application includes:

- Providing API communication between the Android frontend and backend.
- Supporting image preference prediction workflows.
- Processing user interaction and selection-related requests.
- Connecting application functionality with the machine learning pipeline.

The backend is deployed through Hugging Face Spaces.

## Technology Stack

| Component | Technologies |
|---|---|
| Backend | Python, FastAPI |
| Deep Learning | PyTorch |
| Computer Vision | ConvNeXt |
| Sequential Modeling | LSTM |
| Preference Prediction | Siamese-style Neural Network |
| Mobile Application | Android, Kotlin |
| Image Loading | Glide |
| Model Optimization | ONNX, Quantization |
| Cloud Database | Neon PostgreSQL |
| Image Storage | Cloudflare R2 |
| Deployment | Hugging Face Spaces |
| Version Control | Git, GitHub |

## Application Workflow

1. The Android application presents a pair of images to the user.
2. The user selects their preferred image.
3. The backend supports the preference prediction and interaction workflow.
4. The system analyzes image representations and user selection patterns.
5. The collected interactions can support further preference analysis and behavioral modeling.

## Deployment

The backend is deployed on Hugging Face Spaces.

**Live Backend:**  
[Mind Match – Image Preference API](https://huggingface.co/spaces/firesquad/image-preference-backend)

## Running Locally

### Prerequisites

- Python 3.10 or later
- pip
- Git

### Installation

Clone the repository:

```bash
git clone https://github.com/Ruthvik-Korukonda/image-preference-backend.git
```

Navigate to the project directory:

```bash
cd image-preference-backend
```

Install the dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI server:

```bash
uvicorn main:app --reload
```

If the application uses a different FastAPI instance name or requires additional configuration, adjust the command according to `main.py`.

## Repository Structure

```text
image-preference-backend/
│
├── main.py
├── requirements.txt
├── README.md
└── .gitignore
```

## Potential Applications

The Mind Match system explores applications in:

- Personalized recommendation systems
- Human preference modeling
- Behavioral analytics
- AI-driven visual experiences
- Context-aware recommendation engines
- Human-computer interaction research

## Future Scope

- Improve preference prediction through additional user interaction data.
- Explore more advanced sequential modeling techniques.
- Enhance personalization through user-specific preference learning.
- Improve backend performance and scalability.
- Expand the integration between mobile applications and AI services.

## Contributors

This project was developed collaboratively by:

- Ruthvik Korukonda
- Sai Ram Boddu
- Bheemavarapu Bhavya
- Hemanth Yedla
- Charan

## Acknowledgment

This project was developed as part of an internship project focused on machine learning, deep learning, and AI
