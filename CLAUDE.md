# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This repository contains planning and reference documentation for **LemkinAI**, an open-source AI and ML initiative that provides specialized agents and tools for human rights investigations, international criminal justice, and public interest legal work.

**Mission**: Turn messy, high-volume evidence into court-ready insight for human rights and legal cases while maintaining strict evidentiary standards.

## Repository Purpose

This is a **documentation and planning repository** containing:

1. **Agent specifications** for 44+ specialized AI agents across investigative domains
2. **Claude Agent SDK reference documentation** for implementation guidance
3. **Project overview and principles** defining LemkinAI's approach

This repository does NOT contain implementation code - it contains specifications and reference materials for building LemkinAI agents.

## Repository Structure

- **`Agents.md`** (260 lines): Specifications for 44+ domain-specific AI agents organized into investigative areas
- **`LemkinAI_overview.md`** (100 lines): Project mission, principles, capabilities, and differentiation
- **`claude-agent-sdk-developer-guide.md`** (3,100+ lines): Complete reference documentation for the Claude Agent SDK (Python and TypeScript)

## Key Content Areas

### Agents.md - Investigative Agent Specifications

44+ specialized agents organized into domains:

**Domain 1: Investigative Research & Intelligence**
- OSINT Synthesis, Satellite Imagery Analysis, Social Media Evidence Harvesting, Historical Context Research, Legal Framework Advisors

**Domain 2: Document Processing & Analysis**
- Multi-Format Document Parsing, Comparative Document Analysis, Medical/Forensic Record Analysis, Evidence Gap Identification

**Specialized Crime-Specific Analysts**
- Siege & Starvation Warfare, Torture & Ill-Treatment, Genocide Intent, Enforced Disappearance, Forensic Analysis, Digital Forensics, Ballistics, Military Structure & Tactics

Each agent specification includes:
- **Purpose**: What the agent does
- **Capabilities**: Specific functions and outputs
- **Claude Features**: Which Claude API features enable the agent (vision, extended context, web search, etc.)

### LemkinAI_overview.md - Project Principles

**Core Principles**:
- Accuracy over novelty
- Human-in-the-loop by default
- Verifiability, auditability, chain-of-custody
- Open models, open methods, repeatable pipelines

**Key Capabilities**:
- Ingest and preparation (OCR, media processing, normalization)
- Language and text analysis (NER, source verification, multilingual)
- Vision and geospatial (object detection, change detection)
- Reasoning and case construction (timeline assembly, gap-finding)
- Protection and compliance (redaction, audit logs, integrity checks)

### claude-agent-sdk-developer-guide.md - Implementation Reference

Comprehensive technical documentation covering:
- Installation & setup (Python/TypeScript SDKs)
- Core concepts (system prompts, permissions, tools)
- API reference for both SDKs
- Model Context Protocol (MCP) integration
- Permissions, security, hooks system
- Session management and subagents
- Best practices and production patterns
- Examples and troubleshooting

## Working with This Repository

### Editing Agent Specifications (Agents.md)

When adding or modifying agent specifications:

- Follow the established format: Purpose → Capabilities (bulleted) → Claude Features
- Organize agents by investigative domain
- Focus on **what the agent does** and **what outputs it produces**
- Specify which Claude API features enable each capability (vision, extended context, web search, code interpreter, etc.)
- Agents should be practical and implementable with existing Claude API capabilities

### Editing Project Documentation (LemkinAI_overview.md)

- Maintain focus on the value proposition for human rights investigators and legal professionals
- Emphasize the balance between AI acceleration and evidentiary rigor
- Keep principles clear and actionable
- Describe capabilities in terms of investigative workflows, not generic AI features

### Using the SDK Documentation

The `claude-agent-sdk-developer-guide.md` is reference material for implementing LemkinAI agents. When planning implementations:

- Reference the **Permissions & Security** section for agent safety patterns
- Use the **Hooks System** for audit logging and chain-of-custody requirements
- Apply **Best Practices** patterns for production deployment
- Consult **Examples & Use Cases** for similar agent architectures

## Important Context

### Evidentiary Standards

LemkinAI agents must meet strict legal evidentiary requirements:
- **Chain of custody**: Audit trails for all evidence processing
- **Verifiability**: All analysis must be reproducible and explainable
- **Human review**: High-stakes decisions require human oversight gates
- **Source provenance**: Track evidence origins through entire pipeline

### Target Users

Professionals in high-pressure legal environments:
- Public defenders handling high-volume cases
- Civil rights lawyers building systemic claims
- International prosecutors at tribunals (ICC, hybrid courts)
- Human rights investigators documenting atrocities

### Technical Approach

All agents leverage the **Pure Claude Stack**:
- Claude Sonnet 4.5 for core reasoning
- Extended Context (200K tokens) for comprehensive analysis
- Vision API for image/PDF processing
- Artifacts for structured outputs (reports, memos)
- Code Interpreter for data analysis
- Web Search for real-time information

### Implementation Status

This repository contains **specifications and planning materials only**. Actual agent implementations would be built using:
- Claude Agent SDK (Python or TypeScript)
- Model Context Protocol (MCP) for tool integrations
- Custom tools for evidence processing, forensics, legal analysis

## No Build/Test Commands

This is a pure documentation repository with no build process, test suite, or deployment pipeline. Files are meant to be read, edited, and used as reference for building actual agent implementations elsewhere.
