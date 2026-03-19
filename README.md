![n8n](https://img.shields.io/badge/Built%20With-n8n-orange)
![Automation](https://img.shields.io/badge/Type-Automation-blue)
![Status](https://img.shields.io/badge/Status-Active-green)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

# 🚀 Hackathon Tracker — Automated Daily Digest

An AI-powered automation system built with **n8n** that discovers hackathons across India (online & offline) and delivers a curated daily digest directly to your inbox.

---

## 🎯 Why This Project?

Finding relevant hackathons is time-consuming and scattered across multiple platforms.
This project automates the entire discovery and filtering process, saving time and ensuring you never miss opportunities.

---

## 📸 Workflow Overview

```
Schedule Trigger → Edit Fields → AI Agent → Code in JavaScript → Gmail
                                    |
                          Groq Chat Model + Serper (HTTP Request)
```

---

## ✨ Features

* 🔍 Searches multiple platforms — Devfolio, HackerEarth, Unstop, DoraHacks, and local college hackathons
* 🤖 AI-powered summarization using **Groq (LLaMA 3)** — fast and free
* 📅 Runs automatically every day via a Schedule Trigger
* 📧 Sends a clean email with:

  * Hackathon name & link
  * Dates & deadlines
  * Online / Offline tag
  * Prize pool (where available)
* ⚡ Fully automated — no manual effort needed

---

## 🛠️ Tech Stack

| Tool       | Purpose                                  |
| ---------- | ---------------------------------------- |
| n8n        | Workflow automation (self-hosted)        |
| Groq API   | AI model (LLaMA 3 — fast & free)         |
| Serper API | Google Search API for finding hackathons |
| Gmail      | Sending the daily email digest           |

---

## 📦 Setup Instructions

### 1. Prerequisites

* Node.js v18 or higher
* Groq API key
* Serper API key
* Gmail account

---

### 2. Install & Run n8n

```bash
npx n8n
```

Then open:
http://localhost:5678

---

### 3. Import the Workflow

1. Download `hackathon-tracker.json` from this repository
2. Open n8n → **Workflows → Import from File**
3. Select the JSON file

---

### 4. Configure Credentials

Update the following nodes:

* **Groq Chat Model** → Add your Groq API key
* **HTTP Request (Serper)** → Add your Serper API key in headers
* **Gmail Node** → Connect your Gmail via OAuth

---

### 5. Activate the Workflow

Turn the workflow **ON** — it will now run automatically every day.

---

## 📬 Sample Email Output

```
📅 Daily Hackathon — March 19, 2026

1. HackIndia 2026
   🔗 devfolio.co/hackIndia
   📆 April 5 - April 7, 2026
   📍 Offline — Bengaluru
   🏆 Prize: ₹5,00,000

2. Smart India Hackathon (SIH)
   🔗 sih.gov.in
   📆 Registration closes: March 31, 2026
   💻 Online
   🏆 Prize: ₹1,00,000

... and more
```

---

## 🔧 Customization

* Change trigger time in **Schedule Trigger node**
* Modify AI prompt to filter by domain (AI, Web3, etc.)
* Add more search queries for specific regions or colleges

---

## 📁 Repository Structure

```
hackathon-tracker-n8n/
│
├── hackathon-tracker.json   # n8n workflow
└── README.md                # Project documentation
```

---

## 💼 Use Case

This project can be extended into a real-world product for students, developer communities, or platforms to automatically track and recommend hackathons.

---

## 🙋 Author

**Taha**
B.Tech CSE — College of Engineering, Trivandrum

---

## 📄 License

MIT License — free to use, modify, and share.
