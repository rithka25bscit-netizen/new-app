# Phase 6: UI/UX Design — Mealiva Application

## 1. Design Vision & Principles
**Mealiva** should feel warm, welcoming, trustworthy, and effortless to use—removing friction from sharing and finding food.
- **Clarity First:** Clean layouts with clear visual hierarchy so users can post or find a meal in under 30 seconds.
- **Trust & Transparency:** Prominent allergen badges, fresh-looking food photography, and clear pickup windows.
- **Mobile-First & Responsive:** Designed for quick on-the-go use on phones, while scaling cleanly to tablets and desktops.
- **Accessibility:** High-contrast text, readable typography, and clear status indicators (never relying on color alone).

---

## 2. Visual Identity & Color Palette
- **Primary Color (Warm Terracotta / Coral):** `#E86A33` — evokes warmth, appetite, and community.
- **Secondary Color (Fresh Sage Green):** `#3A7D44` — represents freshness, sustainability, and zero-waste.
- **Neutral Background:** `#FAF9F6` (Warm Off-White) with `#FFFFFF` cards for clean readability.
- **Text Colors:** `#1F2937` (Charcoal) for primary text, `#6B7280` (Muted Gray) for secondary metadata.
- **Status Colors:**
  - `Available / Accepted`: `#16A34A` (Green)
  - `Pending`: `#D97706` (Amber)
  - `Expired / Declined`: `#DC2626` (Red)

---

## 3. Typography
- **Headings:** `Plus Jakarta Sans` or `Inter` (Bold/SemiBold) for modern, friendly readability.
- **Body Text:** `Inter` or `System UI` (Regular/Medium, 16px base) for crisp legibility on all screens.

---

## 4. Key Screens & User Flows

### 4.1 Onboarding & Auth
- **Welcome / Login / Register:** Clean, centered card with email/password inputs, role selection pills (`Share Meals`, `Find Meals`, `Both`), and dietary preference chips.

### 4.2 Home / Meal Discovery
- **Top Bar:** Location selector, search bar, and quick filter chips (`All`, `Vegetarian`, `Vegan`, `Halal`, `Nut-Free`, `Nearby`).
- **Meal Feed (Card Grid / List):** Each card displays a food photo, meal title, portions left, approximate distance, pickup window, and dietary/allergen badges.
- **Map Toggle:** Switch between list view and an interactive neighborhood map.

### 4.3 Meal Detail & Request Flow
- **Detail Page:** Large photo header, full ingredient & allergen list, donor profile/rating, pickup window, and a primary **"Request Meal"** button.
- **Request Modal:** Portion selector and optional ETA note.

### 4.4 Post a Meal (Donor Flow)
- **Step-by-Step or Single Clean Form:** Photo upload, title, description, portion count, dietary/allergen tags, and pickup time picker.

### 4.5 Requests & Activity Dashboard
- **Tabs:** `Incoming Requests` (for donors to Accept/Decline) and `My Requests` (for seekers to track status and view pickup address once accepted).

---

## 5. Navigation Structure
- **Mobile:** Bottom navigation bar with 4 tabs: `Discover`, `Post Meal`, `Requests`, `Profile`.
- **Desktop:** Top navigation bar with logo, search, quick `Post Meal` CTA, `Requests` badge, and `Profile` menu.
