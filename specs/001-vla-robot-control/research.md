# Research & Key Decisions: Module 4: Vision-Language-Action (VLA) for Robotic Control

**Feature Branch**: `001-vla-robot-control`
**Date**: 2025-12-19
**Plan**: specs/001-vla-robot-control/plan.md

## Key Decisions Documented

### Decision: Whisper Model Choice

-   **What was chosen**: **Tiny/Base Model**
-   **Rationale**: Prioritizing faster inference and lower computational requirements for broader student accessibility is crucial in an educational context. This choice ensures more students can run examples on less powerful hardware, facilitating initial learning without significant hardware barriers.
-   **Alternatives considered**: Large Model (higher accuracy, better performance with diverse audio inputs, but slower inference, larger model size, and higher computational requirements).

### Decision: LLM Planning Style

-   **What was chosen**: **Step-by-step Planning**
-   **Rationale**: Emphasizing explicit and traceable planning steps makes it easier for students to understand the LLM's reasoning and debug its output. This approach promotes deeper learning of cognitive planning principles, even if it results in more verbose output compared to direct action mapping. Educational clarity is prioritized.
-   **Alternatives considered**: Direct Action Mapping (more concise and potentially faster execution, but makes the LLM's internal logic less transparent for students).

### Decision: Capstone Complexity Level

-   **What was chosen**: **Basic Navigation and Simple Vision**
-   **Rationale**: Focusing on core VLA integration without introducing excessive robotics complexity is essential for balancing educational value with student feasibility. This approach reduces setup burden, simplifies the learning curve, and allows students to concentrate on VLA concepts without being overwhelmed by advanced robotics setup and debugging.
-   **Alternatives considered**: Advanced Manipulation and Complex Multi-modal Perception (fully demonstrates VLA capabilities, but significantly increases complexity and potential for student roadblocks).
