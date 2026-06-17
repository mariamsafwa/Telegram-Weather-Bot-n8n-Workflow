<div align="center">

# 🌤️ Telegram Weather Bot — n8n AI Workflow

**An intelligent Telegram chatbot that answers weather questions using a Google Gemini AI Agent, real-time weather data, and automatic logging to Google Sheets — all built with n8n.**

[![n8n](https://img.shields.io/badge/Built%20with-n8n-EA4B71?style=flat-square&logo=n8n)](https://n8n.io)
[![Gemini](https://img.shields.io/badge/AI-Google%20Gemini-4285F4?style=flat-square&logo=google)](https://aistudio.google.com)
[![Telegram](https://img.shields.io/badge/Platform-Telegram-26A5E4?style=flat-square&logo=telegram)](https://telegram.org)
[![WeatherAPI](https://img.shields.io/badge/Data-WeatherAPI-00BFFF?style=flat-square)](https://www.weatherapi.com)

</div>

---

## 📖 Overview

This n8n workflow powers a fully automated Telegram weather bot with two operational modes:

- **Simple Mode** — A guided keyboard-based flow where users pick a city (Cairo or Giza) and instantly receive the current temperature pulled from the Open-Meteo API.
- **AI Agent Mode** — A conversational AI interface powered by Google Gemini that understands natural language weather queries, fetches real-time data via WeatherAPI, converts temperatures, and logs every result to a Google Sheet.

---

## ✨ Features

| Feature | Description |
|--------|-------------|
| 🤖 **AI-Powered Conversations** | Google Gemini understands natural language weather questions |
| 🌍 **Real-Time Weather Data** | Live data fetched from WeatherAPI (temperature, wind speed, conditions) |
| 🌡️ **Dual Temperature Units** | Automatically converts Celsius to Fahrenheit using a dedicated Code Tool |
| 💾 **Auto-Logging** | Every weather lookup is saved to Google Sheets (city, coordinates, temp °C & °F) |
| 🧠 **Conversation Memory** | Remembers the last 10 messages per user using a sliding window buffer |
| ⌨️ **Reply Keyboard** | Quick-select city buttons for a seamless UX on mobile |
| 🔒 **Topic Enforcement** | AI Agent strictly answers weather-related questions only |

---

## 🏗️ Workflow Architecture

The workflow contains two independent pipelines triggered via Telegram:

### Pipeline 1 — Simple Weather Lookup

```
Telegram Trigger
      │
      ▼
   IF /start?
   ├── YES → Send Keyboard (Cairo / Giza)
   └── NO  → Edit Fields (map city → lat/lng)
                  │
                  ▼
         HTTP Request (Open-Meteo API)
                  │
                  ▼
         Reply with temperature
```

### Pipeline 2 — AI Agent (Conversational)

```
Telegram Trigger
      │
      ▼
  AI Agent (Google Gemini)
      │
      ├── 🌤️  WeatherAPI Tool     → fetch current weather by city name
      ├── 🧮  Code Tool           → convert Celsius → Fahrenheit
      └── 📊  Google Sheets Tool  → log city, coordinates, and temperatures
      │
      ▼
  Reply to user via Telegram
```

---

## 🧩 Nodes Breakdown

| Node | Type | Purpose |
|------|------|---------|
| `Telegram Trigger` | Trigger | Listens for incoming Telegram messages (Pipeline 1) |
| `Telegram Trigger1` | Trigger | Listens for incoming Telegram messages (Pipeline 2) |
| `If` | Logic | Routes `/start` command to keyboard flow |
| `Send a text message` | Telegram | Sends reply keyboard with city options |
| `Edit Fields` | Set | Maps selected city to lat/lng coordinates |
| `HTTP Request` | HTTP | Fetches weather from Open-Meteo API |
| `Send a text message1` | Telegram | Sends temperature reply (Pipeline 1) |
| `AI Agent` | LangChain Agent | Core AI brain — orchestrates tools and responds |
| `Google Gemini Chat Model` | LLM | Powers the AI Agent with Gemini Flash Lite |
| `Simple Memory` | Memory | Sliding window buffer (last 10 messages per chat) |
| `HTTP Request2` | HTTP Tool | Fetches real-time weather from WeatherAPI for the Agent |
| `Code Tool` | Code | Converts C° to F° using `F = C × 1.8 + 32` |
| `Append row in sheet` | Google Sheets Tool | Logs weather data to Google Sheets |
| `Send a text message2` | Telegram | Sends AI Agent response back to the user |

---

## 🔧 Prerequisites

Before importing this workflow, make sure you have the following:

| Service | How to Get It |
|---------|--------------|
| **n8n** | Self-hosted or [n8n Cloud](https://n8n.io/cloud) |
| **Telegram Bot Token** | Create a bot via [@BotFather](https://t.me/BotFather) on Telegram |
| **WeatherAPI Key** | Free account at [weatherapi.com](https://www.weatherapi.com) |
| **Google Gemini API Key** | Generate one at [Google AI Studio](https://aistudio.google.com/app/apikey) |
| **Google Account** | For Google Sheets OAuth2 integration in n8n |

---

## 🚀 Setup Guide

### Step 1 — Import the Workflow

1. Open your n8n instance.
2. Go to **Workflows → Import from file**.
3. Upload `My_workflow.json`.

### Step 2 — Configure Credentials

In n8n, go to **Settings → Credentials** and add the following:

**Telegram API**
- Go to [@BotFather](https://t.me/BotFather) → `/newbot` → copy the token.
- In n8n: add a new **Telegram API** credential and paste the token.

**Google Gemini (PaLM) API**
- Go to [Google AI Studio](https://aistudio.google.com/app/apikey) → create an API key.
- In n8n: add a new **Google PaLM API** credential and paste the key.

**Google Sheets OAuth2**
- In n8n: add a new **Google Sheets OAuth2 API** credential.
- Follow the OAuth flow to connect your Google account.

### Step 3 — Update the WeatherAPI Key

1. Open the `HTTP Request2` node (inside the AI Agent pipeline).
2. Find the query parameter named `key`.
3. Replace `YOUR_WEATHER_API_KEY` with your actual WeatherAPI key.

### Step 4 — Set Up Google Sheets

1. Create a new Google Sheet with the following column headers in row 1:

   | City | latitude | longitude | temperature | temperature_f |
   |------|----------|-----------|-------------|---------------|

2. Copy the Google Sheet ID from the URL:
   `https://docs.google.com/spreadsheets/d/`**`<YOUR_SHEET_ID>`**`/edit`

3. Open the `Append row in sheet in Google Sheets` node and paste your Sheet ID.

### Step 5 — Activate the Workflow

1. Assign your credentials to all Telegram, Gemini, and Google Sheets nodes.
2. Toggle the workflow to **Active**.
3. Open your Telegram bot and send `/start` to test.

---

## 💬 How to Use

**Pipeline 1 (Simple):**
- Send `/start` to the bot.
- Tap **Cairo** or **Giza** from the keyboard.
- Receive the current temperature instantly.

**Pipeline 2 (AI Agent):**
- Send any weather-related question in natural language.
- Example: *"What's the weather like in Alexandria?"*
- The AI fetches the data, converts the temperature, logs it to Sheets, and replies.

---

## 📊 Google Sheets Log Format

Every successful AI Agent weather lookup is automatically saved:

| City | latitude | longitude | temperature | temperature_f |
|------|----------|-----------|-------------|---------------|
| Cairo | 30.0444 | 31.2357 | 33°C | 91.4°F |
| London | 51.5074 | -0.1278 | 18°C | 64.4°F |

---

## ⚠️ Important Notes

- **Never expose your API keys** in public repositories. This file has all sensitive values replaced with placeholders.
- The AI Agent is **strictly limited to weather topics** — it will politely decline any off-topic questions.
- The Gemini model used is `gemini-3.1-flash-lite-preview` — you can swap it for any other supported Gemini model in the `Google Gemini Chat Model` node.
- Memory is session-based (per Telegram `chat.id`) and holds the last **10 messages**.

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

---

<div align="center">
  Made with ❤️ using <a href="https://n8n.io">n8n</a>
</div>
