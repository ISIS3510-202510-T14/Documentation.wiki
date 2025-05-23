
# Table of Contents
- [1. Value Proposition](#1-value-proposition)  
  - [1.1 Student-Side Value](#11-student-side-value)  
  - [1.2 University / Athletics Value](#12-university--athletics-value)  
  - [1.3 Sponsor & Merchant Value](#13-sponsor--merchant-value)  
  - [1.4 Revenue Model Supported by These Metrics](#14-revenue-model-supported-by-these-metrics)  
  - [1.5 The Data Loop in Practice](#15-the-data-loop-in-practice)  
  - [1.6 Bottom Line](#16-bottom-line)  
- [2. Micro-optimisations Strategies](#2-micro-optimisations-strategies)  
- [3. Functionalities and design details](#3-functionalities-and-design-details)  
  - [3.1 Delivered features](#31-delivered-features)  
  - [3.2 BQ](#32-bq)  
  - [3.3 EC Strategies](#33-ec-strategies)  
  - [3.4 Local Storage Strategies](#34-local-storage-strategies)  
  - [3.5 Multi-threading Strategies](#35-multi-threading-strategies)  
  - [3.5 Caching Strategies](#35-caching-strategies)  
. [4. Ethics Video](#4-ethics-video)




# 1. Value Proposition  




## 1.1  Student-Side Value  

| **Implemented capability** | **How it works in the app** | **Tangible benefit for the student** |
|----------------------------|-----------------------------|--------------------------------------|
| **Centralised calendar + geofenced push alerts** | The mobile app keeps a single, always-up-to-date calendar for every varsity sport. A lightweight background service compares the phone’s GPS stream with venue geofences every few minutes. <br><br>**When two conditions are true**—(a) a game is currently live *or* about to start, and (b) the user crosses the geofence radius—an instant-notification card appears with game details, a route link, and a *“Quick Bet”* shortcut. | • Zero planning overhead: students learn about games when they are physically able to attend. <br>• Eliminates FOMO by bridging the “information gap” seconds before kick-off. <br>• Encourages spontaneous attendance, boosting real-world school spirit. |
| **Risk-free virtual betting with one-tap “Quick Bet”** | The same proximity trigger automatically loads a modal bet-sheet pre-filled with the current matchup and default odds. The user can confirm or cancel with a single tap; the wager is stored locally and synced once data is available, ensuring it works even on congested stadium networks. | • Turns passive spectating into an *interactive mini-game* without real money. <br>• One-tap flow removes friction and increases adoption among casual fans. <br>• Creates a shared conversation starter in the stands (“What did you pick?”). |
| **Bet history view & smart suggestions** | Every wager record is time-stamped and tagged with team, sport, and outcome once the score API resolves. A lightweight ML rule counts repeated picks per team and surfaces a *“You might like…”* recommendation banner before that team’s next fixture. | • Students feel the app *“knows their tastes,”* boosting retention. <br>• Helps new bettors build confidence by highlighting patterns (“You’ve backed the Tigers 3 times—here’s their next game”). <br>• Drives deeper engagement without pushy upselling. |
| **In-app merchandise marketplace** | After each game, a server task refreshes the product catalog with score-specific or limited-edition items (e.g., rivalry-game shirts). Views, add-to-cart events, and purchases are counted per brand and category and fed to a dashboard. | • Immediate outlet to celebrate a win or soften a loss with official gear. <br>• No need to open a browser—checkout happens natively, so impulse buys are faster. <br>• Students can discover hot items through *“Trending after tonight’s game”* banners driven by real view data. |

---

## 1.2  University / Athletics Value  

1. **Attendance backed by evidence**  
   * Every geofence trigger is timestamped, so staff can see raw counts of students who were physically “at” or “near” a venue before and after we launched alerts.  
2. **Targeted promotion of under-attended sports**  
   * A dashboard ranks sports by total bets. Disciplines with the lowest counts directly answer our Type 3 question *“Which event series gather the least attention?”*—giving marketers a clear list of teams to boost.  
3. **Operational peace-of-mind on game day**  
   * Weekly boards for API error frequency and endpoint latency (Type 1 questions) let dev-ops fix bottlenecks before traffic spikes, protecting the fan experience.

---

## 1.3  Sponsor & Merchant Value  

| Implemented metric                    | Sponsor-facing insight                                   | Practical use                                       |
| ------------------------------------- | -------------------------------------------------------- | --------------------------------------------------- |
| **Product views by brand / category** | See exactly which jerseys or caps get the most eyeballs. | Decide which SKUs to restock or discount next week. |
| **Proximity counts per game**         | Proof of how many students were inside marketing range.  | Justify venue-specific ad buys or pop-up booths.    |


---

## 1.4  Revenue Model Supported by These Metrics  

| Stream                                 | Key data that makes it work                                                     | Why it scales                                                                |
| -------------------------------------- | ------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| **In-app sponsorships & event promos** | Proximity counts + product-view logs → precise reach numbers in the sales deck. | Brands pay more when they can verify real exposure.                          |
| **Marketplace commissions**            | View-to-purchase funnel in the dashboard.                                       | We optimise catalog order and pricing with the same data, raising take-rate. |


---

## 1.5  The Data Loop in Practice  

1. **Capture** – GPS pings, bet logs, product views, API telemetry.  
2. **Insight** – Dashboards answer Type 1 (reliability), Type 2 (contextual triggers), and Type 3 (engagement gaps).  
3. **Action** –  
   * Send timely alerts → more bets → more marketplace browsing.  
   * Surface low-engagement sports → targeted promos → broader fan base.  
   * Fix slow endpoints → smoother UX → fewer abandoned actions.  

The same data that powers user delight is repackaged as attribution proof for sponsors and as optimisation fuel for our own monetisation flows.

---

## 1.6  Bottom Line  

Campus Picks moves students from passive scrolling to active cheering by combining real-time proximity alerts, frictionless virtual bets, and an on-the-spot merch store. The university receives concrete attendance and engagement numbers, sponsors get audit-ready exposure stats, and we generate sustainable income through ads, gear sales, and a planned premium layer—**all validated by the metrics already live in our dashboards.**


# 2. Micro-optimisations Strategies


# 3. **Functionalities and design details**
## 3.1 **Delivered features**

### Sprint 2

- Real-Time Betting prompt Trigger
- Context-Aware notifications about ongoing or upcoming sports events
- Smart Bet Recommendations identifying repeated bets on the same team and generate personalized bet recommendations
- User authentication 
- External Sports Calendar integration
- Bet selection a& Bet Slip Confirmation

### Sprint 3

 -  Bookmark support for favorite matches.
 - User bet History
 
### Sprint 4

-  Implemented In-App Merchandise Marketplace:
    - Displays a native catalog of official university gear and items.
    - Displays product name, price, image, and category for each item in a scrollable list.
    - Retrieves product listings from the backend API and renders them in-app.

  - Implemented Product Detail View:
    - Displays product information including images, price, description, and view count.  Leverages view count visibility to reinforce purchase intent.
    -   Tracks each user's product views locally enabling personalized recommendations and improved product relevance.

- Shopping cart:
    - Allows users to mark products they intend to buy, storing those selections locally on the device.


--- 

## 3.2 **BQ**

| BQ Type | Business Question                                                                                                         |
|---------|---------------------------------------------------------------------------------------------------------------------------|
| 3       | Which features do users attempt to access but abandon before completing an action, and what might be causing this behavior? |
| 4       | Which marketplace brands or product categories receive the highest number of product views?                                |
| 4       | We are a marketplace that allows universities to offer branded merchandise. What are the most popular university teams among students based on their betting activity? |

---

## 3.3 **EC Strategies**

- **Product View Synchronization:**  
  Product view events are captured locally when the user is offline and synchronized with the backend as soon as connectivity is restored. This synchronization occurs automatically upon detecting network reconnection.
- **Product Data Caching:**  
  The app checks connectivity status before making network requests. If offline, it fetches product data directly from local storage instead of making HTTP requests. Product data fetched from the backend is cached locally using SQLite. Cached data is displayed when offline in the Market Place View, ensuring continuous user experience and reducing backend requests upon reconnection

---

## 3.4 **Local Storage Strategies**

- **Product Views Local Storage:**  
  Product views are initially stored in an SQLite database on the device. A `synced` flag is maintained in each record to track synchronization status with the backend. Data remains persistent until synchronization is successfully completed.
- **Persistent Storage with SQLite:**  
  Product data is persistently stored using SQLite via the `sqflite` package. This ensures products are accessible offline and improves app resilience.

---

## 3.5 **Multi-threading Strategies**

- **Asynchronous Task Handling for product views:**  
  Long-running tasks, such as syncing product views and database operations, are managed asynchronously to ensure the UI remains responsive. Operations leverage Flutter’s built-in async/await mechanism to handle tasks without blocking the main thread.

- **Asynchronous operations for products** 
	Handled using Futures with `async/await` for network requests (`fetchProducts()`), database operations (`insertProduct()`), and caching mechanisms (in-memory caching in `ProductRepository`). Background JSON parsing is offloaded to isolates using `compute()` to maintain UI responsiveness during heavy data processing tasks. Error handling (`try-catch-finally`) ensures robustness, proper fallback to local storage on connectivity failures, and detailed API metrics logging.

---


## 3.5 **Caching Strategies**

- **In-memory Cache for Product Data:**  
	Implements a time-based caching mechanism with a 10-minute expiration to quickly retrieve product data without unnecessary network requests. The cache is invalidated after the defined period to maintain data freshness.
	
- **Image caching strategy for Products :** Uses `cached_network_image` to locally cache product images in the `ProductDetailPage`, enhancing performance by avoiding redundant network requests and improving offline experience.


# 4. Ethics Video



