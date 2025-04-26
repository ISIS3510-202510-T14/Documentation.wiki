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

- **Client**: e.g., Retrofit / Volley / Axios  
- **Backend**: e.g., Firebase Firestore REST API / Custom REST API  
- **Communication Type**: Asynchronous using coroutines / LiveData / callbacks  
- **Error Handling**: Describe fallback mechanisms or error messages  

[Back to Table of Contents](#table-of-contents)  

---

# 4. Local Storage Strategy  

- **Short-term storage**: e.g., SharedPreferences for session info  
- **Long-term storage**: e.g., Room for offline data persistence  
- **Data types stored**: e.g., User session, parking lot data  

[Back to Table of Contents](#table-of-contents)  

---

# 5. Multi-threading Strategy  

- **Threading Framework**: Kotlin Coroutines / AsyncTask / Executors  
- **Dispatcher Usage**: Dispatchers.IO for network / DB, Main for UI  
- **Thread Safety**: Ensure ViewModel state updates are main-thread-safe  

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
