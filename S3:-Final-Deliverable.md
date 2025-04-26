# Table of Contents  
- [1. Features Delivered](#1-features-delivered)  
- [2. Business Questions (BQs)](#2-business-questions-bqs)  
- [3. Connectivity Strategy](#3-connectivity-strategy)  
- [4. Local Storage Strategy](#4-local-storage-strategy)  
- [5. Multi-threading Strategy](#5-multi-threading-strategy)  
- [6. Caching Strategy](#6-caching-strategy)  
- [7. Ethics Video](#7-ethics-video)

---

# 1. Features Delivered  
This section lists the work distribution for all features delivered in this sprint. For reference on tasks delivered for Sprint 2 visit this [link](https://github.com/ISIS3510-202510-T14/Documentation/wiki/S2:-Final-Deriverable#work-distribution).

### Backend

#### Sebastián
- *NA*

#### Federico
- *Business Question C - Analytics on Events Attention*

#### David
- *Business Question B - Endpoint for Logging API Response Times*

---

### Mobile (Flutter App)

#### Sebastian
- *Business Question A - New Relic Error Logging*
- *Bet History Screen*
- *Local Storage for Bets done by User*
- *Thread Optimization with Isolate*
- *EC Strategy for Place Bet Screen (Use of Local Storage)*

#### Federico
- *Bookmark Filter on MatchesScreen*
- *Bookmarks Screen*
- *Connectivity Notifier Utility*
- *Caching Strategy for Team Images*
- *Local Storage for Matches*
- *Local Storage for Bookmarked Matches by User*

#### David
- *Business Question C - Logging on each call to Backend*
- *EC Strategy for Login View*
- *Local Storage for Recommended Bets*
- *Local Storage for User Email*
- *Firebase Credentials Persistence*

[Back to Table of Contents](#table-of-contents)  

---

# 2. Business Questions (BQs)  

These were the business questions addressed in this sprint:

<table border="1" cellspacing="0" cellpadding="5">
  <tr>
    <th>Type</th>
    <th style="width: 300px;">Question</th>
    <th>Done on</th>
    <th>Evidence</th>
  </tr>
  <tr>
    <td rowspan="2"><b>Type 1</b></td>
    <td><b>A. How many times have connection errors occurred across all endpoints in the last week?</b></td>
    <td><a href="https://github.com/ISIS3510-202510-T14/Mobile/issues/62">Mobile #62</a></td>
    <td></td>
  </tr>
  <tr>
    <td><b>B. What is the average response time for key API endpoints over the last week, and are there any noticeable slowdowns?</b> [1]</td>
    <td><a href="https://github.com/ISIS3510-202510-T14/Mobile/issues/63">Mobile #63</a></td>
    <td><img src="https://github.com/user-attachments/assets/aafb5d8f-8363-4f6b-ad42-a83151802cd4" alt="Response Time Chart" width="200"/></td>
  </tr>
  <tr>
    <td><b>Type 3</b></td>
    <td><b>C. What sports events series gather the least attention from our users?</b></td>
    <td><a href="https://github.com/ISIS3510-202510-T14/Backend/issues/38">Backend #38</a></td>
    <td></td>
  </tr>
</table>

<html><head></head><body><pre><code class="language-markdown">## BQ A – New Relic Error-Logging Pipeline  
*(owner – Sebastián)*  

Campus Picks pushes **runtime errors** to New Relic’s Log API without ever blocking the UI.  
Below is the end-to-end flow, followed by setup instructions and code references.

---

### 1 ️⃣ Capture ➜ `ErrorLogRepository.logError()`

| Layer | Where it lives | When it fires | Payload |
|-------|----------------|---------------|---------|
| **HTTP** | `BackendApi`, `BetViewModel`, `MatchesViewModel`, … | Any `catch` on REST calls | `endpoint`, `error_type`, timestamp |
| **Connectivity** | `ConnectivityNotifier` | `ConnectivityResult.none` or API failure | `"connectivity_change"` |
| **Background isolate** | `IsolateManager._sendDraft()` | Failed bet-draft POST | `"isolate_sync"` |
| **Local DB** | Anywhere `DatabaseException` is trapped | DB schema mismatch, etc. | `"local_db_*"` |

All of them call:

```dart
await ErrorLogRepository().logError('/api/bets', 'BadStatus500');
</code></pre>
<p>which simply inserts a row into the <strong><code inline="">error_logs</code></strong> table created in <strong><code inline="">DatabaseHelper</code> v5</strong>.</p>
<hr>
<h3>2 ️⃣ Persist locally (SQLite)</h3>
<pre><code class="language-sql">CREATE TABLE error_logs (
  id         INTEGER PRIMARY KEY AUTOINCREMENT,
  endpoint   TEXT    NOT NULL,
  error_type TEXT    NOT NULL,
  timestamp  TEXT    NOT NULL
);
</code></pre>
<p><em>Why local first?</em><br>
<em>•</em> Works offline<br>
<em>•</em> Fast (no HTTP in the hot path)<br>
<em>•</em> Lets us batch &amp; de-duplicate before shipping</p>
<hr>
<h3>3 ️⃣ Background upload ➜ <code inline="">UploadService.uploadErrorLogs()</code></h3>
<pre><code class="language-dart">final payload = [
  {
    'common': { 'attributes': { 'app': 'CampusPicks', 'env': 'prod' } },
    'logs': logs.map((row) =&gt; {
      'type'     : 'conn_errors',
      'timestamp': row['timestamp'],
      'message'  : row['error_type'],
      'endpoint' : row['endpoint'],
    }).toList()
  }
];

await http.post(
  Uri.https('log-api.newrelic.com', '/log/v1'),
  headers: {
    'Api-Key'      : dotenv.env['NEW_RELIC_USER_LICENSE']!,
    'Content-Type' : 'application/json',
  },
  body: jsonEncode(payload),
);
</code></pre>
<h3>Trigger mechanisms</h3>

Mechanism | File | Frequency | Conditions
-- | -- | -- | --
Workmanager task | main.dart → callbackDispatcher() | every 24 h | device online
App launch (temp) | main.dart | once | none
(Optional) user tap | future settings screen | on demand | none


<hr>
<h3>Diagram</h3>
![Screenshot_20250426_011221](https://github.com/user-attachments/assets/2b4a37df-3f81-402e-a3f3-54f1875e2958)


## BQ B

[1] You can visit this dashboard on the `/analytics/metrics-dashboard/` backend endpoint.

## BQ C




[Back to Table of Contents](#table-of-contents)  

---

# 3. Connectivity Strategy  

<table border="1" cellspacing="0" cellpadding="5">
  <tr>
    <th>Scenario ID</th>
    <th>Event Description</th>
    <th>System Response</th>
    <th>Image</th>
  </tr>
  <tr>
    <td>1</td>
    <td>The user attempts to place a bet without an internet connection.</td>
    <td>The application notifies the user that the bet could not be processed due to connectivity issues and stores the bet amount along with the selected team. When the user returns, the information will be pre-loaded so they can manually retry the bet.</td>
    <td></td>
  </tr>
  <tr>
    <td>2</td>
    <td>The user accesses the list of matches without an internet connection.</td>
    <td>The application attempts to fetch the latest data from the backend to display up-to-date information. Since there is no connection, it falls back to the most recent cached version, prioritizing the latest matches. The user is notified that offline content is being displayed.</td>
    <td></td>
  </tr>
  <tr>
    <td>3</td>
    <td>The app is started for the first time (no user has logged in so far) without an internet connection.</td>
    <td>The application, which is on the LoginScreen, blocks the Log In and Sign Up buttons, shows offline banner and snackbar for as long as user remains offline.>
    <td></td>
  </tr>
  <tr>
    <td>4</td>
    <td>The user opens the application offline after having previously logged in.</td>
    <td>The application securely retrieves the stored credentials and allows offline access with limited functionality, displaying a notice about the restrictions.</td>
    <td></td>
  </tr>
  <tr>
    <td>5</td>
    <td>The user accesses the Recommended Bets section without an Internet connection.</td>
    <td>The app tries to fetch the latest recommendations from the backend; if no network is available, it shows the cached recommendations and notifies the user of offline mode. When connectivity is restored, it syncs in the background and refreshes the view.</td>
    <td></td>
  </tr>
  <tr>
    <td>6</td>
    <td>The user accesses the Matches section without an Internet connection.</td>
    <td>The app tries to fetch the latest recommendations from the backend; if no network is available, it shows the cached matches and notifies the user of offline mode. When connectivity is restored, it syncs in the background and refreshes the view.</td>
    <td></td>
  </tr>
</table>


[Back to Table of Contents](#table-of-contents)  

---

# 4. Local Storage Strategy  

## 4.1. Short-term storage of email for use in `LoginScreen`

## 4.2. Long-term storage of matches

## 4.3. Long-term storage of bookmarked matches

## 4.4. Long-term storage of recommended bets

## 4.5 Long-term storage of bets done by user





[Back to Table of Contents](#table-of-contents)  

---

# 5. Multi-threading Strategy  
To ensure that resource-intensive tasks such as draft synchronization do not block the main UI thread, we adopted a **multi-threading strategy** using Dart's `Isolate` system. This approach enables true parallelism by offloading heavy operations to a background isolate, ensuring the app remains responsive and performant even during background tasks.

This strategy was critical for improving user experience, particularly in scenarios where users work offline or generate multiple drafts that require later synchronization with the backend. By decoupling synchronization from the main thread, we minimized UI freezes, enhanced reliability, and laid the groundwork for future background processing tasks.

## Background Synchronization Framework

* Added `IsolateManager` in `lib/data/services/isolate_manager.dart`, a singleton that manages a background isolate for running tasks such as draft synchronization. It includes methods for initializing the isolate, enqueuing tasks, and handling inter-isolate communication.

* Created `BackgroundSyncService` in `lib/data/services/background_sync_service.dart` as a façade for enqueuing draft synchronization tasks to the background isolate.

## Updates to Draft Synchronization Logic

* Refactored `DraftSyncService` in `lib/data/services/draft_sync_service.dart` to delegate draft synchronization to the background isolate via `BackgroundSyncService`. Removed the inline HTTP POST logic and replaced the `_syncPendingDrafts` method with `_scheduleSync`, which now serializes drafts and sends them to the isolate.

## Application Initialization

* Updated `main.dart` to initialize the background isolate at app startup by calling `IsolateManager().initialize()` in the `main` function.


[Back to Table of Contents](#table-of-contents)  

---

# 6. Caching Strategy

To improve user experience and performance when displaying team logos in match cards, we implemented an **image caching strategy** using the `cached_network_image` package. This approach leverages **network-level caching with disk persistence**, meaning that once an image is fetched, it is stored locally and reused for subsequent loads—eliminating the need to repeatedly download the same image.

These changes were crucial for optimizing app performance, especially in environments with limited connectivity or frequent match updates. By replacing static `Image.asset` calls with `CachedNetworkImage`, we enabled smoother UI rendering, added placeholder and error image handling, and significantly reduced the app’s bandwidth usage during image loading.

## Enhancements to team logo handling:

* `lib/data/models/match_model.dart`: Added `logoTeamA` and `logoTeamB` fields to the `MatchModel` class, defaulting to specific URLs or fallback images if not provided.
* `lib/presentation/widgets/finished_match_card.dart`, `lib/presentation/widgets/live_match_card.dart`, `lib/presentation/widgets/match_card.dart`: Replaced `Image.asset` with `CachedNetworkImage` for team logos, enabling smooth loading with placeholders and error handling.
* `pubspec.yaml` Added the `cached_network_image` dependency to support the new image loading mechanism.

## Minor updates and cleanups:

* `lib/data/repositories/favorite_repository.dart`: Added mapping of `home_logo` and `away_logo` fields to `mutableRow` to support the new logo structure.
* `lib/presentation/viewmodels/matches_view_model.dart`: Updated fallback logos for demo matches to use URLs instead of local assets.

[Back to Table of Contents](#table-of-contents)

---

# 7. Ethics Video

[Back to Table of Contents](#table-of-contents)
---
