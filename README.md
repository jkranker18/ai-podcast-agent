# AI Podcast Agent

Automatically ingests new podcast episodes from curated AI/tech shows, generates high-quality summaries and highlights, and delivers a daily digest by email. (Slack settings exist in `src/core/config.py`, but no code sends to Slack yet.)

## Features

- **RSS Feed Monitoring**: Automatically checks for new episodes from AI/tech podcasts
- **Audio Processing**: Downloads and transcribes audio files using faster-whisper (CPU, int8)
- **AI Summarization**: Generates executive summaries with a local Ollama model (default `llama3.1:8b`)
- **Daily Digest**: Sends formatted email summaries to subscribers
- **Local-First**: Runs entirely on your local machine or GitHub Actions

## Current Status

**Last updated**: 2025-08-29 - System operational and running daily at 11:00 UTC

## Podcasts Monitored

- AI Today Podcast
- CEO AI Podcast
- The TWIML AI Podcast
- Practical AI
- Lex Fridman Podcast

The list is seeded from `PODCAST_FEEDS` in `src/database/init_db.py`.

## Setup

1. Clone this repository
2. Install dependencies: `pip install -r requirements.txt`
3. Configure environment variables in `.env`
4. Run the pipeline once (fetch, download, transcribe, summarize; no digest): `python -m src.main`
5. Or run continuously: `python run_scheduler.py` (pipeline every `FEED_CHECK_INTERVAL_HOURS`). It also schedules a digest job at 06:00 local time, but that job sends no email: `PodcastAgent.send_daily_digest` calls the async composer without `await` (`src/main.py:114`), though it still logs success. The digest is actually sent by `github_actions_runner.py` (see GitHub Actions below).

## GitHub Actions

The system runs automatically via GitHub Actions every day at 11:00 UTC (cron `0 11 * * *`): 6:00 AM Eastern Standard Time, 7:00 AM during daylight saving time. The workflow runs `python github_actions_runner.py`. 