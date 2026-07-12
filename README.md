# 🔎 AI Website Summarizer
### (Part of AI Engineering Module, Scaler - Class 1)

An AI-powered web application that summarizes the contents of any public website using **Groq's Llama 3.3 70B** model.

Built with **Python**, **Gradio**, **BeautifulSoup**, and the **OpenAI Python SDK**.

---

## Features

- 🌐 Fetches webpage content from any URL
- 🧹 Removes unnecessary HTML elements (navigation, scripts, styles, images, etc.)
- 🤖 Uses Groq's Llama 3.3 70B model for high-quality summaries
- 💻 Simple Gradio web interface
- ⚡ Fast inference through the Groq API

---

## Tech Stack

- Python
- Gradio
- Requests
- BeautifulSoup4
- Groq API
- OpenAI Python SDK
- python-dotenv

---

## Project Structure

```
AIWebsiteSummarizer/
│
├── app.py              # Gradio UI
├── scraper.py          # Website content extraction
├── summarizer.py       # AI summarization logic
├── requirements.txt
├── .gitignore
├── .env.example
└── README.md
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/vikramhankare/AIWebsiteSummarizer.git
```

Move into the project

```bash
cd AIWebsiteSummarizer
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## Environment Variables

Create a file named `.env`

```
GROQ_API_KEY=your_groq_api_key_here
```

You can obtain an API key from Groq.

---

## Run the Project

```bash
python app.py
```

The application will launch locally at

```
http://127.0.0.1:7860
```

If `share=True` is enabled, Gradio will also generate a public share link.

---

## How It Works

1. User enters a website URL.
2. The scraper downloads the webpage.
3. HTML is cleaned by removing navigation menus, scripts, styles, headers, footers, images, and other unnecessary elements.
4. Clean text is sent to Groq's Llama 3.3 70B model.
5. The AI generates a concise markdown summary.
6. The summary is displayed in the Gradio interface.

---

## Example

Input

```
https://openai.com
```

Output

```
OpenAI develops advanced AI models and tools including ChatGPT.
The website provides information about products, research,
API services, safety initiatives, and company updates.
```

---

## Future Improvements

- Support PDF summarization
- Support YouTube transcript summarization
- Multi-language summaries
- Adjustable summary length
- Download summary as Markdown or PDF
- Stream AI responses
- Docker support

---

## License

This project is licensed under the MIT License.
