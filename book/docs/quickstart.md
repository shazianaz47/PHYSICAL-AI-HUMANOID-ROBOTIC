---
id: quickstart
title: Quickstart Guide - Physical AI & Humanoid Robotics Textbook
sidebar_label: Quickstart Guide
---

# Quickstart Guide: Physical AI & Humanoid Robotics Textbook

## Overview
This guide provides a rapid introduction to the Physical AI & Humanoid Robotics textbook project, enabling contributors to quickly understand the structure and begin working with the content.

## Prerequisites
- Git for version control
- Node.js 18+ for Docusaurus development
- Basic understanding of Markdown syntax
- Familiarity with robotics concepts (helpful but not required)

## Setup Instructions

### 1. Clone the Repository
```bash
git clone <repository-url>
cd <repository-name>
```

### 2. Install Dependencies
```bash
cd docs  # Navigate to the Docusaurus directory
npm install
```

### 3. Start Local Development Server
```bash
npm start
```
This command starts a local development server and opens the textbook in your browser. Most changes are reflected live without restarting the server.

## Textbook Structure

### Content Organization
The textbook is organized into 4 main modules:
1. **Module 1**: ROS 2 as the robotic nervous system
2. **Module 2**: Digital twins using Gazebo and Unity
3. **Module 3**: AI robot brain with NVIDIA Isaac
4. **Module 4**: Vision-Language-Action systems

Each module follows the structure:
- Overview
- Core concepts
- System architecture
- Applied examples
- 3-4 individual chapters

### Content Creation Workflow
1. Create new content in the appropriate module directory
2. Follow the theory → architecture → application structure for each chapter
3. Use consistent terminology aligned with ROS 2, NVIDIA Isaac, Gazebo, and VLA ecosystems
4. Include proper citations to meet the 40% primary sources requirement
5. Validate technical accuracy against official documentation

## Key Files and Directories

### Docusaurus Configuration
- `docusaurus.config.js`: Main configuration file
- `sidebar.js`: Navigation structure
- `src/css/custom.css`: Custom styling (blue & black theme)

### Content Directories
- `docs/intro/`: Introduction and prerequisites
- `docs/module-1-ros2/`: ROS 2 module content
- `docs/module-2-simulation/`: Simulation module content
- `docs/module-3-ai-brain/`: AI systems module content
- `docs/module-4-vla/`: Vision-Language-Action module content
- `docs/capstone/`: Capstone project content
- `docs/reference/`: Glossary, resources, and FAQ

## Building and Deployment

### Local Build
```bash
npm run build
```
This command generates a static website in the `build` directory.

### Deployment to GitHub Pages
The textbook is configured for deployment to GitHub Pages. After pushing changes to the main branch, the site will automatically be built and deployed.

## Content Guidelines

### Writing Style
- Write for advanced AI students, robotics engineers, and Physical AI practitioners
- Use clear, technical language appropriate for the target audience
- Maintain consistency in terminology across all modules
- Follow the theory → architecture → application progression

### Technical Requirements
- All claims must be verifiable through official documentation or peer-reviewed sources
- Minimum 40% of references must be primary/official sources
- All architectural descriptions must be technically feasible
- Examples must use realistic, industry-aligned scenarios

### Quality Standards
- Each module must clearly map to learning outcomes
- Content must build toward the complete autonomous humanoid capstone
- System architectures must be consistent across modules
- All content must align with the project constitution

## Validation and Review Process

### Content Review Checklist
- [ ] Technical accuracy verified against official documentation
- [ ] Terminology consistent with ROS 2, NVIDIA Isaac, Gazebo, and VLA ecosystems
- [ ] Theory → architecture → application progression maintained
- [ ] Minimum 40% primary sources requirement met
- [ ] Learning outcomes clearly defined and achievable
- [ ] Content appropriate for advanced learners

### Building and Testing
Before submitting changes:
1. Run `npm run build` to ensure the site builds without errors
2. Review content in the development server for formatting issues
3. Verify all links work correctly
4. Confirm navigation structure is logical and accessible

## Getting Help
- For technical issues with Docusaurus: Consult the official Docusaurus documentation
- For content questions: Refer to the project constitution and specification documents
- For architectural decisions: Review the implementation plan and research documents