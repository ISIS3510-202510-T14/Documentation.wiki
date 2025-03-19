# Table of Contents

1. [Business Questions (BQs)](#1-business-questions-bqs)

2. [Analytics Pipeline (AP)](#2-analytics-pipeline-ap)
   - [1. Measuring Real-Time User Attendance at University Sports Events](#1-measuring-real-time-user-attendance-at-university-sports-events)
   - [2. Evaluating Proximity-to-Attendance Conversion at University Sports Events](#2-evaluating-proximity-to-attendance-conversion-at-university-sports-events)
   - [3. Identifying Users Who Have Placed Multiple Bets on the Same Team](#3-identifying-users-who-have-placed-multiple-bets-on-the-same-team)
   - [4. AP Design](#4-ap-design)

3. [Architectural Design (AD)](#3-architectural-design-ad)
   - [3.1 Viewpoints](#31-viewpoints)
   - [3.2 Context Diagram](#32-context-diagram)
   - [3.3 Functional Diagram](#33-functional-diagram)
   - [3.4 Data Model](#34-data-model)
   - [3.5 API Contract and Component Rationale](#35-api-contract-and-component-rationale)
   - [3.6 Input/Output Format for API Contract](#36-inputoutput-format-for-api-contract)
   - [3.7 Mobile App Diagram](#37-mobile-app-diagram)

4. [List of Implemented Features (IF)](#4-list-of-implemented-features-if)

5. [Ethics Component](#9-ethics-component)


---

# 1. Business Questions (BQs)

| **Business Question**                                                     | **If Yes, Then...**                                                                                                                    | **Question Type & Rationale**                                                                                                                                          |
|---------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Does the user seem to be at a university sports venue during a game?**  | Show a real-time betting prompt on their screen for the ongoing match with quick bet and reporting options.                             | **Type 2**: Increases engagement by providing real-time betting opportunities tailored to the user's situation.                                                                                              |
| **Does the user seem to be near a university sports event?**              | Make a pop-up notification appear on their phone letting them know about the event that is taking place nearby.                         | **Type 2**: Enhances the user's experience by providing timely and relevant information based on their location.                                                                                              |
| **Has the user placed multiple bets on the same team recently?**          | Recommend related bets in a prompt on their screen.                                                                                     | **Type 2**: Offers personalized suggestions that enhance user experience and encourage continued engagement.                                                                                                 |

---

# 2. Analytics Pipeline (AP)

---

## 1. Measuring Real-Time User Attendance at University Sports Events

**Reframed BQ:**  
> *“What is the most effective way to leverage real-time user location data to accurately quantify live attendance at university sports events, enabling targeted engagement strategies such as real-time betting promotions?”*

### **Analytics Pipeline Focus**  
- **Ingestion**:  
  - Continuously collect real-time GPS coordinates or beacon data from mobile devices of active users.
- **Processing**:  
  - Compare incoming user location data against geofenced sports venue maps.
  - Verify event status through integration with external sports event calendars.
  - Identify and confirm user presence within active event zones (`isAtGame = true`).
- **Storage**:  
  - Store attendance confirmation data per event (e.g., total attendee count, individual attendance statuses) in a real-time database for immediate retrieval and analysis.
- **Insights for the Analytics Persona**:  
  - Empowers product managers and marketing analysts with immediate visibility into real-time attendance, enabling optimized, location-specific promotional activities.

**End-user Trigger**:  
- Real-time betting prompts or contextual notifications triggered directly to users identified as present at live events.

---

## 2. Evaluating Proximity-to-Attendance Conversion at University Sports Events

**Reframed BQ:**  
> *“How can the business continuously track and analyze user proximity to university sports venues, measure conversion rates from proximity to actual event attendance, and use these insights to enhance the effectiveness of location-based promotional notifications?”*

### **Analytics Pipeline Focus**  
- **Ingestion**:  
  - Continuously ingest streaming GPS location data from mobile app users.
  - Retrieve upcoming event details (location, date, and time) from an integrated sports events database.
- **Processing**:  
  - Apply geospatial algorithms to detect users crossing predefined proximity thresholds (e.g., within 500 meters) around sports venues.
  - Monitor subsequent user movements to validate attendance within event geofences during scheduled event times.
  - Calculate the conversion rate of users transitioning from "near-event" status to confirmed attendees.
- **Storage**:  
  - Persist proximity detection and attendance confirmation events, along with calculated conversion metrics, in structured analytics storage.
- **Insights for the Analytics Persona**:  
  - Allows business stakeholders to measure and optimize the effectiveness of proximity-based marketing initiatives, enhancing targeted engagement and maximizing attendance conversions.

**End-user Trigger**:  
- Immediate, relevant notifications prompting users who enter proximity zones to attend events or engage with event-specific promotions, including betting opportunities.

---

## 3. Identifying Users Who Have Placed Multiple Bets on the Same Team

**Reframed BQ:**  
> *“How can we merge recent betting transactions, ingest user betting history, and analyze repeated bets on the same team to store a ‘loyalty to team X’ score, which can drive personalized bet recommendations?”*

### **Analytics Pipeline Focus**  
- **Ingestion**:  
  - Capture betting transaction logs in real-time from the app or betting platform.  
  - Include metadata: team ID, bet amount, bet outcomes, timestamps.  
- **Processing**:  
  - Aggregate the number of times a user has bet on each team within a defined window (e.g., last 30 days).  
  - Calculate a “loyalty index” or repeated-bet score.  
- **Storage**:  
  - Persist these loyalty scores in a user profile database for quick lookup.  
  - Maintain historical trend data in a warehouse for deeper analytics (e.g., loyalty changes over time).  
- **Insights for the Analytics Persona**:  
  - Marketers or product managers can see which teams are trending among heavy bettors, enabling targeted promotions.  
  - Identify high-loyalty segments for specialized campaigns.

**End-user Trigger**:  
- When the “loyalty index” passes a threshold, prompt the user with related bet offers or suggestions during their next session.

## 4. AP Design
![ap](https://github.com/user-attachments/assets/843edf2c-2161-419d-bc4f-c0fd0b2d9c88)


**Explanation:**

1. **Data Ingestion:** The engine begins by ingesting data from both the Real-Time Database and the ACID Database. This step ensures that the latest user interactions, event logs, and transactional records are available for analysis.

2. **Processing Steps:**
   - **Recommendation Calculation:** Utilizing historical betting data and information on upcoming events, the engine computes personalized bet recommendations for users.
   - **Metrics Computation:** By analyzing logged incidents from the "Location/Time-Based Event Processor," the engine calculates key metrics such as the conversion rate (the percentage of users who were near and eventually attended sports events) and the total number of attendees at each event.

3. **Outputs:** The results from the processing steps—recommended bets and computed metrics—are stored back into the Real-Time Database. This allows other system components and the mobile app to access and utilize this information in real-time.

**Rationale:**

- **Batch Processing:** The engine operates as a scheduled task, likely running daily during off-peak hours (e.g., late night, Colombian time). This approach ensures that resource-intensive computations do not interfere with peak user activity periods.

- **Data Integration:** By aggregating data from both the Real-Time and ACID Databases, the engine can perform comprehensive analyses that consider both real-time user interactions and historical transactional data.

- **Real-Time Updates:** Storing the outputs back into the Real-Time Database facilitates immediate access for other system components and the mobile app, ensuring that users receive up-to-date recommendations and insights.

**Connections:**

- **Input Sources:** The engine connects to the Real-Time Database and the ACID Database to retrieve necessary data for processing.

- **Output Destination:** Processed results are written back to the Real-Time Database, making them accessible to components like the "Bet Management Module" and the mobile app.

- **Interaction with Other Modules:** While the engine primarily interacts with the databases, its outputs influence various system components, including user interfaces and notification services, by providing the data needed for personalized user experiences.

---

# 3. Architectural Design (AD)
---

## 3.1 Viewpoints

Below is the diagram representing the software viewpoints architecture we intend to define:

![viewpoints](https://github.com/user-attachments/assets/eda9debd-7b1d-4b56-a453-899a88037b7d)

*Note:* The Concurrency, Operation, Deployment and Development viewpoints are intentionally omitted in this documentation.

---

## 3.2 Context Diagram

The context diagram shows the **Sports Betting MVP** system and its external interactions at a high level.

![context_diagram](https://github.com/user-attachments/assets/70bc716a-ba0f-4fa7-9c18-6ac59b01c9ab)

### Central Component
- **Sports Betting MVP**: Core system, central node for all connections.

### External Entities and Connections
1. **End User**: Bets and gets prompts—bidirectional link.
2. **Auth Provider**: Authenticates users—sends validation data.
3. **Mobile OS Location Services**: Gives location data—sends GPS/geofence info.
4. **University Sports Calendar**: Provides event schedules—sends game data.
5. **Odds Feed**: Supplies betting odds—sends real-time odds.
6. **Analytics Pipeline**: Processes data, sends insights—bidirectional link.

---

## 3.3 Functional Diagram

Each component and its rationale will be explained in section 3.5.
![functional](https://github.com/user-attachments/assets/0416847a-9fce-4c84-a199-2855b7a21088)



---

## 3.4 Data Model

The core design splits data across two databases:

1. **ACID Database (SQL)** — Uses **PostgreSQL**.
2. **NoSQL Database (Near-Real-Time / Non-Relational)** — Uses **MongoDB**.

This section describes **table schemas** (PostgreSQL) and **collection schemas** (MongoDB) along with their relationships.

---

## ACID Database (PostgreSQL)

### 1. `user` Table

Stores core user profile and balance data for betting transactions.

| Column       | Type                | Constraints                          | Description                                                                                               |
|--------------|---------------------|--------------------------------------|-----------------------------------------------------------------------------------------------------------|
| `user_id`    | UUID (or VARCHAR)   | **PK**                                | Unique identifier for the user in the ACID DB.                                                            |
| `email`      | VARCHAR(...)        | **UNIQUE**                            | User’s email address (if needed for contact).                                                             |
| `phone`      | VARCHAR(...)        | (Optional)                            | Phone number, if relevant.                                                                                |
| `name`       | VARCHAR(...)        | (Optional)                            | Display name or full name.                                                                                |
| `balance`    | DECIMAL(...)        | DEFAULT 0                             | Tracks the user’s funds for betting (if an internal wallet is required).                                  |
| `created_at` | TIMESTAMP           | DEFAULT CURRENT_TIMESTAMP             | Timestamp when the user record was created.                                                               |
| `updated_at` | TIMESTAMP           | On update CURRENT_TIMESTAMP           | Timestamp when the record was last updated.                                                               |

> **Note on Authentication**:  
> - Previously, we might have stored the **Firebase Auth `uid`** in this table. Now, we could store an **External Auth Service ID** or use our Django-based authentication’s primary key here.  
> - Some implementations prefer to keep a separate column for the external ID, especially if it is neccessary to keep the internal `user_id` distinct from any third-party auth identifiers.

---

### 2. `event` Table

Maintains a minimal event record to support transactional integrity for bets, even if detailed real-time data is stored elsewhere (in MongoDB). This ensures bets always reference a valid event in the SQL database.

| Column         | Type                | Constraints                          | Description                                                                             |
|----------------|---------------------|--------------------------------------|-----------------------------------------------------------------------------------------|
| `event_id`     | UUID (or VARCHAR)  | **PK**                                | Unique event identifier in ACID DB.                                                     |
| `rt_event_id`  | VARCHAR(...)        | (Optional, recommended)              | A pointer or reference that correlates to the MongoDB _id if the real-time DB needs it. |
| `name`         | VARCHAR(...)        |                                      | Basic name/label of the event (e.g., “Team A vs Team B”).                               |
| `provider_id`  | VARCHAR(...)        | (Optional)                            | ID or code referencing which sports data provider or an external event code.            |
| `start_time`   | TIMESTAMP          |                                      | Planned start time for the event.                                                       |
| `created_at`   | TIMESTAMP          | DEFAULT CURRENT_TIMESTAMP             | Timestamp when the row was created.                                                     |
| `updated_at`   | TIMESTAMP          | On update CURRENT_TIMESTAMP           | Timestamp when the row was last updated.                                                |

> **Note**:  
> - Keep only the critical fields needed for **bets** and other ACID operations.  
> - Detailed, rapidly changing data (e.g. scores, “live” status) can reside in **MongoDB**.  
> - The column `rt_event_id` helps tie back to the corresponding document in the MongoDB `events` collection.

---

### 3. `bet` Table

Stores transactional betting records, ensuring ACID properties (e.g., fund reservation, bet placement, status updates, etc.).

| Column       | Type                | Constraints                                    | Description                                                                                           |
|--------------|---------------------|------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| `bet_id`     | UUID (or VARCHAR)  | **PK**                                         | Unique identifier for the bet.                                                                        |
| `user_id`    | UUID (or VARCHAR)  | **FK** → `user(user_id)`                       | Links to the user who placed the bet.                                                                 |
| `event_id`   | UUID (or VARCHAR)  | **FK** → `event(event_id)`                     | Links to the event on which the bet was placed.                                                       |
| `stake`      | DECIMAL(...)        | NOT NULL                                       | Amount wagered by the user.                                                                           |
| `odds`       | DECIMAL(...)        | NOT NULL                                       | Odds at the moment of bet placement (could be stored as decimal).                                     |
| `status`     | VARCHAR(...)        | DEFAULT 'placed'                               | Current bet status: e.g., `placed`, `won`, `lost`, `canceled`.                                        |
| `created_at` | TIMESTAMP           | DEFAULT CURRENT_TIMESTAMP                      | Timestamp when the bet was placed.                                                                    |
| `updated_at` | TIMESTAMP           | On update CURRENT_TIMESTAMP                    | Timestamp when the bet was last updated.                                                              |

---

## NoSQL Database (MongoDB)

### Database Structure

Instead of a single Firebase RTDB hierarchy, we now use **MongoDB** collections. Below is an example logical structure mirroring our previous nodes:

1. **`events`** collection
2. **`recommendedBets`** collection
3. **`incidents`** collection (with subtypes or separate collections for proximity vs. attendance)
4. **`analytics`** collection

For each collection, we store documents with references to the SQL data (e.g., user IDs, event IDs) to maintain **relationship consistency**.

> **Note**:  
> - We may choose separate collections for `proximity` vs. `attendance` incidents, or use one collection with a `type` field.  
> - Document `_id` in MongoDB can be an `ObjectId`, a UUID, or any unique string.

---

### 1. `events` Collection

Stores real-time or frequently updated details about sporting events (e.g., location, live status, dynamic odds, etc.). Each MongoDB document might look like:

```json
{
  "_id": "<eventId>",        // Could be a UUID or ObjectId
  "acidEventId": "...",      // References event.event_id in PostgreSQL
  "name": "Team A vs Team B",
  "sport": "soccer",         // e.g. "soccer", "basketball", etc.
  "location": {
    "lat": 123.456,
    "lng": 78.910
  },
  "startTime": "2025-03-19T20:00:00Z",
  "status": "upcoming",      // e.g., "upcoming", "live", "ended"
  "providerId": "...",       // matches event.provider_id in ACID DB
  // Additional fields from the sports data feed as needed
  "updatedAt": "2025-03-19T19:00:00Z"
}
```

> - The field **`acidEventId`** links back to the **`event`** table’s primary key (`event_id`), ensuring the ACID DB and MongoDB remain in sync.  
> - The field **`_id`** in MongoDB can match the `rt_event_id` in the PostgreSQL `event` table if we want a consistent ID across both databases.

---

### 2. `recommendedBets` Collection

Stores **per-user** recommended bets. The Analytics & Recommendation Engine writes to this collection so the mobile app (or other modules) can read and display suggestions in near real time.

A document could look like:

```json
{
  "_id": "<recommendationId>",
  "userId": "<userId>",      // Matches user.user_id in PostgreSQL
  "eventId": "<eventId>",    // Matches events._id in MongoDB
  "betType": "win",          // e.g. "win", "over/under", "handicap", etc.
  "description": "Team A is likely to win based on performance...",
  "createdAt": "2025-03-19T01:23:45Z"
}
```

> - Previously in Firebase, we might have nested recommendations under `/recommendedBets/<userId>/...`; in MongoDB, we can either keep them in a **single collection** (with a `userId` field) or store them in a *sub-collection* per user.  
> - This structure supports easy querying (e.g., `find({ userId: <someUserId> })`).

---

### 3. `incidents` Collection(s)

Logs **user proximity** and **attendance** incidents. These are created by the **Location/Time-Based Event Processor** when it detects relevant spatiotemporal events.

We may store proximity and attendance in **separate collections** or use a single `incidents` collection with a `type` field:

#### Option A: Single Collection

```json
{
  "_id": "<incidentId>",
  "type": "proximity",         // or "attendance"
  "userId": "<userId>",
  "eventId": "<eventId>",
  "timestamp": "2025-03-19T18:30:00Z",
  // ... any additional location/time data if relevant
}
```

#### Option B: Separate Collections

- `incidents_proximity`
- `incidents_attendance`

Each would have the same fields (minus the `type`), e.g.:
```json
// incidents_proximity
{
  "_id": "<incidentId>",
  "userId": "<userId>",
  "eventId": "<eventId>",
  "timestamp": "2025-03-19T18:30:00Z"
  // ...
}

// incidents_attendance
{
  "_id": "<incidentId>",
  "userId": "<userId>",
  "eventId": "<eventId>",
  "timestamp": "2025-03-19T18:45:00Z"
  // ...
}
```

> - The **`userId`** corresponds to `user.user_id` in PostgreSQL.  
> - The **`eventId`** corresponds to the `_id` in the MongoDB `events` collection.  
> - We could also store a direct reference to `acidEventId` if we prefer referencing the SQL row.

---

### 4. `analytics` Collection

Holds **aggregated metrics**, such as daily or per-event conversion rates, total attendance, or any other computed KPI from the **Analytics & Recommendation Engine**. A typical document might be:

```json
{
  "_id": "<metricId>",
  "type": "conversionRate",    // e.g. "conversionRate", "attendanceCount", etc.
  "eventId": "<eventId>",      // or could reference userId, or be a global metric
  "value": 0.42,               // numeric value for the metric
  "timestamp": "2025-03-20T02:00:00Z"
  // ... other dimensions/fields as needed
}
```

> - This closely parallels what we had under `analytics/metrics` in Firebase.  
> - For more complex analytics, we might have multiple documents per date, event, or user segmentation.

---

## Explanation / Relationships

1. **Events**  
   - **PostgreSQL**: Minimal fields in `event` table (`event_id`, `name`, `start_time`…).  
   - **MongoDB**: Full or frequently updated fields in `events` collection (`status`, `location`, `providerId`, etc.).  
   - A document’s `_id` in `events` can map to `rt_event_id` in SQL for cross-referencing.

2. **Recommended Bets**  
   - **MongoDB**: `recommendedBets` collection references `userId` (PostgreSQL `user.user_id`) and `eventId` (MongoDB `events._id`).  
   - Populated by the **Analytics & Recommendation Engine**.  
   - Read by the **Bet Management Module** or the mobile app for user-facing recommendations.

3. **Incidents** (Proximity / Attendance)  
   - Logged in **MongoDB** by the **Location/Time-Based Event Processor**.  
   - Each record references `userId` (matching the PostgreSQL user) and `eventId` (matching the MongoDB event document).  
   - Additional data can be included (GPS coordinates, timestamps, etc.).

4. **Analytics**  
   - Aggregated metrics stored in **MongoDB**.  
   - Each metric references either an event (`eventId`), a user (`userId`), or a global dimension.  
   - Used for reporting, insights, or additional recommendation logic.

5. **User Identifiers**  
   - Our **primary user ID** resides in **PostgreSQL** (`user.user_id`).  
   - For external authentication, store an additional field (if needed).  
   - In MongoDB documents, store `userId` that references the primary key from the SQL table.

---

## Additional Considerations

- **UUIDs vs. ObjectIds**:  
  - In PostgreSQL, we can use UUIDs (native type) or strings as primary keys.  
  - In MongoDB, the default `_id` is an `ObjectId`, but we can override it with a UUID or string if we want consistency across databases.

- **Real-Time Features**:  
  - While Firebase RTDB offered built-in real-time listeners, we can achieve near-real-time updates using **MongoDB Change Streams**, **Pub/Sub** messaging, or **WebSockets** integrated with Django Channels or a separate real-time service.

- **Security & Access Control**:  
  - Instead of Firebase Security Rules, we’ll rely on **Django’s authentication/authorization** and possibly **MongoDB’s access controls**.  
  - API endpoints in our Django monolith handle read/write logic to both databases, ensuring consistent security policies.

- **Backward Compatibility**:  
  - If we had stored `uid` from Firebase Auth as our primary user key, we should maintain a mapping in the `user` table so existing IDs still match.  
  - For any references to `Firebase RTDB keys`, we can store them as strings in MongoDB’s `_id` or a dedicated field, ensuring old references remain valid.

---

## 3.5 API Contract and Component Rationale

### 1. Real-Time Database (Firebase)

**Purpose**  
- Store and synchronize real-time data (sports events, recommended bets, location-based logs) to client apps.  
- Provide a high-level interface for other modules to read/write real-time data.

**Typical Usage**  
- The **Bet Management Module** manages references to upcoming events and recommended bets here (CRUD).  
- The **Location/Time-Based Event Processor** stores location/incidents logs.  
- The **Analytics & Recommendation Engine** writes recommended bets & metrics.  
- The mobile app (user) synchronizes to these references in real time.

Since Firebase Real-Time Database does not follow a strict REST pattern (using WebSocket-like syncing or REST endpoints under the hood), we define an abstract contract:

#### API Contract
```plaintext
1) readData(path: string) => Promise<any>
   - Reads data from a specified path in the real-time DB.
   - Input: path (e.g. "events/<eventId>", "recommendedBets/<userId>", etc.)
   - Output: data object (exact fields omitted here).

2) writeData(path: string, data: any) => Promise<void>
   - Writes/overwrites data at a specified path.
   - Input: path, data payload.
   - No direct output (success/failure).

3) updateData(path: string, partialData: any) => Promise<void>
   - Performs partial update/merge at a path.
   - Input: path, partialData.
   - No direct output (success/failure).

4) deleteData(path: string) => Promise<void>
   - Deletes data at a specified path.
   - Input: path.
   - No direct output (success/failure).
```

> **Note:** In actual Firebase usage, these calls might be handled by client SDK methods or admin SDK calls from the server side. The above is an abstract interface.

---

### 2. ACID Database (SQL)

**Purpose**  
- Provide transactional integrity for critical data like bets, user balances, and relationships to real-time entities.  
- The **Bet Management Module** and **User Management Module** perform synchronous CRUD and transactional operations here.  
- The **Analytics & Recommendation Engine** periodically reads from this DB for data ingestion.

#### API Contract
```plaintext
1) createRecord(entityName: string, payload: any) => Promise<RecordID>
   - Inserts a new record of a specified entity (e.g. "bet", "user", "event") in the ACID DB.
   - Input: entityName, payload.
   - Output: newly created record ID.

2) readRecord(entityName: string, recordId: string) => Promise<any>
   - Retrieves a single record by ID.
   - Input: entityName, recordId.
   - Output: record data.

3) updateRecord(entityName: string, recordId: string, payload: any) => Promise<void>
   - Updates an existing record by ID (often within a transaction).
   - Input: entityName, recordId, payload.
   - No direct output (success/failure).

4) deleteRecord(entityName: string, recordId: string) => Promise<void>
   - Deletes a record by ID.
   - Input: entityName, recordId.
   - No direct output (success/failure).

5) runTransactionalOperation(operations: DBOperation[]) => Promise<void>
   - Executes a sequence of inserts/updates/deletes atomically.
   - Input: array of operations (insert, update, delete).
   - No direct output (success/failure).

6) queryRecords(entityName: string, queryParams: QueryParams) => Promise<any[]>
   - Retrieves multiple records based on filters, joins, etc.
   - Input: entityName, query parameters.
   - Output: list of matching records.
```

---

### 3. Sports Data Integration Module  
*(**Background Worker** – polls external providers & registers webhooks)*

**Purpose**  
- Acts as an adapter to external sports data providers.  
- Updates the Real-Time DB and/or ACID DB with upcoming event info, live data (odds, scores), and final results.  
- Runs on a **scheduled task** (e.g. every minute) to poll for non-live events.  
- Registers **webhooks** with providers for a real-time feed on active/live events.

#### API Contract

> **Inbound from internal system** (if needed, e.g., for starting/stopping tasks):
```plaintext
1) startPolling(providerId: string) => void
   - Initiates periodic polling for a given provider.

2) stopPolling(providerId: string) => void
   - Stops periodic polling for a given provider.

3) registerEventWebhook(eventId: string, callbackUrl: string) => void
   - Registers a webhook on the external provider for a specific live event.

4) onWebhookReceived(payload: any) => void
   - Endpoint invoked by sports providers to deliver live updates.
   - Typically an HTTP endpoint to receive provider webhook callbacks.
   - Internally, updates the Real-Time and/or ACID DB (e.g., update scores, odds).
```

> **Outbound to Real-Time / ACID DB**  
- No direct “API” calls here; rather, this module uses the interfaces of the Real-Time DB and ACID DB to perform writes/updates.

---

### 4. Sports Data Provider (External)

**Purpose**  
- External service(s) providing live sports data.  
- Since this is not under our control, we define the minimal expected interactions.

#### API Contract (High-Level)

> **Inbound** (from us to the provider):
```plaintext
1) pollEvents(providerId: string) => any
   - Calls the provider’s REST endpoint to get upcoming events or odds.
   - Called every minute by the Sports Data Integration Module.

2) registerWebhook(eventId: string, callbackUrl: string) => void
   - Requests the provider to send live updates for eventId to our callbackUrl.
```

> **Outbound** (from provider to us via webhooks):
```plaintext
1) POST /webhook/<providerName>
   - The provider calls our URL with real-time updates (scores, odds).
   - The exact path is determined by our server configuration.
```

---

### 5. Location/Time-Based Event Processor  
*(**Real-time Processing Service** subscribed to spatiotemporal events)*

**Purpose**  
- Receives user location and timing data (via the Unified API) to check proximity or attendance at events.  
- Reads event data from the Real-Time DB (e.g., event location, start time) to determine if the user is “near” or “attending.”  
- Logs these occurrences in the Real-Time DB.  
- Sends notifications to the **Push Service** when conditions are met.

#### API Contract

> **Inbound** (invoked by the Unified API Layer or via a pub/sub topic):
```plaintext
1) processLocationUpdate(userId: string, locationData: any, timestamp: Date) => void
   - Processes incoming location/time data from the user.
   - Reads event info from the Real-Time DB to check if the user is near/attending.
   - Publishes any relevant “proximity” or “attendance” messages internally.
```

> **Outbound** (to Real-Time DB and Push Service):
```plaintext
2) recordProximityIncident(userId: string, eventId: string) => void
   - Writes a proximity log to the Real-Time DB (e.g., "incidents/proximity/...").

3) recordAttendanceIncident(userId: string, eventId: string) => void
   - Writes an attendance log to the Real-Time DB (e.g., "incidents/attendance/...").

4) sendNotification(userId: string, notificationData: any) => void
   - Invokes the external Push Service to alert the user of proximity or attendance triggers.
   - Includes minimal data: user identifier and message content.
```

> **Asynchronous Nature:**  
- This processor may run as a **real-time service** subscribed to an internal queue/topic (e.g., published by the Unified API whenever a user sends location updates).

---

### 6. Push Service (External)

**Purpose**  
- External push mechanism (e.g., via Firebase) for sending notifications to user devices.  
- Not controlled by our backend, so we define a minimal “interface” for how we call it.

#### API Contract (High-Level)
```plaintext
1) sendPushMessage(userToken: string, messagePayload: any) => void
   - Called by internal modules (e.g., Location/Time-Based Event Processor) with the user's device token and message content.
   - The push service handles actual delivery to the user’s mobile device.
```

---

### 7. Analytics & Recommendation Engine  
*(**Batch/Stream Processing Service**, runs nightly or on a schedule)*

**Purpose**  
- Periodically ingests data from the ACID DB (bets, users) and Real-Time DB (location incidents, events) to compute:
  - Recommended bets per user.
  - Metrics such as conversion rate and total attendance.
- Stores the results back to the Real-Time Database.

#### API Contract

> **Inbound** (internal scheduling or manual trigger):
```plaintext
1) runDailyAnalytics() => void
   - Main entry point invoked by a scheduler (cron-like job).
   - Reads data from the ACID & Real-Time DB, runs calculations, then persists results.
```

> **Outbound** (to Real-Time DB):
```plaintext
2) storeRecommendations(userId: string, recommendations: any) => void
   - Writes recommended bets data for a user to the Real-Time DB (e.g., "recommendedBets/<userId>").

3) storeMetrics(metrics: any) => void
   - Writes aggregated metrics (e.g., attendance counts, conversion rates) back to the Real-Time DB 
     (e.g., "analytics/metrics").
```

---

### 8. Bet Management Module (Core Business Logic Service)

**Purpose**  
- Manages all **bet**-related operations: listing events, placing bets, retrieving bet history, etc.  
- Synchronously called by the **Unified API Layer** for each user request.  
- Interacts with both:  
  - **ACID DB** for transactional bet creation, updates, and user balances.  
  - **Real-Time DB** for reading events or recommended bets references.

#### API Contract

> **Inbound** (from the Unified API Layer):
```plaintext
1) listEvents(filterParams: any) => Promise<any[]>
   - Returns a list of upcoming events (optionally filtered by date, team, location, etc.).
   - Internally reads Real-Time DB references (or a mix with the ACID DB if events are stored there).

2) listRecommendedBets(userId: string, filterParams: any) => Promise<any[]>
   - Retrieves recommended bets for a user from the Real-Time DB (e.g., "recommendedBets/<userId>").
   - Optionally applies filtering or sorting.

3) placeBet(userId: string, betInfo: any) => Promise<BetConfirmation>
   - Creates a new bet transaction (ACID DB).
   - Deducts the user balance, inserts the bet record, and returns a confirmation (bet ID, status).

4) getBetHistory(userId: string) => Promise<any[]>
   - Queries the ACID DB for past bets (SELECT).
   - Returns minimal data (bet IDs, outcomes).

5) getBetDetails(betId: string) => Promise<any>
   - Returns detailed information for a specific bet (e.g., stake, odds, result) from the ACID DB.

6) createOrUpdateEvent(eventInfo: any) => Promise<string>
   - (Optional) Used for administrative or scheduled tasks to create/update event records in both the ACID DB and Real-Time DB.
   - Returns the event ID.
```

---

### 9. User Management Module (Support Service)

**Purpose**  
- Handles standard user CRUD operations (profiles, preferences) separate from authentication.  
- Synchronously called by the **Unified API Layer** for user-related requests (e.g., updating profiles).  
- Stores user information in the ACID DB (and optionally in the Real-Time DB if needed).

#### API Contract

> **Inbound** (from the Unified API Layer):
```plaintext
1) createUser(userData: any) => Promise<UserID>
   - Creates a user record in the ACID DB (and, if relevant, in the Real-Time DB).

2) getUser(userId: string) => Promise<any>
   - Retrieves user information from the ACID DB.

3) updateUser(userId: string, userData: any) => Promise<void>
   - Updates user information in the ACID DB.

4) deleteUser(userId: string) => Promise<void>
   - Removes the user record from the ACID DB (and any references in the Real-Time DB).
```

---

### 10. User Authentication Service (External)

**Purpose**  
- Provided by Firebase, this service handles registration, login, and token issuance.  
- We do not implement it ourselves; we only define how to integrate with it.

#### API Contract (High-Level)
```plaintext
1) POST /auth/register 
   - Firebase endpoint to create new user credentials.
   - Returns an auth token or user ID upon success.

2) POST /auth/login 
   - Firebase endpoint to validate credentials and return a session token.

3) verifyToken(token: string) => Promise<AuthUser>
   - Firebase method to verify the authenticity of a JWT or similar credential.
   - Typically used internally by the Unified API Layer to authorize requests.
```

---

### 11. Unified API Layer (API Gateway)

**Purpose**  
- Serves as the *entry point* for all **user-facing HTTP/HTTPS** calls.  
- Forwards requests to the **Bet Management Module** or **User Management Module**.  
- Relays location updates to the **Location/Time-Based Event Processor** when needed.  
- Delegates authentication to Firebase (via token verification) as requests arrive.

#### API Contract

> **Inbound** (from Mobile App / User):
```plaintext
1) POST /users
   - Creates a user (invokes User Management Module's createUser).

2) GET /users/{userId}
   - Retrieves user info (invokes User Management Module's getUser).

3) PUT /users/{userId}
   - Updates user info (invokes User Management Module's updateUser).

4) DELETE /users/{userId}
   - Deletes a user (invokes User Management Module's deleteUser).

5) GET /events
   - Returns upcoming events (invokes Bet Management Module's listEvents).

6) GET /events/recommended
   - Returns recommended bets for the authenticated user (invokes Bet Management Module's listRecommendedBets).

7) POST /bets
   - Places a bet (invokes Bet Management Module's placeBet).

8) GET /bets
   - Retrieves bet history (invokes Bet Management Module's getBetHistory).

9) GET /bets/{betId}
   - Retrieves details for a specific bet (invokes Bet Management Module's getBetDetails).

10) POST /location
   - Receives user location/time data (for geofencing).
   - Forwards data to the Location/Time-Based Event Processor (e.g., processLocationUpdate).
```

> **Outbound:**  
- This layer simply orchestrates requests to internal modules and returns HTTP responses to the client.

---

### 12. User (Mobile App)

**Purpose**  
- Interacts with the **Unified API Layer** over HTTPS and synchronizes with the **Real-Time Database** (via Firebase).  
- Receives push notifications from the **Push Service**.

#### Key Interactions (Not a Strict API)
1. **Login/Register** – Uses Firebase Auth endpoints (`/auth/login`, `/auth/register`).
2. **View/Filter Events** – Calls `GET /events` on the Unified API; also syncs with the Real-Time DB for live updates.
3. **View Recommended Bets** – Calls `GET /events/recommended`; automatically updated if Real-Time DB contains a recommended bets node for the user.
4. **Place a Bet** – Calls `POST /bets`.
5. **View Bet History** – Calls `GET /bets` and `GET /bets/{betId}`.
6. **Send Location Updates** – Calls `POST /location` frequently or streams location data (implementation-specific).

---

## Asynchronous or Background Processes

The following components operate outside the direct request/response cycle:

1. **Sports Data Integration Module**  
   - Runs on a scheduled interval to poll external sports data providers.  
   - Receives asynchronous **webhooks** from providers for live events.

2. **Location/Time-Based Event Processor**  
   - Subscribed to user location events (via an internal queue or direct calls from the Unified API).  
   - Processes real-time checks and logs results to the Real-Time DB while triggering push notifications.

3. **Analytics & Recommendation Engine**  
   - Executes daily or periodic batch jobs to ingest data, compute recommendations, and store metrics.

---

## 3.6 Input/Output Format for API Contract

> **Key Conventions Used Throughout**  
> - **JSON-based** request/response bodies (or message payloads).  
> - **ISO 8601** timestamps (UTC) for date/time fields (e.g., `"2025-01-15T19:20:30Z"`).  
> - **Strings** for UUIDs or Firebase IDs (e.g., `"user_id": "abc123"`).  
> - **Numbers** for currency/balance/odds/stakes, with decimal precision as appropriate.  
> - **Optional fields** are noted as such.  
> - **Examples** are illustrative. Field names must remain consistent with your final code and DB schema.

---

## 1. Real-Time Database (Firebase) API

This interface (often just the Firebase Admin SDK or client SDK) abstracts reading/writing data at paths in the NoSQL store. While Firebase doesn’t strictly use REST calls for all operations, below is a **logical** contract.

### 1.1 `readData(path: string) => Promise<any>`

**Purpose**  
Retrieve JSON data from a specified Firebase RTDB path.

**Input**  
```json
{
  "path": "string" // e.g. "events/event123", "recommendedBets/userABC", etc.
}
```

- `path`: The hierarchical location in RTDB from which data should be read.

**Output**  
```json
{
  "data": { ... } // The JSON object stored at the specified path, or null if not found.
}
```

**Example**  
- **Input**: `path = "events/event123"`  
- **Output**:  
  ```json
  {
    "data": {
      "acidEventId": "ee4b9f1f",
      "name": "Team A vs Team B",
      "sport": "soccer",
      "location": { "lat": 40.7128, "lng": -74.0060 },
      "startTime": "2025-01-15T19:00:00Z",
      "status": "upcoming",
      "providerId": "extProvider001"
    }
  }
  ```

---

### 1.2 `writeData(path: string, data: any) => Promise<void>`

**Purpose**  
**Create/overwrite** data at a path in Firebase RTDB.

**Input**  
```json
{
  "path": "string",
  "data": { ... } // Arbitrary JSON structure to store
}
```

**Output**  
No direct output—just a success/failure (exception) response.

**Example**  
- **Input**:  
  ```json
  {
    "path": "recommendedBets/userABC/reco001",
    "data": {
      "eventId": "event123",
      "betType": "WIN",
      "description": "Recommended bet for next match",
      "createdAt": "2025-01-16T02:00:00Z"
    }
  }
  ```

---

### 1.3 `updateData(path: string, partialData: any) => Promise<void>`

**Purpose**  
**Merge** or partially update fields at a path.

**Input**  
```json
{
  "path": "string",
  "partialData": { ... } // Only changed fields
}
```

**Output**  
No direct output—just success/failure.

**Example**  
- **Input**:  
  ```json
  {
    "path": "events/event123",
    "partialData": {
      "status": "live"
    }
  }
  ```
  This merges `"status": "live"` into the existing event node.

---

### 1.4 `deleteData(path: string) => Promise<void>`

**Purpose**  
Delete data at the specified path.

**Input**  
```json
{
  "path": "string"
}
```

**Output**  
No direct output—just success/failure.

---

## 2. ACID Database (SQL) API

Generic interface for **CRUD** + queries + transactions. In practice, you’ll have more specific APIs for user, event, bet, etc. But here’s the **generic** version.

### 2.1 `createRecord(entityName: string, payload: any) => Promise<RecordID>`

**Purpose**  
Insert a new row in the specified table (user, event, bet, etc.).

**Input**  
```json
{
  "entityName": "string", // e.g. "user", "event", "bet"
  "payload": {
    // The fields relevant to that entity
    // Example for "user":
    "user_id": "string",
    "email": "string",
    "phone": "string (optional)",
    "name": "string (optional)",
    "balance": number,
    "created_at": "string (ISO timestamp)",
    "updated_at": "string (ISO timestamp)"
    // ...
  }
}
```

> The `payload` shape depends on the entity:
> - **user**: must include at least `user_id`, possibly `email`, `balance` (if used).
> - **event**: must include at least `event_id`, `name`, `start_time`.
> - **bet**: must include at least `bet_id`, `user_id`, `event_id`, `stake`, `odds`, `status`.

**Output**  
```json
{
  "recordId": "string" // The newly inserted primary key
}
```
- Typically, this might return the same ID you passed, or an auto-generated one.

---

### 2.2 `readRecord(entityName: string, recordId: string) => Promise<any>`

**Purpose**  
Retrieve a **single** row by its primary key.

**Input**  
```json
{
  "entityName": "string", // e.g. "user"
  "recordId": "string"    // e.g. "abc123"
}
```

**Output**  
```json
{
  "record": {
    // The full row data
  }
}
```
- The schema of `record` depends on `entityName`.

**Example**  
- **Input**:  
  ```json
  {
    "entityName": "bet",
    "recordId": "bet555"
  }
  ```
- **Output**:
  ```json
  {
    "record": {
      "bet_id": "bet555",
      "user_id": "userABC",
      "event_id": "event123",
      "stake": 50.0,
      "odds": 1.85,
      "status": "placed",
      "created_at": "2025-01-15T19:05:00Z",
      "updated_at": "2025-01-15T19:05:00Z"
    }
  }
  ```

---

### 2.3 `updateRecord(entityName: string, recordId: string, payload: any) => Promise<void>`

**Purpose**  
Update an existing row. Usually in an atomic transaction if needed.

**Input**  
```json
{
  "entityName": "string",
  "recordId": "string",
  "payload": {
    // Fields to update
    "status": "string",
    "updated_at": "2025-01-15T20:00:00Z"
  }
}
```

**Output**  
No direct output—just success/failure.

---

### 2.4 `deleteRecord(entityName: string, recordId: string) => Promise<void>`

**Purpose**  
Delete an existing row by ID.

**Input**  
```json
{
  "entityName": "string",
  "recordId": "string"
}
```

**Output**  
No direct output—just success/failure.

---

### 2.5 `runTransactionalOperation(operations: DBOperation[]) => Promise<void>`

**Purpose**  
Execute multiple inserts/updates/deletes **atomically**.

**Input**  
```json
{
  "operations": [
    {
      "type": "insert" | "update" | "delete",
      "entityName": "string",
      "recordId": "string (if needed for update/delete)",
      "payload": { ... } // For insert/update
    },
    // additional operations...
  ]
}
```

**Output**  
No direct output—just success/failure (rollback if any operation fails).

---

### 2.6 `queryRecords(entityName: string, queryParams: QueryParams) => Promise<any[]>`

**Purpose**  
Retrieve **multiple** rows by filter, sorting, etc.

**Input**  
```json
{
  "entityName": "string",
  "queryParams": {
    "filters": [
      { "field": "string", "operator": "=", "value": "any" },
      // additional filters
    ],
    "sort": { "field": "string", "direction": "ASC" | "DESC" },
    "limit": number
    // other query options
  }
}
```

**Output**  
```json
{
  "results": [
    { ... }, // each array element is one record
    ...
  ]
}
```

**Example**  
- **Input**:  
  ```json
  {
    "entityName": "bet",
    "queryParams": {
      "filters": [
        { "field": "user_id", "operator": "=", "value": "userABC" }
      ],
      "sort": { "field": "created_at", "direction": "DESC" },
      "limit": 50
    }
  }
  ```
- **Output**:  
  ```json
  {
    "results": [
      {
        "bet_id": "bet777",
        "user_id": "userABC",
        ...
      },
      ...
    ]
  }
  ```

---

## 3. Sports Data Integration Module

A **background worker** that polls external sports providers and handles webhooks.

### 3.1 `startPolling(providerId: string) => void`

**Input**  
```json
{
  "providerId": "string"
}
```
- Example: `"providerId": "extProvider001"`.

**Behavior**  
- Instructs the module to start the scheduled task that calls the provider’s `pollEvents`.

No direct output.

---

### 3.2 `stopPolling(providerId: string) => void`

**Input**  
```json
{
  "providerId": "string"
}
```
Stops the poll. No direct output.

---

### 3.3 `registerEventWebhook(eventId: string, callbackUrl: string) => void`

**Input**  
```json
{
  "eventId": "string",
  "callbackUrl": "string" // e.g. "https://api.myapp.com/webhook/externalProvider"
}
```

No direct output.

---

### 3.4 `onWebhookReceived(payload: any) => void`

**Inbound HTTP** from external providers. The payload typically includes live updates for an event.

**Input (example)**  
```json
{
  "eventId": "string",
  "timestamp": "string (ISO8601)",
  "type": "scoreUpdate" | "oddsUpdate" | "eventEnd" | ...,
  "details": {
    "score": "2-1",
    "odds": 1.75,
    "status": "live"
  }
}
```
- The exact shape depends on each provider’s spec, but we expect at least an `eventId`.

**Behavior**  
- The module updates Real-Time DB (e.g., `/events/<eventId>`) and/or ACID DB `event` row with new data.  
- No direct return. Respond with HTTP 200 to the provider if successful.

---

## 4. Sports Data Provider (External)

We **do not** control the provider’s internals, but the minimal contract is:

### 4.1 `pollEvents(providerId: string) => any`

**Input**  
```json
{
  "providerId": "string"
}
```
The module calls the provider’s REST endpoint with this `providerId`. The provider responds with:

**Output Example**  
```json
{
  "events": [
    {
      "providerEventId": "AAA111",
      "name": "Team A vs Team B",
      "startTime": "2025-01-15T19:00:00Z",
      "status": "upcoming",
      "odds": 1.85
      // ...
    },
    ...
  ]
}
```

### 4.2 `registerWebhook(eventId: string, callbackUrl: string) => void`

We request the provider to send live updates to our `callbackUrl`. Implementation detail—just conceptual.

### 4.3 `POST /webhook/<providerName>`

The provider calls our `onWebhookReceived` method with a JSON payload (previously shown).

---

## 5. Location/Time-Based Event Processor

A real-time service for geofencing logic.

### 5.1 `processLocationUpdate(userId: string, locationData: any, timestamp: Date) => void`

**Input**  
```json
{
  "userId": "string", 
  "locationData": {
    "lat": number,
    "lng": number
  },
  "timestamp": "string (ISO8601)"
}
```

**Behavior**  
- Reads from RTDB `/events/...` to see if user is near an event location at `timestamp`.  
- Might call `recordProximityIncident` or `recordAttendanceIncident`, then `sendNotification`.

No direct output.

---

### 5.2 `recordProximityIncident(userId: string, eventId: string) => void`

**Input**  
```json
{
  "userId": "string",
  "eventId": "string"
}
```

**Behavior**  
- Writes a new node under `incidents/proximity/<incidentId>` in RTDB, e.g.:
  ```json
  {
    "userId": "string",
    "eventId": "string",
    "timestamp": "2025-01-15T19:10:00Z"
  }
  ```
No direct output.

---

### 5.3 `recordAttendanceIncident(userId: string, eventId: string) => void`

**Input**  
```json
{
  "userId": "string",
  "eventId": "string"
}
```

**Behavior**  
- Similar to proximity, but logs under `incidents/attendance/<incidentId>`.
No direct output.

---

### 5.4 `sendNotification(userId: string, notificationData: any) => void`

**Input**  
```json
{
  "userId": "string",
  "notificationData": {
    "title": "string",
    "body": "string",
    "eventId": "string (optional, if relevant)",
    // ...
  }
}
```

**Behavior**  
- Invokes the external Firebase Push Service with the user’s device token + message.  
No direct output.

---

## 6. Push Service (External)

### 6.1 `sendPushMessage(userToken: string, messagePayload: any) => void`

**Input**  
```json
{
  "userToken": "string", // The device token from Firebase
  "messagePayload": {
    "title": "string",
    "body": "string",
    "clickAction": "string (optional)",
    // ...
  }
}
```

No direct output (the push service handles actual delivery).

---

## 7. Analytics & Recommendation Engine

A **batch/stream** process that runs nightly or periodically.

### 7.1 `runDailyAnalytics() => void`

No direct input—triggered by a scheduler.

**Behavior**  
1. Reads user/bet data from ACID DB.  
2. Reads incidents from RTDB.  
3. Computes recommended bets, usage metrics.  
4. Writes to RTDB via `storeRecommendations` and `storeMetrics`.

No direct output.

---

### 7.2 `storeRecommendations(userId: string, recommendations: any) => void`

**Input**  
```json
{
  "userId": "string",
  "recommendations": [
    {
      "recommendationId": "string (unique within user)",
      "eventId": "string (RTDB key)",
      "betType": "string", // e.g. "WIN", "OVER_UNDER"
      "description": "string",
      "createdAt": "string (ISO8601)"
    },
    ...
  ]
}
```

**Behavior**  
- For each item in `recommendations`, writes to `recommendedBets/<userId>/<recommendationId>` in RTDB.

No direct output.

---

### 7.3 `storeMetrics(metrics: any) => void`

**Input**  
```json
{
  "metrics": [
    {
      "metricId": "string (push key or UUID)",
      "type": "string", // e.g. "conversionRate", "attendanceCount"
      "eventId": "string (optional if metric is event-specific)",
      "value": number,
      "timestamp": "string (ISO8601)"
    },
    ...
  ]
}
```

**Behavior**  
- Writes each metric to `analytics/metrics/<metricId>`.

No direct output.

---

## 8. Bet Management Module

Core business logic for bets and events. Called synchronously by the API Layer.

### 8.1 `listEvents(filterParams: any) => Promise<any[]>`

**Input**  
```json
{
  "filterParams": {
    "sport": "string (optional)",
    "startDate": "string (ISO8601, optional)",
    "endDate": "string (ISO8601, optional)",
    // etc.
  }
}
```

**Output**  
```json
{
  "events": [
    {
      "eventId": "string (RTDB key)",
      "acidEventId": "string (ACID DB ref)",
      "name": "string",
      "sport": "string",
      "location": { "lat": number, "lng": number },
      "startTime": "string (ISO8601)",
      "status": "string",
      "providerId": "string"
    },
    ...
  ]
}
```

> Internally, the module may read from RTDB `/events` or from the ACID DB’s `event` table.

---

### 8.2 `listRecommendedBets(userId: string, filterParams: any) => Promise<any[]>`

**Input**  
```json
{
  "userId": "string",
  "filterParams": {
    // Possibly filter by sport, date, etc.
  }
}
```

**Output**  
```json
{
  "recommendedBets": [
    {
      "recommendationId": "string",
      "eventId": "string",
      "betType": "string",
      "description": "string",
      "createdAt": "string (ISO8601)"
    },
    ...
  ]
}
```
> Pulled from `recommendedBets/<userId>` in RTDB, possibly filtered.

---

### 8.3 `placeBet(userId: string, betInfo: any) => Promise<BetConfirmation>`

**Input**  
```json
{
  "userId": "string",
  "betInfo": {
    "eventId": "string",      // references ACID DB's event or RTDB's <eventId>
    "stake": number,
    "odds": number,
    "status": "placed" // default
  }
}
```

**Output**  
```json
{
  "betId": "string",
  "status": "placed", // or "error" if something fails
  "timestamp": "2025-01-15T19:20:00Z"
}
```

**Behavior**  
- Deducts user’s balance, creates a row in `bet` table.  
- If success, returns `betId` plus final status.  

---

### 8.4 `getBetHistory(userId: string) => Promise<any[]>`

**Input**  
```json
{
  "userId": "string"
}
```

**Output**  
```json
{
  "bets": [
    {
      "betId": "string",
      "eventId": "string",
      "stake": number,
      "odds": number,
      "status": "string",
      "created_at": "string (ISO8601)",
      "updated_at": "string (ISO8601)"
    },
    ...
  ]
}
```
> This is data from the ACID DB `bet` table (filtered by `user_id`).

---

### 8.5 `getBetDetails(betId: string) => Promise<any>`

**Input**  
```json
{
  "betId": "string"
}
```

**Output**  
```json
{
  "bet": {
    "betId": "string",
    "userId": "string",
    "eventId": "string",
    "stake": number,
    "odds": number,
    "status": "string",
    "created_at": "string (ISO8601)",
    "updated_at": "string (ISO8601)"
  }
}
```
> A single record from ACID DB’s `bet` table.

---

### 8.6 `createOrUpdateEvent(eventInfo: any) => Promise<string>`

**Input**  
```json
{
  "eventInfo": {
    "eventId": "string (RTDB key) (optional for create)",
    "acidEventId": "string (ACID DB primary key) (optional)",
    "name": "string",
    "sport": "string",
    "location": { "lat": number, "lng": number },
    "startTime": "string (ISO8601)",
    "status": "string",
    "providerId": "string"
  }
}
```

**Output**  
```json
{
  "eventId": "string" // The final RTDB key or ACID key used
}
```

**Behavior**  
- Writes/updates both the ACID `event` table and the RTDB `events/<eventId>` node to keep them in sync.

---

## 9. User Management Module (Support Service)

### 9.1 `createUser(userData: any) => Promise<UserID>`

**Input**  
```json
{
  "userData": {
    "user_id": "string",   // often the same as Firebase uid
    "email": "string (unique)",
    "phone": "string (optional)",
    "name": "string (optional)",
    "balance": number (optional, default=0)
  }
}
```

**Output**  
```json
{
  "userId": "string"
}
```

---

### 9.2 `getUser(userId: string) => Promise<any>`

**Input**  
```json
{
  "userId": "string"
}
```

**Output**  
```json
{
  "user": {
    "user_id": "string",
    "email": "string",
    "phone": "string",
    "name": "string",
    "balance": number,
    "created_at": "string",
    "updated_at": "string"
  }
}
```

---

### 9.3 `updateUser(userId: string, userData: any) => Promise<void>`

**Input**  
```json
{
  "userId": "string",
  "userData": {
    "phone": "string",
    "name": "string",
    "balance": number,
    // ...
  }
}
```
No output (just success/failure).

---

### 9.4 `deleteUser(userId: string) => Promise<void>`

**Input**  
```json
{
  "userId": "string"
}
```
No output (just success/failure).

---

## 10. User Authentication Service (External)

Typically, you use **Firebase Auth** endpoints:

### 10.1 `POST /auth/register`

**Input**  
```json
{
  "email": "string",
  "password": "string"
}
```

**Output**  
```json
{
  "uid": "string", // Firebase user ID
  "idToken": "string" // JWT
}
```

---

### 10.2 `POST /auth/login`

**Input**  
```json
{
  "email": "string",
  "password": "string"
}
```

**Output**  
```json
{
  "uid": "string",
  "idToken": "string"
}
```

---

### 10.3 `verifyToken(token: string) => Promise<AuthUser>`

**Input**  
```json
{
  "token": "string (JWT or similar)"
}
```

**Output**  
```json
{
  "uid": "string",
  "email": "string",
  "name": "string (optional)",
  "phone": "string (optional)"
}
```

---

## 11. Unified API Layer (API Gateway)

This layer **exposes HTTP endpoints** to the mobile app. It **forwards** requests to the relevant modules. Below are the **request/response** formats for each HTTP route.

### 11.1 `POST /users`

- **Request Body**  
  ```json
  {
    "email": "string",
    "phone": "string (optional)",
    "name": "string (optional)",
    "balance": number (optional)
  }
  ```
  > The Gateway might also get the `uid` from Firebase Auth in the headers.

- **Response Body**  
  ```json
  {
    "userId": "string"
  }
  ```

### 11.2 `GET /users/{userId}`

- **Response Body**  
  ```json
  {
    "user": {
      "user_id": "string",
      "email": "string",
      "phone": "string",
      "name": "string",
      "balance": number,
      "created_at": "string",
      "updated_at": "string"
    }
  }
  ```

### 11.3 `PUT /users/{userId}`

- **Request Body**  
  ```json
  {
    "phone": "string (optional)",
    "name": "string (optional)",
    "balance": number (optional)
  }
  ```
- **Response**: No body (just success status).

### 11.4 `DELETE /users/{userId}`

- **Response**: No body (just success status).

---

### 11.5 `GET /events`

- **Query Params** (optional) for filtering (e.g. `?sport=soccer&startDate=2025-01-15`).
- **Response Body**  
  ```json
  {
    "events": [
      {
        "eventId": "string",
        "acidEventId": "string",
        "name": "string",
        "sport": "string",
        "location": { "lat": number, "lng": number },
        "startTime": "string (ISO8601)",
        "status": "string",
        "providerId": "string"
      },
      ...
    ]
  }
  ```

### 11.6 `GET /events/recommended`

- **Response Body**  
  ```json
  {
    "recommendedBets": [
      {
        "recommendationId": "string",
        "eventId": "string",
        "betType": "string",
        "description": "string",
        "createdAt": "string (ISO8601)"
      },
      ...
    ]
  }
  ```
  > The Gateway deduces `userId` from auth token, then calls `listRecommendedBets`.

---

### 11.7 `POST /bets` (Place a Bet)

- **Request Body**  
  ```json
  {
    "eventId": "string",
    "stake": number,
    "odds": number
  }
  ```
- **Response Body**  
  ```json
  {
    "betId": "string",
    "status": "placed" | "error",
    "timestamp": "string (ISO8601)"
  }
  ```

### 11.8 `GET /bets` (Bet History)

- **Response Body**  
  ```json
  {
    "bets": [
      {
        "betId": "string",
        "eventId": "string",
        "stake": number,
        "odds": number,
        "status": "string",
        "created_at": "string",
        "updated_at": "string"
      },
      ...
    ]
  }
  ```

### 11.9 `GET /bets/{betId}`

- **Response Body**  
  ```json
  {
    "bet": {
      "betId": "string",
      "userId": "string",
      "eventId": "string",
      "stake": number,
      "odds": number,
      "status": "string",
      "created_at": "string",
      "updated_at": "string"
    }
  }
  ```

---

### 11.10 `POST /location`

- **Request Body**  
  ```json
  {
    "lat": number,
    "lng": number,
    "timestamp": "string (ISO8601)"
  }
  ```
  > The Gateway identifies `userId` from auth token, then calls `processLocationUpdate(userId, {lat, lng}, timestamp)`.

- **Response**:  
  No body (just success status).

---

## 12. User (Mobile App)

The Flutter app calls the **Unified API** endpoints in JSON over HTTPS. It also directly **syncs** with the Real-Time Database (e.g., `events/<eventId>`) to get immediate updates.  
- **Push Notifications** are received via Firebase Cloud Messaging on the device.

**Relevant Data Structures**  
- For push messages:  
  ```json
  {
    "notification": {
      "title": "string",
      "body": "string"
    },
    "data": {
      "eventId": "string",
      "type": "proximityAlert",
      ...
    }
  }
  ```

---

## Final Notes

1. **Consistency with ACID Model**  
   - Whenever we use `"eventId"` in an RTDB structure, it refers to `rt_event_id` or an auto-generated Firebase key. Meanwhile, `acidEventId` is the primary key in `event` table.  
   - Similarly, `"userId"` is both the Firebase Auth `uid` and the `user.user_id` in ACID for a 1:1 mapping.

2. **Extending Fields**  
   - If we need additional fields (e.g., `teamAName`, `teamBName`, `score`), we just include them in the relevant requests and DB records. The core shape remains the same.

3. **Data Validation**  
   - For each input payload, we validate types (e.g., `stake` > 0, `odds` > 1.0, `balance` >= 0, etc.) and handle errors accordingly.

4. **Timestamp Storage**  
   - We store times in **ISO8601** strings, but our actual DB schema use `DATETIME`/`TIMESTAMP` types.

5. **Security**  
   - Our system require only authorized users can call certain endpoints (e.g., a user can only `GET /users/{userId}` for their own ID unless admin). Also set **Firebase RTDB rules** to protect these paths from unauthorized writes.

---

## 3.7 Mobile App Diagram

---

# 4. List of Implemented Features (IF)


---

1. **Location-Based Event Detection (Uses a Phone Sensor)**
   - **What**: Continuously gather real-time GPS coordinates from the mobile device.
   - **How**:
     - Implement background location tracking with appropriate device permissions (e.g., iOS Core Location or Android Location Services).
     - Set up geofences around known university sports venues.
   - **Why**:
     - Needed to detect if the user is *at* or *near* a sports venue during an event.
   - **Requirements Addressed**: (a) Uses phone sensor (GPS), (c) Context awareness, (b) & (f) also feed into Type 2 questions and triggers.

2. **Real-Time Betting Prompt Trigger (Answers Type 2 Questions)**
   - **What**: Display a pop-up betting prompt when the user is detected at an active sports game (or is near one).
   - **How**:
     - Upon receiving a “user isAtGame = true” signal from the backend, the mobile app pushes a betting prompt to the foreground.
     - Include quick-bet options and real-time reporting.
   - **Why**:
     - Directly addresses Type 2 questions by providing “real-time betting opportunities tailored to the user’s situation.”
   - **Requirements Addressed**: (b) Answers Type 2 questions.

3. **Context-Aware Notifications (Context Awareness)**
   - **What**: Automatically send alerts about ongoing or upcoming sports events if the user enters a defined proximity threshold (e.g., within 500 meters).
   - **How**:
     - Monitor geospatial data against event locations.
     - When proximity is detected, trigger a push notification with event details.
   - **Why**:
     - Ensures the user receives relevant information at the right time and place.
   - **Requirements Addressed**: (c) Context-aware functionality, (b) also aligns with providing timely info.

4. **Smart Bet Recommendations (Smart Feature)**
   - **What**: Analyze a user’s betting history to identify repeated bets on the same team and generate personalized recommendations or promotions.
   - **How**:
     - On the backend, aggregate recent betting transactions to compute a “loyalty index.”
     - If loyalty surpasses a set threshold, push targeted bet suggestions to the user’s app.
   - **Why**:
     - Delivers a personalized, “smart” feature that increases engagement.
   - **Requirements Addressed**: (d) Smart feature.

5. **User Authentication Module (Allows User Authentication)**
   - **What**: Implement a secure login and session management system.
   - **How**:
     - Support standard OAuth or custom username-password login.
     - Maintain session tokens and encrypt sensitive data.
   - **Why**:
     - Ensures only authorized users can place bets and receive personalized prompts.
   - **Requirements Addressed**: (e) User authentication.

6. **External Sports Calendar Integration (Uses External Services)**
   - **What**: Fetch event schedules from a sports calendar API to check if a game is in progress.
   - **How**:
     - Query an external sports event service (e.g., ESPN API or a university sports calendar).
     - Match event times and locations with user GPS data in real-time.
   - **Why**:
     - Essential to determine if a game is active and to schedule relevant notifications and prompts.
   - **Requirements Addressed**: (f) Uses external service distinct from authentication.
   
   Thanks for the details! I will now research and list additional features and screens that are essential to complement the existing functionalities for your Android-focused sports betting MVP. These will focus on minimal yet necessary components to ensure a streamlined experience, covering features like UI elements, event tracking, user engagement, and real-time betting mechanics.

7. **Sports Event & Odds Browser**  
   - **What:** A user interface for browsing upcoming and live sports events along with their betting odds. This is typically the home screen or main lobby of the app where users can see a list of matches/games available to bet on. Events can be organized by sport or date, and each listing shows basic details (teams/players, start time) and available odds for simple bets (e.g. win/lose).  
   - **How:** The app pulls schedule data from the integrated sports calendar (existing Feature 6) and displays it in a scrollable list or card format. For each event, the relevant odds are fetched from a basic odds source (could be a static feed or simple odds generator for MVP). Users can tap an event to see more details or directly select a bet outcome. The UI will follow Android Material Design guidelines for clarity – e.g. using tabs or filters to quickly find sports or leagues. This screen remains streamlined, showing only essential info and a **“Bet”** button for each outcome to maintain a clean look. (For example, if location-based detection (Feature 1) finds a user near a stadium, the app could highlight that local game at the top of the list.)  
   - **Why:** This feature is the cornerstone of user interaction – without it, users have no easy way to find and choose what to bet on. Industry best-practices note that a sports betting app must let users **see the schedule of matches and available bets, and place wagers in just a few clicks** ([Sports Betting App Development: Comprehensive Guide | Cogniteq](https://www.cogniteq.com/blog/sports-betting-app-development-what-you-should-know#:~:text=,just%20in%20a%20few%20clicks)). Providing a simple, intuitive browsing experience ensures the app is functional even when users aren’t receiving recommendations or notifications. It empowers users to explore betting options on their own, which is essential for engagement and a **user-friendly MVP**.

8. **Bet Selection & Bet Slip Confirmation**  
   - **What:** The workflow for selecting a bet outcome and confirming the wager through a **“bet slip.”** The bet slip is a common betting app interface that collects the user’s chosen bet(s), allows them to enter a stake (amount of points or tokens to wager), and then confirm the bet. This feature covers the screens and logic from the moment a user picks a specific outcome (e.g., Team A to win) to the final confirmation of placing that bet.  
   - **How:** When a user taps on an odd or outcome in the event list, the app adds that pick to a bet slip UI – usually a slide-up panel or separate screen showing the selected bet. The bet slip displays details like the chosen event, outcome, the odds, and a field for the user to input their stake (since no real money is involved in the MVP, this could be virtual credits or just for record). The user can review this information, then hit a **“Place Bet”** (or **“Confirm”**) button. Upon confirmation, the app’s backend (or local database) records the bet with all relevant info (user ID, event, pick, odds, time). A confirmation message or dialog then notifies the user that their bet is placed. The UI/UX is kept minimal – for example, a single bet slip at a time (no complex multi-bet parlays for MVP) to avoid overwhelming the user. This feature leverages Android’s native dialogs or new activities for smooth transitions and uses simple form validation (e.g., stake must be a positive number).  
   - **Why:** **Placing a bet** is the core action in a sports betting app – it’s what all other prompts and recommendations ultimately lead to. A dedicated bet slip ensures the user **understands what they are betting on and the potential outcome before finalizing**, which improves clarity and reduces mistakes. This confirmation step is crucial for user confidence, especially in a real betting scenario. Even though the MVP won’t handle real money, mimicking this bet slip flow prepares the app for future enhancements. It also keeps the UI streamlined by not immediately cluttering the main screen with input fields – instead, it isolates the betting interaction in a focused overlay, aligning with a clean Android UX.

9. **Live Betting Support (Live Scores & Dynamic Updates)**  
   - **What:** Real-time updates for ongoing games, allowing users to follow the action live and even place bets while a match is in progress. This feature includes displaying live scores or key statistics and updating odds dynamically for live betting scenarios. Essentially, it introduces an **“in-play betting”** mode where the app stays updated with the current state of a sports event.  
   - **How:** When a game is marked as live (e.g., it has started and is in progress), the app switches to or highlights a live view for that event. This could be a dedicated **Live Match screen** showing the current score, time remaining, and any major event updates (like goals or points scored). The app connects to a sports data feed or uses the external calendar integration to periodically fetch score updates. These updates are reflected instantly on the UI (for example, using Android’s `Handler` or RxJava to push frequent updates to the view). If live betting is allowed in the MVP, the odds for certain outcomes (like “next goal” or updated win/lose odds) can refresh in real-time. The user can then place a bet via the same bet slip flow, with the system checking that the odds are still valid at confirmation. Context-aware notifications (Feature 3) and real-time prompts (Feature 2) work hand-in-hand with this – for instance, if a favored team falls behind, the app might trigger a prompt suggesting an in-play bet. Throughout, the UI remains simple: perhaps a blinking “Live” indicator and the score; tapping it expands more details.  
   - **Why:** Live data makes the app **more engaging** and keeps users inside the app during games. Even without actual streaming video, showing the live status of a match gives users a reason to stay active and consider new bets as the game evolves. In fact, a **live feed is considered one of the best features to integrate**, since users can easily track the matches they have bets on in real time ([Sports Betting Mobile App Development Cost and Key Features – Exatosoftware](https://exatosoftware.com/sports-betting-mobile-app-development-cost-and-key-features/#:~:text=match%20at%20L350%20The%20live,which%20they%20have%20placed%20bets)). For an MVP, this support demonstrates the platform’s ability to handle real-time interactions. It complements the real-time betting prompt feature by providing the necessary context (users see why a prompt is triggered, like a score change). Overall, live betting support is essential for a modern sports betting experience, ensuring the app isn’t limited to pre-game bets and can handle basic in-play wagers in a streamlined way.

10. **Bet History & Outcome Tracking**  
   - **What:** A dedicated section where users can review all their bets and see outcomes (win or loss) for completed events. This includes a **history screen** listing past bets as well as any currently open (pending) bets. Each entry shows details like the event, the selected outcome, odds, stake, and the result (with won/lost outcome once the event is over).  
   - **How:** Every time a user places a bet (via Feature 8), the details are stored in the app’s database (which could be on-device storage for MVP or a simple cloud backend). The Bet History screen, accessible from a menu or profile, pulls this list of bets and displays them in reverse chronological order (most recent first). For design clarity, you might separate **“Active”** bets (ongoing events) and **“Settled”** bets (completed events) into tabs. When the external sports data (via the calendar or a results API) indicates a match has ended, the backend logic calculates the bet result: mark it as a win if the user’s prediction was correct, or a loss if not, then update the record. The UI can then show a green highlight or trophy icon for wins and a red highlight for losses, along with any payout amount (in our MVP, perhaps just the net points won or zero if lost). Basic filtering or sorting by date or sport can be included if the list grows long, but the MVP can keep it simple. This feature likely requires a background job or push notification from the backend to update bet outcomes once results come in (ensuring the user is notified of wins/losses, possibly via the context-aware notification system).  
   - **Why:** Tracking past bets is critical for transparency and user engagement. Users will naturally want to know **“Did I win that bet?”** and see how their betting decisions have played out. Providing a history builds trust that the app is correctly handling outcomes and gives users insight into their own behavior (which feeds into more informed betting or appreciation of the recommendation engine). Even in an MVP, this feature makes the app feel complete – without it, a user’s interaction would feel one-way (placing bets without feedback). It’s also a basic expectation: betting apps typically allow users to view and filter their wagers ([Full Guide On How To Make A Sports Betting App](https://savvycomsoftware.com/blog/sports-betting-app-development/#:~:text=3)). Including outcome tracking for win/loss closes the loop on the betting experience, supporting the **basic win/loss** requirement directly by showing final results for every bet.

11. **User Profile & Preference Settings**  
   - **What:** A simple user account area for managing personal settings and viewing basic profile information. This feature builds on the **User Authentication Module** (existing Feature 5) by providing in-app options related to the user’s account and preferences. Key elements might include profile info (username, email), app settings for notifications and location, and perhaps personalization options like favorite sports or teams.  
   - **How:** After logging in, the user can access the profile screen (often via an icon or side menu). The profile displays the user’s name or handle and possibly a profile picture (optional for MVP). In terms of settings, the user can toggle permissions or preferences: for example, enabling/disabling location-based prompts or context notifications, managing notification frequency, etc. If the user wants to tailor the experience, they could select favorite sports or teams from a list – this data would be saved to their profile and used by the Smart Bet Recommendations engine (Feature 4) to suggest more relevant bets. The profile section would also include a **“Log Out”** button and basic account management like password change or a link to support (if any). On the backend side, these preferences are stored with the user’s account record. The design stays minimal: a single scrollable screen with clear sections (Account Info, Preferences, etc.), using standard Android form switches and menus.  
   - **Why:** While not directly tied to placing bets, a profile/settings section is important for **user comfort and control**. It lets users know they have an account identity in the app (increasing engagement and trust) and allows them to manage aspects of the experience – which is crucial in a context-aware app that uses location and notifications. For example, a user who doesn’t want location-based prompts can turn that off, improving their satisfaction rather than uninstalling the app. Likewise, choosing favorite teams/sports can enhance the effectiveness of other features (notifications and recommendations) by aligning with user interests. Including profile management in the MVP ensures the app isn’t a “black box” – users aren’t locked into default behaviors and can personalize certain elements, all while keeping the overall UI **streamlined and easy to navigate** (an essential aspect of a user-friendly MVP).

Below is **Feature #12**, focusing on a **navigation design** (e.g., navbar, tab bar, or drawer) that unifies access to the previously mentioned features. As requested, it follows the same **What/How/Why** format and integrates seamlessly with the rest of the MVP functionality.

---

### 12. **Unified Navigation Design (Nav Bar / Drawer / Tabs)**

- **What**:  
  A structured navigation layout that allows users to quickly switch between the core sections of the app—e.g., Home (Sports Events), Live Games, Bet History, and Profile/Settings. This ensures a consistent and intuitive user flow across all the features listed so far.

- **How**:
  1. **Navigation Pattern**:  
     - **Bottom Navigation Bar**: Common in Android apps for up to 3–5 primary sections. It typically includes icons (and optionally text labels) for quick access.  
     - **Navigation Drawer**: If more space is required for secondary links or if a simpler main screen is desired, an expandable drawer can be used.  

     For an MVP, a **Bottom Navigation Bar** with 3–4 main items is often more straightforward and modern:
     - **“Home/Events”** (Default/Primary): Shows the Sports Event & Odds Browser (Feature 7).  
     - **“Live”**: Direct link to any live game list or real-time betting (Feature 9).  
     - **“History”**: Direct link to Bet History & Outcome Tracking (Feature 10).  
     - **“Profile”** (or a similar icon): Takes users to the User Profile & Preferences (Feature 11).

  2. **Navigation Implementation**:  
     - Use **Android’s Jetpack Navigation Component** or a standard Fragment-based approach, with each feature represented by a fragment or activity.  
     - Set up consistent **App Bars/Toolbars** for each screen, showing relevant titles (“Events,” “Live Games,” “History,” “Profile”), with a back button when necessary.  
     - For cross-feature transitions (e.g., tapping an event on the “Home” screen navigates to a detail screen for Bet Selection & Bet Slip Confirmation, Feature 8), ensure that the user can easily return to the main screen via the nav bar or the top-left “Back” arrow.  

  3. **Contextual Navigation**:  
     - If a real-time prompt (Feature 2) or context-aware notification (Feature 3) takes the user to a specific bet page, the user should still be able to access the bottom nav to switch sections.  
     - Highlight the active section of the navigation bar using a colored icon or text label to let the user know where they are in the app.

- **Why**:  
  - **User-Friendliness**: Having a unified nav structure is crucial for discoverability and consistency across all features. Users expect to find primary app sections in a persistent navigation bar or a clearly accessible drawer.  
  - **Efficiency**: Quick switching between the main features—Events, Live, History, Profile—improves overall usability, especially for an app that depends on timely interaction and real-time updates.  
  - **Scalability**: As more features are added in future iterations (e.g., payments, advanced stats), a well-designed navigation system allows easy expansion without confusing the user.

---

# 5. Ethics Component
**Description:**  
- Deliver the ethics portion as specified in the syllabus (worth up to 46 points).

*(Section awaiting content...)*

---


