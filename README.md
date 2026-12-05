# Website Summarizer

A lightweight Python web scraping and AI summarization tool that extracts clean text from any webpage and generates a concise Markdown summary using OpenAI's `gpt-4o-mini`.

## How It Works

```text
[Target URL] ──► scraper.py (requests + BeautifulSoup)
                      │  Strips <script>/<style> tags & extracts clean text
                      ▼
               OpenAI gpt-4o-mini (Chat Completions API)
                      │
                      ▼
              [Markdown Summary]
```

## Tech Stack
- **Language:** Python
- **Web Scraping:** `requests`, `beautifulsoup4`
- **LLM Integration:** `openai` (`gpt-4o-mini`)
- **Environment Management:** `python-dotenv`

## Project Structure
- `scraper.py` — Fetches HTML using a custom `User-Agent` header, removes `<script>` and `<style>` elements, and returns normalized plain text.
- `summarizer.py` *(or `main.py`)* — Constructs system/user prompts and calls `gpt-4o-mini` to output clean Markdown summaries.

## Setup & Usage

```bash
git clone [https://github.com/chuzzy0/Website-summarizer.git](https://github.com/chuzzy0/Website-summarizer.git)
cd Website-summarizer
python3 -m venv .venv && source .venv/bin/activate
pip install openai requests beautifulsoup4 python-dotenv

# Create a .env file with your OpenAI API key
echo 'OPENAI_API_KEY="your-api-key-here"' > .env

# Run the summarizer
python summarizer.py
```

*(Note: Replace `python summarizer.py` with your main filename if it is named `main.py`.)*
