# Controlling Humanoids: Using rclpy to Bridge Python Agents with ROS Controllers

## Introduction to rclpy

In the previous chapter, we explored the fundamental communication mechanisms of ROS 2 using command-line tools and conceptual understanding. Now, we'll dive into how to programmatically interact with a ROS 2 system using Python, a language widely favored in robotics for its readability and extensive libraries.

`rclpy` is the official Python client library for ROS 2. It provides a straightforward way to write ROS 2 nodes in Python, allowing you to create publishers, subscribers, service servers, service clients, and more. `rclpy` integrates seamlessly with Python's asyncio, enabling efficient asynchronous operations within your ROS 2 applications.

This chapter will guide you through writing Python nodes to control a robot, specifically focusing on sending commands to influence its motion or state. While our examples will be general, the principles apply directly to controlling humanoid robots.

## Creating a ROS 2 Node with rclpy

Every interaction with the ROS 2 graph from Python starts with creating a `Node`. A `Node` object provides the entry point for all ROS 2 functionalities, such as creating publishers, subscribers, and services.

```python
# Minimal rclpy node example
import rclpy
from rclpy.node import Node

def main(args=None):
    rclpy.init(args=args) # Initialize the rclpy library
    node = Node('my_first_rclpy_node') # Create a node with a name
    node.get_logger().info('Hello from my first rclpy node!')
    rclpy.spin_once(node, timeout_sec=1) # Spin the node once to process callbacks
    node.destroy_node() # Destroy the node
    rclpy.shutdown() # Shutdown the rclpy library

if __name__ == '__main__':
    main()
```
This minimal example demonstrates the lifecycle of an `rclpy` node: initialization, creation, spinning (which allows callbacks to be processed), destruction, and shutdown.

## Publishing Commands for Robot Control

To control a robot, you typically send commands to specific topics that its controllers subscribe to. Common message types for robot control include `geometry_msgs/msg/Twist` for velocity commands (linear and angular) and `sensor_msgs/msg/JointState` or custom messages for direct joint position/velocity/effort commands.

For humanoid robots, you often publish messages to a topic that a joint trajectory controller subscribes to, specifying the desired positions for various joints (e.g., arm joints, leg joints).

### Python Script to Publish Joint Commands

Here's an example of an `rclpy` node that publishes a simple joint command. For this example, we'll assume a topic named `/joint_commands` expects `std_msgs/msg/Float64` to control a single joint. In a real humanoid, you'd use a more complex message type like `trajectory_msgs/msg/JointTrajectory`.

```python
# T020: Placeholder for joint command publisher script
import rclpy
from rclpy.node import Node
from std_msgs.msg import Float64 # For a simple single joint command

class JointCommandPublisher(Node):

    def __init__(self):
        super().__init__('joint_command_publisher')
        self.publisher_ = self.create_publisher(Float64, '/joint_commands', 10)
        self.timer_period = 1.0  # seconds
        self.timer = self.create_timer(self.timer_period, self.timer_callback)
        self.current_position = 0.0
        self.target_position = 1.0
        self.moving_forward = True
        self.get_logger().info('Joint Command Publisher ready.')

    def timer_callback(self):
        msg = Float64()
        if self.moving_forward:
            self.current_position += 0.1
            if self.current_position >= self.target_position:
                self.moving_forward = False
        else:
            self.current_position -= 0.1
            if self.current_position <= 0.0:
                self.moving_forward = True
        
        msg.data = self.current_position
        self.publisher_.publish(msg)
        self.get_logger().info(f'Publishing joint command: {msg.data}')

def main(args=None):
    rclpy.init(args=args)
    node = JointCommandPublisher()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```
This script demonstrates the basic structure for sending continuous commands to a joint. In a real system, you would integrate this with higher-level planning or sensor feedback.
