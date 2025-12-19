# Quickstart Guide: Contributing to Module 2 - The Digital Twin (Gazebo & Unity)

**Purpose**: A guide for authors and contributors to get started with writing and developing simulation content for Module 2.

---

## 1. Environment Setup

1.  **Clone the repository**: (If not already done)
    ```bash
    git clone <repository_url>
    cd Hackathon-book
    ```
2.  **Checkout the Feature Branch**: Ensure you are on the `002-digital-twin-sim` branch for this module.
    ```bash
    git checkout 002-digital-twin-sim
    ```
3.  **Install Docusaurus Dependencies**: (If not already done)
    ```bash
    npm install
    ```
4.  **Install Gazebo**: Follow official documentation for installing Gazebo (preferably a ROS 2 compatible version like Gazebo Garden/Fortress).
5.  **Install Unity**: Download and install Unity Hub and a Unity Editor version (e.g., LTS 2022.x). Install Unity Robotics Hub for better ROS 2 integration.

---

## 2. Writing Workflow (using Spec-Kit Plus)

This project uses a spec-driven workflow. For each new chapter or significant section:

1.  **Specify the Chapter**: Run `/sp.specify` with a detailed description of the chapter's content, learning objectives, and key simulation examples (e.g., specific Gazebo world, Unity scene setup, sensor configuration).
2.  **Plan the Content**: Use `/sp.plan` to create a technical plan, outlining section headings, simulation setups, code examples (Python/C#), and diagrams.
3.  **Generate Tasks**: Use `/sp.tasks` to break down the plan into a checklist of concrete writing and development tasks.

---

## 3. Creating and Editing Content

-   All book content for Module 2 resides in the `docs/module-2-digital-twin/` directory.
-   Create new Markdown files for your chapters within this folder.
-   Follow the structure outlined in your `plan.md` and the tasks in `tasks.md`.
-   **Gazebo Content**: Include SDF/URDF XML snippets or full files, and Python scripts for ROS 2 integration.
-   **Unity Content**: Include C# scripts, Unity project setup instructions, and descriptions of scene configurations.

---

## 4. Validation and Quality Checks (MANDATORY)

Adherence to the project constitution is non-negotiable.

1.  **Runnable Simulations**: EVERY Gazebo world, Unity scene, and sensor simulation example must be tested to ensure it runs correctly and produces the described output.
2.  **Source-Grounding**: Every technical claim must be traceable to an authoritative source (Gazebo docs, Unity docs, research papers). Add citations as you write.
3.  **Preview the Content**: Run Docusaurus locally to see how your content looks.
    ```bash
    npm run start
    ```
    This will launch a local server, typically at `http://localhost:3000`.

---

## 5. Submitting Your Work

1.  **Commit Your Changes**: Make small, logical commits.
    ```bash
    git add .
    git commit -m "feat(docs): draft chapter on Gazebo simulation basics"
    ```
2.  **Push to the remote** and open a Pull Request when the chapter is complete and validated.
