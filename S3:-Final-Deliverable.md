**Some considerations before going into the review of the sprint activities:**
We would like to highlight that the APK for the mobile application was shared with the TAs via Microsoft Teams. Therefore, we expect any source code to mainly rely on static analysis of the code.

If the TAs wish to perform dynamic analysis (running the app and interacting with the backend services), we kindly ask them to reach out to one of the team members. We will provide the necessary instructions to properly set up and test the mobile app along with the associated infrastructure.

Thank you for your time and support throughout the project!

---

# Table of Contents  
- [1. Features Delivered](#1-features-delivered)  
- [2. Business Questions (BQs)](#2-business-questions-bqs)  
- [3. Eventual Connectivity Strategy](#3-eventual-connectivity-strategy)  
- [4. Local Storage Strategy](#4-local-storage-strategy)  
- [5. Multi-threading Strategy](#5-multi-threading-strategy)  
- [6. Caching Strategy](#6-caching-strategy)
- [7. New Functionalities](#7-new-functionalities-not-covered-above)
- [8. Ethics Video](#8-ethics-video)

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

#### Sebastián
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
  </tr>
  <tr>
    <td rowspan="2"><b>Type 1</b></td>
    <td><b>A. How many times have connection errors occurred across all endpoints in the last week?</b></td>
  </tr>
  <tr>
    <td><b>B. What is the average response time for key API endpoints over the last week, and are there any noticeable slowdowns?</b> [1]</td>
  </tr>
  <tr>
    <td><b>Type 3</b></td>
    <td><b>C. What sports events series gather the least attention from our users?</b></td>
  </tr>
</table>

## BQ A 
Campus Picks funnels runtime errors to New Relic Logs through an offline-first batched pipeline. It works and looks on the way presented below:

<h3> Capture → <code inline="">ErrorLogRepository.logError()</code></h3>

Layer | Code location | When it fires | Example call
-- | -- | -- | --
HTTP failures | BackendApi, BetViewModel, MatchesViewModel, … | catch on any REST call | logError('/api/bets', 'BadStatus500')
Connectivity | ConnectivityNotifier | ConnectivityResult.none | logError('connectivity_change', 'none')
Background isolate | IsolateManager._sendDraft() | Failed draft POST | logError('isolate_sync', 'Timeout')
SQLite issues | Any catch(DatabaseException) | Schema mismatch / I/O errors | logError('local_db_bets', 'MissingColumn')

![Screenshot_20250426_011221](https://github.com/user-attachments/assets/dc90e041-ea4f-4a82-aae5-1fbf007cebed)



## BQ B
A "API Metrics Dashboard" dashboard that displays the average response times for different API endpoints. It includes a filter form at the top, allowing users to specify a start and end date as well as minimum and maximum response times to refine the displayed data. The table below the form dynamically lists each endpoint and its corresponding average response time, pulling the data from the backend logs database. If no data matches the filters, the table shows a message indicating that no data is available. The overall design is simple, clean, and user-friendly, making it easy to monitor API performance.

You can visit this dashboard on the `/analytics/metrics-dashboard/` backend endpoint.

![Metrics_Dashboard](https://github.com/user-attachments/assets/aafb5d8f-8363-4f6b-ad42-a83151802cd4)

## BQ C
A new feature has been introduced to the analytics dashboard that visualizes betting activity by sport through a bar chart. This enhancement involves backend changes, including the addition of a `get_bet_count_by_sport` function in `views.py` that maps events to sports and counts associated bets using `Counter`, returning the data as a dictionary. The `dashboard_view` function was also updated to include this data in the context as `sport_bet_counts`. On the frontend, the dashboard now features a new "Sports attention" section containing a bar chart rendered with Chart.js, which dynamically displays data from the backend-provided `sport_bet_counts` variable.





[Back to Table of Contents](#table-of-contents)  

---

# 3. Eventual Connectivity Strategy  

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
    <td><img src="https://github.com/user-attachments/assets/16ef4335-2c10-4583-8fd2-5cf25b501a40" width="300"></td>
  </tr>
  <tr>
    <td>2</td>
    <td>The user accesses the list of matches without an internet connection.</td>
    <td>The application attempts to fetch the latest data from the backend to display up-to-date information. Since there is no connection, it falls back to the most recent cached version, prioritizing the latest matches. The user is notified that offline content is being displayed.</td>
    <td><img src="https://github.com/user-attachments/assets/138f2c5b-800b-4769-9166-4af2977a020b" width="300"></td>
  </tr>
  <tr>
    <td>3</td>
    <td>The app is started for the first time (no user has logged in so far) without an internet connection.</td>
    <td>The application, which is on the LoginScreen, blocks the Log In and Sign Up buttons, shows offline banner and snackbar for as long as user remains offline.</td>
    <td><img src="https://github.com/user-attachments/assets/cca8cf2c-3f3c-42de-bb23-7da3db1838e4" width="300"></td>
  </tr>
  <tr>
    <td>4</td>
    <td>The user opens the application offline after having previously logged in.</td>
    <td>The application securely retrieves the stored credentials and allows offline access with limited functionality, displaying a notice about the restrictions.</td>
    <td><img src="https://github.com/user-attachments/assets/36522891-daa9-481d-8968-8e2d9b461f65" width="300"></td>
  </tr>
  <tr>
    <td>5</td>
    <td>The user accesses the Recommended Bets section without an Internet connection.</td>
    <td>The app tries to fetch the latest recommendations from the backend; if no network is available, it shows the cached recommendations and notifies the user of offline mode. When connectivity is restored, it syncs in the background and refreshes the view.</td>
    <td><img src="https://github.com/user-attachments/assets/2d6a1ffb-f61a-4f55-835a-74965e8d833c" width="300"></td>
  </tr>
  <tr>
    <td>6</td>
    <td>The user accesses the Matches section without an Internet connection.</td>
    <td>The app tries to fetch the latest recommendations from the backend; if no network is available, it shows the cached matches and notifies the user of offline mode. When connectivity is restored, it syncs in the background and refreshes the view.</td>
    <td><img src="https://github.com/user-attachments/assets/290505ba-0821-4400-b6a7-956ee7a5ddb0" width="300"></td>
  </tr>
</table>



[Back to Table of Contents](#table-of-contents)  

---

# 4. Local Storage Strategy  

## 4.1. Short-term storage of email for use in `LoginScreen`

On `lib/presentation/screens/login_screen.dart` we implemented a functionality in `LoginScreen` to save the user's email to local storage using `shared_preferences` upon successful login and load it when the screen initializes.

## 4.2. Long-term storage of matches
Added `MatchRepository` to handle database operations for matches, including fetching, adding, updating, and removing match records. See (`lib/data/repositories/match_repository.dart`)

## 4.3. Long-term storage of recommended bets
Added `RecommendedBetRepository` for managing `RecommendedBet` entities, with methods for CRUD operations. See (`lib/data/repositories/recommended_bet_repository.dart`)

## 4.4 Long-term storage of bets done by user
Added `BetRepository` to abstract database operations for `BetModel`, including methods for insertion, retrieval, updating, and deletion of bets. See (`lib/data/repositories/bet_repository.dart`)

## 4.5 Short-term storage of bet placement
`BetModel` Updates: Added `isDraft` and `syncedAt` fields to track offline drafts and their sync status. Updated JSON serialization/deserialization to handle these fields (These are written into a local sql db).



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
# 7. New Functionalities
We will explain some of the new functionalities developed in this sprint that have been so far not thoroughly covered above.
## Bookmark Support
In the Matches Screen:

1. Each match card has a star icon at the top.
2. Tapping the star bookmarks the match (highlighting the star).
3. The AppBar has a star button too; tapping it filters the list to show only bookmarked matches.

This lets users easily track and access their favorite or important games without scrolling through all matches.

<img src="https://github.com/user-attachments/assets/a2d50e54-7b35-4852-a2bf-807be1582c04" width="400"/>

## User Bet History
This is the "My Bets" screen of our mobile app.
It lists the user's placed bets, each bet is marked as "PLACED" with a purple label on a card showing:
1. The match (e.g., Santo Andre W vs Sao Jose W),
2. The team the user bet on,
3. The odds,
4. The stake amount,
5. And the placement date and time.

<img src="https://github.com/user-attachments/assets/f7479778-5d3e-42a0-a797-0d788da814e9" width="400"/>

[Back to Table of Contents](#table-of-contents)

---

# 8. Ethics Video
[Ethics video](https://youtu.be/OR2GW4NKWGw)

[Back to Table of Contents](#table-of-contents)
---
