# Advanced Configuration

If you want to configure custom API endpoints, edit the raw configuration files, or integrate custom models, this page outlines the advanced setup options.

---

## Manual Config Editing

While most settings are handled through the UI, you can manually enter your API keys or customize the default behaviour by editing `xray_config.lua` in the plugin folder (`koreader/plugins/xray.koplugin/xray_config.lua`).

Here is a template config file:

```lua
-- X-Ray API Configuration

return {
    -- Google Gemini API Key
    -- To get an API key: https://aistudio.google.com/
    gemini_api_key = "", 
    
    -- ChatGPT API Key 
    -- To get an API key: https://platform.openai.com/api-keys
    chatgpt_api_key = "",  

    -- DeepSeek API Key
    -- To get an API key: https://platform.deepseek.com/
    deepseek_api_key = "",

    -- Anthropic Claude API Key
    -- To get an API key: https://console.anthropic.com/
    claude_api_key = "",

    -- Custom API slot 1 (e.g., OpenRouter, any OpenAI-compatible endpoint)
    custom1_api_key  = "",   -- Your API key for this endpoint
    custom1_endpoint = "",   -- e.g., "https://openrouter.ai/api/v1/chat/completions"
    custom1_model    = "",   -- e.g., "google/gemini-3.8-flash"
    custom1_format   = "",   -- optional: "openai" or "anthropic" (default: auto-detected from endpoint)
    custom1_headers  = "",   -- optional: extra HTTP headers, one per line, e.g., "CF-Access-Client-Id: xxx\nCF-Access-Client-Secret: yyy"

    -- Custom API slot 2 (e.g., a local Ollama server)
    custom2_api_key  = "",
    custom2_endpoint = "",   -- e.g., "http://localhost:11434/v1/chat/completions"
    custom2_model    = "",   -- e.g., "llama3"
    custom2_format   = "",   -- optional: "openai" or "anthropic" (default: auto-detected from endpoint)
    custom2_headers  = "",   -- optional: extra HTTP headers, one per line ("Header-Name: value")
}
```

> [!NOTE]
> Settings like model selection, language preferences, and spoiler modes are managed through the on-screen UI menu and stored in a separate `settings.json` file outside the plugin folder. This ensures your settings persist even if you uninstall and reinstall the plugin.

---

## Custom API Providers

For advanced users, you can configure up to two custom API providers (e.g., **OpenRouter**, **openmodel.ai**, LiteLLM, or a self-hosted server) supporting either OpenAI or Anthropic payload formats.

- **Configurable Endpoint**: Set your own endpoint (e.g., `https://openrouter.ai/api/v1/chat/completions` or `https://api.openmodel.ai/v1/messages`).
- **Auto-Format Detection**: The plugin automatically detects Anthropic-compatible endpoints (if the URL contains `/v1/messages` or `/messages`) and formats the request body/headers accordingly. You can also explicitly set `"openai"` or `"anthropic"` in the `customX_format` config key.
- **Reasoning Models**: If your custom model is a reasoning model (e.g., DeepSeek-R1), toggle **Is Reasoning Model** in the UI to allocate a larger token budget for extended thinking chains.
- **Provider-Specific Headers**: The plugin automatically includes required attribution headers (like `HTTP-Referer` and `X-Title` for OpenRouter) and required version/authorization headers for Anthropic-compatible endpoints.
- **Custom HTTP Headers**: If your endpoint sits behind an authenticating gateway or proxy (such as Cloudflare Access), set `custom1_headers` or `custom2_headers` in `xray_config.lua` as a newline-separated string of `Header-Name: value` lines (e.g., `"CF-Access-Client-Id: xxx\nCF-Access-Client-Secret: yyy"`). These headers are applied to every request and connection test for that slot, and are preserved in your config backup across plugin updates.

---

## KOReader Dispatcher Actions & Hardware Keys

The plugin registers full Dispatcher actions, enabling you to bind physical hardware buttons, custom key events, or multi-touch gestures to specific X-Ray features via KOReader's **Gesture Manager** or **Key Mapping**:

| Dispatcher Action ID | Action Title | Target View |
|---|---|---|
| `xray_quick_menu` | `X-Ray: Quick Menu` | Opens X-Ray Quick Menu overlay |
| `xray_full_menu` | `X-Ray: Full Menu` | Opens full X-Ray multi-tab menu |
| `xray_characters` | `X-Ray: Characters` | Jumps directly to Characters list |
| `xray_locations` | `X-Ray: Locations` | Jumps directly to Locations list |
| `xray_terms` | `X-Ray: Glossary & Terms` | Jumps directly to Glossary & Terms |
| `xray_timeline` | `X-Ray: Plot Timeline` | Jumps directly to Timeline view |
| `xray_historical_figures` | `X-Ray: Historical Figures` | Jumps directly to Historical Figures |
| `xray_open_image_gallery` | `X-Ray: Images & Maps` | Opens the full Image Gallery |
| `xray_images` | `X-Ray: Images` | Opens X-Ray Images view |

---

## Maintenance & Logs

Under the Maintenance menu (**Tools Menu → X-Ray → Settings → Maintenance**), you'll find several useful utilities:

- **Rebuild X-Ray Data (Clean Fetch)**: Purges all cached entities, mentions, and state history for the current book and performs a clean initial fetch from scratch. Useful when switching book modes, changing verbosity levels, or resetting accidental duplicate merges.
- **Clear Cache**: Wipes the saved cache file for your current book.
- **View Log**: Opens the plugin's `xray.log` file in a scrollable viewer directly inside KOReader — no file manager needed. The viewer automatically scrolls to the bottom so the most recent entries are immediately visible. This is the fastest way to see what the plugin is doing or to diagnose a problem.
- **Reset All Settings to Default**: Reverts all plugin options to their factory settings.
- **Beta Channel**: Opt into pre-release builds to test the latest features before they are officially released.

---

## Related Pages

- **[AI Providers & Models](6.-AI-Providers-&-Models)** — details on the supported model providers and reasoning settings.
- **[Data Management & Settings](5.-Data-Management)** — settings available in the UI for database management, languages, and updates.
- **[External Data Format (`xray_cache.json`)](External-Data-Format)** — JSON cache schema and overwrite-protection guide for third-party connectors.
