
# Track and Score Contact Engagement with Zoho CRM, PDL, News & Reddit

This workflow automatically monitors **new or updated Zoho CRM Contacts**, enriches them with **People Data Labs (PDL)**, tracks public mentions across **news platforms and Reddit**, calculates an overall **engagement score**, updates CRM fields, and optionally creates a **Deal** when engagement is high.

It helps sales, SDR, and marketing teams identify influential or highly visible contacts early—without manual research.

---

## 🚀 Quick Start – Instant Setup

1. Import the workflow JSON into your **[n8n account](https://n8n.partnerlinks.io/om1efg2qgvwi)**.
2. Add credentials for:

   * **Zoho CRM (OAuth2)**
   * **People Data Labs (PDL) API Key**
   * **GNews API Key**
3. Configure a **Zoho CRM webhook** in the **Contacts** module to trigger on **Create** and **Update** events.
4. Ensure the following custom fields exist in Zoho CRM → **Contacts**:

   * `Social_Profiles`
   * `Engagement_Score`
   * `Mentions_Counts`
   * `Social_Status`
5. Create or update a Contact to trigger the workflow and see enrichment and scoring in action.

---

## 🔍 What It Does

This automation turns Zoho CRM into an **engagement intelligence system** by:

* Listening to contact creation or updates via Zoho CRM webhooks
* Enriching contacts with verified social and digital profiles using **PDL**
* Tracking public visibility through:

  * **News mentions** (via GNews)
  * **Reddit discussions and appearances**
* Calculating a unified **Engagement Score** based on visibility signals
* Updating Zoho CRM contact records with enrichment and scoring data
* Automatically creating a **Deal** when engagement crosses a defined threshold

This enables faster prioritization and smarter outreach based on real-world signals.

---

## 🎯 Who’s It For

* **B2B sales teams & SDRs** prioritizing high-visibility contacts
* **CRM administrators** automating enrichment and scoring
* **Marketing and growth teams** tracking public mentions
* **PR or brand teams** monitoring executive or influencer exposure
* Anyone replacing manual research with automated intelligence

---

## 🧩 Requirements

| Tool                       | Purpose                                |
| -------------------------- | -------------------------------------- |
| **n8n**                    | Workflow automation                    |
| **Zoho CRM**               | Contact source and scoring destination |
| **People Data Labs (PDL)** | Contact enrichment & social profiles   |
| **GNews API**              | News mention tracking                  |
| **Internet Access**        | Required for external APIs             |

### Required Zoho CRM Contact Fields

* `Social_Profiles`
* `Engagement_Score`
* `Mentions_Counts`
* `Social_Status`

---

## ⚙️ Setup & Workflow Details

### 1. Import & Credentials

* Import the workflow into n8n
* Connect **Zoho CRM OAuth2** for all Zoho nodes
* Add the **PDL API key** as an HTTP header:

  ```
  x-api-key: YOUR_PDL_API_KEY
  ```
* Add the **GNews API key** as a query parameter:

  ```
  apikey=YOUR_GNEWS_API_KEY
  ```

---

### 2. Configure Zoho CRM Webhook

In **Zoho CRM → Developer Space → Webhooks**:

* **Module:** Contacts
* **Method:** POST
* **Trigger:** Create + Update
* **Webhook URL:**

  ```
  https://YOUR-N8N-URL/webhook/zoho-crm-new-contact
  ```

Test by creating or updating a Contact record.

---

### 3. Engagement Scoring Logic

The engagement score is calculated using signals such as:

* Presence of verified social profiles
* Number of news mentions
* Reddit discussion volume
* Any additional signals you choose to add (sentiment, frequency, recency)

A configurable threshold (default: **≥ 200**) determines whether the workflow automatically creates a **Deal**.

---

## 🛠 Customization Options

| Node / Section            | What You Can Customize                              |
| ------------------------- | --------------------------------------------------- |
| **Engagement Scoring**    | Adjust weights for news, Reddit, and social signals |
| **High Engagement Check** | Change score threshold for hot contacts             |
| **Deal Creation**         | Customize deal name, stage, pipeline, and owner     |
| **Social Profiles**       | Extend enrichment to more platforms                 |
| **CRM Notes**             | Add detailed mention or scoring breakdown           |

---

## ➕ Optional Enhancements

| Enhancement               | Benefit                                       |
| ------------------------- | --------------------------------------------- |
| **Slack Notifications**   | Real-time alerts for high-engagement contacts |
| **Google Sheets Logging** | Track engagement trends over time             |
| **Scheduled Re-Scans**    | Periodic re-enrichment of existing contacts   |
| **AI Sentiment Analysis** | Prioritize positive vs negative exposure      |
| **Dashboards**            | Visualize engagement scores and spikes        |

---

## 💡 Use Case Examples

1. **Automatic lead prioritization** – Route high-engagement contacts to SDRs
2. **Executive monitoring** – Detect when key contacts appear in news
3. **Influencer discovery** – Identify contacts with growing public buzz
4. **PR opportunity alerts** – Act quickly on sudden visibility spikes
5. **CRM enrichment automation** – Replace manual research completely

---

## 🧯 Troubleshooting

| Issue                    | Possible Cause                    | Solution                                  |
| ------------------------ | --------------------------------- | ----------------------------------------- |
| Workflow not triggering  | Webhook misconfiguration          | Verify URL and trigger settings           |
| No social profiles found | Limited public footprint          | Test with known public figures            |
| Deal not created         | Score below threshold             | Lower the engagement threshold            |
| API errors (401/403)     | Invalid or expired keys           | Reconnect Zoho, PDL, or GNews credentials |
| Reddit results empty     | Rate limiting or keyword mismatch | Add retries or adjust keywords            |

---

## 🤝 Need Help?

This workflow is built by **WeblineIndia n8n automation experts**.

We can help you:

* Deploy this workflow in production
* Add more enrichment or intelligence sources
* Build advanced scoring models
* Create dashboards and alerts
* Scale the workflow for enterprise use

Reach out to build smarter, data-driven CRM automations 🚀
