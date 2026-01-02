# Track and Score Contact Engagement with Zoho CRM, PDL, News & Reddit

This workflow automatically monitors new or updated **Zoho CRM Contacts**, enriches them using **People Data Labs (PDL)**, checks public mention activity across **news platforms and Reddit**, calculates an overall engagement score, updates CRM fields, and optionally creates a Deal when engagement is high — helping sales, SDRs, and marketing teams spot influential or highly visible contacts early. :contentReference[oaicite:1]{index=1}

---

## 🚀 Quick Start – Instant Setup

1. Import this workflow JSON into your **n8n** instance. :contentReference[oaicite:2]{index=2}
2. Add credentials for:
   - **Zoho CRM OAuth2**
   - **People Data Labs (PDL) API Key**
   - **GNews API Key** for news mentions :contentReference[oaicite:3]{index=3}
3. Configure a **Zoho CRM webhook** in **Contacts** module to trigger on _create_ and _update_ events. :contentReference[oaicite:4]{index=4}
4. Ensure your Zoho CRM has the following custom fields on the **Contacts** module:
   - `Social_Profiles`
   - `Engagement_Score`
   - `Mentions_Counts`
   - `Social_Status` :contentReference[oaicite:5]{index=5}
5. Update or create a Contact to trigger the workflow and watch enrichment and scoring fire! :contentReference[oaicite:6]{index=6}

---

## 🔍 What It Does

This automation turns your Zoho CRM into an engagement intelligence engine by:

- Listening to contact creation or updates in Zoho CRM via webhook. :contentReference[oaicite:7]{index=7}
- Enriching contact records with verified digital profiles (LinkedIn, Twitter, Facebook, GitHub, etc.) using **PDL**. :contentReference[oaicite:8]{index=8}
- Checking public visibility — such as news mentions via **GNews** and discussions or mentions on **Reddit**. :contentReference[oaicite:9]{index=9}
- Combining these signals into an **Engagement Score** that reflects visibility and influence. :contentReference[oaicite:10]{index=10}
- Updating Zoho CRM with all enrichment and engagement data. :contentReference[oaicite:11]{index=11}
- Optionally creating a **Deal** when engagement crosses a defined threshold — alerting your team to hot prospects. :contentReference[oaicite:12]{index=12}

This helps teams prioritize high‑engagement contacts and act faster on public signals without manual research. :contentReference[oaicite:13]{index=13}

---

## 🎯 Who’s It For

- **B2B sales teams & SDRs** wanting to find highly visible contacts. :contentReference[oaicite:14]{index=14}
- **CRM administrators** who want automated enrichment and scoring. :contentReference[oaicite:15]{index=15}
- **Marketing analysts** tracking brand and executive mentions online. :contentReference[oaicite:16]{index=16}
- **Growth teams** prioritizing public‑facing prospects. :contentReference[oaicite:17]{index=17}
- Anyone looking to automate **lead scoring and visibility tracking** without spreadsheets. :contentReference[oaicite:18]{index=18}

---

## 🧩 Requirements

| Tool                               | Purpose                            |
| ---------------------------------- | ---------------------------------- |
| **n8n**                            | Workflow automation                |
| **Zoho CRM**                       | Source contact and scoring updates |
| **People Data Labs (PDL) API Key** | Contact social profile enrichment  |
| **GNews API Key**                  | News mention tracking              |
| **Internet Access**                | Needed for external API calls      |

Zoho CRM must have these custom Contact fields set up:

- `Social_Profiles`
- `Engagement_Score`
- `Mentions_Counts`
- `Social_Status` :contentReference[oaicite:19]{index=19}

---

## ⚙️ Setup & Workflow Details

### 1. Import and Credentials

- Import the workflow into n8n. :contentReference[oaicite:20]{index=20}
- Connect Zoho OAuth2 for all Zoho CRM nodes. :contentReference[oaicite:21]{index=21}
- Add your PDL API key in the HTTP header `x-api-key`. :contentReference[oaicite:22]{index=22}
- Add the GNews API key in the GNews node query parameter `apikey`. :contentReference[oaicite:23]{index=23}

### 2. Configure Zoho CRM Webhook

In Zoho CRM Developer Space → Webhooks:

- Module: **Contacts**
- URL: `https://YOUR-N8N-URL/webhook/zoho-crm-new-contact`
- Method: **POST**
- Trigger: **Create + Update** :contentReference[oaicite:24]{index=24}

Test by modifying a Contact to trigger enrichment and scoring. :contentReference[oaicite:25]{index=25}

### 3. Engagement Score Logic

The workflow combines signals from:

- Verified social profiles
- News mentions count
- Reddit appearances
- Additional signals you define (like sentiment or volume) :contentReference[oaicite:26]{index=26}

A score threshold can be set (default ≥ 200) to govern high‑engagement outcomes like **Deal creation**. :contentReference[oaicite:27]{index=27}

---

## 🛠 Customize Nodes & Scoring

| Node                   | What You Can Customize                                           |
| ---------------------- | ---------------------------------------------------------------- | --------------------------------------- |
| **Engagement Scoring** | Adjust weights for likes, comments, mentions, and news relevance |
| **IF High Engagement** | Change the threshold (e.g., ≥ 200) for hot contact               |
| **Deal Creation**      | Customize Deal name, stage, pipeline mapping                     |
| **Social Profiles**    | Extend with more networks (TikTok, Instagram, etc.)              |
| **Notes / Mentions**   | Modify notes to include full mention breakdown                   | :contentReference[oaicite:28]{index=28} |

---

## ➕ Add‑Ons / Optional Enhancements

| Feature                   | Benefit                                            |
| ------------------------- | -------------------------------------------------- | --------------------------------------- |
| **Slack Notifications**   | Real‑time alerts for contacts exceeding thresholds |
| **Google Sheets Logging** | Trend analytics on engagement over time            |
| **Scheduled Re‑Scans**    | Periodic re‑enrichment for updated mentions        |
| **UTM Tracking**          | Monitor marketing signal impact                    |
| **AI Sentiment Scoring**  | Prioritize positive vs negative media attention    | :contentReference[oaicite:29]{index=29} |

---

## 💡 Use Case Examples

1. **Automatic lead prioritization** — Score contacts and route high‑engagement ones to your SDRs. :contentReference[oaicite:30]{index=30}
2. **Brand or executive monitoring** — See when key contacts appear in major news. :contentReference[oaicite:31]{index=31}
3. **Influencer detection** — Identify contacts with social media buzz worth outreach. :contentReference[oaicite:32]{index=32}
4. **PR opportunity alerts** — Detect sudden news spikes and act fast. :contentReference[oaicite:33]{index=33}
5. **CRM enrichment automation** — Replace manual research with API‑driven enrichment. :contentReference[oaicite:34]{index=34}

---

## 🧯 Troubleshooting Guide

| Issue                    | Possible Cause                    | Solution                            |
| ------------------------ | --------------------------------- | ----------------------------------- | --------------------------------------- |
| Workflow not triggering  | Zoho CRM webhook misconfigured    | Check webhook URL, trigger settings |
| No social profiles found | Contact no known public footprint | Test with widely visible profiles   |
| Deal not created         | Engagement score too low          | Lower the score threshold           |
| HTTP 401 or API errors   | Invalid or expired credentials    | Reconnect Zoho / PDL / GNews keys   |
| Reddit search empty      | Rate limiting or keyword mismatch | Add retry logic & adjust keywords   | :contentReference[oaicite:35]{index=35} |

---

## 🤝 Need Help?

This workflow is built by **WeblineIndia n8n automation developers**.

We can help you:

- Deploy this workflow in production
- Integrate additional CRM or intelligence sources
- Add dashboards, alerts, or reporting
- Build custom scoring or scoring pipelines
- Scale the logic for enterprise needs :contentReference[oaicite:36]{index=36}

Contact us for expert automation support!
