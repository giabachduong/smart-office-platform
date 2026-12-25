# Smart Office Platform — Requirements Specification

**Document version:** 0.1  
**Project status:** Initial requirements  
**Product type:** Internal workspace booking platform

## 1. Project Overview

Smart Office is an internal workspace booking platform designed to help company employees discover, reserve, and manage shared office resources.

The initial version supports meeting rooms and phone booths. Employees can check resource availability and create bookings without requiring administrative approval.

The system will also provide administrative functionality for managing workspace resources and users.

An AI-powered booking assistant is planned as a future feature.

## 2. Project Scope

### 2.1 In Scope

- Single-company internal platform.
- Employee and administrator accounts.
- Meeting room management.
- Phone booth management.
- Resource availability search.
- Booking creation and cancellation.
- Booking modification.
- Booking conflict prevention.
- Role-based authorization.
- Administrative resource management.

### 2.2 Out of Scope for MVP

- Multi-tenant SaaS functionality.
- External company accounts.
- Payment processing.
- Automatic booking approval workflows.
- Mobile applications.
- AI-powered booking assistant (planned for a later phase).

## 3. User Roles

### 3.1 Employee

An employee can:

- Authenticate and access the platform.
- View available workspace resources.
- Search for resources based on requirements.
- Check availability for a selected time interval.
- Create a booking.
- View their own bookings.
- Modify or cancel their own bookings.

### 3.2 Administrator

An administrator can:

- Perform employee-level actions.
- Create, update, and deactivate workspace resources.
- View and manage user accounts.
- View bookings across the organization.
- Manage resource information and amenities.

### 3.3 AI Booking Assistant (Future)

The AI assistant will interpret natural-language requests and recommend suitable resources.

It will not independently authorize or confirm bookings. All booking operations must pass through the backend's business rules and authorization checks.

## 4. Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| FR-01 | Users can authenticate. | Must |
| FR-02 | The system supports Employee and Admin roles. | Must |
| FR-03 | Employees can view workspace resources. | Must |
| FR-04 | Employees can search resources by type and capacity. | Must |
| FR-05 | Employees can check resource availability. | Must |
| FR-06 | Employees can create bookings. | Must |
| FR-07 | The system prevents overlapping bookings for the same resource. | Must |
| FR-08 | Employees can view their own bookings. | Must |
| FR-09 | Employees can cancel their own bookings. | Must |
| FR-10 | Employees can modify their own bookings. | Should |
| FR-11 | Administrators can create and update resources. | Must |
| FR-12 | Administrators can deactivate resources. | Must |
| FR-13 | Administrators can manage user accounts. | Should |
| FR-14 | The system provides an AI booking assistant. | Future |

## 5. Business Rules

### BR-01: Booking Availability

A resource cannot have two active bookings with overlapping time intervals.

### BR-02: Instant Confirmation

A valid booking is confirmed immediately without administrator approval.

### BR-03: Booking Ownership

Employees can modify or cancel only their own bookings.

Administrators have broader management permissions.

### BR-04: Booking Time Validation

- The start time must be earlier than the end time.
- Bookings cannot start in the past.
- All timestamps must be handled consistently across the system.

### BR-05: Resource Status

Only active resources can receive new bookings.

### BR-06: Resource Capacity

The requested number of participants must not exceed the resource capacity.

### BR-07: Booking Conflict

Two bookings overlap when:

`newStart < existingEnd AND newEnd > existingStart`

Bookings that meet exactly at their boundary are allowed. For example, 10:00–11:00 and 11:00–12:00 do not overlap.

### BR-08: Booking Duration

- Meeting room bookings must be at least 15 minutes.
- Meeting room bookings cannot exceed 4 hours.
- Phone booth bookings cannot exceed 1 hour.
- Duration limits must be validated by the backend.

### BR-09: Booking Ownership

Employees can only create bookings for themselves in the MVP.

### BR-10: Cancellation Policy

- Employees can cancel their own bookings at least 1 hour before the booking start time.
- Cancellation is not allowed when less than 1 hour remains.
- Cancellation is allowed when exactly 1 hour remains.
- Administrators can manage bookings according to their administrative permissions.


## 6. Non-functional Requirements

### NFR-01: Security

- Passwords must not be stored in plaintext.
- Protected operations require authentication.
- Authorization must be enforced by the backend.
- Sensitive credentials must not be committed to Git.

### NFR-02: Reliability

- Concurrent booking requests must not create overlapping confirmed bookings.
- Booking operations must preserve database consistency.
- Failed booking operations must not leave partially created records.

### NFR-03: Maintainability

- The backend should follow a modular architecture.
- Business logic should be separated from API and persistence concerns.
- Code should follow consistent naming and formatting conventions.

### NFR-04: Testability

- Core business logic must have automated tests.
- Booking conflict prevention must be tested.
- Important API operations must have integration tests.

### NFR-05: Performance

The system should provide responsive resource searches and booking operations under normal expected usage. Quantitative performance targets will be defined later.

## 7. Initial Technology Stack

| Component | Technology |
|---|---|
| Backend | Java, Spring Boot |
| Frontend | React, TypeScript |
| Database | PostgreSQL |
| ORM | Spring Data JPA |
| Backend Testing | JUnit, Mockito |
| API Documentation | OpenAPI / Swagger |
| Version Control | Git, GitHub |
| Containerization | Docker |
| CI/CD | GitHub Actions |
| AI Integration | LLM API (future) |

## 8. Architecture Direction

The initial backend will follow a Modular Monolith architecture.

The system will separate responsibilities into modules such as:

- User Management
- Resource Management
- Booking Management
- Authentication and Authorization
- AI Integration (future)

PostgreSQL will serve as the source of truth for resource availability and booking records.

## 9. Future Development

Potential future improvements include:

- AI-powered natural-language booking.
- Email notifications.
- Calendar integration.
- Booking analytics.
- Resource utilization reports.
- More advanced availability and scheduling rules.

## 10. Open Questions

The following details require further decisions before implementation:

- Whether resources have opening hours.
- Whether phone booths have different booking duration limits.
- What happens to future bookings when an administrator deactivates a resource.

These rules will be refined before implementing the booking engine.