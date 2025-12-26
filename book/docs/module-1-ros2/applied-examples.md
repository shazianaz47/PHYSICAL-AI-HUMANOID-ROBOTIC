---
id: module-1-ros2-applied-examples
title: Module 1 - Applied Examples
sidebar_label: Applied Examples
---

# Module 1: ROS 2 Applied Examples

This section provides practical examples that demonstrate the application of ROS 2 concepts in real-world robotic scenarios. These examples build upon the theory and architecture concepts covered earlier.

## Example 1: Simple Publisher-Subscriber System

Let's create a basic publisher-subscriber system that demonstrates topic communication:

```python
# publisher.py
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class MinimalPublisher(Node):
    def __init__(self):
        super().__init__('minimal_publisher')
        self.publisher_ = self.create_publisher(String, 'topic', 10)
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
    minimal_publisher = MinimalPublisher()
    rclpy.spin(minimal_publisher)
    minimal_publisher.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

```python
# subscriber.py
import rclpy
from rclpy.node import Node
from std_msgs.msg import String

class MinimalSubscriber(Node):
    def __init__(self):
        super().__init__('minimal_subscriber')
        self.subscription = self.create_subscription(
            String,
            'topic',
            self.listener_callback,
            10)
        self.subscription  # prevent unused variable warning

    def listener_callback(self, msg):
        self.get_logger().info(f'I heard: "{msg.data}"')

def main(args=None):
    rclpy.init(args=args)
    minimal_subscriber = MinimalSubscriber()
    rclpy.spin(minimal_subscriber)
    minimal_subscriber.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

## Example 2: Service Client-Server Implementation

Here's a practical example of a service for robot configuration:

```python
# server.py
import rclpy
from rclpy.node import Node
from example_interfaces.srv import SetBool

class MinimalService(Node):
    def __init__(self):
        super().__init__('minimal_service')
        self.srv = self.create_service(SetBool, 'set_bool', self.set_bool_callback)

    def set_bool_callback(self, request, response):
        response.success = True
        if request.data:
            response.message = 'Successfully enabled feature'
            self.get_logger().info('Feature enabled')
        else:
            response.message = 'Successfully disabled feature'
            self.get_logger().info('Feature disabled')
        return response

def main(args=None):
    rclpy.init(args=args)
    minimal_service = MinimalService()
    rclpy.spin(minimal_service)
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

## Example 3: Action Server for Robot Navigation

This example shows how to implement an action server for navigation tasks:

```python
import rclpy
from rclpy.action import ActionServer, GoalResponse, CancelResponse
from rclpy.node import Node
from rclpy.callback_groups import ReentrantCallbackGroup
from rclpy.executors import MultiThreadedExecutor

from nav2_msgs.action import NavigateToPose
import time

class NavigateToPoseActionServer(Node):
    def __init__(self):
        super().__init__('navigate_to_pose_action_server')
        self._action_server = ActionServer(
            self,
            NavigateToPose,
            'navigate_to_pose',
            execute_callback=self.execute_callback,
            goal_callback=self.goal_callback,
            cancel_callback=self.cancel_callback,
            callback_group=ReentrantCallbackGroup())

    def goal_callback(self, goal_request):
        self.get_logger().info('Received goal request')
        return GoalResponse.ACCEPT

    def cancel_callback(self, goal_handle):
        self.get_logger().info('Received cancel request')
        return CancelResponse.ACCEPT

    async def execute_callback(self, goal_handle):
        self.get_logger().info('Executing goal...')

        feedback_msg = NavigateToPose.Feedback()

        # Simulate navigation progress
        for i in range(0, 101, 10):
            if goal_handle.is_cancel_requested:
                goal_handle.canceled()
                self.get_logger().info('Goal canceled')
                return NavigateToPose.Result()

            feedback_msg.current_pose = goal_handle.request.pose  # Simplified
            feedback_msg.distance_remaining = 100 - i  # Simplified

            goal_handle.publish_feedback(feedback_msg)
            self.get_logger().info(f'Navigation progress: {i}%')

            time.sleep(1)  # Simulate work

        goal_handle.succeed()
        result = NavigateToPose.Result()
        result.result = True
        self.get_logger().info('Navigation completed successfully')
        return result

def main(args=None):
    rclpy.init(args=args)
    navigate_to_pose_action_server = NavigateToPoseActionServer()

    executor = MultiThreadedExecutor()
    executor.add_node(navigate_to_pose_action_server)

    try:
        executor.spin()
    finally:
        navigate_to_pose_action_server.destroy_node()
        rclpy.shutdown()

if __name__ == '__main__':
    main()
```

## Example 4: Parameter Management

Implementing dynamic parameter configuration:

```python
import rclpy
from rclpy.node import Node
from rclpy.parameter import Parameter

class ParameterExample(Node):
    def __init__(self):
        super().__init__('parameter_example')

        # Declare parameters with default values
        self.declare_parameter('robot_name', 'turtlebot4')
        self.declare_parameter('max_velocity', 0.5)
        self.declare_parameter('safety_distance', 0.3)

        # Access parameter values
        self.robot_name = self.get_parameter('robot_name').value
        self.max_velocity = self.get_parameter('max_velocity').value
        self.safety_distance = self.get_parameter('safety_distance').value

        self.get_logger().info(
            f'Robot: {self.robot_name}, '
            f'Max velocity: {self.max_velocity}, '
            f'Safety distance: {self.safety_distance}'
        )

def main(args=None):
    rclpy.init(args=args)
    parameter_example = ParameterExample()
    rclpy.spin(parameter_example)
    parameter_example.destroy_node()
    rclpy.shutdown()

if __name__ == '__main__':
    main()
```

## Example 5: Launch File for Complex System

A launch file that combines multiple nodes:

```python
# complex_system.launch.py
from launch import LaunchDescription
from launch_ros.actions import Node
from ament_index_python.packages import get_package_share_directory
import os

def generate_launch_description():
    return LaunchDescription([
        Node(
            package='demo_nodes_py',
            executable='talker',
            name='publisher',
            parameters=[
                {'param1': 'value1'},
                {'param2': 42}
            ],
            remappings=[
                ('chatter', 'my_chatter')
            ]
        ),
        Node(
            package='demo_nodes_py',
            executable='listener',
            name='subscriber',
            remappings=[
                ('chatter', 'my_chatter')
            ]
        ),
        Node(
            package='rviz2',
            executable='rviz2',
            name='rviz',
            arguments=['-d', os.path.join(get_package_share_directory('my_robot'), 'rviz', 'config.rviz')]
        )
    ])
```

## Exercise: Create Your Own ROS 2 System

Now it's your turn to implement a simple robotic system using the concepts learned:

1. Create a node that publishes sensor data (e.g., laser scan or camera data)
2. Create a node that processes this sensor data (e.g., obstacle detection)
3. Create a node that makes decisions based on the processed data (e.g., navigation decisions)
4. Use services for configuration changes
5. Use parameters for runtime configuration

Use the examples above as a foundation and adapt them to your specific robotic application.