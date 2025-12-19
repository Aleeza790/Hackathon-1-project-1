# Data Model: Module 4: Vision-Language-Action (VLA) for Robotic Control

**Feature Branch**: `001-vla-robot-control`
**Date**: 2025-12-19
**Plan**: specs/001-vla-robot-control/plan.md

## Overview

This feature is a book module implemented using Docusaurus. As such, it does not involve a traditional software data model with entities, relationships, or database schemas. The "data model" primarily refers to the structure and organization of the book's content within the Docusaurus framework.

## Content Structure

The content is organized as Markdown (`.md` or `.mdx`) files, structured within directories to form chapters and sections. Key elements include:

-   **Markdown Files (`.md` / `.mdx`)**: Core content, including text, code blocks, images, and embedded Docusaurus components.
    -   Each file represents a page or sub-section of a chapter.
-   **`_category_.json`**: Metadata files used by Docusaurus to define sidebar categories, labels, positions, and collapsed states for documentation.
-   **Static Assets**: Images (`.png`, `.jpg`, `.svg`), videos, and other media files stored in `static/` or within documentation directories.
-   **Code Examples**: Snippets or full example projects embedded within Markdown files or referenced from a dedicated `assets/` directory.

## External Data Interactions

While there isn't an internal data model, the module will interact with external APIs and services, such as:

-   **OpenAI Whisper**: Input audio data, output transcribed text.
-   **LLM APIs**: Input text prompts, output planned action sequences.
-   **ROS 2**: Input commands, output robot states/sensor data (within simulations).

These interactions are defined by the respective external API specifications, not by an internal data model for the book itself.
