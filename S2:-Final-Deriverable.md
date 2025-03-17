# Table of Contents
1. [Business Questions (BQs)](#1-business-questions-bqs)
2. [Analytics Pipeline (AP)](#2-analytics-pipeline-ap)
3. [Architectural Design (AD)](#3-architectural-design-ad)
4. [List of Implemented Features (IF)](#4-list-of-implemented-features-if)
5. [Viva Voce – Part 1 (AP and BQ)](#5-viva-voce--part-1-ap-and-bq)
6. [Viva Voce – Part 2 (AD-implementation-and-arguments)](#6-viva-voce--part-2-ad-implementation-and-arguments)
7. [Viva Voce – Part 3 (GUI)](#7-viva-voce--part-3-gui)
8. [Viva Voce – Part 4 (IF – Implemented Features)](#8-viva-voce--part-4-if--implemented-features)
9. [Ethics Component](#9-ethics-component)
10. [Collaboration & Team Competences](#10-collaboration--team-competences)
11. [Individual Process Competences](#11-individual-process-competences)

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

## 1. Detecting the User’s Presence at a University Sports Venue During a Game

**Reframed BQ:**  
> *“How can we ingest and analyze real-time location data to determine if a user is physically within a university sports venue during an active event, and then store these findings so we can trigger real-time betting prompts?”*

### **Analytics Pipeline Focus**  
- **Ingestion**:  
  - Collect real-time device GPS signals or beacon data from the user’s mobile app.  
- **Processing**:  
  - Compare user coordinates against a geofenced map of sports venues where events are in progress.  
  - Check event schedules (ingested from a sports calendar API) to confirm a live game.  
  - Inference engine decides if the user’s coordinates intersect with an “active game zone.”  
- **Storage**:  
  - Store the derived event-participation status (e.g., `isAtGame = true`) in a session or user-specific record for quick retrieval.  
- **Insights for the Analytics Persona**:  
  - Allows product managers or marketing analysts to see how many users are currently attending games and measure real-time engagement.

**End-user Trigger**:  
- If the pipeline flags `isAtGame = true`, display a real-time betting prompt in the user’s mobile app.

---

## 2. Detecting Proximity to a University Sports Event

**Reframed BQ:**  
> *“How can we continuously gather and process user location data to detect when someone is near an upcoming university sports event, store that proximity insight, and trigger a relevant notification?”*

### **Analytics Pipeline Focus**  
- **Ingestion**:  
  - Stream user’s GPS location data at set intervals.  
  - Pull data from an events database (e.g., local sports calendar) to know event times and coordinates.  
- **Processing**:  
  - Use geospatial algorithms to determine “proximity threshold” (e.g., 500 meters from the stadium).  
  - Filter or aggregate user location events to flag those crossing the threshold.  
- **Storage**:  
  - Write proximity detections to a short-term events table or cache, keyed by user ID and event ID.  
- **Insights for the Analytics Persona**:  
  - Historical logs of how many users crossed proximity boundaries for events—helpful for analyzing marketing campaign effectiveness or event attendance patterns.

**End-user Trigger**:  
- If a user is flagged as “near event,” automatically push a notification about the ongoing or upcoming match.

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

---

# 3. Architectural Design (AD)

## 3.1 Viewpoints

Below is the diagram representing the software viewpoints architecture we intend to define:

![viewpoints](https://github.com/user-attachments/assets/eda9debd-7b1d-4b56-a453-899a88037b7d)

*Note:* The Concurrency and Operation viewpoints are intentionally omitted in this documentation.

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

# 5. Viva Voce – Part 1 (AP and BQ)
**Description:**  
- Be prepared to justify and explain the implemented analytics pipeline.  
- Discuss the X business questions (where X equals the number of group members; each member must implement one BQ).

*(Section awaiting content...)*

---

# 6. Viva Voce – Part 2 (AD Implementation and Arguments)
**Description:**  
- Implement X architectural and design patterns in mobile applications (where X equals the number of group members; each member must implement at least one).  
- Justify design choices by explaining styles and design patterns used.

*(Section awaiting content...)*

---

# 7. Viva Voce – Part 3 (GUI)
**Description:**  
- Implement X views per platform following the approved UI/UX designs (where X equals the number of subgroup members; each member implements at least one view).  
- Be ready to justify and explain these views.

*(Section awaiting content...)*

---

# 8. Viva Voce – Part 4 (IF – Implemented Features)
**Description:**  
- Present and justify all implemented features with a minimum per platform of:  
  a. One functionality that uses at least one phone sensor.  
  b. One functionality that answers type 2 questions.  
  c. One functionality that is context aware.  
  d. One functionality considered a smart feature.  
  e. One functionality that allows user authentication.  
  f. One functionality that uses external services (at least one, different from authentication, connected to the backend).

*(Section awaiting content...)*

---

# 9. Ethics Component
**Description:**  
- Deliver the ethics portion as specified in the syllabus (worth up to 46 points).

*(Section awaiting content...)*

---

# 10. Collaboration & Team Competences
**Description:**  
- **Team Competences:**  
  - Use technology tools correctly (e.g., repository, Wiki) ensuring all team members contribute (commit history, etc.).  
  - Report tasks and progress using repository mechanisms (issues, milestones).
  
*(Section awaiting content...)*

---

# 11. Individual Process Competences
**Description:**  
- **Written Artifacts:**  
  - Deliver clearly organized and consistently formatted documents.  
- **Repository Tools Usage:**  
  - Demonstrate effective use of milestones, issues, squash and merge, Kanban boards, and detailed commits.

*(Section awaiting content...)*
