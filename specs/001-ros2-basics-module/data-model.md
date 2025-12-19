# Content Data Model

**Purpose**: This document defines the structure of the book's content, treating the content itself as data.

---

## Entity Relationship Diagram (Conceptual)

```
[Module] 1..* --- 1..* [Chapter]
  |
  +-- title (string)
  +-- target_audience (string)
  +-- focus (string)
  +-- word_count_target (integer)

[Chapter]
  |
  +-- title (string)
  +-- content (Markdown)
  +-- runnable_examples (CodeBlock[])
  +-- learning_objectives (string[])
```

---

## Entity Definitions

### Module

Represents a top-level section of the book, equivalent to a "Part" or "Unit".

- **Fields**:
    - `title`: The display name of the module (e.g., "Module 1: The Robotic Nervous System (ROS 2)").
    - `target_audience`: A description of the intended reader (e.g., "Beginner–intermediate robotics students").
    - `focus`: A summary of the key technologies covered.
    - `word_count_target`: The estimated word count for the entire module.
- **Relationships**:
    - Has one or more **Chapters**.

### Chapter

Represents a single chapter within a Module. This is the primary unit of content.

- **Fields**:
    - `title`: The display name of the chapter (e.g., "ROS 2 Basics: Nodes, Topics, Services").
    - `content`: The body of the chapter in Markdown format.
    - `runnable_examples`: An array of code blocks that must be validated to run correctly.
    - `learning_objectives`: A list of skills or knowledge the reader will gain.
- **Relationships**:
    - Belongs to one **Module**.

---

## State Transitions

N/A for this model, as content is managed via Git versioning, not a state machine. The writing workflow (Draft -> Review -> Published) will be managed at the process level.
