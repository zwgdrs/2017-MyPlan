# CLAUDE.md — AI Assistant Guide for 2017-MyPlan

## Project Overview

2017-MyPlan is a planning/productivity application repository. This file provides context and conventions for AI assistants working in this codebase.

## Repository Status

This repository is in its initial state. The foundational structure is being established.

## Directory Structure

```
/
├── CLAUDE.md          # AI assistant guide (this file)
└── .git/              # Git version control
```

## Development Workflow

### Branch Naming

- Feature branches: `claude/<description>-<sessionId>`
- Main development happens on feature branches before merging

### Git Conventions

- Write clear, descriptive commit messages
- Keep commits focused on a single logical change
- Push to feature branches; do not push directly to `main` without review

### Getting Started

1. Clone the repository
2. Check out or create your feature branch
3. Make changes and commit
4. Push to your branch and open a pull request

## Code Style & Conventions

*(To be updated as the codebase grows)*

- Prefer clarity over cleverness
- Keep functions small and focused
- Add comments only where the logic is not self-evident

## Testing

*(To be updated when a testing framework is adopted)*

## CI/CD

*(To be updated when CI/CD pipelines are configured)*

## Key Notes for AI Assistants

- Always read existing code before proposing changes
- Do not introduce unnecessary dependencies
- Follow existing patterns and conventions in the codebase
- Keep changes minimal and focused on the task at hand
- When in doubt, ask the user for clarification
