# Article Generator from Links (n8n)

A simple n8n workflow that takes a URL (article or YouTube video), does some basic research, and generates a draft article posted to GitHub.

## 🤔 What This Does

1. User submits a link 
2. Workflow extracts the content from the link
3. An LLM generates a short article based on that content
4. The article gets pushed to a GitHub repository as a markdown file

## 🧩 Current Limitations

- **YouTube support is not fully implemented** - the workflow is structured to handle it, but right now it works best with text-based articles
- **The output is basic** - it creates a simple draft, not a polished final piece
- **GitHub is just a placeholder** - ideally this would post to a CMS or blog platform

## 📦 Built With

- n8n (open source)
- LLM API (OpenAI or similar)
- GitHub API

## 🔧 Why I Built This

This was a learning project to understand:
- Integrating multiple APIs
- Working with JSON data structures

It took longer than expected, especially getting used to JSON parsing and API authentication.

## 🚀 Room for Improvement

There's a lot that could be added:
- Proper YouTube video transcription and analysis
- Better content extraction (currently basic)
- Publishing to WordPress, Medium, or a blog
- Adding images to the generated articles
- Better prompt engineering for higher quality outputs

## 📂 Setup

1. Import the workflow into n8n
2. Add your API keys (LLM, GitHub)
3. Configure the webhook URL
4. Test by sending a link

---

**Status:** Working but basic. A good starting point for something bigger.
