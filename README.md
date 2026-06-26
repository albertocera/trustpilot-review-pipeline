# 🔍 Trustpilot Review Intelligence Pipeline

**Youthquake** | 2026
*Alberto Cera*

## 📌 Overview
Automated pipeline built with n8n for collecting and analyzing 
Trustpilot reviews using AI. Covers both Italian and international 
markets, extracting structured insights via GPT-4.

## ⚙️ Pipeline Structure
| Workflow | Description |
|----------|-------------|
| Collect Reviews IT | Scrapes Trustpilot IT reviews via HTTP request |
| Collect Reviews INT | Scrapes Trustpilot international reviews |
| Post Process Reviews | AI analysis, topic clustering and metrics |

## 🔄 How It Works
1. Fetch reviews from Trustpilot via HTTP
2. Extract and clean review cards via CSS selectors
3. Send each review to GPT-4 for structured insight extraction
4. Assign topic clusters and compute aggregated metrics

## 🤖 AI Extraction
Each review is analyzed by GPT-4 to extract:
- **Sentiment** (positive / neutral / negative)
- **Topics** (3-7 keywords)
- **Key issue** (main problem if any)
- **Summary** (max 25 words)

## 🛠️ Tech Stack
**Automation:** n8n
**AI:** GPT-4 (OpenAI)
**Languages:** JavaScript
**Data:** JSON, HTTP REST API
