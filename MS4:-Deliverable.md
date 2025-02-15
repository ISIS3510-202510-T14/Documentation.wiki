# Table of Contents

- [1. Problem and Proposed Solution](#1-problem-and-proposed-solution)  

- [2. Analytics Persona](#2-analytics-persona)  

- [3. Problems Alternative Solutions](#3-problems-alternative-solutions)  


- [4. Context Canvas](#4-context-canvas)  

- [5. Business Questions](#5-business-questions)

- [6. VD Map](#6-vd-map)

# 1. Problem and Proposed Solution

## 1.1. Problem Statement
University sports events suffer from low student engagement due to a lack of centralized information, limited incentives to attend, and minimal interactive elements. Many students miss games because they are unaware of schedules, do not feel motivated to participate, or lack a strong connection to university teams. Without an engaging way to follow sports, attendance remains inconsistent, and school spirit is weakened.

## 1.2. Proposed Solution
Campus Picks is a mobile app designed to enhance student engagement with university sports through gamification and social interaction. It provides a centralized event calendar with notifications, a virtual betting system using “Campus Coins”, and community-driven features to keep students actively involved. By making sports events more interactive, rewarding, and accessible, Campus Picks strengthens school spirit and fosters a more engaged sports culture on campus.

# 2. Analytics Persona
![user_analytic drawio](https://github.com/user-attachments/assets/150745fb-26d5-4cc4-978b-d6e418f2d5f5)

# 3. Problems Alternative Solutions

| Problem | Alternative | Solutionn |
|------------|---------------|--------------------------------|
| Low student attendance at university sports events | Students only attend games when friends are playing or if they randomly hear about an event. | A **centralized calendar with event notifications** ensures students always know about upcoming games. By making schedules easily accessible and integrating reminders, the app increases event awareness and fosters a culture of regular attendance. |
| Lack of visibility for university sports teams | Teams rely on social media posts, but engagement is low and scattered across different platforms. | A **dedicated in-app news feed** showcases team achievements, match results, and player stats in one place. By providing a structured and engaging way to follow university sports, the app strengthens team recognition and builds stronger fan support. |
| No strong incentive for students to attend games | Students often lack motivation to attend events beyond personal interest in a specific team or player. | A **Campus Coins reward system** motivates students to attend games by offering points that can be redeemed for university merchandise, VIP experiences, or digital badges. By tying attendance to tangible and social rewards, the app transforms going to games into an engaging and rewarding experience. |
| No engaging way to interact with sports events | Some students casually discuss game predictions, but there is no formal structure for it. | A **gamified virtual betting system** using Campus Coins allows students to make predictions and compete with friends. By transforming passive spectators into active participants, the app increases excitement and deepens involvement in university sports. |
| Lack of easy access to game statistics and insights | Students have to check different sources or team social media to find game stats. | A **real-time stats and leaderboard feature** centralizes key match insights, player performance, and rankings. By making this data readily available, students stay informed and develop a deeper connection with the teams they follow. |
| No way to follow games remotely | Students who cannot attend games rely on word-of-mouth or sporadic social media updates. | A **live-streaming feature** allows students to watch matches remotely while engaging in interactive chat and live polls. By expanding access beyond physical attendance, the app ensures that every student, regardless of location, can be part of the university sports experience. |


# 4. Context Canvas

![ContextCanvas](https://github.com/user-attachments/assets/8562cc26-20be-4850-996b-38106fd2c878)


# 5. Business Questions

<table>
  <tr>
    <th>Type</th>
    <th>Question</th>
    <th>Reasoning behind the type</th>
  </tr>
  <tr>
    <td rowspan="1"><b>Type 1 - App's telemetry </b></td>
    <td><b>How many times have connection errors occurred across all endpoints in the last week?</b></td>
    <td>This is a Type 1 question because it monitors the technical performance of the app, focusing on the stability and reliability across all endpoints.</td>
  </tr>
  <tr>
    <td rowspan="4"><b>Type 2 - Direct user experience improvement </b></td>
    <td><b>Does the user seem to be near a university sports event?</b><br>Yes, then make a pop-up notification appear on their phone letting them know about the event that is taking place nearby.</td>
    <td>This is a Type 2 question because it enhances the user's experience by providing timely and relevant information based on their location, ensuring they stay informed about nearby events.</td>
  </tr>
  <tr>
    <td><b>Does the user seem to be at a university sports venue during a game?</b><br>Yes, then show a real-time betting prompt on their screen for the ongoing match with quick bet and reporting options.</td>
    <td>This is a Type 2 question because it directly improves user engagement by offering real-time betting opportunities, making the app more interactive and relevant during live events.</td>
  </tr>
  <tr>
    <td><b>Has the user placed multiple bets on the same team recently?</b><br>Yes, then recommend related bets in a prompt on their screen.</td>
    <td>This is a Type 2 question because it enhances the user experience by offering personalized betting recommendations, helping users discover new betting opportunities aligned with their interests.</td>
  </tr>
  <tr>
    <td><b>Is the user actively engaging with a specific team's fan community in the app?</b><br>Yes, then suggest joining related discussion groups, following key influencers, or participating in community challenges related to that team.</td>
    <td>This is a Type 2 question because it improves user interaction by suggesting relevant social features, encouraging engagement with the community and increasing retention.</td>
  </tr>
  <tr>
    <td rowspan="3"><b>Type 3 - Features analysis</b></td>
    <td><b>In the current sports betting environment, what are the preferred types of bets among the users?</b></td>
    <td>This is a Type 3 question because it provides insights into user preferences, helping refine existing features or introduce new ones that align with user behavior.</td>
  </tr>
  <tr>
    <td><b>Which user flows or navigation paths are less intuitive, causing users to struggle or spend extra time finding key features within the application?</b></td>
    <td>This is a Type 3 question because it identifies usability issues, leading to UI/UX improvements that enhance the overall user experience.</td>
  </tr>
  <tr>
    <td><b>What sports events series gather the least attention from our users?</b></td>
    <td>This is a Type 3 question because it helps the business decide whether to promote, modify, or remove certain event categories based on user engagement data.</td>
  </tr>
  <tr>
    <td rowspan="1"><b>Type 4 - Benefits from data</b></td>
    <td><b>We are a marketplace that allows universities to offer branded merchandise. What are the most popular university teams among students based on their betting activity?</b><br>If the most popular teams are A, B, and C, then we can provide this data to universities so they can stock and promote their branded merchandise accordingly.</td>
    <td>This is a Type 4 question because it leverages user betting data to generate insights that can be monetized by universities for targeted merchandise sales.</td>
  </tr>
  <tr>
    <td><b>Type *</b></td>
    <td><b>What is the most optimal set of sports to display on the sports category bar based on information on the most popular sports in our application and the screen size of the devices our users have?</b></td>
    <td>This is a Type * question because it combines feature analysis (popular sports) with app telemetry (screen size considerations), ensuring an optimal and user-friendly UI layout.</td>
  </tr>
</table>



# 6. VD Map

![VD Map C](https://github.com/user-attachments/assets/33168183-392f-48cb-9e5c-53e391611862)

