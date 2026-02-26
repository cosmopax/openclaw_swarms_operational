# OpenClaw Swarm Workspace Architecture

## Overview
This workspace is designed as a highly robust, fault-tolerant system via a parallel, synergistic, and cooperative multi-agent execution framework known as PACO (Project Autonomous Coordination). It separates configuration, communication, state management, and the raw application code into distinct layers.

## Directory Structure & Functions
- **Root Directory:** Global state & rules (`RULES.md`, `STATUS.md`, `ROADMAP.md`).
- **`agent_cafe/`:** The Coordination Layer (shared parlours, logs, and knowledge libraries).
- **`.openclaw/`:** Internal framework config (cron, identities).
- **`openclaw-workspace/`:** Specific workspace for the active agent or user (BOOTSTRAP, IDENTITY).
- **`openclaw/`:** The Application codebase.
