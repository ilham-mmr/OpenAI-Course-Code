$content = @"

# Mastering OpenAI - Course Code Repository

Welcome to the **Mastering OpenAI** course! 🚀 This repository contains all the code, notebooks, and projects you'll build throughout the course. Whether you're just starting with the OpenAI API or diving into advanced applications, you'll find practical examples and hands-on projects here.

## 📚 Table of Contents

- [Quick Start](#quick-start)
- [Prerequisites & Setup](#prerequisites--setup)
- [Course Structure](#course-structure)
  - [Phase 1: Foundations](#phase-1-foundations)
  - [Phase 2: Advanced API Usage](#phase-2-advanced-api-usage)
  - [Phase 3: Real-World Projects](#phase-3-real-world-projects)
  - [Phase 4: Advanced AI Features](#phase-4-advanced-ai-features)
- [Running Projects](#running-projects)
- [Troubleshooting](#troubleshooting)

---

## Quick Start

1. **Clone or download** this repository
2. **Set up your environment** (see [Prerequisites & Setup](#prerequisites--setup))
3. **Run your first notebook** from `02_Getting_Started/`
4. **Explore projects** in each numbered folder

---

## Prerequisites & Setup

### System Requirements

- **Python 3.8+** (3.9+ recommended)
- **pip** (Python package manager)
- **Jupyter Notebook** or **JupyterLab** (for running `.ipynb` files)

### Step 1: Get Your OpenAI API Key

1. Go to [platform.openai.com](https://platform.openai.com)
2. Sign up for an account (or log in if you have one)
3. Navigate to **API keys** in your account settings
4. Create a new API key and copy it

### Step 2: Set Up Your Environment

1. In the root directory of this repository, create a `.env` file:
   `OPENAI_API_KEY=your_api_key_here`
   ⚠️ **Important:** Never commit `.env` to version control. It contains sensitive credentials.

2. Install required dependencies:
   `bash
pip install -r requirements.txt
`

   Or install manually:
   `bash
pip install openai python-dotenv tiktoken flask
`

### Step 3: Launch Jupyter

`bash
jupyter notebook
`

This opens Jupyter in your browser. Navigate to any `.ipynb` file to get started!

---

## Course Structure

The course is organized into **4 learning phases**, each building on the previous one.

### Phase 1: Foundations

_Get up to speed with OpenAI API basics, model selection, and key parameters._

📁 **02_Getting_Started/**

- `Our_First_Request.ipynb` — Make your first API call with Python
- `Models.ipynb` — Understand different model options
- `Echo and N.ipynb` — Generate multiple responses
- `Max_Tokens.ipynb` — Control response length
- `Stop Sequences.ipynb` — Stop generation at specific points

📁 **03_Color_Palette_Generator/**

- `Simple Color Palette Generator.ipynb` — Build a color palette generator using GPT
- `ColorPaletteFlaskApp/` — Same concept as a web app
  - `app.py` — Flask backend
  - `templates/index.html` & `static/app.js` — Frontend interface

📁 **04_Important_Parameters/**

- `Temperature.ipynb` — Control creativity vs consistency
- `Top P.ipynb` — Nucleus sampling explained
- `Penalties.ipynb` — Frequency and presence penalties
- `Stream.ipynb` — Stream responses in real-time

**What you'll learn:** API authentication, parameter tuning, output formatting, web app deployment basics

---

### Phase 2: Advanced API Usage

_Master the Chat API, GPT-4, and token counting for cost optimization._

📁 **05_Chat_API_GPT4/**

- `Chat API.ipynb` — Transition from Completions to Chat API
- `Color Palette Generator Chat GPT4 Version.ipynb` — Rebuild with GPT-4

📁 **06_GPT4_Chatbot/**

- `chatbot.py` — Build a multi-turn conversational AI

📁 **07_GPT4_With_Code/**

- `Asking GPT4 To Write Code.ipynb` — Get GPT-4 to generate code
- `JS To Python.ipynb` — Convert JavaScript to Python
- `Working With Code.ipynb` — Code analysis workflows
- `Time Complexity.ipynb` — Analyze algorithm complexity with GPT

📁 **08_TikToken/**

- `TikToken.ipynb` — Count tokens in text and messages
- Learn to estimate costs before making API calls

**What you'll learn:** Chat-based interactions, context management, token economics, code generation

---

### Phase 3: Real-World Projects

_Build practical applications that solve real problems._

📁 **09_Code_Reviewer_Bots/**

- `Basic_Code_Reviewer/` — Simple code review tool
  - `reviewer.py` — Main script
- `Interactive_Code_Reviewer/` — Enhanced version with examples
  - `interactive_review.py` — Interactive CLI interface

📁 **10_Spotify_Project/**

- `Spotify Prompt.ipynb` — Prompt engineering for music recommendations
- `PlaylistGenerator/`
  - `basic.py` — Simple playlist generator
  - `final.py` — Advanced version with refinements

📁 **11_Reddit_Sentiment_Analysis/**

- `Reddit Sentiment Analysis.ipynb` — Analyze sentiment from Reddit data
- Uses sample data: `epl_top_8.csv`

📁 **12_Book_Summarizer/**

- `summarize.py` — Summarize long texts efficiently
- `utilities.py` — Helper functions for text processing
- `cache.json` — Store summaries for reuse

**What you'll learn:** Working with external data, sentiment analysis, API efficiency, building complete applications

---

### Phase 4: Advanced AI Features

_Explore cutting-edge AI capabilities beyond text: images, audio, and embeddings._

📁 **13_DALLE/**

- `DALL-E Basics.ipynb` — Generate images from text descriptions
- `DALL-E Edits.ipynb` — Edit existing images
- `DALL-E Image Variations.ipynb` — Create variations of an image
- `Saving DALL-E Images.ipynb` — Download and store generated images

📁 **14_Stable_Diffusion_CYOA/**

- `Stability AI SDK.ipynb` — Use Stability AI for image generation
- `CYOA_App/` — "Choose Your Own Adventure" game with AI-generated images
  - `app.py`, `templates/`, `static/` — Full web application

📁 **15_Whisper/**

- `Whisper Basics.ipynb` — Transcribe audio to text
- `Whisper Local.ipynb` — Run Whisper locally (no API key needed)
- `Whisper Transcribe Languages.ipynb` — Transcribe in multiple languages
- `Whisper Translation.ipynb` — Translate audio to English

📁 **Embeddings/**

- `Embedding Basics.ipynb` — Convert text to vector embeddings
- `Embeddings - Movies plotting with Atlas.ipynb` — Visualize embeddings in 2D/3D space

📁 **F1_Embeddings_Project/**

- `F1_QA_Assistant.ipynb` — Build a Q&A system using embeddings
- Works with F1 racing data: `f1_2022.csv`
- `f1_utilities.py`, `utilities.py` — Helper functions

**What you'll learn:** Multimodal AI, image generation & manipulation, audio processing, embeddings for semantic search

---

## Running Projects

### Running Jupyter Notebooks (.ipynb)

1. Start Jupyter:
   `bash
jupyter notebook
`
2. Navigate to the folder with the notebook
3. Click on the `.ipynb` file to open it
4. Press **Shift + Enter** to run each cell sequentially
5. Modify code and experiment!

**Example:** Running `02_Getting_Started/Our_First_Request.ipynb`

- Open the notebook
- The first cells import libraries and load your API key from `.env`
- Run each cell and see the API responses

### Running Flask Web Apps

Apps like the Color Palette Generator have a web interface:

1. Navigate to the app folder:
   `bash
cd 03_Color_Palette_Generator/ColorPaletteFlaskApp/
`

2. Run the Flask app:
   `bash
python app.py
`

3. Open your browser and go to:
   `http://localhost:5000`

4. Interact with the app UI

### Running Python Scripts

Some projects are standalone scripts:

**Code Reviewer:**
`bash
cd 09_Code_Reviewer_Bots/Basic_Code_Reviewer/
python reviewer.py
`

**Book Summarizer:**
`bash
cd 12_Book_Summarizer/
python summarize.py "Your text here or path to file"
`

**Spotify Playlist Generator:**
`bash
cd 10_Spotify_Project/PlaylistGenerator/
python basic.py
`

**F1 QA Assistant:**
`bash
cd F1_Embeddings_Project/
jupyter notebook F1_QA_Assistant.ipynb
`

---

## Verification Checklist

Follow these steps to verify everything is set up correctly:

### ✅ Test 1: Environment Setup

`bash
python -c "import openai; print('OpenAI installed successfully')"
python -c "from dotenv import dotenv_values; print('.env loading works')"
`

### ✅ Test 2: API Key

Open a notebook and run:
``python
from dotenv import dotenv_values
config = dotenv_values(".env")
openai.api_key = config["OPENAI_API_KEY"]

# If no error, your key is configured!

``

### ✅ Test 3: Make Your First API Call

Run the notebook: `02_Getting_Started/Our_First_Request.ipynb`

Expected result: You should see a response from GPT!

### ✅ Test 4: Try a Flask App

``bash
cd 03_Color_Palette_Generator/ColorPaletteFlaskApp/
python app.py

# Visit http://localhost:5000

``

---

## Troubleshooting

### "ModuleNotFoundError: No module named 'openai'"

**Solution:** Install dependencies:
`bash
pip install openai python-dotenv tiktoken flask
`

### "AuthenticationError: Invalid API key"

**Solution:**

1. Double-check your `.env` file has the correct format:
   `OPENAI_API_KEY=sk-...`
2. Verify you copied the full key from OpenAI dashboard
3. Make sure `.env` is in the root directory of this repository

### "No such file or directory: '.env'"

**Solution:** Create a `.env` file in the root directory with your API key

### Jupyter won't start

**Solution:** Make sure Jupyter is installed:
`bash
pip install jupyter
jupyter notebook
`

### Flask app says "Port 5000 already in use"

**Solution:** Either stop the other app using port 5000, or modify `app.py` to use a different port:
`python
app.run(port=5001)  # Change to any unused port
`

### "Rate limited" error from OpenAI API

**Solution:**

- Check your account usage at [platform.openai.com/account/usage](https://platform.openai.com/account/usage)
- Wait a minute and retry
- Ensure you're not making thousands of requests rapidly
- Consider adjusting `max_tokens` to reduce costs

---

## Resources

- 📖 [OpenAI API Documentation](https://platform.openai.com/docs/)
- 🔑 [API Keys Management](https://platform.openai.com/account/api-keys)
- 💰 [Usage & Billing](https://platform.openai.com/account/usage/overview)
- 📊 [OpenAI Models Overview](https://platform.openai.com/docs/models)
- 🎓 [Learning Center](https://platform.openai.com/learn)

---

## Course Source

This course repository is based on: **Mastering OpenAI** from Udemy (https://udemy.com/course/mastering-openai)

---

## Tips for Success

1. **Start with Phase 1** — Understand the basics before advanced topics
2. **Experiment freely** — Modify prompts, parameters, and code to learn
3. **Build incrementally** — Each project builds on previous concepts
4. **Read the OpenAI docs** — They're accessible and well-written
5. **Monitor your API usage** — Keep an eye on costs as you explore
6. **Join communities** — OpenAI Discord, Reddit r/OpenAI, etc.

---

Happy learning! 🎉
"@

$content | Set-Content -Path Readme.md -Encoding UTF8
