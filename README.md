# openai-text-summarize
A simple Python script that uses OpenAI's GPT-3.5-turbo to summarize text with adjustable word counts.
# Simple OpenAI Text Summarizer

A lightweight Python script that uses the OpenAI API (`gpt-3.5-turbo`) to generate concise summaries of text. 
This script handles API authentication securely using environment variables.

## 🚀 Features

* **Quick Summarization:** Uses GPT-3.5 to condense long text blocks.
* **Customizable:** detailed in the code, you can adjust word count limits.
* **Metadata:** Returns the summary plus the original and new character counts.
* **Secure:** Uses a `.env` file to keep your API key safe.

## 📋 Prerequisites

* **Python 3.7+** installed on your machine.
* **OpenAI API Key**: You need an active key from [OpenAI](https://platform.openai.com/).

## 🛠️ Setup & Installation

Since you are adding this file manually:

1.  **Download the Script**
    Ensure `summarizer_simple.py` is in your project folder.

2.  **Install Python Dependencies**
    Open your terminal or command prompt in the folder and run the following command. 
    
    *Note: This script uses the older OpenAI syntax. You must install a version lower than 1.0.0:*
    ```bash
    pip install "openai<1.0.0" python-dotenv
    ```

3.  **Configure API Key**
    Create a new file named `.env` in the same folder and add your key:
    ```env
    OPENAI_API_KEY=sk-your_actual_api_key_here
    ```

## 💻 Usage

### Running the Script
To test the summarizer with the default sample text included in the file:

```bash
python summarizer_simple.py
