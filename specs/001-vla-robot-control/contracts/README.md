# Contracts: Module 4: Vision-Language-Action (VLA) for Robotic Control

**Feature Branch**: `001-vla-robot-control`
**Date**: 2025-12-19
**Plan**: specs/001-vla-robot-control/plan.md

## Overview

This feature is a book module implemented using Docusaurus. It does not expose traditional external APIs that require formal API contracts (e.g., OpenAPI schemas). The primary "contracts" relevant to this module pertain to the expected formats and interactions with external services and the internal structure of Docusaurus content.

## External Service Interactions

The module will describe interactions with the following external services:

-   **OpenAI Whisper API**:
    -   **Input**: Audio data (various formats, e.g., WAV, MP3).
    -   **Output**: Transcribed text (string).
    -   **Contract**: Adheres to the official OpenAI Whisper API documentation.
-   **LLM APIs (e.g., OpenAI, Claude)**:
    -   **Input**: Text prompts, potentially including context or system messages.
    -   **Output**: Structured text representing a cognitive plan or action sequence.
    -   **Contract**: Adheres to the official LLM provider's API documentation for text generation and structured output.
-   **ROS 2 Interface**:
    -   **Input**: ROS 2 messages (e.g., `geometry_msgs/Twist`, custom action messages) to control robotic platforms.
    -   **Output**: ROS 2 messages (e.g., sensor data, feedback from actions).
    -   **Contract**: Adheres to standard ROS 2 message definitions and custom message interfaces defined within the robotic system.

## Internal Content Contracts (Docusaurus)

While not "API contracts," the following represent internal structural agreements for maintainability and consistency:

-   **Markdown Format**: All content files (`.md`, `.mdx`) must conform to CommonMark and Docusaurus-specific Markdown extensions.
-   **Front Matter**: Each Markdown file must include Docusaurus-compatible YAML front matter for metadata (e.g., `title`, `sidebar_label`, `slug`).
-   **File Naming**: Consistent file naming conventions for chapters and assets.
-   **Image Referencing**: Standard Docusaurus methods for referencing static images.
