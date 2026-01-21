# Top Artists Leaderboard 🎵

## Overview
Top Artists Leaderboard is a web-based application that displays the most popular music artists using real-time data fetched from the Last.fm public API. The application dynamically ranks artists based on listener count and updates automatically when the data changes.

This project was built to demonstrate real-world REST API integration, asynchronous JavaScript programming, and dynamic UI rendering.

---

## Features
- Fetches real-time artist data using the Last.fm REST API
- Displays top artists ranked by popularity
- Shows artist images with fallback handling
- Responsive and clean user interface
- Dynamic DOM updates without page reloads

---

## Tech Stack
- HTML
- CSS
- JavaScript
- Last.fm REST API

---

## How It Works
1. The application sends a request to the Last.fm API to retrieve top artists.
2. The response is parsed as JSON.
3. Artist data such as name, listeners, and images are dynamically rendered on the page.
4. Fallback logic ensures UI stability when API data is missing.

---

## How to Run Locally
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/top-artists-leaderboard.git
