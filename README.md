# Business Analysis & System Analysis Test Assignment

## Overview

This repository contains solutions for a technical assignment covering:
- BPMN 2.0 process modeling
- Requirements analysis (User Story + Use Cases)
- REST API design and backend process description

The goal is to demonstrate ability to analyze business processes, formalize requirements, and design system interfaces.

---

# Task 1 — IT Equipment Provisioning Process (BPMN 2.0)

## Description

A BPMN 2.0 AS-IS model was created based on the provided business process describing IT equipment request handling through Service Desk, Supply, Logistics, and Supplier.

## Artifacts
- BPMN diagram (Mermaid + PDF export)
- Identified process gaps and assumptions

## Key Observations / Questions
- No clear ownership of cross-system request lifecycle (System #1 vs System #2)
- Lack of synchronization mechanism between systems
- Undefined reservation logic in inventory system (System #3)
- No exception handling for supplier or logistics delays
- Missing confirmation mechanisms for delivery completion

---

# Task 2 — Marketplace Product Publishing Feature

## Approach

The feature was analyzed from a business and system perspective using:
- User Story definition
- Use Case modeling
- Optional process decomposition

## Deliverables
- User Story specification
- Use Case descriptions with main and alternative flows

---

# Task 3 — User Registration API

## Scope

Design of REST API for user registration triggered by "Register" action in UI, including:
- Endpoint design
- Request/response schema
- Error handling model
- Backend validation and processing logic

## Deliverables
- OpenAPI 3.0 specification
- Backend processing algorithm (step-by-step validation flow)

---

## Notes

This solution focuses on clarity, completeness, and traceability of requirements to system behavior.
