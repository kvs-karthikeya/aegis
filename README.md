# AegisIRT: Multi-Language AI Self-Healing for Clinical Trial Systems

## Overview

AegisIRT is an advanced AI-powered self-healing system designed specifically for Interactive Voice Response Systems (IVRS) and Interactive Web Response Technologies (IRT) used in clinical trials. It leverages deep learning neural networks (TensorFlow.js for the frontend API and a Python backend for comprehensive training and model persistence) to automatically identify and suggest fixes for broken UI locators and elements.

The system is built to be highly adaptable, supporting a wide range of programming languages and testing frameworks, ensuring robust and reliable automation in complex clinical trial environments. With its feedback-driven learning mechanism, AegisIRT continuously improves its healing capabilities based on real-world user input.

## Features

*   **AI-Powered Locator Healing**: Utilizes a deep neural network to predict optimal healing strategies for broken UI elements.
*   **Multi-Language Compatibility**: Generates healing suggestions compatible with various programming languages and testing frameworks.
*   **Clinical Trial Context Awareness**: Incorporates specialized features and training data relevant to patient enrollment, randomization, drug dispensing, and other clinical trial workflows.
*   **Feedback-Driven Learning**: Allows users to approve, reject, or correct AI suggestions, continuously retraining and improving the underlying neural network.
*   **Real-time Predictions**: Provides immediate healing suggestions through a responsive web interface.
*   **Scalable Architecture**: Built with a Next.js frontend and a Python Flask backend, allowing for flexible deployment and integration.
*   **About Me Section**: Includes a dedicated section accessible via a button, providing insights into the creator's background, academic journey, passions, and professional aspirations, along with links to LinkedIn, Email, and GitHub.
*   **"A K.V.S.K Production" Footer**: A custom footer acknowledging the creator at the bottom of the application page.

## Supported Languages & Frameworks

AegisIRT's neural network is trained to generate compatible healing strategies for the following languages and their common testing frameworks:

*   **Java**: Selenium WebDriver
*   **C#**: Selenium WebDriver
*   **Python**: Selenium WebDriver
*   **C++**: Custom WebDriver
*   **SQL**: Database Testing
*   **JavaScript**: Playwright/WebDriverIO
*   **TypeScript**: Playwright
*   **Ruby**: Selenium WebDriver
*   **HTML**: DOM Testing
*   **CSS**: Style Testing
*   **YAML**: Config Testing
*   **Groovy**: Jenkins/Gradle
*   **Bash**: Shell Testing

## Architecture

Core Architecture: The Agentic Loop
AegisIRT moves beyond static prediction models. It utilizes an Agentic Orchestration layer designed for the high-stakes environment of IRT/IVRS testing:

Context Extraction: Identifies specific Clinical Trial workflows (Patient Enrollment, Randomization, RTSM) from broken locators.

Multi-Modal Reasoning: Leveraging Gemini 2.5 Flash, the system generates repair hypotheses based on raw DOM data and Snapshot Diffs.

Autonomous Verification: A headless Puppeteer instance executes the suggested fix in a live browser environment.

Self-Correction: If verification fails, the agent observes the failure and initiates a "Self-Healing" retry loop until a stable locator is found.

## Setup and Installation

To get AegisIRT up and running, follow these steps:

### Prerequisites

*   Node.js (LTS version recommended)
*   Python 3.8+
*   pip (Python package installer)

### 1. Clone the Repository

```bash
git clone <your-repository-url>
cd AegisIRT


### Deployment & Production Notes

The live demo hosted on Vercel is optimized for serverless execution. While the core engine is designed for stateful snapshot.json comparison, the production demo
defaults to "Zero-Knowledge" healing. This showcases the AI's ability to reason through DOM changes in real-time even when a persistent filesystem is unavailable.
