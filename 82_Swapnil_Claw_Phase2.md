

**BITS Pilani**

**Study Project – Phase 2 Document**

*System Design & Proof of Concept*

| Course Title: | Study Project |
| :---- | :---- |
| **Project Title:** | Claw – A Mobile-First Operations Hub for Solo Service Providers |
| **Group Number** | 82 |
| **Group Name** | CodingNinjas |
| **Student Names:** | Om Mishra , Yash Agarwal , Divyanshu Pandey |
| **Student ID:** | 2023ebcs786 , 2023ebcs753 , 2023ebcs728 |
| **Project Advisor:** | Swapnil Saurav |
| **Date of Submission:** | 16 February 2026 |

*Academic Year 2025–26*

# **1. Phase 2 Summary**

## **Overview**

Phase 1 established the problem space: solo service providers in India manage their businesses through fragmented tools (WhatsApp, Google Calendar, Excel), leading to double bookings, revenue leakage, client friction, and zero business visibility. Phase 1 also defined the functional and non-functional requirements, analyzed the competitive landscape, and justified the project's academic and market relevance.

Phase 2 translates that problem understanding into concrete system design and a working proof of concept. This document covers:

* The system architecture — how the frontend, backend, and database layers interact
* The complete database schema — every table, relationship, constraint, and index
* Module-wise design — how each feature (authentication, clients, services, scheduling, analytics, WhatsApp integration) is structured internally
* Technology stack justification — why each library and framework was selected, and what alternatives were considered
* API contract design — every REST endpoint, its inputs, outputs, and error handling
* UI/UX decisions — screen flow, navigation, gesture system, and mobile-first design rationale
* A working proof of concept demonstrating the core scheduling flow end-to-end

The PoC is a functional React Native mobile app connected to a live Express.js backend and PostgreSQL database. It covers the complete path from user registration through client creation, service definition, appointment booking (including recurring appointments), and the dashboard view — which is the primary workflow that Claw is designed to optimize.

# **2. System Architecture Design**

## **Architecture Overview**

Claw follows a standard three-tier client-server architecture. The frontend is a React Native mobile application. The backend is a Node.js/Express.js REST API server. The database is PostgreSQL, hosted on Supabase.

```
┌─────────────────────────────────────────────────┐
│              Mobile Client (Frontend)             │
│   React Native + Expo + TypeScript + NativeWind   │
│                                                   │
│   Expo Router (file-based navigation)             │
│   TanStack Query (server state + caching)         │
│   Expo Secure Store (JWT token storage)           │
└──────────────────────┬──────────────────────────┘
                       │  HTTPS / JSON
                       │  Authorization: Bearer <JWT>
                       ▼
┌─────────────────────────────────────────────────┐
│              API Server (Backend)                 │
│         Node.js + Express.js + Zod               │
│                                                   │
│   Routes: auth, clients, services,                │
│           appointments, analytics, ratings        │
│   Middleware: JWT authentication                  │
│   Services: Nodemailer (email)                    │
└──────────────────────┬──────────────────────────┘
                       │  PostgREST client
                       │  (Supabase JS SDK)
                       ▼
┌─────────────────────────────────────────────────┐
│              Database Layer                       │
│         PostgreSQL via Supabase                   │
│                                                   │
│   Tables: users, services, clients,               │
│           appointments, password_resets, ratings   │
│   Indexes: composite on (user_id, date_time)      │
└─────────────────────────────────────────────────┘
```

## **Data Flow**

A typical user action follows this path:

1. The user interacts with a React Native screen (e.g., taps "Book Appointment")
2. The screen component calls a function from the API client (`lib/api.ts`), which fires an HTTP request with the JWT token attached in the Authorization header
3. The Express.js server receives the request, the auth middleware verifies the JWT and extracts the `userId`
4. The route handler validates the request body using Zod schemas
5. The handler queries PostgreSQL through the Supabase JS client
6. The response is transformed from snake_case (database) to camelCase (frontend) and sent back as JSON
7. TanStack Query caches the response on the client side with a 5-minute stale time, preventing redundant network requests

## **Key Architectural Decisions**

**Why a separate Express backend instead of calling Supabase directly from the frontend?**

We considered calling Supabase directly using Row Level Security (RLS) policies, which is a common Supabase pattern. We chose a dedicated backend for three reasons: (1) complex business logic like recurring appointment generation and conflict detection is cleaner in server-side JavaScript than in PostgreSQL RLS policies, (2) the email service for password resets requires server-side secrets that cannot be exposed in a mobile app, and (3) having an API layer gives us flexibility to switch databases later without touching the frontend.

**Why JWT instead of session-based authentication?**

JWTs are stateless — the server does not need to maintain session storage. This keeps the backend simple and makes horizontal scaling trivial. The token is stored securely using Expo Secure Store, which uses the iOS Keychain and Android Keystore under the hood.

# **3. Database Schema Design**

## **Entity-Relationship Overview**

The data model captures four core entities and their relationships:

```
Users ──┬── 1:N ──→ Services
        ├── 1:N ──→ Clients
        ├── 1:N ──→ Appointments
        ├── 1:N ──→ Password Resets
        └── 1:1 ──→ Ratings

Appointments ──→ N:1 ── Clients
Appointments ──→ N:1 ── Services
```

A **User** (the solopreneur) owns all their data. A User creates **Services** (what they offer), manages **Clients** (who they serve), and books **Appointments** (when they serve). Every row in every table belongs to exactly one user — there is no cross-user data sharing, which simplifies authorization.

## **Complete Schema Definition**

```sql
-- Core user accounts
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password VARCHAR(255) NOT NULL,
  business_name VARCHAR(255) NOT NULL,
  phone VARCHAR(20),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

The `users` table stores authentication credentials alongside business identity. The `password` field stores bcrypt hashes, never plaintext. We added `phone` as optional because some practitioners want to display their contact number but it is not required for account creation.

```sql
-- Service offerings
CREATE TABLE services (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  title VARCHAR(255) NOT NULL,
  duration INTEGER NOT NULL,       -- in minutes
  price DECIMAL(10,2) NOT NULL,
  currency VARCHAR(3) DEFAULT 'INR',
  is_active BOOLEAN DEFAULT true,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

Services have a `duration` (used to auto-calculate appointment end times) and `is_active` flag. The `is_active` toggle is deliberate: when a practitioner discontinues a service, we mark it inactive rather than deleting it, because existing appointments still reference that service. `ON DELETE CASCADE` on `user_id` ensures that if a user account is deleted, all their services go with it.

```sql
-- Client records
CREATE TABLE clients (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  phone VARCHAR(20) NOT NULL,
  email VARCHAR(255),
  notes TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

The `notes` field is important for the use case. Solopreneurs track personal details about their clients — a tutor notes that a student struggles with geometry, a trainer notes a knee injury. This context lives alongside the structured data.

```sql
-- Appointment bookings
CREATE TABLE appointments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  client_id UUID REFERENCES clients(id) ON DELETE CASCADE,
  service_id UUID REFERENCES services(id) ON DELETE SET NULL,
  date_time TIMESTAMPTZ NOT NULL,
  end_time TIMESTAMPTZ NOT NULL,
  status VARCHAR(20) DEFAULT 'pending',
  notes TEXT,
  series_id UUID,
  is_recurring BOOLEAN DEFAULT false,
  recurrence_pattern VARCHAR(20),
  recurrence_end_date TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);
```

This is the most complex table. Key design decisions:

* **`end_time` is stored explicitly** rather than computed from `date_time + duration`. This avoids repeated joins to the services table on every query and handles the edge case where a service's duration changes after appointments are booked.
* **`service_id` uses `ON DELETE SET NULL`** instead of `CASCADE`. If a service is deleted, we preserve the appointment record (it happened), we just lose the service reference. This protects historical data.
* **`client_id` uses `ON DELETE CASCADE`**. If a client is removed, their appointments are deleted too — an intentional choice since appointments without a client are meaningless.
* **`series_id`** groups recurring appointments into a series. This allows bulk operations (e.g., cancelling all future appointments in a series) without needing a separate `series` table.
* **`status`** has four values: `pending`, `confirmed`, `completed`, `cancelled`. This is enforced at the application layer via Zod validation rather than a PostgreSQL CHECK constraint, which gives us more flexibility for future status additions.

```sql
-- Password reset tokens
CREATE TABLE password_resets (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  code VARCHAR(6) NOT NULL,
  expires_at TIMESTAMPTZ NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

Time-limited 6-digit codes for password recovery. The `expires_at` field is set to 15 minutes from creation. Expired codes are cleaned up on the next reset attempt for the same user.

```sql
-- In-app ratings
CREATE TABLE ratings (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES users(id) ON DELETE CASCADE,
  rating INTEGER CHECK (rating >= 1 AND rating <= 5),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id)
);
```

One rating per user, enforced by a UNIQUE constraint. If a user submits a rating again, it updates the existing row via an upsert.

## **Indexing Strategy**

```sql
CREATE INDEX idx_appointments_user_date ON appointments(user_id, date_time);
CREATE INDEX idx_clients_user ON clients(user_id);
```

* **`idx_appointments_user_date`** is a composite index. Every appointment query filters by `user_id` first, then by date range. This index serves the dashboard ("show today's appointments"), the appointment list ("show appointments between date X and date Y"), and the analytics queries ("show all completed appointments in the last 30 days") — which are the three most frequent read operations.
* **`idx_clients_user`** accelerates client list loading and search. Since every client query filters by `user_id`, this index prevents a full table scan.

We do not index `status` separately because it has low cardinality (only 4 possible values), and the appointment queries already filter by `user_id` + date range first, which narrows results sufficiently.

## **UUID Primary Keys**

We use UUIDs instead of auto-incrementing integers for two reasons: (1) Supabase generates UUIDs by default via `gen_random_uuid()`, and (2) UUIDs are safe to expose in URLs and API responses without leaking information about the total number of records.

# **4. Module-wise Design**

## **4.1 Authentication Module**

**Purpose:** Register new users, authenticate existing users, manage sessions, and handle password recovery.

**Components:**
* Frontend: `(auth)/login.tsx`, `(auth)/register.tsx`, `(auth)/forgot-password.tsx`, `(auth)/reset-password.tsx`, `context/AuthContext.tsx`
* Backend: `routes/auth.js`, `middleware/auth.js`, `services/email.js`

**Registration Flow:**
1. User enters business name, email, and password on the register screen
2. Frontend validates email format and password length (minimum 6 characters)
3. Backend checks for duplicate email, hashes the password with bcrypt (10 salt rounds), inserts the user row, and returns a JWT
4. Frontend stores the JWT in Expo Secure Store and navigates to the dashboard

**Login Flow:**
1. User enters email and password
2. Backend fetches the user by email, compares the password against the stored bcrypt hash
3. On match, returns a JWT signed with `{ userId, email }` and a 7-day expiry
4. Frontend stores the token and navigates to the dashboard

**Session Persistence:**
The `AuthContext` provider runs on app start. It reads the stored token from Expo Secure Store, hits `GET /auth/me` to validate it, and sets the user state. If the token is expired or invalid, the user is redirected to the login screen.

**Password Recovery:**
1. User enters their email on the forgot-password screen
2. Backend generates a random 6-digit code, stores it in `password_resets` with a 15-minute expiry, and sends it via Gmail SMTP through Nodemailer
3. User enters the code and new password on the reset-password screen
4. Backend verifies the code, checks expiry, hashes the new password, updates the user record, and deletes the used reset code

**Security Note:** The forgot-password endpoint does not reveal whether the email exists. It always returns a success message to prevent user enumeration attacks.

## **4.2 Client Management Module**

**Purpose:** CRUD operations for client records, search functionality, and client-appointment history views.

**Components:**
* Frontend: `(tabs)/clients/index.tsx` (list + search), `(tabs)/clients/[id].tsx` (detail), `new-client.tsx` (create/edit)
* Backend: `routes/clients.js`

**Key Features:**
* **Client List:** Fetches all clients for the authenticated user, sorted by creation date. Displays name, phone, and total appointment count.
* **Search:** The search bar filters clients by name or phone number. This is implemented via a `?search=` query parameter that performs case-insensitive matching using Supabase's `ilike` operator.
* **Client Detail:** Displays full client info, private notes, and the last 20 appointments with this client. Also shows total revenue generated from this client (sum of prices from completed appointments).
* **Quick Actions:** From the client detail screen, the user can initiate a phone call (via `Linking.openURL('tel:...')`) or open a WhatsApp chat (via deep link).
* **Deletion:** Deleting a client cascades to delete all their appointments. This is handled by the database's `ON DELETE CASCADE` constraint.

**Validation:**
* Name: required, non-empty
* Phone: required, minimum 10 digits
* Email: optional, validated for format if provided

## **4.3 Service Catalog Module**

**Purpose:** Define, manage, and toggle services that the practitioner offers.

**Components:**
* Frontend: `(tabs)/services.tsx` (list), `new-service.tsx` (create/edit)
* Backend: `routes/services.js`

**Key Features:**
* **Create Service:** Title, duration (in minutes, minimum 5), and price (in INR). Currency is hardcoded to INR for the Indian market.
* **Edit Service:** Uses the same `new-service.tsx` screen with a `serviceId` query parameter. Loads existing data and updates on save.
* **Active/Inactive Toggle:** Services can be deactivated without deletion. Inactive services do not appear in the appointment booking flow but remain in the database for historical reference.
* **Deletion:** Services are deletable with confirmation. Appointments referencing a deleted service have their `service_id` set to NULL (not cascaded), preserving the appointment record.

## **4.4 Appointment Scheduling Module**

**Purpose:** The core feature — creating, managing, and tracking appointments with conflict detection and recurring support.

**Components:**
* Frontend: `new-appointment.tsx` (creation), `appointments.tsx` (list), `appointment/[id].tsx` (detail), `appointment-reminder/[id].tsx` (reminder modal), `(tabs)/index.tsx` (dashboard with swipe actions)
* Backend: `routes/appointments.js`

**Single Appointment Creation Flow:**
1. User selects a client from a searchable list (or creates a new one inline)
2. User selects a service from their active services
3. User picks a date (today or future) and time
4. The end time is auto-calculated: `start_time + service.duration`
5. On submission, the backend checks for conflicts — any existing non-cancelled appointment that overlaps with the new time slot
6. If no conflicts, the appointment is created with `status: 'pending'`
7. If conflicts exist, the API returns `409 Conflict` with the conflicting appointment details

**Conflict Detection Logic:**
```
A new appointment (start_new, end_new) conflicts with an existing appointment (start_existing, end_existing) if:
  start_existing < end_new AND end_existing > start_new
```
This catches all four overlap cases: partial overlap from the left, partial overlap from the right, complete containment, and complete enclosure.

**Recurring Appointment Creation:**
1. User toggles "Recurring" on the booking form
2. User selects frequency: Weekly (every 7 days), Bi-weekly (every 14 days), or Monthly (same date next month)
3. User selects an end date
4. The backend generates all dates from start to end based on the pattern
5. A hard limit of 52 appointments prevents accidental creation of excessive records
6. All generated dates are checked for conflicts individually
7. If any date conflicts, the entire batch is rejected with details of which dates have conflicts
8. If no conflicts, all appointments are inserted in one batch with a shared `series_id` (UUID)
9. The frontend shows a summary: "Created 8 recurring appointments" with the total cost preview

**Series Cancellation:** `DELETE /appointments/series/:seriesId` cancels only future pending/confirmed appointments in the series. Past appointments and completed appointments are untouched.

**Status Workflow:**
```
Pending → Confirmed → Completed
                    → Cancelled
Pending → Cancelled
```
Status transitions are not enforced at the database level — the API accepts any valid status value. This was a deliberate simplicity choice: the four-status model is simple enough that strict state machine enforcement adds complexity without real benefit.

**Gesture-Based Management (Dashboard):**
On the home screen, today's appointments appear as swipeable cards:
* **Swipe right** reveals a "Mark Done" button (sets status to `completed`)
* **Swipe left** reveals "Cancel" and "Mark Done" buttons
* Each swipe triggers haptic feedback via `expo-haptics`
* The swipeable component uses `react-native-gesture-handler` and `react-native-reanimated` for smooth 60fps animations

## **4.5 Analytics & Dashboard Module**

**Purpose:** Give the solopreneur quantified visibility into their business performance.

**Components:**
* Frontend: `(tabs)/analytics.tsx`, `(tabs)/index.tsx` (dashboard stats)
* Backend: `routes/analytics.js`, `routes/appointments.js` (stats endpoint)

**Dashboard Stats (Home Screen):**
* Weekly revenue: Sum of service prices for completed appointments from Monday to now
* Monthly revenue: Sum of service prices for completed appointments from 1st of month to now
* Today's pending appointments count
* Today's earned revenue

**Analytics Screen:**
* **Period Selector:** 7 days, 30 days, or 90 days
* **Revenue Overview:** Total revenue for the selected period, with percentage change compared to the previous equivalent period. For example, if viewing 30 days, it compares against the 30 days before that.
* **Revenue by Service:** Breakdown showing which services generate the most revenue, sorted by total. This helps practitioners identify their most profitable offerings.
* **Top Clients:** Top 5 clients ranked by revenue, with appointment count. Helps identify high-value relationships.
* **Completion Rate:** Percentage split between completed, cancelled, and pending/confirmed appointments. A high cancellation rate signals a problem.
* **Busiest Days:** Appointment count per day of the week (Monday–Sunday). Helps practitioners plan their availability and identify peak demand days.

**Inactive Client Detection:**
* Scans all clients and identifies those with no appointment in the last 30+ days
* Clients who have never had an appointment show as "Never visited" and appear first
* Each inactive client card has a "Reach Out" button that opens WhatsApp with a pre-composed re-engagement message

**All analytics are computed server-side** in the analytics route. The frontend receives pre-calculated values, which keeps the mobile app lightweight and prevents complex computation on the device.

## **4.6 WhatsApp Integration Module**

**Purpose:** Leverage WhatsApp (the dominant communication platform in India) for client reminders and re-engagement without requiring an API subscription.

**Components:**
* Frontend: `lib/notifications.ts` (message generation + deep link construction)

**How It Works:**
This is not an API integration — it uses WhatsApp's URL scheme (`whatsapp://send?phone=...&text=...`) to open WhatsApp with a pre-composed message. The user just taps send. This approach requires zero backend infrastructure, no WhatsApp Business API subscription, and works on every device with WhatsApp installed.

**Message Templates:**

*Appointment Reminder:*
```
Hi {clientName}!
Quick reminder: Your {serviceName} session is in 1 hour at {time}.
See you soon!
- {businessName}
```

*Inactive Client Re-engagement:*
```
Hi {clientName}!
It's been a while since we last met. Would you like to schedule a session?
Looking forward to seeing you!
- {businessName}
```

**Integration Points:**
* Home screen: "Remind" button on each appointment card
* Appointment detail: WhatsApp icon in the contact section
* Appointment reminder modal: Primary "Send WhatsApp Reminder" action
* Analytics: "Reach Out" button on inactive client cards
* Client detail: WhatsApp action button

## **4.7 Notification Module**

**Purpose:** Schedule local device notifications to remind the practitioner about upcoming appointments.

**Components:**
* Frontend: `lib/notifications.ts`, `notification-settings.tsx`

**Implementation:**
* Uses `expo-notifications` to schedule local notifications
* Default: notification fires 1 hour before each appointment
* Configurable reminder time: 15 min, 30 min, 1 hour, 2 hours, 1 day (stored in AsyncStorage)
* Tapping a notification navigates to the appointment reminder modal
* Notifications are cancelled when an appointment is completed or cancelled
* On dashboard load, the app schedules reminders for all of today's upcoming appointments

**Limitations:**
* Expo Go has limited notification support on iOS — full notification functionality requires a development build
* This is documented in the notification settings screen with a banner explaining the limitation

# **5. Technology Stack Justification**

| Technology | Role | Why We Chose It | Alternative Considered |
| :---- | :---- | :---- | :---- |
| **React Native 0.81** | Mobile framework | Single codebase for iOS + Android. We are a small team and cannot afford to maintain two native codebases. | Flutter — considered but our team has stronger JavaScript/TypeScript experience |
| **Expo SDK 54** | Development platform | Provides managed build tools, OTA updates, and Expo Go for rapid testing on physical devices without Xcode/Android Studio setup | Bare React Native — too much native configuration overhead for a semester project |
| **Expo Router 6** | Navigation | File-based routing eliminates manual route configuration. Adding a new screen is as simple as creating a file in `app/`. | React Navigation (manual) — more boilerplate, same underlying library |
| **TypeScript** | Type safety | Catches type errors at compile time. Especially valuable for API response shapes — if the backend changes a field name, the frontend compiler catches it immediately. | Plain JavaScript — faster to write but we spent too much time debugging `undefined is not a function` errors in earlier projects |
| **NativeWind 4** | Styling | Tailwind CSS utility classes in React Native. Consistent with web Tailwind knowledge, fast to iterate, no context switching between styling approaches. | StyleSheet.create — more verbose, harder to scan, requires separate style objects |
| **TanStack Query 5** | Server state | Handles caching (5-min stale time), background refetching, optimistic updates, and loading/error states out of the box. Eliminates hand-rolled state management for API data. | Redux Toolkit Query — heavier, more boilerplate. SWR — less feature-rich for mutations |
| **Express.js 4** | API server | Minimal, unopinionated, well-documented. Every team member has used it before. | Fastify — faster but smaller ecosystem. Hono — newer, less battle-tested |
| **PostgreSQL (Supabase)** | Database | Relational data model fits naturally (Users → Clients → Appointments → Services). Supabase provides a free managed instance with zero-config setup and a JS SDK. | MongoDB — considered, but the data is inherently relational. Firebase — considered, but Firestore's query limitations (no joins, limited aggregations) would have made the analytics module painful |
| **Zod 3** | Validation | Schema-based runtime validation on the backend. Type-safe, composable, and provides clear error messages. | Joi — similar but Zod's TypeScript integration is tighter |
| **JWT (jsonwebtoken)** | Authentication | Stateless tokens — no session store needed. 7-day expiry balances security and convenience. | Session cookies — awkward for mobile apps. Passport.js — unnecessary abstraction for a single auth strategy |
| **bcryptjs** | Password hashing | Industry-standard, 10 salt rounds, slow by design to resist brute-force attacks. | argon2 — technically superior but bcrypt is well-tested and sufficient |
| **Nodemailer** | Email | Sends password reset emails via Gmail SMTP. Simple setup with App Passwords. | SendGrid/Mailgun — free tiers exist but require account setup and domain verification |
| **expo-haptics** | Haptic feedback | Provides tactile confirmation for swipe gestures and status changes. Small library, native-backed. | No alternative — this is the standard Expo solution |
| **react-native-gesture-handler + reanimated** | Gestures & animation | Hardware-accelerated swipe gestures running on the native UI thread. Smooth 60fps animations. | Built-in PanResponder — runs on the JS thread, janky on low-end devices |

# **6. API Design**

## **Base URL & Authentication**

Base URL: `http://<server-ip>:3000/api`

All endpoints except registration, login, forgot-password, and reset-password require a JWT token in the `Authorization: Bearer <token>` header.

## **Authentication Endpoints**

| Method | Endpoint | Request Body | Response |
| :---- | :---- | :---- | :---- |
| POST | `/auth/register` | `{ email, password, businessName, phone? }` | `{ token, user }` |
| POST | `/auth/login` | `{ email, password }` | `{ token, user }` |
| GET | `/auth/me` | — | `{ user }` |
| PUT | `/auth/profile` | `{ businessName?, phone? }` | `{ user }` |
| POST | `/auth/forgot-password` | `{ email }` | `{ message }` |
| POST | `/auth/reset-password` | `{ email, code, newPassword }` | `{ message }` |

## **Client Endpoints**

| Method | Endpoint | Request / Query | Response |
| :---- | :---- | :---- | :---- |
| GET | `/clients` | `?search=name_or_phone` | `{ clients: [...] }` |
| GET | `/clients/:id` | — | `{ client, appointments, totalRevenue }` |
| POST | `/clients` | `{ name, phone, email?, notes? }` | `{ client }` |
| PUT | `/clients/:id` | `{ name?, phone?, email?, notes? }` | `{ client }` |
| DELETE | `/clients/:id` | — | `{ message }` |

## **Service Endpoints**

| Method | Endpoint | Request Body | Response |
| :---- | :---- | :---- | :---- |
| GET | `/services` | — | `{ services: [...] }` |
| POST | `/services` | `{ title, duration, price, currency?, isActive? }` | `{ service }` |
| PUT | `/services/:id` | `{ title?, duration?, price?, isActive? }` | `{ service }` |
| DELETE | `/services/:id` | — | `{ message }` |

## **Appointment Endpoints**

| Method | Endpoint | Request / Query | Response |
| :---- | :---- | :---- | :---- |
| GET | `/appointments` | `?startDate, ?endDate, ?status, ?clientId` | `{ appointments: [...] }` |
| GET | `/appointments/today` | — | `{ date, count, todayRevenue, appointments }` |
| GET | `/appointments/stats` | — | `{ week: {revenue, count}, month: {revenue, count} }` |
| POST | `/appointments` | `{ clientId, serviceId, dateTime, notes?, isRecurring?, recurrencePattern?, recurrenceEndDate? }` | `{ message, appointment, count, seriesId? }` |
| PATCH | `/appointments/:id/status` | `{ status }` | `{ message, appointment }` |
| PUT | `/appointments/:id` | `{ clientId?, serviceId?, dateTime?, notes? }` | `{ message, appointment }` |
| DELETE | `/appointments/:id` | — | `{ message }` |
| DELETE | `/appointments/series/:seriesId` | — | `{ message, cancelledCount }` |

**Error Response (Conflict):**
```json
{
  "error": "2 time slot(s) conflict with existing appointments",
  "conflictingDates": [
    {
      "date": "2026-02-10T10:00:00.000Z",
      "conflicts": [{ "id": "...", "dateTime": "...", "endTime": "..." }]
    }
  ]
}
```

## **Analytics Endpoints**

| Method | Endpoint | Query | Response |
| :---- | :---- | :---- | :---- |
| GET | `/analytics/overview` | `?days=30` | `{ period, revenue, revenueByService, topClients, completionRate, busiestDays }` |
| GET | `/analytics/inactive-clients` | `?days=30` | `{ clients: [...], count }` |

## **Ratings Endpoints**

| Method | Endpoint | Request Body | Response |
| :---- | :---- | :---- | :---- |
| POST | `/ratings` | `{ rating }` (1–5) | `{ message, rating }` |
| GET | `/ratings/me` | — | `{ rating }` |

# **7. UI/UX Design Decisions**

## **Navigation Structure**

The app uses a 5-tab bottom navigation bar, chosen because tabs are the most intuitive mobile navigation pattern and all primary sections remain one tap away:

| Tab | Icon | Screen | Purpose |
| :---- | :---- | :---- | :---- |
| Home | `home-outline` | Dashboard | Today's agenda, stats, quick actions |
| Clients | `people-outline` | Client list | Manage client records |
| Services | `list-outline` | Service catalog | Manage offerings |
| Analytics | `analytics-outline` | Business insights | Revenue, trends, inactive clients |
| Settings | `settings-outline` | Account | Profile, notifications, help |

Secondary screens (appointment creation, client detail, appointment detail) open as stack screens above the tabs. Modal screens (`new-appointment`, `new-client`, `new-service`) slide up from the bottom with `presentation: 'modal'` for a clear visual distinction between navigation and creation flows.

## **Screen Flow Diagram**

```
App Start
  ↓
Auth Check (index.tsx)
  ├─ Not authenticated → Login
  │                        ├─ → Register
  │                        └─ → Forgot Password → Reset Password
  └─ Authenticated → Tab Navigator
                       ├─ Home (Dashboard)
                       │    ├─ → Appointment Detail
                       │    ├─ → Appointment Reminder (modal)
                       │    ├─ → New Appointment (modal)
                       │    ├─ → New Client (modal)
                       │    ├─ → New Service (modal)
                       │    └─ → All Appointments
                       ├─ Clients
                       │    ├─ → Client Detail
                       │    │    └─ → New Appointment (modal)
                       │    └─ → New Client (modal)
                       ├─ Services
                       │    └─ → New Service (modal)
                       ├─ Analytics
                       └─ Settings
                            ├─ → Edit Profile (modal)
                            ├─ → Notification Settings (modal)
                            ├─ → Help & Support
                            └─ → Terms & Privacy
```

## **One-Handed Operation Design**

The interface is designed for thumb-zone reachability on a standard mobile device:

* **Floating Action Buttons** are positioned at the bottom-right corner, the natural resting position for the right thumb
* **Tab bar** sits at the bottom edge — all five sections are reachable without stretching
* **Swipe gestures** on appointment cards work naturally with a horizontal thumb motion
* **Pull-to-refresh** uses a downward pull, a universal mobile gesture
* **Critical actions** (book appointment, add client) are always within thumb reach, while destructive actions (delete) require scrolling down, reducing accidental triggers

## **Color System**

| Role | Color | Hex |
| :---- | :---- | :---- |
| Primary (brand) | Indigo | `#6366F1` |
| Text (primary) | Dark Slate | `#0F172A` |
| Text (secondary) | Slate Gray | `#64748B` |
| Background | White | `#FFFFFF` |
| Surface | Light Gray | `#F8FAFC` |
| Status: Pending | Amber | `#F59E0B` |
| Status: Confirmed | Blue | `#3B82F6` |
| Status: Completed | Emerald | `#10B981` |
| Status: Cancelled | Slate | `#94A3B8` |
| Error / Danger | Red | `#EF4444` |
| Success | Green | `#10B981` |

The status colors were chosen to be instantly distinguishable at a glance. Amber for pending (needs attention), blue for confirmed (acknowledged), green for completed (done), and gray for cancelled (inactive).

## **Haptic Feedback**

Haptic feedback is used consistently to confirm user actions without requiring visual attention:

* `ImpactFeedbackStyle.Light` — swipe gesture threshold reached, button taps
* `ImpactFeedbackStyle.Medium` — send WhatsApp reminder
* `NotificationFeedbackType.Success` — appointment status changed, form submitted successfully

# **8. Proof of Concept Demo**

## **What the PoC Demonstrates**

The proof of concept covers the complete core workflow that Claw is designed to optimize:

1. **User Registration** — Creating an account with business name, email, and password
2. **Service Creation** — Defining a service (e.g., "Math Tutoring", 60 min, Rs. 500)
3. **Client Creation** — Adding a client with name, phone, and notes
4. **Appointment Booking** — The full flow: select client → select service → pick date and time → book
5. **Recurring Appointments** — Setting up a weekly series of 4 sessions
6. **Dashboard View** — Viewing today's appointments, weekly and monthly revenue stats
7. **Swipe Gestures** — Swiping right to complete, swiping left to cancel
8. **WhatsApp Reminder** — Sending a pre-composed reminder via WhatsApp deep link
9. **Analytics** — Viewing revenue breakdown, top clients, busiest days, and inactive client alerts
10. **Client Detail** — Viewing a client's full appointment history and revenue contribution

## **Demo Video**

[**Watch the Claw PoC Demo on YouTube**](https://youtu.be/wPcF_HNjneQ)

The demo was recorded on a physical Android device running Expo Go, connected to the Express.js backend over a local network.

## **How to Run the PoC Locally**

Prerequisites: Node.js 18+, npm, Expo Go on a mobile device, a free Supabase project.

```bash
# Clone and install
git clone <repository-url>
cd Claw
npm install
cd backend && npm install && cd ..

# Configure backend environment
# Create backend/.env with Supabase URL, service key, JWT secret, email credentials

# Run the SQL schema in Supabase SQL Editor (see Section 3)

# Start backend
cd backend && npm run dev

# Start frontend (in a separate terminal)
npx expo start
# Scan QR code with Expo Go (same WiFi network)
```

# **9. Revised Functional Requirements**

Based on the design and PoC implementation, here are the updated functional requirements with specific, testable acceptance criteria:

| # | Requirement | Acceptance Criteria |
| :---: | :---- | :---- |
| FR-1 | User registration with email and password | Account is created with business name, email, password. JWT is returned. Duplicate email returns 400 error. |
| FR-2 | User login with email and password | Valid credentials return JWT + user object. Invalid credentials return 401. |
| FR-3 | Password recovery via email code | 6-digit code is sent to registered email. Code expires after 15 minutes. Valid code + new password updates the account. |
| FR-4 | Client CRUD with name, phone, email, notes | Clients are created, listed, updated, and deleted. Name and phone are required. Deletion cascades to appointments. |
| FR-5 | Client search by name or phone | Typing "Raj" in the search bar returns all clients whose name or phone contains "Raj", case-insensitive. |
| FR-6 | Service CRUD with title, duration, price | Services are created with duration in minutes (min 5) and price in INR. Active/inactive toggle works without data loss. |
| FR-7 | Single appointment creation with conflict detection | Selecting client → service → date → time creates an appointment. If the time overlaps with an existing non-cancelled appointment, a conflict error with details is returned. |
| FR-8 | Auto-calculated end time | When booking a 60-minute service at 10:00 AM, end time is automatically set to 11:00 AM. |
| FR-9 | Recurring appointment creation (weekly, bi-weekly, monthly) | Setting "weekly" from Feb 1 to Mar 1 generates 5 appointments, all sharing a series_id. Maximum 52 per batch. |
| FR-10 | Appointment status transitions | Status can be changed between pending, confirmed, completed, and cancelled via PATCH endpoint. |
| FR-11 | Swipe gestures on dashboard | Swiping right on an appointment card reveals "Mark Done". Swiping left reveals "Cancel" and "Mark Done". Haptic feedback fires on threshold. |
| FR-12 | Dashboard with today's agenda and revenue | Home screen shows today's non-cancelled appointments sorted by time, weekly revenue, monthly revenue, and today's earned amount. |
| FR-13 | WhatsApp reminder with pre-composed message | Tapping "Remind" opens WhatsApp with the client's phone number and a message containing client name, service, and time. |
| FR-14 | Business analytics with period selection | Analytics screen shows revenue, revenue-by-service, top 5 clients, completion rate, and busiest days for selectable 7/30/90-day periods. |
| FR-15 | Inactive client detection | Clients with no appointment in the last 30 days appear in a "Win-back" list with a WhatsApp outreach button. |
| FR-16 | Series cancellation | Deleting a recurring series cancels only future pending/confirmed appointments. Past and completed appointments are preserved. |

## **Non-Functional Requirements**

| # | Requirement | Measurable Criteria |
| :---: | :---- | :---- |
| NFR-1 | One-handed operability | All primary actions (book appointment, view dashboard, complete appointment) are reachable by thumb without repositioning the hand. FABs are bottom-right. Tab bar is at the bottom edge. |
| NFR-2 | Fast onboarding | Registration requires 3 fields (business name, email, password). A new user can register and reach the dashboard in under 30 seconds. |
| NFR-3 | Screen load time | Dashboard and appointment list load within 2 seconds on a 4G connection. TanStack Query's 5-minute cache provides instant loads for repeated visits. |
| NFR-4 | Password security | Passwords are hashed with bcrypt (10 salt rounds). Plaintext passwords are never stored or logged. Reset codes expire in 15 minutes. |
| NFR-5 | JWT authentication | All data-access endpoints require a valid JWT. Requests without a token return 401. Expired tokens return 401. Token has 7-day expiry. |
| NFR-6 | Data isolation | Every database query filters by `user_id`. A user cannot access, view, or modify another user's data under any circumstances. |
| NFR-7 | Input validation | All API inputs are validated with Zod schemas. Invalid inputs return 400 with a human-readable error message. |
| NFR-8 | Cross-platform compatibility | The app runs on both iOS and Android from a single codebase via Expo. Tested on Android physical device and iOS simulator. |
| NFR-9 | Haptic feedback | Every gesture interaction (swipe, status change, form submission) triggers haptic feedback. Feedback style matches action severity. |
| NFR-10 | Graceful error handling | Network errors show user-friendly alerts. Form validation errors appear inline below the relevant field. Server errors display "Something went wrong" rather than stack traces. |

# **10. Updated Timeline and Milestones**

## **Phase 2 Activities Completed (03 Feb – 16 Feb 2026)**

| Week | Activity | Status |
| :---- | :---- | :---- |
| Week 5 (03–09 Feb) | System architecture finalization, database schema design and deployment on Supabase, backend API scaffolding (auth, clients, services routes) | Completed |
| Week 6 (10–16 Feb) | Appointment module with conflict detection and recurring logic, analytics API, frontend screens for all modules, gesture system, WhatsApp integration, PoC demo recording, Phase 2 document | Completed |

## **Phase 3 Plan (16 Feb – 03 Mar 2026)**

| Week | Planned Activity |
| :---- | :---- |
| Week 7 (16–22 Feb) | End-to-end testing across all modules, edge case handling (empty states, network errors, timezone issues), UI polish and responsiveness fixes on multiple screen sizes |
| Week 8 (23 Feb – 03 Mar) | Test case documentation and execution report, performance optimization (query efficiency, load time profiling), risk analysis update, future enhancements roadmap, final report and presentation preparation |

# **11. Risk Reassessment**

Updating the risk analysis from Phase 1 based on implementation experience:

| # | Risk | Phase 1 Assessment | Phase 2 Update |
| :---: | :---- | :---- | :---- |
| 1 | Cross-platform UI inconsistencies | High concern | **Lower than expected.** NativeWind + Expo handles most differences. Minor styling differences exist (date picker appearance) but don't affect functionality. |
| 2 | Gesture handling conflicts | High concern | **Mitigated.** Swipe thresholds and haptic feedback work reliably. The `react-native-gesture-handler` library handles the native gesture recognition cleanly. No conflicts with navigation gestures observed. |
| 3 | Time constraints during Phase 3 | Medium concern | **On track.** Core features are complete. Phase 3 is focused on testing, polish, and documentation rather than new feature development. MoSCoW prioritization worked — all "Must Have" and "Should Have" features are implemented. |
| 4 | Supabase free tier rate limits | Medium concern | **Not an issue so far.** TanStack Query's 5-minute cache significantly reduces API calls. Typical usage generates ~50–100 API calls per session, well within free tier limits. |
| 5 | WhatsApp deep-link device behavior | Medium concern | **Partially validated.** Works reliably on tested Android devices. iOS testing pending (requires WhatsApp installed). The deep link approach is simple enough that edge cases are rare. |
| 6 | Analytics query performance | Medium concern | **Acceptable.** Analytics queries on a dataset of ~200 appointments return in under 500ms. The composite index on `(user_id, date_time)` handles the date-range filtering efficiently. For a solo practitioner's data volume (hundreds, not millions of records), performance is not a realistic concern. |

**New Risk Identified:**

| # | Risk | Impact | Mitigation |
| :---: | :---- | :---- | :---- |
| 7 | Expo Go notification limitations on iOS | Reminder feature won't fire on iOS in development | Documented as a known limitation. Full functionality requires a development build. WhatsApp reminders serve as the primary reminder mechanism regardless. |

# **12. Supervisor Review and Approval**

**Advisor Feedback:**

*(To be filled after review)*

**Supervisor Comments:**

*(To be filled after review)*

**Recommendations:**

*(To be filled after review)*

**Signature:** ___________________________

**Date:** _______________________________
