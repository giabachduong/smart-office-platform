
# Smart Office — Domain Model

**Version:** 0.1

## 1. Overview

The initial domain model consists of four core entities:

- User
- Resource
- Booking
- Amenity

## 2. Entities

### 2.1 User

Represents an employee or administrator.

| Attribute | Type | Description |
|---|---|---|
| id | Long | Unique identifier |
| name | String | Full name |
| email | String | Login email |
| passwordHash | String | Hashed password |
| role | UserRole | EMPLOYEE or ADMIN |
| active | Boolean | Account status |

### 2.2 Resource

Represents a bookable workspace.

| Attribute | Type | Description |
|---|---|---|
| id | Long | Unique identifier |
| name | String | Resource name |
| type | ResourceType | Resource category |
| capacity | Integer | Maximum capacity |
| location | String | Physical location |
| active | Boolean | Resource status |

Initial resource types:
- MEETING_ROOM
- PHONE_BOOTH

### 2.3 Booking

Represents a reservation made by a user.

| Attribute | Type | Description |
|---|---|---|
| id | Long | Unique identifier |
| user | User | Booking owner |
| resource | Resource | Reserved resource |
| startTime | LocalDateTime | Start time |
| endTime | LocalDateTime | End time |
| status | BookingStatus | Booking state |
| createdAt | LocalDateTime | Creation timestamp |
| cancelledAt | LocalDateTime | Cancellation timestamp |

Initial booking statuses:
- CONFIRMED
- CANCELLED

### 2.4 Amenity

Represents an available resource feature.

| Attribute | Type | Description |
|---|---|---|
| id | Long | Unique identifier |
| name | String | Amenity name |
| description | String | Description |

## 3. Relationships

- One User can have many Bookings.
- One Resource can have many Bookings.
- One Resource can have many Amenities.
- One Amenity can belong to many Resources.

## 4. Design Decisions

1. Meeting rooms and phone booths share the Resource entity.
2. Booking records are retained after cancellation.
3. Booking ownership is represented by a relationship to User.
4. Resource availability and booking conflicts are managed by the backend.
5. The initial system uses a modular monolith architecture.

## 5. Future Extensions

- DESK resource type.
- Additional booking statuses.
- Resource-specific booking policies.
- Booking audit history.
