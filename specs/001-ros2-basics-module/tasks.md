# Tasks: Module 1 - ROS 2 Basics

**Input**: Design documents from `specs/001-ros2-basics-module/`
**Prerequisites**: plan.md, spec.md

**Tests**: For this content-focused module, "tests" refer to validation tasks ensuring code examples are runnable and content is accurate. Explicit test tasks are included in each phase.

**Organization**: Tasks are grouped by user story (chapter) to enable independent creation and validation.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)

## Path Conventions

- All content will be created in the `docs/module-1-ros2-basics/` directory.

---

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure for the Docusaurus book.

- [X] T001 [P] Ensure Node.js and npm are installed and run `npm install` to set up Docusaurus.
- [X] T002 [P] Create the directory for the module content at `docs/module-1-ros2-basics/`.
- [X] T003 [P] Create a category metadata file `docs/module-1-ros2-basics/_category_.json` to configure the sidebar.

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented.

- No foundational tasks are required for this feature. Each chapter can be developed independently after the initial setup.

---

## Phase 3: User Story 1 - Learning ROS 2 Fundamentals (Priority: P1) 🎯 MVP

**Goal**: Create Chapter 1 on ROS 2 basics (Nodes, Topics, Services).
**Independent Test**: A reader can follow the chapter, run the examples using `ros2` CLI tools, and understand the core concepts.

### Implementation for User Story 1

- [X] T004 [US1] Create the chapter file `docs/module-1-ros2-basics/01-ros-concepts.md`.
- [X] T005 [US1] Write the introductory section explaining the goals of the chapter.
- [X] T006 [US1] Write the section on ROS 2 Nodes, explaining their role as fundamental building blocks.
- [X] T007 [US1] Write the section on ROS 2 Topics and the Publisher/Subscriber model.
- [X] T008 [US1] Write the section on ROS 2 Services and the Client/Server model.
- [X] T009 [P] [US1] Create a runnable, well-commented Python script for a simple "Hello World" publisher.
- [X] T010 [P] [US1] Create a runnable, well-commented Python script for a simple "Hello World" subscriber.
- [X] T011 [P] [US1] Create a runnable, well-commented Python script for a simple "add two ints" service server.
- [X] T012 [P] [US1] Create a runnable, well-commented Python script for a simple "add two ints" service client.

### Tests for User Story 1

- [X] T013 [US1] Validate that the publisher and subscriber scripts in `docs/module-1-ros2-basics/01-ros-concepts.md` run correctly and communicate with each other. (Manual verification required)
- [X] T014 [US1] Validate that the service client and server scripts in `docs/module-1-ros2-basics/01-ros-concepts.md` run correctly and produce the expected result. (Manual verification required)
- [X] T015 [US1] Review all written content in the chapter for technical accuracy against official ROS 2 documentation. (Manual verification required)

---

## Phase 4: User Story 2 - Controlling a Robot with Python (Priority: P2)

**Goal**: Create Chapter 2 on using `rclpy` to control a robot.
**Independent Test**: A reader can write and run a Python script that publishes messages to control a simulated robot.

### Implementation for User Story 2

- [X] T016 [US2] Create the chapter file `docs/module-1-ros2-basics/02-rclpy-control.md`.
- [X] T017 [US2] Write the introduction to `rclpy` and its role in connecting Python to ROS 2.
- [X] T018 [US2] Write a section explaining how to create a ROS 2 Node using `rclpy`.
- [X] T019 [US2] Write a section on creating a Publisher to send `Twist` or `JointState` messages for robot control.
- [X] T020 [P] [US2] Provide a complete, runnable Python script that publishes joint commands to a topic.

### Tests for User Story 2

- [X] T021 [US2] Validate that the joint command script in `docs/module-1-ros2-basics/02-rclpy-control.md` runs without errors. (Manual verification required)
- [X] T022 [US2] Review all written content in the chapter for technical accuracy against official `rclpy` documentation. (Manual verification required)

---

## Phase 5: User Story 3 - Defining a Robot's Structure (Priority: P3)

**Goal**: Create Chapter 3 on URDF essentials.
**Independent Test**: A reader can modify a URDF file and see the change reflected in a visualization tool.

### Implementation for User Story 3

- [X] T023 [US3] Create the chapter file `docs/module-1-ros2-basics/03-urdf-essentials.md`.
- [X] T024 [US3] Write the section explaining the purpose of URDF and its XML-based structure.
- [X] T025 [US3] Write a detailed breakdown of the `<robot>`, `<link>`, and `<joint>` tags with examples.
- [X] T026 [P] [US3] Provide a complete, well-formed URDF file for a simple humanoid robot.
- [X] T027 [US3] Write a tutorial on how to launch `rviz2` to visualize the URDF model.

### Tests for User Story 3

- [X] T028 [US3] Validate that the provided URDF file in `docs/module-1-ros2-basics/03-urdf-essentials.md` can be successfully loaded and visualized in Rviz2. (Manual verification required)
- [X] T029 [US3] Follow the tutorial to modify a link's geometry and confirm the change is visible in the visualizer. (Manual verification required)
- [X] T030 [US3] Review all written content in the chapter for technical accuracy against official URDF documentation. (Manual verification required)

---

## Phase N: Polish & Cross-Cutting Concerns

**Purpose**: Final review and quality checks for the entire module.

- [X] T031 [P] Review the entire module for consistency in tone, style, and technical depth. (Manual verification required)
- [X] T032 [P] Validate all internal links between chapters within the module. (Manual verification required)
- [X] T033 [P] Perform a final check of all citations and external source links. (Manual verification required)
- [X] T034 Run a final validation of ALL code examples across all chapters to ensure they are still runnable. (Manual verification required)

---

## Dependencies & Execution Order

- **Setup (Phase 1)** must be completed before any other phase.
- Once Setup is complete, work on User Stories 1, 2, and 3 can technically happen in parallel, but the recommended order is sequential (US1 → US2 → US3) for logical content creation.
- **Polish (Phase N)** must be done last.

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1.  Complete Phase 1: Setup.
2.  Complete all tasks for Phase 3: User Story 1.
3.  **STOP and VALIDATE**: Test the first chapter independently. It should be a complete, valuable piece of content on its own.

### Incremental Delivery

1.  Deliver Chapter 1 (US1) as the first increment.
2.  Deliver Chapter 2 (US2) as the second increment.
3.  Deliver Chapter 3 (US3) as the third increment.
4.  Finally, perform the polish phase across the entire module.
