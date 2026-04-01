# Football API (football-api128) – Spotlight Documentation

## 1. Introduction
The **Football API** provides football (soccer) match data including teams, scores, fixtures, and leagues.  
This API has a single endpoint (`/`) to retrieve all matches in one request, making it simple and easy to use.

---

## 2. API Overview
**Base URL:**

https://v1.football-api128.p.rapidapi.com/

**Authentication:**  
Use your RapidAPI key in request headers:

X-RapidAPI-Key: YOUR_API_KEY X-RapidAPI-Host: football-api128.p.rapidapi.com

---

## 3. Key Endpoint

### Get All Matches

GET /

Returns a list of all football matches, including:
- Home and away teams
- Match date and time
- Score
- League information

**Request Headers:**

X-RapidAPI-Key: YOUR_API_KEY X-RapidAPI-Host: football-api128.p.rapidapi.com

---

## 4. Example Request

**cURL**
```bash
curl --request GET 'https://football-api128.p.rapidapi.com/' \
-H 'X-RapidAPI-Key: YOUR_API_KEY' \
-H 'X-RapidAPI-Host: football-api128.p.rapidapi.com'

JavaScript (fetch)

fetch('https://football-api128.p.rapidapi.com/', {
  headers: {
    'X-RapidAPI-Key': 'YOUR_API_KEY',
    'X-RapidAPI-Host': 'football-api128.p.rapidapi.com'
  }
})
.then(res => res.json())
.then(console.log);


---

5. Usage Examples

Retrieve all football matches for today

Display home vs away teams and scores

Show league-wise match lists



---

6. Contact & Support

For questions or support regarding Football API:

Email: kyawwinnhtun9@gmail.com 

---
