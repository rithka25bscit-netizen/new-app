# Phase 11: Database Design — Mealiva Application

## 1. Overview
This document defines the relational database schema for **Mealiva** (PostgreSQL) to store user details, meal listings, sharing requests, and community reviews.

---

## 2. Entity-Relationship Diagram
```mermaid
erDiagram
    USERS ||--o{ MEALS : "posts (donor_id)"
    USERS ||--o{ MEAL_REQUESTS : "requests (receiver_id)"
    MEALS ||--o{ MEAL_REQUESTS : "receives (meal_id)"
    USERS ||--o{ REVIEWS : "writes (reviewer_id)"
    MEALS ||--o{ REVIEWS : "rated_on (meal_id)"

    USERS {
        uuid id PK
        string name
        string email UK
        string password_hash
        string role
        string location
        text[] dietary_preferences
        timestamp created_at
    }

    MEALS {
        uuid id PK
        uuid donor_id FK
        string title
        text description
        int portions_available
        string[] dietary_tags
        string[] allergens
        string pickup_window
        string approximate_location
        string exact_address
        string photo_url
        string status
        timestamp expires_at
        timestamp created_at
    }

    MEAL_REQUESTS {
        uuid id PK
        uuid meal_id FK
        uuid receiver_id FK
        int portions_requested
        string note
        string status
        timestamp created_at
        timestamp updated_at
    }

    REVIEWS {
        uuid id PK
        uuid meal_id FK
        uuid reviewer_id FK
        uuid donor_id FK
        int rating
        text comment
        timestamp created_at
    }
```

---

## 3. Table Definitions

### 3.1 `users`
Stores registered community members (donors, receivers, or both).
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PRIMARY KEY` | Unique user identifier |
| `name` | `VARCHAR(100)` | `NOT NULL` | Display name |
| `email` | `VARCHAR(255)` | `UNIQUE, NOT NULL` | Login email |
| `password_hash` | `TEXT` | `NOT NULL` | Hashed password |
| `role` | `VARCHAR(20)` | `NOT NULL` | `donor`, `receiver`, or `both` |
| `location` | `VARCHAR(120)` | | Neighborhood / city |
| `dietary_preferences` | `TEXT[]` | | e.g., `['Vegetarian', 'Nut-Free']` |
| `created_at` | `TIMESTAMP` | `DEFAULT NOW()` | Account creation time |

### 3.2 `meals`
Stores meal listings posted by donors.
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PRIMARY KEY` | Unique meal identifier |
| `donor_id` | `UUID` | `REFERENCES users(id)` | Meal provider |
| `title` | `VARCHAR(150)` | `NOT NULL` | Meal title |
| `description` | `TEXT` | | Ingredients & details |
| `portions_available` | `INT` | `NOT NULL, CHECK >= 0` | Remaining portions |
| `dietary_tags` | `TEXT[]` | | e.g., `['Vegan', 'Halal']` |
| `allergens` | `TEXT[]` | | e.g., `['Dairy', 'Gluten']` |
| `pickup_window` | `VARCHAR(100)` | `NOT NULL` | Pickup time range |
| `approximate_location` | `VARCHAR(120)` | `NOT NULL` | Public neighborhood |
| `exact_address` | `TEXT` | `NOT NULL` | Shared only after acceptance |
| `photo_url` | `TEXT` | | Hosted meal image URL |
| `status` | `VARCHAR(20)` | `DEFAULT 'available'` | `available`, `claimed`, `expired` |
| `expires_at` | `TIMESTAMP` | `NOT NULL` | Listing expiration time |
| `created_at` | `TIMESTAMP` | `DEFAULT NOW()` | Post creation time |

### 3.3 `meal_requests`
Tracks sharing requests from receivers to donors.
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PRIMARY KEY` | Unique request identifier |
| `meal_id` | `UUID` | `REFERENCES meals(id)` | Requested meal |
| `receiver_id` | `UUID` | `REFERENCES users(id)` | Requesting user |
| `portions_requested` | `INT` | `NOT NULL, CHECK > 0` | Number of portions |
| `note` | `TEXT` | | Optional pickup ETA/note |
| `status` | `VARCHAR(20)` | `DEFAULT 'pending'` | `pending`, `accepted`, `declined`, `picked_up`, `cancelled` |
| `created_at` | `TIMESTAMP` | `DEFAULT NOW()` | Request time |
| `updated_at` | `TIMESTAMP` | `DEFAULT NOW()` | Last status update |

### 3.4 `reviews`
Stores post-pickup ratings and feedback.
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PRIMARY KEY` | Unique review identifier |
| `meal_id` | `UUID` | `REFERENCES meals(id)` | Reviewed meal |
| `reviewer_id` | `UUID` | `REFERENCES users(id)` | User leaving review |
| `donor_id` | `UUID` | `REFERENCES users(id)` | Donor being rated |
| `rating` | `INT` | `CHECK (rating BETWEEN 1 AND 5)` | 1–5 star rating |
| `comment` | `TEXT` | | Optional feedback |
| `created_at` | `TIMESTAMP` | `DEFAULT NOW()` | Review time |
