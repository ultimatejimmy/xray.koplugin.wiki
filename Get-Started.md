# Get Started

Here's how to install the plugin and get everything set up.

## 1. Installation

1. Grab the [latest release](https://github.com/ultimatejimmy/koreader-xray-plugin/releases) and extract the zip file.
2. Copy the `xray.koplugin` folder into your KOReader plugins directory. 
   - **Linux/Android**: `~/.config/koreader/plugins/`
   - **Kindle/Kobo**: `mnt/us/koreader/plugins/` (or wherever your plugins folder is)
3. Restart KOReader.

[Screenshot Placeholder: Plugins Folder Structure]

## 2. Get an API Key

The plugin needs an API key to process the book's text. Google Gemini is generally the best option since their free tier gives you plenty of requests.

### Google Gemini (Recommended)
1. Go to [Google AI Studio](https://aistudio.google.com/).
2. Sign in and click "Create API Key".
3. Copy the key.

### OpenAI ChatGPT 
If you prefer ChatGPT:
1. Go to your [OpenAI Dashboard](https://platform.openai.com/api-keys).
2. Generate a new secret key. 
*(Keep in mind you'll need a funded OpenAI account for this).*

## 3. Setup in KOReader

1. Open any book in KOReader.
2. Go to **Menu → X-Ray → Settings → AI Settings**.
3. Select either the Google Gemini or ChatGPT option and paste your key in.
4. You can also pick your primary model here. `gemini-1.5-flash` is a solid default.

[Screenshot Placeholder: AI Settings Menu]

## 4. Fetching Data

1. With a book open, navigate to **Menu → X-Ray → Fetch X-Ray Data**.
2. Give it about 30 to 60 seconds to run.
3. A summary will pop up when it's done. Everything is now saved locally, so you don't need an internet connection to use X-Ray for this book again.

[Screenshot Placeholder: Fetching Data Progress]

Next, check out the **[Core Features](Core-Features)** to see what you can do.
