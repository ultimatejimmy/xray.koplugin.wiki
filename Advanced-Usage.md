

If you want to dig a bit deeper into what the plugin can do, here are a few extra features.

## Gestures

You can tie the X-Ray menu to any of KOReader's gestures (like corner taps or edge swipes):
1. Go to **Menu → Settings → Taps and Gestures → Gesture Manager**.
2. Pick whatever gesture you prefer.
3. Look for **X-Ray Quick Menu** or **X-Ray Characters** in the action list and assign it.

## Manual Config Editing

While most settings are handled through the UI, you can manually enter your API keys by editing `xray_config.lua` in the plugin folder. It should look like this:

```lua
-- X-Ray API Configuration

return {
    -- Google Gemini API Key
    -- To get an API key: https://makersuite.google.com/app/apikey
    -- Enter your API key here:
    gemini_api_key = "AIzaSy...", 
    
    -- ChatGPT API Key 
    -- To get an API key: https://platform.openai.com/api-keys
    -- Enter your API key here:
    chatgpt_api_key = "sk-...",  
}
```

Note: Other settings like model selection and spoiler preferences are managed through the on-screen menu and stored in a separate `settings.json` file outside the plugin folder, so your settings will persist even if you uninstall and reinstall the plugin.

## Maintenance Tools

Under the Maintenance menu, you'll find a few useful utilities:

- **Clear Cache**: Sometimes the AI gets confused or returns weird data. Hit this to wipe the saved file for your current book and start fresh.
- **Troubleshooting**: If things aren't working right, take a look at the `xray.log` file in the plugin folder. It usually points directly to whatever is going wrong.

## Adding New Languages

The plugin natively supports 8 languages (English, German, French, Spanish, Brazilian Portuguese, Russian, Turkish, and Simplified Chinese). If your language isn't supported yet, you can request it and we can add additional languages, or you can easily add it yourself! The plugin requires two separate translation files:

1.  **UI Strings (`languages/<lang>.po`)**: This handles the buttons, menus, and messages. You can use `en.po` as a template and translate the `msgstr` values.
2.  **AI Prompts (`prompts/<lang>.lua`)**: This is crucial because it tells the AI to provide descriptions and summaries in your language. Without this, the AI may respond in English even if the UI is localized.

Once you've created these files, the plugin will automatically detect them in the **Menu → X-Ray → Language** settings. 

We welcome pull requests for new languages!

