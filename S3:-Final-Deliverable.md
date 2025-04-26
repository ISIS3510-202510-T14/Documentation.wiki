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
This section lists all the features delivered in this sprint, including those from Sprint 2.

| Feature | Description |
|--------|-------------|
| Feature 1 | _Describe the feature briefly_ |
| Feature 2 | _Describe the feature briefly_ |
| ... | ... |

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
    <td><b>How many times have connection errors occurred across all endpoints in the last week?</b></td>
    <td><a href="https://github.com/ISIS3510-202510-T14/Mobile/issues/62">Mobile #62</a></td>
    <td></td>
  </tr>
  <tr>
    <td><b>What is the average response time for key API endpoints over the last week, and are there any noticeable slowdowns?</b> [1]</td>
    <td><a href="https://github.com/ISIS3510-202510-T14/Mobile/issues/63">Mobile #63</a></td>
    <td><img src="https://github.com/user-attachments/assets/aafb5d8f-8363-4f6b-ad42-a83151802cd4" alt="Response Time Chart" width="200"/></td>
  </tr>
  <tr>
    <td><b>Type 3</b></td>
    <td><b>How many times have connection errors occurred across all endpoints in the last week?</b></td>
    <td><a href="https://github.com/ISIS3510-202510-T14/Backend/issues/38">Backend #38</a></td>
    <td></td>
  </tr>
</table>

[1] You can visit this dashboard on the `/analytics/metrics-dashboard/` backend endpoint.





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
    <td>The user attempts to log in online by sending credentials to Firebase for authentication.</td>
    <td>The application sends the login data to the backend. If authentication is successful, the session is initiated and the token is stored; if connectivity issues cause the authentication to fail, the user is notified and allowed to retry.</td>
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
    <td>The user is near a sports event location.</td>
    <td>The application detects the user's proximity to an upcoming sports event using geofencing and pushes a notification reminding them about the event.</td>
    <td></td>
  </tr>
  <tr>
    <td>6</td>
    <td>The user is at an ongoing sports event.</td>
    <td>Upon detecting the user's presence at the event via geolocation, the application sends a push notification featuring a bet button to encourage immediate betting actions.</td>
    <td></td>
  </tr>
  <tr>
    <td>7</td>
    <td>The user accesses the Recommended Bets section without an Internet connection.</td>
    <td>The app tries to fetch the latest recommendations from the backend; if no network is available, it shows the cached recommendations (sorted by descending date) and notifies the user of offline mode. When connectivity is restored, it syncs in the background and refreshes the view.</td>
    <td></td>
  </tr>
</table>


[Back to Table of Contents](#table-of-contents)  

---

# 4. Local Storage Strategy  

- **Short-term storage**: e.g., SharedPreferences for session info  
- **Long-term storage**: e.g., Room for offline data persistence  
- **Data types stored**: e.g., User session, parking lot data  

[Back to Table of Contents](#table-of-contents)  

---

# 5. Multi-threading Strategy  
<TO-DO> Section introduction

## Background Synchronization Framework:

* Added `IsolateManager` in `lib/data/services/isolate_manager.dart`, a singleton that manages a background isolate for running tasks such as draft synchronization. It includes methods for initializing the isolate, enqueuing tasks, and handling inter-isolate communication. (`[lib/data/services/isolate_manager.dartR1-R98](diffhunk://#diff-bb83ccb54b61950c0a4f9add91558a98f001ccbaa4f5c96c2d6576b0133a6eb3R1-R98)`)

* Created `BackgroundSyncService` in `lib/data/services/background_sync_service.dart` as a façade for enqueuing draft synchronization tasks to the background isolate. (`[lib/data/services/background_sync_service.dartR1-R13](diffhunk://#diff-c442c25c0682dea65be2d8e70534946ed82e22f180439c0a7fabd1e16a1aff59R1-R13)`)

## Updates to Draft Synchronization Logic:

* Refactored `DraftSyncService` in `lib/data/services/draft_sync_service.dart` to delegate draft synchronization to the background isolate via `BackgroundSyncService`. Removed the inline HTTP POST logic and replaced the `_syncPendingDrafts` method with `_scheduleSync`, which now serializes drafts and sends them to the isolate. (`[[1]](diffhunk://#diff-885de922e96e7a8d624e348b5d80ce59bd8b1db6c0d39ac2af179f8e151a3a41L1-R19)`, `[[2]](diffhunk://#diff-885de922e96e7a8d624e348b5d80ce59bd8b1db6c0d39ac2af179f8e151a3a41L41-L83)`)

## Application Initialization:

* Updated `main.dart` to initialize the background isolate at app startup by calling `IsolateManager().initialize()` in the `main` function. (`[[1]](diffhunk://#diff-e61eb31d013d12616f5532636a88cfa63631dda8f7829e5424e68542214d1608R1)`, `[[2]](diffhunk://#diff-e61eb31d013d12616f5532636a88cfa63631dda8f7829e5424e68542214d1608R85-R87)`)

## Dependency Updates:

* Added the `path` package to `pubspec.yaml` to support isolate-related functionality. (`[pubspec.yamlL28-R28](diffhunk://#diff-8b7e9df87668ffa6a04b32e1769a33434999e54ae081c52e5d943c541d4c0d25L28-R28)`)  

[Back to Table of Contents](#table-of-contents)  

---

# 6. Caching Strategy  

- **In-memory caching**: e.g., ViewModel state holders  
- **Disk caching**: OkHttp cache layer (if used)  
- **Future plans**: e.g., LRU cache for static assets or frequent queries  

[Back to Table of Contents](#table-of-contents)

---

# 7. Ethics Video

[Back to Table of Contents](#table-of-contents)
---
