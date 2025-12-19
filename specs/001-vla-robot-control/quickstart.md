# Quickstart: Module 4: Vision-Language-Action (VLA) for Robotic Control

**Feature Branch**: `001-vla-robot-control`
**Date**: 2025-12-19
**Plan**: specs/001-vla-robot-control/plan.md

## Overview

This `quickstart.md` provides instructions to rapidly set up the development environment, build the Docusaurus book, and run the key code examples for Module 4: Vision-Language-Action (VLA) for Robotic Control.

## 1. Environment Setup

Before proceeding, ensure you have completed the following installations:

-   **Node.js & npm**: Required for Docusaurus. (Already installed as per T001)
-   **NVIDIA Isaac Sim**: Required for robotic simulation. (Confirm T002 completed)
-   **Isaac ROS**: Required for hardware-accelerated perception. (Confirm T003 completed)
-   **ROS 2 & Nav2 Dependencies**: Required for robotic control and navigation. (Confirm T004 completed)
-   **Python 3.x**: Ensure you have a compatible Python installation (recommended 3.8+).
-   **Git**: For version control.

### Recommended Development Environment

-   **OS**: Ubuntu 20.04+ (for full ROS 2 compatibility) or Windows with WSL2/Docker for development.
-   **IDE**: VS Code with Python, PowerShell, and Markdown extensions.

## 2. Project Setup

1.  **Clone the Repository**:
    ```bash
    git clone [repository-url]
    cd Hackathon-book
    ```
2.  **Install Docusaurus Dependencies**:
    ```bash
    npm install
    ```
    (This should already be done as per T001)

## 3. Building and Serving the Book

1.  **Build the Docusaurus Site**:
    ```bash
    npm run build
    ```
2.  **Serve the Site Locally**:
    ```bash
    npm run start
    ```
    Open your browser to `http://localhost:3000` (or the port indicated in the terminal) to view the book.

## 4. Running Code Examples

Each chapter in Module 4 will include runnable code examples. This section provides a general guide. Specific instructions for each example will be detailed within the respective Markdown files.

### 4.1. Voice-to-Action (Whisper) Example

1.  Navigate to the example directory:
    ```bash
    cd assets/module-4-vla/whisper-example/
    ```
2.  Install Python dependencies:
    ```bash
    pip install -r requirements.txt
    ```
3.  Execute the Whisper script (example command):
    ```bash
    python whisper_voice_command.py --audio_file [path_to_audio.wav]
    ```
    *Refer to `specs/001-vla-robot-control/research.md` for the chosen Whisper model (tiny/base vs. large) and follow instructions accordingly.*

### 4.2. Cognitive Planning (LLM) Example

1.  Navigate to the example directory:
    ```bash
    cd assets/module-4-vla/llm-planning-example/
    ```
2.  Install Python dependencies:
    ```bash
    pip install -r requirements.txt
    ```
3.  Set up API keys (e.g., OpenAI API key) as environment variables (`OPENAI_API_KEY`).
4.  Execute the LLM planning script (example command):
    ```bash
    python llm_ros_planner.py --prompt "Move to the kitchen and pick up the cup."
    ```
    *Refer to `specs/001-vla-robot-control/research.md` for the chosen LLM planning style (step-by-step vs. direct action mapping) and follow instructions accordingly.*

### 4.3. Capstone Pipeline Example (Full Humanoid Control)

1.  **Launch Isaac Sim (or other simulator)**:
    Start the simulation environment as per NVIDIA Isaac Sim documentation.
2.  Navigate to the example directory:
    ```bash
    cd assets/module-4-vla/capstone-humanoid/
    ```
3.  Launch ROS 2 nodes (example command):
    ```bash
    ros2 launch capstone_humanoid_bringup humanoid_pipeline.launch.py
    ```
4.  Interact via voice commands (example):
    ```bash
    # (Assuming voice command interface is running and listening)
    # Say: "Robot, move forward five meters."
    ```
    *Refer to `specs/001-vla-robot-control/research.md` for the chosen Capstone complexity level and follow instructions accordingly.*

## 5. Troubleshooting

-   **Dependency Issues**: Ensure all `npm` and `pip` dependencies are correctly installed.
-   **Path Errors**: Verify all file paths and environment variables are correctly set.
-   **API Key Errors**: Double-check API keys and internet connectivity for external LLM/Whisper services.
-   **ROS 2 Errors**: Ensure ROS 2 environment is sourced and all nodes are correctly launched.
