# 🎬 YouTube → Instagram Reel Automation (n8n)

Automatically discover trending educational AI/automation content on YouTube, clip the single best 30–60 second moment, render it as a subtitled vertical Reel, and publish it to Instagram — hands-free.

Built with **n8n**, **Google Gemini**, **Apify**, **Supadata**, and **JSON2Video**.

---

## ✨ What it does

| Stage | Description |
|---|---|
| 🧠 Topic ideation | Gemini invents an evergreen/trending AI-automation topic + 2 YouTube search queries |
| 🔎 Video discovery | Apify's YouTube Scraper searches YouTube and returns candidate videos |
| 📝 Transcript pull | Supadata extracts a timestamped transcript for the chosen video |
| ✂️ Clip selection | A second Gemini agent ranks sliding 50s windows and picks the best complete, hook-driven clip (30–60s) |
| ⬇️ Download & trim | Apify downloads the source video; timestamps are converted and validated |
| 🎞️ Render | JSON2Video renders a 9:16 clip with burned-in subtitles + watermark |
| ✍️ Caption generation | Gemini rewrites the caption, CTA, and 12–15 relevant hashtags |
| 📤 Publish | Posts the finished Reel directly to Instagram via the Graph API |

No manual editing, captioning, or posting required — you trigger it, it does the rest.

---

## 🗺️ Architecture

```mermaid
flowchart TD
    A[Manual Trigger] --> B[AI: Generate Topic + Search Queries]
    B --> C[Apify: YouTube Search]
    C --> D[Dedupe + Pick Random Video]
    D --> E[Supadata: Get Transcript]
    E --> F[Generate Candidate Windows]
    F --> G[AI: Rank Top 5 Clips]
    G --> H[Validate + Select Best Clip 30-60s]
    H --> I[Apify: Download Source Video]
    I --> J[Prepare + Generate JSON2Video Payload]
    J --> K[JSON2Video: Render Vertical Clip w/ Subtitles]
    K --> L{Render Done?}
    L -->|No, wait 45s| K
    L -->|Yes| M[AI: Generate IG Caption + Hashtags]
    M --> N[Create IG Reel Container]
    N --> O[Poll Container Status]
    O --> P[Publish Reel to Instagram]
```

---

## 📋 Prerequisites

- A running [n8n](https://n8n.io/) instance (self-hosted or cloud)
- Accounts + API access for:

| Service | Purpose | Free tier? |
|---|---|---|
| [Google AI Studio](https://aistudio.google.com/) (Gemini API) | Topic generation, clip ranking, captioning | ✅ |
| [Apify](https://apify.com/) | YouTube search scraping + video downloading | ✅ (limited) |
| [Supadata](https://supadata.ai/) | YouTube transcript extraction | ✅ (limited) |
| [JSON2Video](https://json2video.com/) | Vertical video rendering with subtitles | ✅ (limited) |
| [Meta for Developers](https://developers.facebook.com/) | Instagram Graph API access token + Business Account ID | Free |

---

## 🚀 Setup

1. **Import the workflow**
   Download [`workflow.json`](./workflow.json) and import it into n8n (`Workflows → Import from File`).

2. **Connect credentials** for each of these node types:
   - `Google Gemini Chat Model` (×3) → your Gemini API key
   - Apify nodes (`Run Apify Youtube Scraper Streamers`, `Youtube Video Downloader`, `Get Youtube Video url`) → your Apify API token
   - `Get transcript in timestamped text` → your Supadata API key
   - `Create JSON2Video Render` / `Checking Rendering Status` → your JSON2Video API key (Header Auth)

3. **Set your Instagram credentials**
   - Replace the placeholder `YOUR_FACEBOOK_ACCESS_TOKEN` in these three HTTP Request nodes with a valid long-lived token:
     - `Create Instagram Reel Container`
     - `Check Reel Status`
     - `Instagram Posting`
   - Replace the hardcoded Instagram Business Account ID `17841415268100361` in the same three nodes' URLs with your own.

   > 🔒 **Do this via n8n credentials or environment variables — never hardcode secrets directly in node parameters.** See [Security](#-security) below.

4. **Test manually** before scheduling anything. Trigger the workflow by hand and verify each stage (topic → clip → render → publish) works end to end.

5. *(Optional)* Swap the **Manual Trigger** node for a **Schedule Trigger** once you're confident in the output quality.

---

## 🔒 Security

- This repo's `workflow.json` uses placeholder values (`YOUR_FACEBOOK_ACCESS_TOKEN`, etc.) — **never commit real API keys, tokens, or credentials to version control.**
- Store all secrets in n8n's built-in credential manager or as environment variables (`{{$env.VAR_NAME}}`), not inline in node parameters.
- If a real token is ever accidentally committed or shared, **revoke and rotate it immediately** in the issuing service's dashboard (e.g., Meta App dashboard for Instagram tokens).
- Consider adding `workflow.json` to `.gitignore` locally if you keep a version with live credentials for personal use, and only commit a sanitized copy.

---

## ⚠️ Known limitations

- Video selection among scraped results is **random**, not ranked by performance metrics (views, recency, engagement).
- No retry/error-handling branch if JSON2Video rendering fails, times out, or returns an error status.
- Instagram Business Account ID and watermark text (`"DG"`) are hardcoded — update these for your own account before running.
- No built-in duplicate-topic detection across runs — the same topic/video could be picked again on a future run.

---

## 🛠️ Tech stack

- [n8n](https://n8n.io/) — workflow orchestration
- [Google Gemini](https://ai.google.dev/) — LLM for ideation, ranking, and copywriting
- [Apify](https://apify.com/) — YouTube scraping and video downloading
- [Supadata](https://supadata.ai/) — YouTube transcript API
- [JSON2Video](https://json2video.com/) — programmatic video rendering
- [Instagram Graph API](https://developers.facebook.com/docs/instagram-api/) — Reel publishing

---

## 📄 License

Add your preferred license here (e.g., MIT).