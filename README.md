# Automated Job Searcher & Applier

[![n8n](https://img.shields.io/badge/n8n-Workflow-red)](https://n8n.io)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Docker](https://img.shields.io/badge/docker-ready-brightgreen)](docker-compose.yml)

An intelligent n8n workflow that automatically scrapes LinkedIn job listings, analyzes them using AI, scores opportunities based on your profile, and organizes results in Google Sheets.

![Workflow Overview](screenshots/workflow.png)

## Features

- **Automated Job Scraping**: Leverages Apify's LinkedIn Jobs Scraper to collect up to 100 job postings daily
- **AI-Powered Analysis**: Uses Google Gemini 2.0 Flash to intelligently evaluate job matches against your candidate profile
- **Smart Scoring System**: Rates jobs on a 10-point scale across 5 key metrics:
  - Role Relevance (0-3 points)
  - Skill Match (0-3 points)
  - Compensation Quality (0-2 points)
  - Location/Remote Fit (0-1 point)
  - Career Growth Potential (0-1 point)
- **Organized Tracking**: Automatically logs all analyzed jobs to Google Sheets with recommendations
- **Daily Automation**: Runs automatically at 8 AM daily via schedule trigger
- **Clear Recommendations**: Provides APPLY, CONSIDER, or SKIP recommendations based on scoring

## Architecture

### Workflow Diagram

![n8n Workflow](screenshots/workflow.png)

### Process Flow

```
Schedule Trigger (8 AM Daily)
    ↓
Apify LinkedIn Jobs Scraper (100 jobs)
    ↓
Get Dataset Items
    ↓
Limit (25 jobs)
    ↓
Google Gemini AI Analysis
    ↓
Parse & Format Results
    ↓
Google Sheets (Log Results)
```

**Key Components:**
- **Schedule Trigger**: Initiates the workflow daily at 8 AM
- **Apify Scraper**: Fetches up to 100 LinkedIn job postings
- **Limiter**: Processes 25 jobs per run to manage API costs
- **AI Analysis**: Google Gemini evaluates each job against your profile
- **Data Processing**: Formats and structures the AI responses
- **Storage**: Saves results to Google Sheets for easy tracking

## Prerequisites

1. **n8n Instance**: Self-hosted or cloud n8n workflow automation
2. **Apify Account**: For LinkedIn job scraping
   - API Key required
   - Actor: `hKByXkMQaC5Qt9UMN` (LinkedIn Jobs Scraper)
3. **Google Account**: 
   - Google Sheets API access
   - OAuth2 credentials configured
4. **Google Gemini API**: 
   - PaLM API account
   - API key for Gemini 2.0 Flash model

## Setup Instructions

### 1. Import the Workflow

1. Open your n8n instance
2. Click **Workflows** → **Import**
3. Upload the `Job Applier.json` file
4. The workflow will be created with all nodes

### 2. Configure API Credentials

#### Apify Integration
1. Navigate to **Settings** → **Credentials**
2. Add new **Apify API** credential
3. Enter your Apify API token
4. Name it: `Apify account`

#### Google Gemini API
1. Add new **Google PaLM API** credential
2. Enter your Gemini API key
3. Name it: `Google Gemini(PaLM) Api account`

#### Google Sheets
1. Add new **Google Sheets OAuth2 API** credential
2. Complete OAuth2 authentication flow
3. Grant necessary permissions
4. Name it: `Google Sheets account`

### 3. Configure Google Sheet

1. Create a new Google Sheet named **Job Search Docs**
2. Set up the following columns in Sheet1:
   - `job_title`
   - `company`
   - `location`
   - `total_score`
   - `recommendation`
   - `reasoning`
   - `link`
3. Copy the Google Sheet ID from the URL
4. Update the Sheet ID in the **Append or update row in sheet** node

**Example Sheet Structure:**

![Google Sheets Setup](screenshots/data-sheet.png)

### 4. Customize Your Profile

Edit the AI prompt in the **Message a model** node to match your profile:

```
Candidate profile:
- Current level: [Your experience level]
- Target roles: [Your target job titles]
- Skills: [Your key skills]
- Preferred locations: [Your location preferences]
- Priorities: [What matters most to you]
```

### 5. Adjust Job Search Parameters

In the **Run an Actor** node, customize the search URL:

```json
{
  "count": 100,
  "scrapeCompany": true,
  "urls": [
    "https://www.linkedin.com/jobs/search/?keywords=software+engineer&location=Remote"
  ]
}
```

## Scoring System

### Total Score: 0-10 Points

| Metric | Points | Description |
|--------|--------|-------------|
| **Role Relevance** | 0-3 | How well the role matches target positions |
| **Skill Match** | 0-3 | Alignment with your technical skills |
| **Compensation** | 0-2 | Salary/benefits quality |
| **Location/Remote** | 0-1 | Geographic and remote work fit |
| **Career Growth** | 0-1 | Learning and advancement potential |

### Recommendations

- **8-10 points**: 🟢 **APPLY** - Excellent match, apply immediately
- **5-7 points**: 🟡 **CONSIDER** - Good fit, review carefully
- **0-4 points**: 🔴 **SKIP** - Poor match, not recommended

**Happy Job Hunting! **