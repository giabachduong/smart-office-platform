# Database Design

**Project:** Smart Office --- Intelligent Workspace Booking Platform\
**Status:** Initial design proposal\
**Database:** PostgreSQL

## 1. Design goals

The database must:

-   represent users, workspace resources, bookings, and resource
    amenities;
-   preserve booking history instead of deleting cancelled bookings;
-   prevent two confirmed bookings from overlapping for the same
    resource;
-   store timestamps unambiguously across time zones and daylight-saving
    changes;
-   enforce data-integrity rules even when application code has bugs.

The project is an internal platform for one company. Multi-tenancy is
outside the MVP scope.

## 2. Entity relationship diagram

``` mermaid
erDiagram
    USERS ||--o{ BOOKINGS : creates
    RESOURCES ||--o{ BOOKINGS : receives
    RESOURCES ||--o{ RESOURCE_AMENITIES : has
    AMENITIES ||--o{ RESOURCE_AMENITIES : describes

    USERS {
        BIGINT id PK
        VARCHAR name
        VARCHAR email UK
        VARCHAR password_hash
        VARCHAR role
        BOOLEAN active
        TIMESTAMPTZ created_at
    }

    RESOURCES {
        BIGINT id PK
        VARCHAR name
        VARCHAR type
        INTEGER capacity
        VARCHAR location
        BOOLEAN active
        TIMESTAMPTZ created_at
    }

    BOOKINGS {
        BIGINT id PK
        BIGINT user_id FK
        BIGINT resource_id FK
        TIMESTAMPTZ start_time
        TIMESTAMPTZ end_time
        VARCHAR status
        TIMESTAMPTZ created_at
        TIMESTAMPTZ cancelled_at
    }

    AMENITIES {
        BIGINT id PK
        VARCHAR name UK
        VARCHAR description
    }

    RESOURCE_AMENITIES {
        BIGINT resource_id PK, FK
        BIGINT amenity_id PK, FK
    }
```

## 3. Tables

### 3.1 `users`

Stores employee and administrator accounts.

  -----------------------------------------------------------------------
Column            Type              Constraints       Purpose
  ----------------- ----------------- ----------------- -----------------
`id`              BIGINT            Primary key       Stable user
identifier

`name`            VARCHAR(100)      NOT NULL          Display name

`email`           VARCHAR(255)      NOT NULL, UNIQUE  Login identity

`password_hash`   VARCHAR(255)      NOT NULL          Password hash;
never store a
plaintext
password

`role`            VARCHAR(20)       NOT NULL          `EMPLOYEE` or
`ADMIN`

`active`          BOOLEAN           NOT NULL, default Whether the
TRUE              account is active

`created_at`      TIMESTAMPTZ       NOT NULL          Account creation
time
  -----------------------------------------------------------------------

Email addresses should be normalized (for example, trimmed and
lowercased) by the application before storage so that casing does not
create duplicate login identities.

### 3.2 `resources`

Stores bookable spaces.

  -----------------------------------------------------------------------
Column            Type              Constraints       Purpose
  ----------------- ----------------- ----------------- -----------------
`id`              BIGINT            Primary key       Stable resource
identifier

`name`            VARCHAR(100)      NOT NULL          Resource name

`type`            VARCHAR(30)       NOT NULL          `MEETING_ROOM` or
`PHONE_BOOTH`

`capacity`        INTEGER           NOT NULL, greater Maximum number of
than 0            people

`location`        VARCHAR(255)      NOT NULL          Building, floor,
or area

`active`          BOOLEAN           NOT NULL, default Whether the
TRUE              resource can be
booked

`created_at`      TIMESTAMPTZ       NOT NULL          Resource creation
time
  -----------------------------------------------------------------------

A resource should normally be deactivated rather than deleted if it has
booking history.

### 3.3 `bookings`

Stores booking records, including cancelled bookings.

  -----------------------------------------------------------------------
Column            Type              Constraints       Purpose
  ----------------- ----------------- ----------------- -----------------
`id`              BIGINT            Primary key       Stable booking
identifier

`user_id`         BIGINT            NOT NULL, foreign User who created
key to `users.id` the booking

`resource_id`     BIGINT            NOT NULL, foreign Booked resource
key to            
`resources.id`

`start_time`      TIMESTAMPTZ       NOT NULL          Booking start
instant

`end_time`        TIMESTAMPTZ       NOT NULL          Booking end
instant

`status`          VARCHAR(20)       NOT NULL          `CONFIRMED` or
`CANCELLED`

`created_at`      TIMESTAMPTZ       NOT NULL          Record creation
time

`cancelled_at`    TIMESTAMPTZ       NULL              When the booking
was cancelled
  -----------------------------------------------------------------------

A cancelled booking remains in the table for history and auditability.
It does not block availability.

### 3.4 `amenities`

Stores reusable features such as a monitor, whiteboard, or
video-conferencing equipment.

Column          Type           Constraints        Purpose
  --------------- -------------- ------------------ ---------------------------
`id`            BIGINT         Primary key        Stable amenity identifier
`name`          VARCHAR(100)   NOT NULL, UNIQUE   Amenity name
`description`   VARCHAR(255)   NULL               Optional explanation

### 3.5 `resource_amenities`

Implements the many-to-many relationship between resources and
amenities.

  -----------------------------------------------------------------------
Column            Type              Constraints       Purpose
  ----------------- ----------------- ----------------- -----------------
`resource_id`     BIGINT            Foreign key to    Resource
`resources.id`    reference

`amenity_id`      BIGINT            Foreign key to    Amenity reference
`amenities.id`
  -----------------------------------------------------------------------

The pair (`resource_id`, `amenity_id`) is the composite primary key.
This prevents the same amenity from being assigned to the same resource
more than once.

## 4. Keys and relationships

-   Each table has a primary key that uniquely identifies a row.
-   `bookings.user_id` references `users.id`.
-   `bookings.resource_id` references `resources.id`.
-   `resource_amenities.resource_id` references `resources.id`.
-   `resource_amenities.amenity_id` references `amenities.id`.
-   Foreign keys protect referential integrity: a booking cannot
    reference a user or resource that does not exist.
-   Foreign keys do **not** decide whether a user is authorized to book.
    Authorization is checked by the application.

For the MVP, avoid cascading deletion of users, resources, or bookings.
Deleting a user or resource that has historical bookings could destroy
useful records. Prefer account/resource deactivation and explicit
retention policies.

## 5. Time and interval semantics

Use PostgreSQL `TIMESTAMPTZ` for booking timestamps.

`TIMESTAMPTZ` represents an instant in time. PostgreSQL stores the
instant internally and converts it for display according to the session
time zone. It does not preserve the original time-zone name supplied by
the user.

The application should:

1.  interpret a user's selected office-local time using the office's
    configured time zone;
2.  convert it to an unambiguous instant before persistence;
3.  return or display it in the appropriate local time zone.

In Java, use `Instant` for persisted instants, or `OffsetDateTime` at
API boundaries when an explicit offset is useful. Do not treat
`LocalDateTime` by itself as a globally unambiguous instant.

Bookings use half-open intervals: **`[start_time, end_time)`**. The
start is included and the end is excluded. Therefore, a booking from
10:00 to 11:00 and another from 11:00 to 12:00 do not overlap.

A valid booking must satisfy:

``` text
start_time < end_time
```

## 6. Booking overlap and concurrency

For a new interval `[newStart, newEnd)` and an existing interval
`[existingStart, existingEnd)`, they overlap when:

``` text
newStart < existingEnd
AND
newEnd > existingStart
```

Only `CONFIRMED` bookings block a resource. `CANCELLED` bookings are
retained but ignored for availability.

**Important:** checking availability only in Java is not sufficient. Two
requests could check the same free slot at nearly the same time and both
attempt to create a booking. The database must protect the invariant as
well.

PostgreSQL can enforce this with an exclusion constraint using a
timestamp range and GiST index. The migration below uses the
`btree_gist` extension so that resource IDs can be compared in the same
constraint.

## 7. Initial PostgreSQL DDL

This is a proposed starting migration, not yet an application migration.
Review it before running it against a real database.

``` sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE users (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(20) NOT NULL
        CHECK (role IN ('EMPLOYEE', 'ADMIN')),
    active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE resources (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    type VARCHAR(30) NOT NULL
        CHECK (type IN ('MEETING_ROOM', 'PHONE_BOOTH')),
    capacity INTEGER NOT NULL CHECK (capacity > 0),
    location VARCHAR(255) NOT NULL,
    active BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE bookings (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    user_id BIGINT NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    resource_id BIGINT NOT NULL REFERENCES resources(id) ON DELETE RESTRICT,
    start_time TIMESTAMPTZ NOT NULL,
    end_time TIMESTAMPTZ NOT NULL,
    status VARCHAR(20) NOT NULL
        CHECK (status IN ('CONFIRMED', 'CANCELLED')),
    created_at TIMESTAMPTZ NOT NULL DEFAULT CURRENT_TIMESTAMP,
    cancelled_at TIMESTAMPTZ,
    CONSTRAINT booking_valid_time
        CHECK (start_time < end_time),
    CONSTRAINT booking_cancel_timestamp_consistent
        CHECK (
            (status = 'CANCELLED' AND cancelled_at IS NOT NULL)
            OR
            (status = 'CONFIRMED' AND cancelled_at IS NULL)
        ),
    CONSTRAINT no_overlapping_confirmed_bookings
        EXCLUDE USING GIST (
            resource_id WITH =,
            tstzrange(start_time, end_time, '[)') WITH &&
        )
        WHERE (status = 'CONFIRMED')
);

CREATE TABLE amenities (
    id BIGINT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL UNIQUE,
    description VARCHAR(255)
);

CREATE TABLE resource_amenities (
    resource_id BIGINT NOT NULL
        REFERENCES resources(id) ON DELETE RESTRICT,
    amenity_id BIGINT NOT NULL
        REFERENCES amenities(id) ON DELETE RESTRICT,
    PRIMARY KEY (resource_id, amenity_id)
);

CREATE INDEX idx_bookings_user_id ON bookings(user_id);
CREATE INDEX idx_bookings_resource_time
    ON bookings(resource_id, start_time, end_time);
```

The exclusion constraint prevents overlapping confirmed bookings for the
same resource, including when concurrent transactions attempt to insert
conflicting rows. An application request that violates it must be
handled gracefully (for example, return a conflict response rather than
an internal server error).

The database constraint above does not enforce every business rule. The
application service must still validate account activity, resource
activity, participant capacity, role/ownership permissions, cancellation
timing, and resource-specific duration limits.

## 8. Where each rule belongs

  -----------------------------------------------------------------------
Rule                                Primary enforcement location
  ----------------------------------- -----------------------------------
Referenced user/resource exists     Database foreign key

Unique email and amenity name       Database unique constraint

Valid start and end ordering        Database CHECK constraint

No overlapping confirmed bookings   Database exclusion constraint

Only active resources can be booked Application service

Only active users can create        Application service
bookings

Participant count does not exceed   Application service
capacity

Employee can manage only their own  Application authorization/service
booking

Employee cancellation is allowed    Application service
only at least one hour before start

Meeting room duration: 15 minutes   Application service
to 4 hours

Phone booth maximum duration: 1     Application service
hour

Admin-only resource management      Application authorization/service
-----------------------------------------------------------------------

The service should validate user-facing rules before attempting the
database write. The database remains the final protection against
conflicting confirmed bookings.

## 9. Open decisions

These items are not finalized and should not be silently assumed:

1.  **Office time zone:** Which time zone should the platform use if the
    company has more than one office?
2.  **Booking hours:** Are bookings allowed at any time, or only during
    defined office hours?
3.  **Phone booth minimum duration:** Should it also have a 15-minute
    minimum?
4.  **Resource deactivation:** What should happen to future confirmed
    bookings when an admin deactivates a resource?
5.  **Participants:** Should the MVP store only a participant count, or
    eventually support named invitees?

## 10. Design status

This document defines the initial relational model and the key
booking-integrity strategy. It is a design baseline. The schema may
evolve as the API, validation rules, and implementation are developed.