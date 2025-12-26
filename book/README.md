# Physical AI & Humanoid Robotics — Spec-Driven Textbook

This is a comprehensive textbook on Physical AI & Humanoid Robotics, teaching embodied intelligence through designing, simulating, and deploying humanoid robots using ROS 2, Gazebo/Unity, NVIDIA Isaac, and Vision-Language-Action systems.

## Ready-to-Run Commands

### 1. Install Dependencies
```bash
cd book
npm install
```

### 2. Start Development Server
```bash
npm start
```
This will start the Docusaurus development server and open the textbook in your browser at `http://localhost:3000`.

### 3. Build Static Site
```bash
npm run build
```
This creates a static website in the `build` directory that can be deployed to any web server or GitHub Pages.

### 4. Serve Built Site Locally
```bash
npm run serve
```
This serves the built site locally to preview the production build.

## Browser URL
- Local development: `http://localhost:3000`
- The textbook will be accessible at the above URL once you run `npm start`

## Conversion Summary

### Total Markdown Files Converted
- 11 Spec-Kit markdown files from `specs/001-physical-ai-textbook/`:
  - spec.md → docs/spec.md
  - plan.md → docs/plan.md
  - data-model.md → docs/data-model.md
  - quickstart.md → docs/quickstart.md
  - research.md → docs/research.md
  - tasks.md → docs/tasks.md
  - contracts/textbook-content-contract.md → docs/textbook-content-contract.md
  - checklists/requirements.md → docs/requirements.md

### Additional Files Created
- 13 new documentation files created for textbook structure:
  - docs/intro/index.md
  - docs/intro/learning-outcomes.md
  - docs/intro/prerequisites.md
  - docs/module-1-ros2/index.md, overview.md, core-concepts.md, system-architecture.md, applied-examples.md, chapter-1-1.md
  - docs/module-2-simulation/index.md
  - docs/module-3-ai-brain/index.md
  - docs/module-4-vla/index.md
  - docs/capstone/index.md
  - docs/reference/glossary.md, resources.md, faq.md

### Location of Docusaurus Docs
- All documentation is located in the `book/docs/` directory
- Organized by modules with clear navigation structure
- Each file includes proper Docusaurus front-matter with id, title, and sidebar_label

### Features
- Complete textbook structure with 4 modules (ROS 2, Simulation, AI Brain, VLA Systems)
- Theory → Architecture → Application progression in each chapter
- Learning outcomes and prerequisites clearly defined
- Glossary, resources, and FAQ for comprehensive learning
- Responsive design and search functionality
- GitHub Pages ready configuration

The textbook is now ready to run locally without additional edits. Simply follow the "Ready-to-Run Commands" above to start exploring the Physical AI & Humanoid Robotics textbook.
