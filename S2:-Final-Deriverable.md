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
**Description:**  
- Include a complete architectural design.  
  - Outline architecture design choices, design patterns, and tactics.  
  - Provide diagrams with accompanying rationale (explain each diagram).

*(Section awaiting content...)*

---

# 4. List of Implemented Features (IF)
**Description:**  
- List all the features that have been implemented in this sprint (as part of the Wiki).  
- This list is necessary for the Viva Voce presentation.

*(Section awaiting content...)*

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
