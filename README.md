# WhatsApp Chat Analyzer

WhatsApp Chat Analyzer is a Streamlit app for exploring exported WhatsApp chat logs. It parses the chat export, shows message statistics, and generates visual summaries such as timelines, activity heatmaps, word clouds, emoji analysis, and top users.

## Features

- Upload a WhatsApp chat export in `.txt` format
- View total messages, words, media messages, and links
- Explore monthly and daily timelines
- See busy days, busy months, and weekly activity heatmaps
- Analyze top users in group chats
- Generate a word cloud and most common words list
- Review emoji usage statistics

## Requirements

- Python 3.9 or newer
- The packages listed in `requirements.txt`

## Setup

1. Clone the repository.
2. Install the dependencies:

```bash
pip install -r requirements.txt
```

## Run the app

Start the Streamlit app with:

```bash
streamlit run app.py
```

Then open the local URL shown in the terminal.

## How to use

1. Export a WhatsApp chat as a text file.
2. Open the app in your browser.
3. Upload the exported chat file from the sidebar.
4. Choose a user or select `Overall` to analyze the full chat.
5. Click `Show Analysis` to generate the results.

## Project Structure

- `app.py` - Streamlit UI and visualizations
- `helper.py` - Analysis and chart helper functions
- `preprocessor.py` - WhatsApp chat parsing and dataframe creation
- `stop_hinglish.txt` - Stop words used for word filtering
- `requirements.txt` - Python dependencies

## Notes

- The app expects the standard WhatsApp export format.
- Media messages are counted as `<Media omitted>` entries.
