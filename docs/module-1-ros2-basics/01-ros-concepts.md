# ROS 2 Basics: Nodes, Topics, Services, and the Pub/Sub Model

## Introduction

Welcome to Module 1, "The Robotic Nervous System," where we begin our journey into the fascinating world of the Robot Operating System 2 (ROS 2). ROS 2 is not an operating system in the traditional sense, but rather a flexible framework for writing robot software. It provides tools, libraries, and conventions that simplify the task of building complex robot applications across a wide variety of robotic platforms.

In this chapter, we will lay the foundational knowledge for understanding how different parts of a robot application communicate and coordinate their actions. We will explore the core concepts of ROS 2, including:

-   **Nodes**: The fundamental building blocks of a ROS 2 system, representing individual processes.
-   **Topics**: The primary mechanism for asynchronous, one-way data streaming.
-   **Services**: Used for synchronous, request-response communication patterns.

By the end of this chapter, you will have a solid understanding of these communication paradigms and be able to implement simple ROS 2 applications.

## ROS 2 Nodes: The Building Blocks of Robot Applications

In ROS 2, a **Node** is an executable process that performs a specific task. Think of a robot application not as a single, monolithic program, but as a collection of smaller, specialized programs (nodes) that work together. For instance, one node might be responsible for reading data from a LiDAR sensor, another for controlling the robot's motors, and yet another for navigating a map.

Nodes are designed to be modular and loosely coupled. This modularity offers several benefits:

-   **Reusability**: Individual nodes can be reused in different robot projects.
-   **Fault Tolerance**: If one node crashes, the rest of the system can continue to operate (or fail gracefully).
-   **Distribution**: Nodes can run on different machines across a network, allowing for distributed computing.

Each node in a ROS 2 system typically has a unique name, which allows other nodes to identify and interact with it.

## ROS 2 Topics: Asynchronous Data Streaming

**Topics** are the most common way for nodes to exchange data in ROS 2. They implement a *publish/subscribe* (pub/sub) messaging model.

-   A node that *sends* data to a topic is called a **publisher**.
-   A node that *receives* data from a topic is called a **subscriber**.

When a publisher sends a message to a topic, all nodes subscribed to that topic will receive a copy of the message. This communication is asynchronous and one-way: the publisher sends data without waiting for a response, and subscribers process data as it arrives.

Topics are ideal for streaming data that changes frequently, such as sensor readings (LiDAR scans, camera images, IMU data) or robot odometry.

### Hello World Publisher (Python)

Let's create a simple ROS 2 Python node that publishes "Hello World" messages to a topic.

```python
# T009: Placeholder for publisher script
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class HelloWorldPublisher(Node):

    def __init__(self):
        super().__init__('hello_world_publisher')
        self.publisher_ = self.create_publisher(String, 'chatter', 10)
        timer_period = 0.5  # seconds
        self.timer = self.create_timer(timer_period, self.timer_callback)
        self.i = 0

    def timer_callback(self):
        msg = String()
        msg.data = f'Hello World: {self.i}'
        self.publisher_.publish(msg)
        self.get_logger().info(f'Publishing: "{msg.data}"')
        self.i += 1

def main(args=None):
    rclpy.init(args=args)
    node = HelloWorldPublisher()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

### Hello World Subscriber (Python)

And here's a corresponding subscriber node that receives and prints these messages.

```python
# T010: Placeholder for subscriber script
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class HelloWorldSubscriber(Node):

    def __init__(self):
        super().__init__('hello_world_subscriber')
        self.subscription = self.create_subscription(
            String,
            'chatter',
            self.listener_callback,
            10)
        self.subscription  # prevent unused variable warning

    def listener_callback(self, msg):
        self.get_logger().info(f'I heard: "{msg.data}"')

def main(args=None):
    rclpy.init(args=args)
    node = HelloWorldSubscriber()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

## ROS 2 Services: Synchronous Request-Response

While topics are excellent for continuous data streams, sometimes nodes need to perform a specific task and get an immediate result. This is where **services** come in. Services provide a synchronous, request-response communication mechanism.

-   A node that offers a service is called a **service server**.
-   A node that requests the service is called a **service client**.

When a client makes a request to a service server, the client *blocks* (waits) until the server processes the request and sends back a response. This is analogous to a function call in a distributed system.

Services are suitable for tasks like:

-   Triggering an action (e.g., "take a picture," "move arm to pose").
-   Querying for a specific piece of information (e.g., "what is the current robot status?").
-   Performing a computation that returns a single result.

### Add Two Integers Service Server (Python)

Here's a service server that adds two integers.

```python
# T011: Placeholder for service server script
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts # You would define your own srv for this

class AddTwoIntsService(Node):

    def __init__(self):
        super().__init__('add_two_ints_server')
        self.srv = self.create_service(AddTwoInts, 'add_two_ints', self.add_two_ints_callback)
        self.get_logger().info('Add Two Ints Service ready.')

    def add_two_ints_callback(self, request, response):
        response.sum = request.a + request.b
        self.get_logger().info(f'Incoming request: a={request.a}, b={request.b}. Sending response: sum={response.sum}')
        return response

def main(args=None):
    rclpy.init(args=args)
    node = AddTwoIntsService()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

### Add Two Integers Service Client (Python)

And the corresponding client that calls the service.

```python
# T012: Placeholder for service client script
import rclpy
from rclpy.node import Node
from example_interfaces.srv import AddTwoInts # You would define your own srv for this
import sys

class AddTwoIntsClient(Node):

    def __init__(self):
        super().__init__('add_two_ints_client')
        self.client = self.create_client(AddTwoInts, 'add_two_ints')
        while not self.client.wait_for_service(timeout_sec=1.0):
            self.get_logger().info('service not available, waiting again...')
        self.req = AddTwoInts.Request()

    def send_request(self, a, b):
        self.req.a = a
        self.req.b = b
        self.future = self.client.call_async(self.req)

def main(args=None):
    rclpy.init(args=args)
    node = AddTwoIntsClient()
    a = int(sys.argv[1]) if len(sys.argv) > 1 else 1
    b = int(sys.argv[2]) if len(sys.argv) > 2 else 2
    node.send_request(a, b)

    while rclpy.ok():
        rclpy.spin_once(node)
        if node.future.done():
            try:
                response = node.future.result()
            except Exception as e:
                node.get_logger().error(f'Service call failed: {e}')
            else:
                node.get_logger().info(
                    f'Result of add_two_ints: for {node.req.a} + {node.req.b} = {response.sum}')
            break
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```
