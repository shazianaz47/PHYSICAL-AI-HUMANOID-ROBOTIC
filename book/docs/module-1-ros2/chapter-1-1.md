---
id: module-1-ros2-chapter-1-1
title: Module 1 - Chapter 1.1 - Introduction to ROS 2 Nodes
sidebar_label: Chapter 1.1 - ROS 2 Nodes
---

# Module 1 - Chapter 1.1: Introduction to ROS 2 Nodes

This chapter introduces ROS 2 nodes, the fundamental building blocks of any robotic system. We'll explore the theory behind nodes, their architectural patterns, and practical applications.

## Theory: Understanding ROS 2 Nodes

### What is a Node?

A node is a process that performs computation in a ROS 2 system. It's the basic unit of execution that encapsulates specific functionality within a robotic application. Nodes communicate with each other through topics, services, and actions.

### Node Characteristics

- **Process-based**: Each node runs as a separate process
- **Communication Hub**: Serves as a central point for ROS communication
- **Modular**: Encapsulates specific functionality to promote reusability
- **Configurable**: Can be parameterized for different use cases

### Node Lifecycle

ROS 2 nodes follow a well-defined lifecycle that includes:
1. **Unconfigured**: Node is created but not yet configured
2. **Inactive**: Node is configured but not yet active
3. **Active**: Node is fully operational
4. **Finalized**: Node is shutting down

## Architecture: Node Design Patterns

### Single Responsibility Pattern

Each node should focus on a specific function to ensure maintainability and testability. This pattern promotes:

- **Maintainability**: Changes to one function don't affect others
- **Testability**: Individual functions can be tested in isolation
- **Reusability**: Well-defined nodes can be reused in different systems

### Component-Based Architecture

For nodes that share resources or need to reduce overhead, components can be used within a single process:

- **Resource Sharing**: Components can share memory and other resources
- **Reduced Overhead**: Less process management overhead
- **Tight Coupling**: Components are closely related and managed together

### Node Composition

Nodes can be composed in various ways:

- **Standalone**: Each node runs in its own process
- **Component**: Multiple nodes run in the same process
- **Lifecycle**: Nodes with explicit state management

## Application: Creating Your First ROS 2 Node

Let's create a simple ROS 2 node that demonstrates the basic structure:

```python
# my_first_node.py
import rclpy
from rclpy.node import Node

class MyFirstNode(Node):
    def __init__(self):
        # Initialize the node with a name
        super().__init__('my_first_node')

        # Log a message to indicate the node is running
        self.get_logger().info('My First Node has been started')

def main(args=None):
    # Initialize ROS communications
    rclpy.init(args=args)

    # Create the node
    my_first_node = MyFirstNode()

    # Keep the node running until interrupted
    rclpy.spin(my_first_node)

    # Destroy the node explicitly
    my_first_node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

### Running the Node

To run this node:

1. Make sure you have ROS 2 installed (Humble Hawksbill or later recommended)
2. Create a Python package for your node
3. Save the code as `my_first_node.py`
4. Run the node with: `python3 my_first_node.py`

You should see the output: `[INFO] [my_first_node]: My First Node has been started`

### Node with Parameters

Let's extend our node to accept parameters:

```python
import rclpy
from rclpy.node import Node

class ParameterizedNode(Node):
    def __init__(self):
        super().__init__('parameterized_node')

        # Declare parameters with default values
        self.declare_parameter('robot_name', 'turtlebot4')
        self.declare_parameter('operating_mode', 'autonomous')

        # Get parameter values
        robot_name = self.get_parameter('robot_name').value
        operating_mode = self.get_parameter('operating_mode').value

        self.get_logger().info(f'Robot: {robot_name}, Mode: {operating_mode}')

def main(args=None):
    rclpy.init(args=args)
    node = ParameterizedNode()
    rclpy.spin(node)
    node.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

You can run this node with custom parameters:
```bash
ros2 run my_package parameterized_node --ros-args -p robot_name:=humanoid_robot -p operating_mode:=teleoperated
```

## Exercises

1. **Basic Node Creation**: Create a node that publishes your name and a welcome message to the log.

2. **Parameter Practice**: Create a node with at least 3 different parameter types (string, integer, boolean) and log their values.

3. **Node Composition**: Create two simple nodes that work together (e.g., one that generates random numbers and another that logs them).

## Summary

In this chapter, we've learned:
- The fundamental concept of ROS 2 nodes
- How nodes fit into the overall system architecture
- How to create basic nodes with and without parameters
- The importance of the single responsibility pattern

In the next chapter, we'll explore topics and the publish-subscribe communication pattern in detail.