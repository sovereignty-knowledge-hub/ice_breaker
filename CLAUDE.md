# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Ice Breaker is a Flask-based web application that generates personalized conversation starters by analyzing LinkedIn and Twitter profiles using LangChain and OpenAI.

## Development Commands

### Running the Application
```bash
# Install dependencies
pipenv install

# Run the Flask application
pipenv run python app.py

# Or directly with pipenv shell
pipenv shell
python app.py
```

The application runs on `http://0.0.0.0:5000` by default.

### Code Quality Tools
```bash
# Format code with Black
pipenv run black .

# Sort imports with isort
pipenv run isort .

# Lint code with pylint
pipenv run pylint [module_name]
```

### Testing
```bash
# Note: No test files currently exist, but the README mentions pytest
pipenv run pytest .
```

## Architecture & Key Components

### Core Pipeline Flow (`ice_breaker.py:ice_break_with`)
The `ice_break_with(name: str)` function orchestrates the complete pipeline:

1. **Profile Discovery** (agents/)
   - LinkedIn agent finds profile URL from person's name using Tavily search
   - Twitter agent finds username from person's name using Tavily search

2. **Data Scraping** (third_parties/)
   - LinkedIn data fetched via Scrapin.io API
   - Twitter data fetched via mock implementation (real Twitter API integration available)

3. **AI Chain Processing** (chains/custom_chains.py)
   - Three parallel LCEL chains process the combined LinkedIn + Twitter data:
     - `get_summary_chain()` → Summary (short summary + 2 facts)
     - `get_interests_chain()` → TopicOfInterest (3 topics)
     - `get_ice_breaker_chain()` → IceBreaker (2 conversation starters)

4. **Output**
   - Returns tuple of (Summary, TopicOfInterest, IceBreaker, profile_pic_url)
   - Each output is a Pydantic model with `.to_dict()` method for JSON serialization

### Web API Endpoints (`app.py`)
- `GET /` - Serves the main HTML interface
- `POST /process` - Accepts form data with `name` field, returns JSON with ice breaker data

### Key Modules

**agents/** - LangChain ReAct agents for profile discovery
- Uses GPT-4o-mini model with temperature=0 for deterministic results
- Leverages LangChain hub prompt `hwchase17/react`
- Tavily search tool wrapped in LangChain Tool interface
- Returns profile URLs/usernames as strings

**chains/custom_chains.py** - LCEL chains for AI content generation
- Uses LCEL pipe syntax: `prompt | llm | parser`
- Two LLM instances: standard (temp=0) and creative (temp=1)
- All chains use GPT-3.5-turbo
- Pydantic output parsers ensure structured responses

**third_parties/** - External API integrations
- `linkedin.py`: Scrapin.io API integration with mock mode for testing
- `twitter.py`: Twitter API integration with `scrape_user_tweets_mock()` fallback

**output_parsers.py** - Pydantic models with `to_dict()` methods
- `Summary`: summary string + facts list
- `TopicOfInterest`: topics_of_interest list
- `IceBreaker`: ice_breakers list
- PydanticOutputParser instances provide format instructions to LLM

## API Dependencies

Required environment variables in `.env` (see `.env.example`):
- `OPENAI_API_KEY` - OpenAI API for LLM (agents use GPT-4o-mini, chains use GPT-3.5-turbo)
- `SCRAPIN_API_KEY` - Scrapin.io for LinkedIn data scraping
- `TAVILY_API_KEY` - Tavily for web search in agents
- `TWITTER_API_KEY`, `TWITTER_API_SECRET`, `TWITTER_ACCESS_TOKEN`, `TWITTER_ACCESS_SECRET` - Optional, for real Twitter data

Optional LangSmith tracing for debugging:
- `LANGCHAIN_TRACING_V2=true`
- `LANGCHAIN_API_KEY`
- `LANGCHAIN_PROJECT=ice_breaker`

Note: If LangSmith tracing is enabled without a valid API key, the application will error.

## Development Notes

- Flask runs in debug mode by default on host 0.0.0.0
- LangChain agents use `verbose=True` for debugging output
- Twitter integration uses mock data by default (`scrape_user_tweets_mock` in ice_breaker.py:25)
- To use real Twitter data, change line 25 in `ice_breaker.py` from `scrape_user_tweets_mock` to `scrape_user_tweets`
- No unit tests currently exist despite pytest being in dependencies