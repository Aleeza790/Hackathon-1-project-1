# Research & Decisions for Module 1

**Purpose**: Document the key architectural and content strategy decisions for the AI-Driven Robotics Book.

---

### Decision 1: Docusaurus Content Structure

- **Decision**: Use a multi-page Docusaurus structure with a hierarchical sidebar.
- **Rationale**: The book's content is naturally hierarchical (Modules -> Chapters). A sidebar is the most intuitive navigation method for this kind of structured documentation, allowing users to easily see the overall layout and jump between sections. It is the standard for Docusaurus documentation sites.
- **Alternatives considered**:
    - **Single-page scrolling site**: Rejected because it would be too long and difficult to navigate for a ~40,000-word book.
    - **Separate Docusaurus site per module**: Rejected as it would fragment the user experience and make cross-module linking more difficult.

---

### Decision 2: Module Order and Technical Depth

- **Decision**: The module order specified by the user (ROS 2 → Gazebo/Unity → NVIDIA Isaac → VLA → Capstone) will be adopted. Technical depth will be consistent across all modules.
- **Rationale**: This order represents a logical pedagogical progression, starting with the fundamental middleware (ROS 2), moving to simulation (Gazebo), then advanced simulation and perception (Isaac), followed by AI-driven control (VLA), and culminating in a project that integrates all concepts. This follows the principle of "Consistency in Technical Depth".
- **Alternatives considered**: None. The proposed order is standard for robotics education.

---

### Decision 3: Code Example Formatting

- **Decision**: All code examples will be presented in clear, well-commented code blocks adhering to standard Python (PEP 8) and ROS 2 conventions.
- **Rationale**: Adhering to official style guides is crucial for educational material, as it teaches students best practices from the start. Clear comments are essential for explaining the *why* behind the code, which is a core tenet of good teaching. This supports the "Practical Reproducibility" principle.
- **Alternatives considered**:
    - **Jupyter Notebooks**: Rejected for the core book content as they are harder to integrate into a standard Docusaurus site. However, they may be offered as supplementary downloadable materials.

---

### Decision 4: Sourcing and Citation Strategy

- **Decision**: The sourcing strategy will strictly follow the project constitution. Official documentation is the primary source, supplemented by peer-reviewed papers where necessary. APA format will be used for all academic citations.
- **Rationale**: This enforces the "Source-Grounded Writing" and "Technical Accuracy" principles. Using official documentation as the primary source ensures the information is correct and up-to-date.
- **Alternatives considered**: None. The constitution is non-negotiable.
