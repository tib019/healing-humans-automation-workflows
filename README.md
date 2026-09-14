# Healing Humans – Automation Workflows

![Version](https://img.shields.io/badge/version-0.1.0-blue.svg)
![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)

Production-grade AI automation pipelines for webinar knowledge management and sales call analysis.

## Stack

```
Zoom → Zapier → n8n → GPT-4o / GPT-4.1-mini → Pinecone (Vector DB) + Google Drive
```

---

## Workflows

### 1. Zapier: Zoom Transcript → n8n (`/zapier/zoom-to-n8n-transcript.json`)

Triggers on new Zoom audio transcripts, filters by meeting topic, and sends the transcript as JSON to an n8n webhook.

**Tools:** Zapier · Zoom · Webhook

**Setup:**
- Replace `YOUR_ZAPIER_ZOOM_AUTH_ID` with your Zoom authentication in Zapier
- Replace `YOUR_N8N_INSTANCE/webhook/webinar-knowledge-ingest` with your n8n webhook URL
- Adjust the filter value (`Fallstudienworkshop`) to match your meeting topic

---

### 2. n8n: Webinar Knowledge Pipeline (`/n8n/webinar-knowledge-pipeline.json`)

Receives a webinar transcript via webhook, analyzes it with GPT-4.1-mini into three structured protocols (Lehrbuch / Mindset / Biomechanik), then:
- Upserts 3 vector records into Pinecone (direct NDJSON API)
- Uploads Markdown + Google Doc to Drive
- Exports Google Doc as PDF and saves it

**Tools:** n8n · OpenAI GPT-4.1-mini · Pinecone · Google Drive

**Setup:**
1. Set `YOUR_PINECONE_API_KEY` in the `Upsert to Pinecone` HTTP node header
2. Set `YOUR_PINECONE_HOST` in the `Set Config` node
3. Set `YOUR_GOOGLE_DRIVE_FOLDER_ID` in the `Set Config` node
4. Connect your Google Drive credentials

---

### 3. n8n: Sales Call Transcript Analysis (`/n8n/call-transcript-analysis.json`)

Watches a Google Drive folder for new JSON files (call transcripts from your CRM), parses them, sends them to GPT-4o for structured sales analysis, and stores the result as a vector in Pinecone.

**GPT-4o output per call:**
```json
{
  "kpi_score": 1-10,
  "abschluss_wahrscheinlichkeit": 0-100,
  "staerken": [...],
  "schwaechen": [...],
  "kundencharakteristik": "...",
  "coaching_empfehlung": "..."
}
```

**Tools:** n8n · Google Drive · OpenAI GPT-4o · Pinecone

**Setup:**
1. Set `YOUR_DRIVE_FOLDER_ID` — Google Drive folder to watch for new call JSON files
2. Connect Google Drive, OpenAI, and Pinecone credentials in n8n

---

## Import Instructions

### n8n
1. Open n8n → Workflows → Import from file
2. Select the `.json` file from `/n8n/`
3. Configure credentials and replace all `YOUR_*` placeholders

### Zapier
1. Open Zapier → Make a Zap → Import
2. Upload the `.json` file from `/zapier/`
3. Reconnect Zoom authentication and set webhook URL

---

## Architecture

```
                    ┌─────────────┐
                    │    Zoom     │
                    └──────┬──────┘
                           │ new transcript
                    ┌──────▼──────┐
                    │   Zapier    │ filter by topic
                    └──────┬──────┘
                           │ POST webhook
              ┌────────────▼────────────────────────┐
              │        n8n Webinar Pipeline          │
              │  Normalize → GPT-4.1-mini → Parse   │
              │     (Lehrbuch / Mindset / Biomech)   │
              └────┬───────────────────┬─────────────┘
                   │                   │
          ┌────────▼──────┐   ┌────────▼──────────┐
          │   Pinecone    │   │   Google Drive    │
          │  (3 vectors)  │   │  (MD + Doc + PDF) │
          └───────────────┘   └───────────────────┘

              ┌────────────────────────────────────┐
              │     n8n Call Transcript Pipeline   │
              │  Drive Trigger → Parse JSON →      │
              │  GPT-4o Analysis → Pinecone        │
              └────────────────────────────────────┘
```

---

## Security Note

All credentials and instance-specific IDs have been replaced with `YOUR_*` placeholders. Never commit real API keys.
