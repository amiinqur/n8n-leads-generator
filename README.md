# Leads Generator Automation (n8n + Google Maps + WhatsApp)

## Overview
This project automates lead generation from Google Maps and sends personalized messages to potential leads via WhatsApp. It leverages AI for message personalization and helps streamline outreach campaigns.

## Goal
- Extract business leads from Google Maps.
- Generate personalized messages using AI.
- Send messages to leads automatically via WhatsApp.

## Tools Used
- **n8n** – Automation workflow platform
- **Google Sheets** – Store extracted leads and track outreach
- **WhatsApp Web** – Sending messages to leads
- **Apify** – Scraping data from Google Maps
- **Google Gemini** – AI-generated personalized messages

## How It Works
1. Leads are scraped from **Google Maps** using **Apify**.  
2. Data is stored in **Google Sheets**.  
3. n8n workflow triggers when new leads are added.  
4. **AI (Google Gemini)** generates personalized messages for each lead.  
5. Messages are sent automatically through **WhatsApp Web**.  
6. Status updates (sent, failed, pending) are logged back in **Google Sheets**.
