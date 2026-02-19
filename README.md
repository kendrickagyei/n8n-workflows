
# n8n Workflows Collection

A collection of n8n automation workflows for various use cases including AI-powered automation, web scraping, video generation, messaging integrations, and more.

## Table of Contents

1. [Overview](#overview)
2. [Workflows](#workflows)
   - [Weather Facts](#weather-facts)
   - [Slack WorkFlow](#slack-workflow)
   - [Vertex Text to Video](#vertex-text-to-video)
   - [Fire Crawl Demo](#fire-crawl-demo)
   - [My Workflow 4 (AI News Digest)](#my-workflow-4-ai-news-digest)
   - [Text to Video](#text-to-video)
   - [Email Assistant](#email-assistant)
   - [My Workflow](#my-workflow)
   - [My Workflow 5](#my-workflow-5)
   - [HTTP Request On Cats](#http-request-on-cats)
   - [Google Workflow](#google-workflow)
   - [Image To Video](#image-to-video)
   - [Crawler Will Come Back](#crawler-will-come-back)
3. [Getting Started](#getting-started)
4. [Requirements](#requirements)

---

## Overview

This repository contains 14 n8n workflow JSON files covering various automation scenarios:

- **AI & Machine Learning**: OpenAI GPT models, Perplexity, LangChain agents
- **Video Generation**: Google Vertex AI (Veo), WaveSpeed AI (ByteDance Seedance)
- **Web Scraping**: FireCrawl API
- **Communication**: Slack, Telegram, Gmail
- **Cloud Services**: Google Drive, Google Sheets, Vertex AI
- **Automation**: Scheduled tasks, webhooks, polling workflows

---

## Workflows

### Weather Facts

**File**: `8R3y1mPQ9artvGhK7ZPiT-Weather_Facts.json`

A simple weather data fetcher that retrieves current weather information for Accra, Ghana using the OpenWeatherMap API.

**Nodes**:
- Manual Trigger
- HTTP Request → OpenWeatherMap API

**Use Case**: Get real-time weather data for a specific location

---

### Slack WorkFlow

**File**: `-5RGigQ4fr53ddk5zaka2-Slack_WorkFlow.json`

An AI-powered Slack bot that automatically responds to mentions using OpenAI's GPT-4.1-mini model with conversation memory.

**Nodes**:
- Slack Trigger (app_mention, any_event)
- OpenAI Chat Model (GPT-4.1-mini)
- AI Agent (LangChain)
- Simple Memory (Buffer Window)
- Slack → Send message

**Use Case**: AI assistant that responds to team messages in Slack, impersonating a team member with context awareness

---

### Vertex Text to Video

**File**: `51NAEHYWsLbBNKZ6Ounss-Vertex_Text_to_Video.json`

A video generation workflow with dual triggers - chat-based and manual execution.

**Nodes**:
- Chat Trigger → OpenAI Model (GPT-4.1-mini)
- Manual Trigger → HTTP Request (kodekey.ai API)

**Use Case**: Generate videos from text prompts using AI models

---

### Fire Crawl Demo

**File**: `cfTwUY7asEqC5xJIdWpSk-Fire_Crawl_Demo.json`

A web scraping workflow that extracts content from TechCrunch's generative AI category.

**Nodes**:
- Manual Trigger
- HTTP Request → FireCrawl API (scrapes techcrunch.com/generative-ai)

**Use Case**: Automated web scraping for content aggregation

---

### My Workflow 4 (AI News Digest)

**File**: `CLFkCR_FzAOZ-ma5Jq1g4-My_workflow_4.json`

A comprehensive daily AI news aggregation workflow that searches, filters, and distributes AI news.

**Nodes**:
- Schedule Trigger (6 AM daily)
- Perplexity → Search AI news
- OpenAI (GPT-4.1-mini) → Cross-check against past news, format summaries
- Google Sheets → Past News Log (deduplication)
- Gmail → Send daily digest

**Use Case**: Automated daily AI news briefing with deduplication

---

### Text to Video

**File**: `erydVH5X0_s4B23EZ8B64-Text_to_Video.json`

A sophisticated video generation workflow using Google Vertex AI's Veo model.

**Nodes**:
- Manual Trigger
- HTTP Request → Google Vertex AI (Veo-3.0-fast-generate-001)
- Wait (polling)
- HTTP Request → Fetch operation result
- If → Check completion status
- Edit Fields → Process base64 video
- Convert to File

**Use Case**: Generate videos from text prompts using Google's Veo AI model

---

### Email Assistant

**File**: `LVQB2ka0KNtQAoJneSjWd-Text_to_Image_Generation.json`

An AI-powered email assistant that processes incoming emails and generates AI responses.

**Nodes**:
- Email Trigger (IMAP)
- AI Agent (LangChain)
- OpenAI Chat Model
- Email → Send response

**Use Case**: Automated email responses using AI

---

### My Workflow

**File**: `MJOGLMDItl1tYgJO6y2rw-My_workflow.json`

A general-purpose AI workflow with multiple AI integrations.

**Use Case**: Versatile AI automation task

---

### My Workflow 5

**File**: `LoZpiwUeLdEl9nw39GWGf-My_workflow_5.json`

Another AI workflow for automation tasks.

**Use Case**: Additional AI automation

---

### HTTP Request On Cats

**File**: `qls3O5-J3dMPGptfPQRMy-HTTP_Request_On_Cats.json`

A fun workflow that fetches cat facts/images from an API.

**Nodes**:
- Manual Trigger
- HTTP Request → Cat API

**Use Case**: Entertainment/demo workflow for HTTP requests

---

### Google Workflow

**File**: `IJUOppGbQuti6uL1aOt1Q-google_WorkFlow.json`

A workflow integrating various Google services.

**Use Case**: Google services automation

---

### Image To Video

**File**: `Y2sw_vX_t29oJs37Ui2LR-Image_To_Video.json`

A comprehensive image-to-video generation workflow that watches a Google Drive folder and generates videos from images.

**Nodes**:
- Google Drive Trigger (watch folder for new images)
- Telegram → Send photo to user
- Google Sheets → Log image
- Telegram Trigger → Receive user prompt
- Google Sheets Tool → Get last row
- OpenAI (GPT-4.1-mini) → Generate video prompt
- HTTP Request → WaveSpeed AI (ByteDance Seedance)
- Wait → Poll for completion
- HTTP Request → Fetch result
- If → Check status
- Telegram → Send generated video

**Use Case**: Automated image-to-video conversion triggered by Google Drive uploads

---

### Crawler Will Come Back

**File**: `ZU7tD4Gv9mAgeOD5DyVO9-Crawler_Will_Come_Back.json`

A web scraping workflow that extracts news from websites and sends results via email.

**Nodes**:
- Manual Trigger
- HTTP Request → FireCrawl API (extract from techcrunch.com)
- Wait (30 seconds)
- HTTP GET Request → Poll for results
- If → Check success status
- Gmail → Send scraped news

**Use Case**: Automated news scraping and email delivery

---

## Getting Started

1. **Install n8n**: Follow the [official n8n installation guide](https://docs.n8n.io/hosting/installation/)
2. **Import Workflows**: 
   - Open n8n
   - Go to Workflows → Import from File
   - Select the JSON file
3. **Configure Credentials**: Set up required credentials for each service:
   - OpenAI API
   - Google Cloud (Sheets, Drive, Vertex AI)
   - Slack API
   - Telegram Bot
   - FireCrawl API
   - WaveSpeed AI
   - Gmail
   - Perplexity API
4. **Activate**: Turn on the workflow

---

## Requirements

### Common Dependencies
- **n8n** (self-hosted or cloud)
- **OpenAI API** key (for GPT models)

### Service-Specific Credentials
- **Google Cloud**: OAuth2 for Sheets, Drive, Vertex AI
- **Slack**: Bot token and signing secret
- **Telegram**: Bot API token
- **FireCrawl**: API key
- **WaveSpeed AI**: API key
- **Perplexity**: API key
- **Gmail**: OAuth2 or App Password
- **OpenWeatherMap**: API key

---

## License

This is a personal collection of n8n workflows. Feel free to use and modify as needed.

---

## Author

Kendrick Agyei

---

## Notes

- Some workflows may require paid API subscriptions
- Workflows use n8n's credential system for secure API key storage
- Polling workflows (video generation) use wait nodes for async operations
