# Phase 2: Requirement Analysis — Mealiva Application

## 1. Overview
This phase analyzes the core user needs for **Mealiva**, focusing on community food sharing, discovering available meals, and managing meal requests between providers (donors/hosts) and seekers (recipients).

---

## 2. User Roles
- **Meal Provider (Donor / Host):** Users who have surplus homemade meals, groceries, or extra portions they want to share with others.
- **Meal Seeker (Recipient):** Users looking for nearby available meals, affordable/free food options, or specific dietary dishes.
- **Administrator / Moderator:** Ensures platform safety, handles reported listings, and monitors community guidelines.

---

## 3. Core User Needs

### 3.1 Sharing Meals
- **Create Meal Listings:** Providers need a simple form to post a meal with title, description, portion count, ingredients/allergens, dietary tags (vegan, halal, gluten-free, etc.), pickup window, and photos.
- **Availability & Expiry:** Meals must have a clear expiration/pickup deadline so outdated listings are automatically hidden or marked unavailable.
- **Location Privacy:** Show approximate neighborhood/distance publicly, revealing the exact pickup address only after a request is accepted.

### 3.2 Finding Food
- **Location-Based Discovery:** Seekers need to browse or search for available meals nearby using distance filters or a map/list view.
- **Search & Filtering:** Filter by dietary preferences, allergens, cuisine type, portion availability, and pickup time.
- **Meal Details & Trust:** View provider ratings/reviews, clear ingredient lists, and pickup instructions before requesting.

### 3.3 Managing Requests
- **Requesting a Meal:** Seekers can send a request for a specific number of portions with an optional note (e.g., pickup ETA).
- **Provider Approval Workflow:** Providers receive notifications and can **Accept** or **Decline** incoming requests.
- **Status Tracking:** Both parties can track request states (`Pending`, `Accepted`, `Picked Up`, `Cancelled`, `Expired`).
- **In-App Coordination:** Simple messaging or status updates for pickup coordination, plus automatic portion count updates when a request is accepted.

---

## 4. Summary of Key System Requirements
| Area | Requirement | Priority |
| :--- | :--- | :--- |
| **Sharing Meals** | Post, edit, and expire meal listings with photos & allergen info | High |
| **Finding Food** | Location-based search, dietary filters, and real-time availability | High |
| **Managing Requests** | Request/accept/decline workflow with live portion tracking | High |
| **Safety & Trust** | Allergen disclosures, user ratings, and privacy-preserving addresses | High |
| **Notifications** | Real-time alerts for new requests, approvals, and pickup reminders | Medium |
