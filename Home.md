# Welcome to yt-study

**yt-study** is an advanced CLI tool that transforms YouTube videos into high-quality, structured study notes using Large Language Models (LLMs).

## 📚 Documentation Index

### 🚀 Getting Started
-   [**Installation Guide**](Installation.md): Setup instructions for pip, uv, and source.
-   [**Quick Start**](Usage.md#quick-start): Generate your first set of notes in minutes.

### ⚙️ Configuration & Customization
-   [**Configuration Guide**](Configuration.md): Setup API keys, default models, and concurrency settings.
-   [**Supported Models**](Configuration.md#advanced-model-selection): Choose between Gemini, GPT-4, Claude, and others.

### 📖 Usage Guides
-   [**CLI Reference**](Usage.md): Comprehensive guide to commands and flags.
-   [**Batch Processing**](Usage.md#3-batch-processing-file-input): How to process playlists and lists of URLs.
-   [**Troubleshooting & FAQ**](FAQ.md): Solutions for common errors (IP blocks, missing transcripts).

### 🛠 Internals
-   [**Architecture**](Architecture.md): Deep dive into the orchestrator, providers, and data flow.

---

## Why yt-study?

Video tutorials are great, but they are linear and hard to search. `yt-study` solves this by:

1.  **Extracting Knowledge**: Converting audio transcripts into text.
2.  **Structuring Content**: Using LLMs to organize information into headers, bullet points, and code blocks.
3.  **Preserving Context**: Handling long videos via recursive chunking so no detail is lost.
4.  **Breaking Down Barriers**: Translating foreign language content into English notes automatically.

## Community

-   [GitHub Repository](https://github.com/whoisjayd/yt-study)
-   [Report a Bug](https://github.com/whoisjayd/yt-study/issues/new?template=bug_report.yml)
-   [Request a Feature](https://github.com/whoisjayd/yt-study/issues/new?template=feature_request.yml)
