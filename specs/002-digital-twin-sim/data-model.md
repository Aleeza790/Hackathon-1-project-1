# Content Data Model for Module 2: The Digital Twin (Gazebo & Unity)

**Purpose**: This document defines the structure of content within Module 2, treating the simulation concepts and setups as data.

---

## Entity Relationship Diagram (Conceptual)

```
[Module 2: Digital Twin] 1 -- * [Chapter]
  |
  +-- title (string)
  +-- target_audience (string)
  +-- focus (string)
  +-- word_count_target (integer)

[Chapter]
  |
  +-- title (string)
  +-- content (Markdown)
  +-- runnable_examples (CodeBlock[] or ConfigurationFile[])
  +-- learning_objectives (string[])

[GazeboSimulation] 1 -- 1 [Chapter] (Chapter 1)
  |
  +-- physics_properties (string)
  +-- collision_models (string[])
  +-- world_description (XML/SDF)

[UnityDigitalTwin] 1 -- 1 [Chapter] (Chapter 2)
  |
  +-- scene_assets (string[])
  +-- rendering_techniques (string)
  +-- interaction_scripts (C#)

[SensorSimulation] 1 -- 1 [Chapter] (Chapter 3)
  |
  +-- sensor_type (enum: LiDAR, Depth, IMU)
  +-- simulation_platform (enum: Gazebo, Unity)
  +-- output_data_format (string)
  +-- noise_model_description (string)
```

---

## Entity Definitions

### Module 2: Digital Twin

Represents the top-level module focusing on simulation concepts.
- **Fields**: (Inherited from general `Module` entity, but specific to Digital Twin focus)
    - `title`: "Module 2: The Digital Twin (Gazebo & Unity)"
    - `target_audience`: "Robotics students learning simulation and environment building"
    - `focus`: "Physics simulation (gravity, collisions), Unity rendering, and sensor simulation"
    - `word_count_target`: 2,000–4,000 words
- **Relationships**: Contains three specific **Chapters**.

### Chapter

Represents a single chapter within Module 2.
- **Fields**: (Inherited from general `Chapter` entity)
    - `title`: Chapter title (e.g., "Gazebo Simulation Basics")
    - `content`: Markdown text.
    - `runnable_examples`: Examples can be Gazebo world files (SDF), Unity project files, or Python scripts.
    - `learning_objectives`: Specific learning outcomes for the chapter.

### GazeboSimulation

Details for content related to Gazebo simulation.
- **Fields**:
    - `physics_properties`: Explanation of gravity, friction, damping.
    - `collision_models`: Description of how collision shapes are defined.
    - `world_description`: Example SDF (Simulation Description Format) or URDF files for Gazebo worlds.

### UnityDigitalTwin

Details for content related to Unity for digital twins.
- **Fields**:
    - `scene_assets`: Description of 3D models, textures, materials used.
    - `rendering_techniques`: Explanation of lighting, post-processing for realism.
    - `interaction_scripts`: C# scripts for basic robot control or environment interaction within Unity.

### SensorSimulation

Details for content related to simulating specific sensor types.
- **Fields**:
    - `sensor_type`: The type of sensor being simulated (LiDAR, Depth Camera, IMU).
    - `simulation_platform`: Whether the simulation is shown in Gazebo or Unity.
    - `output_data_format`: The format of the simulated sensor data (e.g., `sensor_msgs/msg/LaserScan` for LiDAR).
    - `noise_model_description`: How realistic sensor noise is introduced (if applicable).

---

## State Transitions

N/A for this model, as content is managed via Git versioning.
