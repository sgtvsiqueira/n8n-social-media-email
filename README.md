# N8N Social Media Email Generator

**Brief description**: n8n workflow for automated lead analysis from social media profiles and personalized email generation

## Features
- Social media data extraction from LinkedIn and Twitter/X profiles
- AI-powered content analysis using OpenAI GPT-4
- Automated personalized email generation with custom subject lines
- Google Sheets integration for lead management and progress tracking
- Automated email dispatch with CC to sender for tracking

## Installation
1. Import workflow JSON into n8n instance
2. Install required community nodes (if any)
3. Create API credentials:
   - Google Sheets OAuth2 API for trigger and data management
   - RapidAPI key for Twitter and LinkedIn profile data
   - OpenAI API key for GPT-4 integration
   - SMTP credentials for email sending
4. Configure in respective developer portals:
   - Enable Google Sheets API and configure OAuth2 consent
   - Subscribe to RapidAPI Twitter API and LinkedIn Profile Data APIs
   - Set up OpenAI API access with sufficient credits
   - Configure SMTP settings for email delivery

## Setup Requirements
- n8n instance (self-hosted or cloud)
- Google Sheets account with API access enabled
- RapidAPI account with Twitter and LinkedIn API subscriptions
- OpenAI account with API credits
- SMTP email service or Gmail app password configured

## Version Info
- Latest: v1.0.0
- Recent additions:
  - Social media profile analysis integration
  - AI-powered personalized email generation
  - Automated workflow with progress tracking

## Compatibility
- Fair-code licensed
- Requires n8n workflow platform
- Compatible with Google Sheets, RapidAPI services, and OpenAI GPT models