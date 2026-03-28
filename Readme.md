# 📊 Google Sheets Sentiment Analyzer — n8n AI Workflow

Automatically analyze hotel customer reviews stored in Google Sheets and write back the sentiment result — Positive, Neutral, or Negative — using GPT-4o Mini.

---

## 🚀 What It Does

Run the workflow manually, and it reads every review from your Google Sheet, sends each one to GPT-4o Mini for sentiment analysis, then writes the result back into the same sheet — no manual reading, no spreadsheet formulas, no extra tools needed.

---

## 🔄 Workflow Overview

```
Manual Trigger (click to run)
        ↓
Fetch reviews from Google Sheets
        ↓
GPT-4o Mini classifies sentiment
        ↓
Write result back to Google Sheets
```

---

## 🧩 Nodes Breakdown

| Node | Type | Purpose |
|------|------|---------|
| **Manual Trigger** | Trigger | Starts the workflow on demand |
| **Fetch Sheet Row** | Google Sheets | Reads all rows from the review sheet |
| **OpenAI Message Model** | AI (OpenAI) | Classifies each review as Positive / Neutral / Negative |
| **Append or Update Row** | Google Sheets | Writes the sentiment result back into the matching row |

---

## ⚙️ Configuration

### Prerequisites

- [n8n](https://n8n.io/) instance (self-hosted or cloud)
- Google account with OAuth2 connected
- OpenAI API Key
- A Google Sheet with a **Review** column (and a **Result** column to write back into)

### Credentials Required

| Credential | Used By |
|-----------|---------|
| `Google Sheets OAuth2` | Fetch Sheet Row + Append or Update Row nodes |
| `OpenAI API` | OpenAI Message Model node |

### Sheet Structure

Your Google Sheet should have at least these two columns:

| Review | Result |
|--------|--------|
| "Great stay, loved the pool!" | *(auto-filled)* |
| "Room was okay, nothing special." | *(auto-filled)* |
| "Terrible experience, noisy and dirty." | *(auto-filled)* |

The workflow matches rows by the **Review** column and writes back to the **Result** column.

---

## 🤖 AI Output Format

The model is strictly instructed to return **one word only**:

```
Positive
Neutral
Negative
```

No explanations, no extra text — just the label. This keeps the sheet clean and machine-readable.

Model used: **GPT-4o Mini** — fast, accurate for classification tasks, and cost-efficient at scale.

---

## 📦 How to Import

1. Copy the workflow JSON
2. Open your n8n instance
3. Go to **Workflows → Import from JSON**
4. Paste the JSON and click **Import**
5. Connect your Google Sheets and OpenAI credentials
6. Update the **Document ID** and **Sheet Name** in both Google Sheets nodes to match your sheet
7. Click **Execute Workflow** to run ✅

---

## 💬 How It Works in Practice

1. You collect hotel reviews in a Google Sheet
2. Click **Execute Workflow** in n8n
3. Each review is read row by row
4. GPT-4o Mini classifies the sentiment
5. The result (`Positive`, `Neutral`, or `Negative`) is written back into the same row

---

## 🛠️ Customization Ideas

- **Scheduled Run:** Replace the manual trigger with a Schedule Trigger to run daily/hourly automatically
- **More Labels:** Extend the prompt to return categories like `Very Positive`, `Mixed`, `Very Negative`
- **Topic Extraction:** Ask the model to also return the main complaint or praise (e.g., "Cleanliness", "Staff", "Location")
- **Email Alerts:** Add an email node to notify the team when new Negative reviews are detected
- **Dashboard:** Feed the results into Google Looker Studio for a live sentiment dashboard
- **Multi-sheet:** Loop over multiple sheets to analyze reviews from different hotel branches

---

## 📁 File Structure

```
n8n-gsheet-sentiment/
├── workflow.json          ← Import this into n8n
└── README.md              ← You are here
```

---

## 👤 Author

Built with ❤️ using [n8n](https://n8n.io/) by **Vignesh — n8n AI Automation**

---

## 📄 License

MIT — free to use, modify, and share.