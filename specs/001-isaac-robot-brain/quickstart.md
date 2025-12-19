# Quickstart Guide: Contributing to Module 3 - The AI-Robot Brain (NVIDIA Isaac)

**Purpose**: A guide for authors and contributors to get started with writing and developing simulation and perception content for Module 3.

---

## 1. Environment Setup

1.  **Clone the repository**: (If not already done)
    ```bash
    git clone <repository_url>
    cd Hackathon-book
    ```
2.  **Checkout the Feature Branch**: Ensure you are on the `001-isaac-robot-brain` branch for this module.
    ```bash
    git checkout 001-isaac-robot-brain
    ```
3.  **Install Docusaurus Dependencies**: (If not already done)
    ```bash
    npm install
    ```
4.  **Install Isaac Sim**: Follow official NVIDIA documentation for installing NVIDIA Omniverse Launcher and Isaac Sim.
5.  **Install Isaac ROS**: Follow official NVIDIA documentation for setting up Isaac ROS, including JetPack installation (if on Jetson), ROS 2 (Humble/Iron), and relevant Isaac ROS packages.
6.  **Install Nav2 Dependencies**: Follow official ROS 2 documentation for installing Nav2 packages, specifically for your ROS 2 distribution.

---

## 2. Writing Workflow (using Spec-Kit Plus)

This project uses a spec-driven workflow. For each new chapter or significant section:

1.  **Specify the Chapter**: Run `/sp.specify` with a detailed description of the chapter's content, learning objectives, and key simulation/perception examples (e.g., specific Isaac Sim scene, Isaac ROS VSLAM configuration, Nav2 setup for humanoid).
2.  **Plan the Content**: Use `/sp.plan` to create a technical plan, outlining section headings, simulation setups, code examples (Python), and diagrams.
3.  **Generate Tasks**: Use `/sp.tasks` to break down the plan into a checklist of concrete writing and development tasks.

---

## 3. Creating and Editing Content

-   All book content for Module 3 resides in the `docs/module-3-isaac-robot-brain/` directory.
-   Create new Markdown files for your chapters within this folder.
-   Follow the structure outlined in your `plan.md` and the tasks in `tasks.md`.
-   **Isaac Sim Content**: Include Omniverse USD snippets or full files, and Python scripts for simulation control.
-   **Isaac ROS Content**: Include ROS 2 launch files, Python/C++ nodes, and configuration files for VSLAM and perception.
-   **Nav2 Content**: Include ROS 2 launch files, YAML configuration, and Python scripts for Nav2 setup and path planning specific to humanoids.

---

## 4. Validation and Quality Checks (MANDATORY)

Adherence to the project constitution is non-negotiable.

1.  **Runnable Simulations**: EVERY Isaac Sim scene, Isaac ROS pipeline, and Nav2 example must be tested to ensure it runs correctly and produces the described output.
2.  **Source-Grounding**: Every technical claim must be traceable to an authoritative source (NVIDIA Isaac docs, Isaac ROS docs, Nav2 docs). Add citations as you write.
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
    git commit -m "feat(docs): draft chapter on Isaac Sim essentials"
    ```
2.  **Push to the remote** and open a Pull Request when the chapter is complete and validated.
