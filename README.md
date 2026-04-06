# 🚀 AI ICP & Lead Generation Automation (n8n Workflow)

## 📌 Overview

This project is an **AI-powered ICP (Ideal Customer Profile) and Lead Generation System** built using n8n, OpenAI, Slack, and Apify.

It automates the complete flow from:
👉 ICP data collection → AI analysis → LinkedIn search → Lead extraction → Data storage

---

## ⚙️ Key Features

### 💬 1. Slack-Based ICP Collection

* Interactive Slack bot asks **7 structured questions**
* Captures:

  * Industry
  * Company Size
  * Geography
  * Target Roles
  * Services
  * Value Proposition
  * Website

---

### 🧠 2. AI ICP Analysis

* Uses OpenAI (GPT-4o-mini)
* Converts ICP data into:

  * Target industries
  * Target roles
  * Pain points
  * Buying triggers
  * Messaging angles
  * LinkedIn search queries

---

### 🔍 3. Automated LinkedIn Prospecting

* Generates smart LinkedIn search queries
* Uses Apify API to scrape profiles
* Supports:

  * Role-based targeting
  * Location-based filtering
  * Multi-query execution

---

### 🎯 4. Lead Filtering Engine

* Filters high-quality leads based on:

  * Keywords (Founder, Marketer, Recruiter, etc.)
  * Profile relevance
* Removes irrelevant data

---

### 📊 5. Data Storage & Management

* Stores:

  * ICP responses → Google Sheets
  * Extracted leads → Google Sheets
* Structured and ready for outreach

---

### ⚡ 6. End-to-End Automation

* Fully automated pipeline:
  Slack → AI → LinkedIn → Google Sheets

---

## 🛠️ Tech Stack

* **n8n** (Workflow Automation)
* **OpenAI API (GPT-4o-mini)**
* **Slack API**
* **Apify API (LinkedIn Scraper)**
* **Google Sheets API**
* **JavaScript (n8n Code Nodes)**

---

## 📂 Project Structure

* `workflow.json` → Main automation workflow

---

## 🚀 How to Use

1. Import `workflow.json` into n8n
2. Connect APIs:

   * OpenAI
   * Slack
   * Google Sheets
   * Apify
3. Trigger workflow via Slack
4. Answer ICP questions
5. Get:

   * AI-generated strategy
   * LinkedIn leads automatically

---

## 💡 Use Cases

* B2B Lead Generation
* Sales Automation
* Marketing Agencies
* Startup Growth Systems

---

## 🔥 Highlights

* AI-driven ICP generation
* Automated LinkedIn prospecting
* Smart lead filtering
* Real-world sales automation system
* Scalable architecture

---

## 👤 Author

**Tarun Patel**
