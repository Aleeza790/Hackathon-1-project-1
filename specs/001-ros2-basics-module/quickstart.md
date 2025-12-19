# Quickstart Guide: Contributing to the AI Robotics Book

**Purpose**: A guide for authors and contributors to get started with writing and developing content for a module.

---

## 1. Environment Setup

1.  **Clone the repository**:
    ```bash
    git clone <repository_url>
    cd Hackathon-book
    ```
2.  **Install Dependencies**: Ensure you have a recent version of Node.js and npm installed to run Docusaurus.
    ```bash
    npm install
    ```
3.  **Checkout the Feature Branch**: Make sure you are on the correct feature branch for the module you are working on.
    ```bash
    # Example for Module 1
    git checkout 001-ros2-basics-module
    ```

---

## 2. Writing Workflow (using Spec-Kit Plus)

This project uses a spec-driven workflow. Do not start writing Markdown directly. Follow this process:

1.  **Specify the Chapter**: For each new chapter, run the `/sp.specify` command with a detailed description of the chapter's content, learning objectives, and key examples.
    ```bash
    /sp.specify Create chapter on ROS 2 topics, including pub/sub model, message types, and a runnable Python example...
    ```
2.  **Plan the Content**: Use the `/sp.plan` command to create a technical plan for the chapter. This will outline the section headings, code examples, and diagrams needed.
3.  **Generate Tasks**: Use `/sp.tasks` to break down the plan into a checklist of concrete writing tasks.

---

## 3. Creating and Editing Content

-   All book content resides in the `/docs` directory.
-   Create a new Markdown file for your chapter within the appropriate module folder (e.g., `docs/module-1-ros2-basics/`).
-   Follow the structure outlined in your `plan.md` and the tasks in `tasks.md`.

---

## 4. Validation and Quality Checks (MANDATORY)

Adherence to the project constitution is non-negotiable.

1.  **Runnable Code**: EVERY code example must be tested to ensure it runs correctly and produces the output described in the text.
2.  **Source-Grounding**: Every technical claim must be traceable to an authoritative source. Add citations as you write.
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
    git commit -m "feat(docs): draft chapter on ROS 2 topics"
    ```
2.  **Push to the remote** and open a Pull Request when the chapter is complete and validated.
