# 🔧 Setup Guide

This guide walks you through getting the **YouTube → Instagram Reel Automation** workflow running from scratch — from creating accounts to your first successful published Reel.

---

## Table of Contents

1. [Requirements](#1-requirements)
2. [Create accounts & get API keys](#2-create-accounts--get-api-keys)
3. [Import the workflow into n8n](#3-import-the-workflow-into-n8n)
4. [Configure credentials in n8n](#4-configure-credentials-in-n8n)
5. [Configure the Instagram Graph API](#5-configure-the-instagram-graph-api)
6. [Update hardcoded values](#6-update-hardcoded-values)
7. [Run a test execution](#7-run-a-test-execution)
8. [Go live (scheduling)](#8-go-live-scheduling)
9. [Troubleshooting](#9-troubleshooting)

---

## 1. Requirements

- An n8n instance — either:
  - [n8n Cloud](https://n8n.io/cloud/) (easiest, no hosting needed), or
  - Self-hosted via [Docker](https://docs.n8n.io/hosting/installation/docker/) / [npm](https://docs.n8n.io/hosting/installation/npm/)
- A Meta (Facebook) Developer account with an **Instagram Business or Creator account** connected to a Facebook Page
- ~15–20 minutes to collect API keys

---

## 2. Create accounts & get API keys

### 2.1 Google Gemini API key
1. Go to [Google AI Studio](https://aistudio.google.com/apikey).
2. Sign in and click **Create API key**.
3. Copy the key — you'll paste it into n8n in Step 4.

### 2.2 Apify API token
1. Sign up at [apify.com](https://apify.com/).
2. Go to **Settings → API & Integrations**.
3. Copy your **Personal API token**.
4. (Optional but recommended) Open these two actors in Apify Store and click "Try for free" once so they're linked to your account:
   - [YouTube Scraper (streamers/youtube-scraper)](https://console.apify.com/actors/h7sDV53CddomktSi5)
   - [YouTube Video Downloader (streamers/youtube-video-downloader)](https://console.apify.com/actors/UUhJDfKJT2SsXdclR)

### 2.3 Supadata API key
1. Sign up at [supadata.ai](https://supadata.ai/).
2. Go to your dashboard's **API Keys** section and generate a key.

### 2.4 JSON2Video API key
1. Sign up at [json2video.com](https://json2video.com/).
2. Go to **Dashboard → API Key** and copy it.

### 2.5 Instagram Graph API access token + Business Account ID
This is the most involved step — see [Section 5](#5-configure-the-instagram-graph-api) for full detail. For now, just create your Meta Developer app:
1. Go to [developers.facebook.com/apps](https://developers.facebook.com/apps/).
2. Click **Create App → Other → Business**.
3. Add the **Instagram Graph API** product to the app.

---

## 3. Import the workflow into n8n

1. Download `workflow.json` from this repository.
2. Open your n8n instance.
3. Click **Workflows → Add Workflow → Import from File** (or drag-and-drop the file onto the canvas).
4. The workflow will appear with all nodes but **no credentials attached yet** — that's expected.

---

## 4. Configure credentials in n8n

For each service, create a credential once and n8n will let you reuse it across nodes.

| Node(s) | Credential type to create | Where to paste the key |
|---|---|---|
| `Google Gemini Chat Model`, `Google Gemini Chat Model1`, `Google Gemini Chat Model2` | **Google Gemini (PaLM) API** | API key from Step 2.1 |
| `Run Apify Youtube Scraper Streamers`, `Youtube Video Downloader`, `Get Youtube Video url` | **Apify API** (OAuth2/API token) | Token from Step 2.2 |
| `Get transcript in timestamped text` | **Supadata API** | Key from Step 2.3 |
| `Create JSON2Video Render`, `Checking Rendering Status` | **Header Auth** (generic) — header name `Authorization`, value `Bearer <your JSON2Video key>` | Key from Step 2.4 |

**How to attach a credential in n8n:**
1. Open a node → click the credential dropdown → **Create New Credential**.
2. Paste in the key/token.
3. Save. Repeat for each node listed above — n8n will suggest the existing credential for nodes of the same type.

---

## 5. Configure the Instagram Graph API

This is the step most people get stuck on. Follow it carefully.

1. **Connect a Facebook Page to your Instagram Business account** (if not already done): Instagram app → Settings → Account → switch to Professional Account → link to a Facebook Page.
2. In your Meta Developer app (created in Step 2.5), go to **Tools → Graph API Explorer**.
3. Select your app, then select permissions:
   - `instagram_basic`
   - `instagram_content_publish`
   - `pages_read_engagement`
   - `pages_show_list`
4. Click **Generate Access Token** and authorize.
5. This gives you a **short-lived token** (~1 hour). Exchange it for a **long-lived token** (~60 days) using:
   ```
   GET https://graph.facebook.com/v25.0/oauth/access_token
       ?grant_type=fb_exchange_token
       &client_id={app-id}
       &client_secret={app-secret}
       &fb_exchange_token={short-lived-token}
   ```
6. Find your **Instagram Business Account ID**:
   ```
   GET https://graph.facebook.com/v25.0/me/accounts?access_token={your-token}
   ```
   Take the returned Page ID, then:
   ```
   GET https://graph.facebook.com/v25.0/{page-id}?fields=instagram_business_account&access_token={your-token}
   ```
   The `instagram_business_account.id` field is what you need.

7. **Store the token securely in n8n** rather than pasting it into node parameters:
   - Create an n8n **Header Auth** credential (header name: `Authorization`, no need if using query param) — or —
   - Add it as an environment variable on your n8n instance (e.g. `IG_ACCESS_TOKEN`) and reference it in nodes as `{{$env.IG_ACCESS_TOKEN}}`.
8. Update the three HTTP Request nodes that currently contain the placeholder `YOUR_FACEBOOK_ACCESS_TOKEN`:
   - `Create Instagram Reel Container`
   - `Check Reel Status`
   - `Instagram Posting`

> ⚠️ Long-lived tokens expire after ~60 days. Set a calendar reminder to refresh it, or automate refresh with a scheduled workflow.

---

## 6. Update hardcoded values

Search the workflow for these values and replace them with your own:

| Value | Found in | Replace with |
|---|---|---|
| `YOUR_FACEBOOK_ACCESS_TOKEN` | `Create Instagram Reel Container`, `Check Reel Status`, `Instagram Posting` | Your access token or credential reference |
| `17841415268100361` | Same 3 nodes (in the URL) | Your Instagram Business Account ID |
| `"DG"` (watermark text) | `Generate JSON2Video Payload` code node | Your own watermark/initials, or remove the watermark element |

---

## 7. Run a test execution

1. Open the workflow and click **Execute Workflow** (top right) — this triggers the `Manual Trigger` node.
2. Watch each node execute in sequence. Expected total run time: **3–8 minutes**, mostly spent waiting on:
   - Apify video download
   - JSON2Video rendering (polled every 45s)
3. Check for a successful `Instagram Posting` node output — it should return a new Instagram media `id`.
4. Open Instagram and confirm the Reel was published.

If any node fails, see [Troubleshooting](#9-troubleshooting) below.

---

## 8. Go live (scheduling)

Once a manual run works end to end:

1. Replace the **Manual Trigger** node with a **Schedule Trigger** node (e.g., daily or weekly).
2. Consider adding:
   - A duplicate-topic check against previously posted content
   - Error-handling branches (e.g., n8n's `Error Trigger` workflow) so failed renders don't fail silently
3. Set the workflow to **Active**.

---

## 9. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Apify actor returns 0 videos | Search query too narrow/niche | Broaden the AI's topic prompt, or check Apify actor run logs |
| JSON2Video render stuck at `status: pending` | Free-tier queue delay | Increase the `Wait` node duration, or check JSON2Video dashboard for errors |
| Instagram publish fails with `code: 100` | Video URL not publicly accessible, or wrong media type | Confirm the rendered video URL from JSON2Video is public and is an MP4 |
| Instagram publish fails with `OAuthException` | Expired or invalid access token | Regenerate a long-lived token (Step 5) |
| `Missing required field` error in `Validate Input` node | An upstream node returned unexpected/empty data | Re-run and inspect the `Merge1` node's output for missing fields |
| Gemini returns unparseable JSON | Model hallucinated formatting outside the schema | Nodes already strip ` ```json ` fences — check the raw `text` output if it still fails |

---

Need help? Open an issue in this repository with the failing node name and its error output (with any tokens redacted).
