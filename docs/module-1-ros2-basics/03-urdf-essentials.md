# URDF Essentials: Building and Interpreting Humanoid Robot Descriptions

## The Universal Robot Description Format (URDF)

The Universal Robot Description Format (URDF) is an XML format used in ROS 2 to describe all elements of a robot. This includes its visual appearance, physical properties (mass, inertia, collision geometry), and the kinematic and dynamic properties of its joints and links. Essentially, a URDF file serves as a blueprint for your robot, enabling various ROS 2 tools and packages (like simulators, motion planners, and visualization tools) to understand and interact with your robot.

For humanoid robots, URDF is crucial for defining the complex articulated structure, ensuring that each limb, joint, and sensor is accurately represented.

## Core URDF Tags: `<robot>`, `<link>`, and `<joint>`

Every URDF file begins with a `<robot>` tag, which acts as the root element and gives the robot its name. Inside this tag, the robot's structure is defined using two primary elements: `<link>` and `<joint>`.

### The `<link>` Tag: Defining Robot Components

A `<link>` tag describes a rigid body part of the robot. This could be a base, a limb segment, a sensor housing, or any other fixed component. Each link has:

-   **Visual properties**: How it looks (e.g., shape, color, mesh).
-   **Collision properties**: How it interacts physically with the environment (e.g., geometry for collision detection).
-   **Inertial properties**: Its mass and moment of inertia (important for physics simulation).

Here’s a simplified example of a link:

```xml
<link name="base_link">
  <visual>
    <geometry>
      <box size="0.2 0.2 0.1"/>
    </geometry>
    <material name="blue">
      <color rgba="0 0 0.8 1"/>
    </material>
  </visual>
  <collision>
    <geometry>
      <box size="0.2 0.2 0.1"/>
    </geometry>
  </collision>
  <inertial>
    <mass value="1.0"/>
    <inertia ixx="0.01" ixy="0.0" ixz="0.0" iyy="0.01" iyz="0.0" izz="0.01"/>
  </inertial>
</link>
```

### The `<joint>` Tag: Connecting Robot Components

A `<joint>` tag describes how two links are connected and how they can move relative to each other. Joints define the robot's kinematic structure. Key attributes of a joint include:

-   `name`: A unique identifier for the joint.
-   `type`: The type of joint (e.g., `revolute`, `continuous`, `prismatic`, `fixed`).
-   `parent`: The name of the link closer to the robot's base.
-   `child`: The name of the link further from the robot's base, which moves relative to the parent.
-   `axis`: The axis of rotation or translation.

Example of a revolute joint:

```xml
<joint name="shoulder_pitch_joint" type="revolute">
  <parent link="base_link"/>
  <child link="upper_arm_link"/>
  <axis xyz="0 1 0"/>
  <limit lower="-1.57" upper="1.57" effort="10.0" velocity="0.5"/>
</joint>
```

### Simple Humanoid URDF Example

Here’s a very basic URDF for a two-link "humanoid" arm to illustrate the structure.

```xml
<!-- T026: Placeholder for simple humanoid URDF example -->
<?xml version="1.0"?>
<robot name="simple_humanoid_arm">

  <material name="red">
    <color rgba="1 0 0 1"/>
  </material>
  <material name="green">
    <color rgba="0 1 0 1"/>
  </material>

  <!-- Base Link -->
  <link name="base_link">
    <visual>
      <geometry>
        <box size="0.1 0.1 0.1"/>
      </geometry>
      <material name="red"/>
    </visual>
    <collision>
      <geometry>
        <box size="0.1 0.1 0.1"/>
      </geometry>
    </collision>
    <inertial>
      <origin xyz="0 0 0" rpy="0 0 0"/>
      <mass value="0.1"/>
      <inertia ixx="0.001" ixy="0.0" ixz="0.0" iyy="0.001" iyz="0.0" izz="0.001"/>
    </inertial>
  </link>

  <!-- Shoulder Joint -->
  <joint name="shoulder_joint" type="revolute">
    <parent link="base_link"/>
    <child link="upper_arm_link"/>
    <origin xyz="0 0 0.05" rpy="0 0 0"/>
    <axis xyz="0 0 1"/>
    <limit lower="-1.57" upper="1.57" effort="10" velocity="1"/>
  </joint>

  <!-- Upper Arm Link -->
  <link name="upper_arm_link">
    <visual>
      <geometry>
        <cylinder length="0.2" radius="0.03"/>
      </geometry>
      <origin xyz="0 0 0.1" rpy="0 0 0"/>
      <material name="green"/>
    </visual>
    <collision>
      <geometry>
        <cylinder length="0.2" radius="0.03"/>
      </geometry>
      <origin xyz="0 0 0.1" rpy="0 0 0"/>
    </collision>
    <inertial>
      <origin xyz="0 0 0.1" rpy="0 0 0"/>
      <mass value="0.2"/>
      <inertia ixx="0.001" ixy="0.0" ixz="0.0" iyy="0.001" iyz="0.0" izz="0.001"/>
    </inertial>
  </link>

</robot>
```

## Visualizing URDF Models with Rviz2

Once you have a URDF file, `rviz2` is an indispensable tool for visualizing your robot model. `rviz2` allows you to see the kinematic structure, joint limits, and even the sensor data from your robot.

To visualize a URDF model:

1.  Ensure your ROS 2 environment is sourced.
2.  Launch the `robot_state_publisher` and `joint_state_publisher_gui` nodes, typically within a launch file, or manually for simple cases. These nodes read your URDF and publish the robot's state.
3.  Launch `rviz2`.
4.  In `rviz2`, add a `RobotModel` display and ensure it is subscribed to the correct `robot_description` topic. You may also need to add a `JointState` display.

### Modifying URDF and Seeing Changes

A key aspect of working with URDF is the ability to rapidly iterate on your robot's design. After modifying a URDF file, you typically need to reload the model in your visualization tool to see the changes.

To see the change reflected:

1.  Edit your `.urdf` file in a text editor.
2.  Save the changes.
3.  Depending on how `rviz2` was launched, you might be able to simply save the file and see the changes automatically if a launch file is set up for hot-reloading. Otherwise, you may need to restart the `robot_state_publisher` or even `rviz2` itself.

For example, try changing the `length` attribute of the `cylinder` in the `upper_arm_link` within the example URDF above and observe how the arm's length changes in `rviz2`.
