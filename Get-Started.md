### 1. Installation

Download the latest release, extract it, and copy the `xray.koplugin` folder to your KOReader plugins directory (`~/.config/koreader/plugins/`) and restart KOReader.

### 2. Get an API Key

You'll need an API key to generate the data. **Google Gemini** is highly recommended because it offers a generous free tier that is more than enough for this plugin.
1. Go to [Google AI Studio](https://makersuite.google.com/app/apikey).
2. Sign in and click "Create API Key".
3. Copy the key (it usually starts with `AIza...`).

*(Alternatively, you can use a paid ChatGPT API key from OpenAI).*

### 3. Setup in KOReader

1. Open any book in KOReader.
2. Navigate to **Menu → X-Ray → AI Settings**.
3. Select **Google Gemini API Key** and paste your key.

### 4. Fetch Data

1. Go to **Menu → X-Ray → Fetch AI Data**.
2. Wait about 10-15 seconds for the API to analyze the text.
3. Once it's done, you can access all the X-Ray features offline.

## Usage

You can access the plugin through the standard top menu (**Menu → X-Ray**) or set up a quick gesture in KOReader's gesture manager. 

**Main menu options:**
- **Characters:** View all characters, search for specific ones, or filter by who appears in the current chapter.
- **Timeline:** View a chronological list of major events.
- **Historical Figures:** See real-world people mentioned in the book and their historical context.
- **My Character Notes:** Add or edit personal notes for specific characters.
- **Clear Cache:** Deletes the downloaded data for the current book so you can re-fetch it.

## Configuration (Optional)

If you prefer to configure the plugin manually instead of using the UI, you can create an `xray.koplugin/config.lua` file:

```lua
return {
    -- API Keys
    gemini_api_key = "AIzaSy...",
    chatgpt_api_key = "sk-...",
    
    -- Default Provider
    default_provider = "gemini",  -- or "chatgpt"
    
    -- Model Selection
    gemini_model = "gemini-1.5-flash", 
}