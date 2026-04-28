# Screener.in Data API

A Node.js Express server that scrapes financial data from Screener.in and exposes it through structured API endpoints.

## Overview

This service retrieves and parses financial data such as ratios, profit & loss, balance sheet, quarterly results, and shareholding patterns for NSE-listed companies.

## Features

- Extracts financial data from Screener.in
- Provides multiple REST API endpoints
- Supports consolidated and standalone data
- Returns structured JSON responses
- Includes additional Yahoo Finance metrics

## Installation

```bash
git clone https://github.com/yourusername/screener-api.git
cd screener-api
npm install
```

## Usage

```bash
node app.js
```

## Server runs on

```
http://localhost:3000
```

## Important Configuration

Before running the project, update the request headers in your code:

```js
const headers = {
  "accept": "*/*",
  "accept-encoding": "gzip, deflate, br, zstd",
  "accept-language": "en-US,en;q=0.9",

  // IMPORTANT: Replace the cookie value with your own valid session cookies.
  // Cookie is ONLY required for the Quick Ratios endpoint.
  // Other endpoints will work without it.
  "cookie": "csrftoken=YOUR_TOKEN; sessionid=YOUR_SESSION_ID",

  "priority": "u=1, i",
  "referer": url,
  "sec-ch-ua": '"Google Chrome";v="131", "Chromium";v="131", "Not_A Brand";v="24"',
  "sec-ch-ua-mobile": "?0",
  "sec-ch-ua-platform": '"Windows"',
  "sec-fetch-dest": "empty",
  "sec-fetch-mode": "cors",
  "sec-fetch-site": "same-origin",
  "user-agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64)",
  "x-requested-with": "XMLHttpRequest"
};
```

## API Endpoints

- **Ratios**  
  `GET /api/ratios?code=RELIANCE&type=consolidated`

- **Quick Ratios (Requires Cookie)**  
  `GET /api/quickratio?code=RELIANCE&type=consolidated`

- **Profit & Loss**  
  `GET /api/profit-loss?code=RELIANCE&type=consolidated`

- **Quarterly Results**  
  `GET /api/quarters?code=RELIANCE&type=consolidated`

- **Trading-Ready Quarterly Data**  
  `GET /api/trading/quarters?code=RELIANCE&type=consolidated`

- **Balance Sheet (Latest Column)**  
  `GET /api/balance-sheet?code=RELIANCE&type=consolidated`

- **Shareholding Pattern**  
  `GET /api/shareholding?code=RELIANCE`

- **Additional Metrics (Yahoo Finance)**  
  `GET /api/peter?symbol=RELIANCE`

## Parameters

- `code`: NSE stock symbol (without `.NS`)
- `type`: `consolidated` or omit for standalone

## Tech Stack

- Node.js  
- Express  
- Axios  
- Cheerio  

## Disclaimer

This project is intended for educational and research purposes only.  
It uses web scraping techniques to extract publicly available data from third-party websites.

The author does not guarantee the accuracy, completeness, or reliability of the data.  
Use of this project should comply with the terms of service of the respective data providers.  
The author is not responsible for any misuse of this code or any consequences arising from its use.

**This README is enhanced using AI and this project is vibecoded**
