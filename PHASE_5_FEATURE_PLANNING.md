# Phase 5: Feature Planning — Mealiva Application

## 1. Overview
This phase outlines the core features of **Mealiva**, translating user needs and target personas into concrete application capabilities.

---

## 2. Main Features

### 2.1 User Registration & Onboarding
- **Account Creation:** Register using email/password or social sign-in.
- **Role Selection:** Choose primary role(s) during onboarding (Food Donor, Food Receiver, or both).
- **Profile Setup:** Add display name, neighborhood/location, dietary preferences, and allergen alerts.

### 2.2 User Login & Authentication
- **Secure Login:** Email/password authentication with password reset support.
- **Session Management:** Persistent login tokens and secure logout.
- **Profile & Privacy Controls:** Update personal details, notification preferences, and address visibility settings.

### 2.3 Meal Posting (For Food Donors)
- **Create Meal Listing:** Post meal title, description, portion count, photos, and preparation time.
- **Dietary & Allergen Tags:** Tag meals (e.g., Vegetarian, Vegan, Halal, Gluten-Free, Nut-Free) and list key ingredients.
- **Pickup Window & Expiry:** Set available pickup times and automatic expiration deadlines.
- **Manage Listings:** Edit, pause, or delete active meal posts and view remaining portions.

### 2.4 Meal Discovery (For Food Receivers)
- **Browse & Search:** View available nearby meals in a list or map view, and search by keyword.
- **Smart Filters:** Filter by distance, dietary tags, allergen-free options, and pickup availability.
- **Meal Detail View:** Inspect full meal descriptions, photos, donor ratings, and approximate pickup area.

### 2.5 Request & Pickup Management
- **Send Meal Request:** Receivers request 1 or more portions with an optional pickup note/ETA.
- **Approve / Decline Requests:** Donors review incoming requests and accept or decline them.
- **Status Tracking:** Real-time status updates (`Pending`, `Accepted`, `Picked Up`, `Cancelled`, `Expired`) with automatic portion deduction.

### 2.6 Trust, Safety & Notifications
- **Ratings & Reviews:** Post-pickup feedback to build community trust.
- **Real-Time Notifications:** Alerts for new requests, request approvals, and upcoming pickup reminders.
- **Reporting & Moderation:** Flag inappropriate or unsafe listings for review.
