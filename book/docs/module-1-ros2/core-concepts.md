---
id: module-1-ros2-core-concepts
title: Module 1 - Core Concepts
sidebar_label: Core Concepts
---

# Module 1: ROS 2 Core Concepts

This section covers the fundamental concepts of ROS 2 that form the foundation for all robotic applications. Understanding these concepts is essential for building robust and maintainable robotic systems.

## Nodes

Nodes are the fundamental building blocks of a ROS 2 system. Each node is a process that performs a specific computation and communicates with other nodes through topics, services, or actions.

- **Definition**: A process that performs computation in a ROS 2 system
- **Purpose**: Encapsulate specific functionality in a modular way
- **Best Practices**: Keep nodes focused on a single responsibility

## Topics and Publishers/Subscribers

Topics enable asynchronous communication between nodes through a publish-subscribe pattern.

- **Publisher**: Sends messages to a topic
- **Subscriber**: Receives messages from a topic
- **Message Types**: Defined using `.msg` files with standardized formats
- **Quality of Service (QoS)**: Configurable reliability and durability settings

## Services

Services provide synchronous request-response communication between nodes.

- **Service Definition**: Defined using `.srv` files with request and response structures
- **Client**: Sends a request and waits for a response
- **Server**: Receives requests and sends responses
- **Use Cases**: Configuration, triggering actions, synchronous data retrieval

## Actions

Actions handle long-running tasks with feedback and goal management.

- **Goal**: Request to start a long-running task
- **Feedback**: Continuous updates on task progress
- **Result**: Final outcome of the completed task
- **Cancelation**: Ability to cancel running tasks
- **Use Cases**: Navigation, manipulation, calibration tasks

## Parameters

Parameters allow runtime configuration of nodes.

- **Dynamic Configuration**: Change node behavior without restarting
- **Parameter Types**: String, integer, float, boolean, lists
- **Parameter Server**: Centralized parameter management
- **Node Parameters**: Each node can declare its own parameters

## Launch Files

Launch files define and execute complex systems with multiple nodes.

- **Composition**: Define which nodes to run and their configurations
- **Lifecycle Management**: Control node startup order and dependencies
- **Arguments**: Parameterize launch files for different scenarios
- **YAML Format**: Human-readable configuration format