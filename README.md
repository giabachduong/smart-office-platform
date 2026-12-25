
# Smart Office Platform

An intelligent workspace booking platform built with Java, Spring Boot, React, TypeScript, PostgreSQL, and AI.

## Overview

Smart Office is an internal workspace management and booking platform.

Employees can discover available meeting rooms and workspaces, manage their bookings, and receive intelligent room recommendations.

## Planned Features

- User authentication and authorization
- Room and workspace management
- Room search and availability checking
- Booking creation, modification, and cancellation
- Booking conflict prevention
- Administrative management
- AI-powered booking assistant

## Technology Stack

| Component | Technology |
|---|---|
| Backend | Java, Spring Boot |
| Frontend | React, TypeScript |
| Database | PostgreSQL |
| Testing | JUnit, Mockito |
| Containerization | Docker |
| CI/CD | GitHub Actions |
| AI Integration | LLM API |

## Architecture

The project will initially follow a modular monolith architecture.

The backend will own business logic, authorization, booking validation, and data management.

AI will assist users with natural-language requests and recommendations. All booking decisions will remain under backend control.

## Project Status

Currently in the initial setup and requirements design phase.
